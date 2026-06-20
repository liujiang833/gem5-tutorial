# 第二章 · Ruby 内存子系统

gem5 提供两套缓存/内存子系统：**Classic** 与 **Ruby**。Classic 用一组通用的 `Cache` SimObject 拼装层级，一致性由总线 snooping 隐式完成，适合快速搭建；**Ruby** 则把缓存一致性协议作为"一等公民"——协议用专门的领域语言 **SLICC** 描述，编译成 cycle 级的状态机，可以精确建模 cache-to-cache 传输、目录、invalidation、片上网络等多核行为。研究多核访存与一致性时，Ruby 是必需的工具。

本章自底向上分析 Ruby：先看一次访存请求如何从 Core 进入 Ruby（2.1），再看协议状态机如何建模（2.2），然后是缓存的实例化与配置（2.3）。在此基础上，**2.4 以 ARM 的 CHI 协议为例，用一个多线程整数矩阵乘法（igemm）量化"共享 L2 相对私有 L2"对 DDR 带宽的节省**；最后分析承载一致性消息的片上网络（2.5）。

> 本章所有源码引用基于 **gem5 v25.1**，路径相对仓库根目录的 `gem5-study/` 子模块。

> **构建提示**：本仓库 `gem5-study/build_opts/ARM` 默认 `PROTOCOL="CHI"`，即 `scons build/ARM/gem5.opt` 直接得到 **CHI** 协议二进制（用于 2.4）。2.1–2.3 的示例使用 **MESI_Two_Level** 教学协议，需额外构建：`scons build/ARM_MESI_Two_Level/gem5.opt PROTOCOL=MESI_Two_Level`。

> **运行约定**：可运行的配置脚本已归档在 gem5 仓库内的 `jl-tutorials/ch2/`（分支 `gem5-tutorial-dev`）。本章所有 `scons` / `./build/...` 命令均假定**工作目录为 gem5 仓库根目录**（即本仓库的 `gem5-study/` 子模块）。

---

## 2.1 Core 与 Ruby 的连接机制

O3CPU（第一章）的访存请求以 classic 的 `Packet` 形式从 dcache/icache port 发出。Ruby 内部却是消息驱动的协议世界。连接两者的桥梁是 **RubyPort** 与 **Sequencer**。

### 2.1.1 连接拓扑

```
   O3CPU                RubyPort / Sequencer              Ruby 协议世界
 ┌────────┐  Packet   ┌──────────────────────┐  RubyRequest  ┌──────────────┐
 │ dcache │──────────▶│ MemResponsePort       │─────────────▶│ L1Cache      │
 │  port  │◀──────────│  recvTimingReq()      │              │ Controller   │
 └────────┘  响应回调  │  ↓ makeRequest()      │◀─────────────│ (状态机)      │
              ▲        │ Sequencer             │  hitCallback └──────────────┘
              │        │  m_RequestTable       │
       ruby_hit_callback└──────────────────────┘
```

`RubyPort` 是一个 `ClockedObject`，内部封装了若干 classic 端口类，用于把 `Packet` 世界对接到 Ruby：

**源码位置**：[`src/mem/ruby/system/RubyPort.hh:64-245`](../gem5-study/src/mem/ruby/system/RubyPort.hh)

```cpp
class RubyPort : public ClockedObject
{
  public:
    class MemRequestPort : public QueuedRequestPort { /* ... */ };

    class MemResponsePort : public QueuedResponsePort
    {
      public:
        void hitCallback(PacketPtr pkt);
        void evictionCallback(Addr address);
      protected:
        bool recvTimingReq(PacketPtr pkt);   // CPU 请求的入口
    };
```

`Sequencer` 继承自 `RubyPort`，是真正负责"请求排队、状态追踪、回调 CPU"的核心。

**源码位置**：[`src/mem/ruby/system/Sequencer.hh:85-371`](../gem5-study/src/mem/ruby/system/Sequencer.hh)

### 2.1.2 请求入口：从 Packet 到 RubyRequest

CPU 的 timing 请求首先抵达 `MemResponsePort::recvTimingReq()`，它在保存好返回路径（SenderState）后调用 `owner.makeRequest(pkt)`：

**源码位置**：[`src/mem/ruby/system/RubyPort.cc:249-341`](../gem5-study/src/mem/ruby/system/RubyPort.cc)

```cpp
bool
RubyPort::MemResponsePort::recvTimingReq(PacketPtr pkt)
{
    // ... pio / cache-maintenance 等特殊情况处理 ...

    // 保存请求来源端口，供响应时回溯
    pkt->pushSenderState(new SenderState(this));

    // 提交给 Ruby
    RequestStatus requestStatus = owner.makeRequest(pkt);

    if (requestStatus == RequestStatus_Issued) {
        return true;
    }
    // 未能下发：弹出 SenderState，加入重试队列
    SenderState *ss = safe_cast<SenderState *>(pkt->popSenderState());
    delete ss;
    addToRetryList();
    return false;
}
```

`Sequencer::makeRequest()` 把 classic `Packet` 的命令翻译成 `RubyRequestType`（LD/ST/IFETCH/ATOMIC/Locked_RMW…），做完容量与阻塞检查后，登记到请求表并下发：

**源码位置**：[`src/mem/ruby/system/Sequencer.cc:951-1087`](../gem5-study/src/mem/ruby/system/Sequencer.cc)

```cpp
RequestStatus
Sequencer::makeRequest(PacketPtr pkt)
{
    if ((m_outstanding_count >= m_max_outstanding_requests) &&
        !pkt->req->isHTMAbort()) {
        return RequestStatus_BufferFull;     // MSHR 满，反压 CPU
    }
    // ... 根据 pkt 类型确定 primary_type / secondary_type ...
    //     例如普通读 → RubyRequestType_LD，普通写 → RubyRequestType_ST

    RequestStatus status = insertRequest(pkt, primary_type, secondary_type);
    if (status != RequestStatus_Ready && status != RequestStatus_Aliased)
        return status;
    if (status != RequestStatus_Aliased)
        issueRequest(pkt, secondary_type);    // 真正构造 RubyRequest 并入队
    return RequestStatus_Issued;
}
```

### 2.1.3 请求表：排序与合并

Sequencer 用一张以**缓存行地址**为键的请求表追踪所有未完成请求。同一行的请求被串到一个链表里，从而实现对同地址访问的串行化与合并（coalescing）。

**源码位置**：[`src/mem/ruby/system/Sequencer.hh:242-244`](../gem5-study/src/mem/ruby/system/Sequencer.hh)

```cpp
// RequestTable 同时容纳读写请求并处理 aliasing
std::unordered_map<Addr, std::list<SequencerRequest>> m_RequestTable;
// 不带地址的请求（如 TLBI），保证彼此不 alias
std::unordered_map<uint64_t, SequencerRequest> m_UnaddressedRequestTable;
```

`insertRequest()` 在插入时若发现该行已有未完成请求，则返回 `RequestStatus_Aliased`——后到的请求"搭车"等待，不再单独下发到协议层：

**源码位置**：[`src/mem/ruby/system/Sequencer.cc:307-385`](../gem5-study/src/mem/ruby/system/Sequencer.cc)

```cpp
Addr line_addr = makeLineAddress(pkt->getAddr());
auto &seq_req_list = m_RequestTable[line_addr];
seq_req_list.emplace_back(pkt, primary_type, secondary_type, curCycle());
m_outstanding_count++;
if (seq_req_list.size() > 1) {
    return RequestStatus_Aliased;     // 同行已有在途请求 → 合并
}
```

### 2.1.4 构造 RubyRequest 并入队

`issueRequest()` 把请求封装成一个 `RubyRequest` 消息，放进 controller 的 **mandatory queue**——这就是请求正式进入协议状态机的地方：

**源码位置**：[`src/mem/ruby/system/Sequencer.cc:1090-1179`](../gem5-study/src/mem/ruby/system/Sequencer.cc)

```cpp
msg = std::make_shared<RubyRequest>(clockEdge(), blk_size, m_ruby_system,
        pkt->getAddr(), pkt->getSize(), pc, secondary_type,
        RubyAccessMode_Supervisor, pkt, PrefetchBit_No, proc_id, core_id);

Tick latency = cyclesToTicks(
        m_controller->mandatoryQueueLatency(secondary_type));
m_mandatory_q_ptr->enqueue(msg, clockEdge(), latency, /* ... */);
```

`RubyRequest` 携带物理地址、行地址、请求类型、大小、PC 以及原始 `Packet` 指针：

**源码位置**：[`src/mem/ruby/slicc_interface/RubyRequest.hh:61-253`](../gem5-study/src/mem/ruby/slicc_interface/RubyRequest.hh)

```cpp
class RubyRequest : public Message
{
  public:
    Addr m_PhysicalAddress;
    Addr m_LineAddress;
    RubyRequestType m_Type;
    Addr m_ProgramCounter;
    int  m_Size;
    PacketPtr m_pkt;            // 回指原始 packet
    // ...
};
```

`RubyRequestType` 枚举本身用 SLICC 定义，编译期生成 C++ 头文件：

**源码位置**：[`src/mem/ruby/protocol/RubySlicc_Exports.sm:168-200`](../gem5-study/src/mem/ruby/protocol/RubySlicc_Exports.sm)

### 2.1.5 响应回调

协议处理完成后，controller 调用 Sequencer 的 `readCallback()` / `writeCallback()`，后者遍历该行的请求链表，对每个请求执行 `hitCallback()`，把数据写回 `Packet` 并最终通过 `ruby_hit_callback()` → `MemResponsePort::hitCallback()` 送回 CPU。

**源码位置**：[`src/mem/ruby/system/Sequencer.cc:597-640`](../gem5-study/src/mem/ruby/system/Sequencer.cc)（`readCallback`）、[`RubyPort.cc:484-506`](../gem5-study/src/mem/ruby/system/RubyPort.cc)（`ruby_hit_callback`）

至此，一次访存在 Ruby 中的"进-出"闭环完成：

```
recvTimingReq → makeRequest → insertRequest → issueRequest → mandatoryQueue
     │                                                            │
     │                                                       (协议状态机处理)
     ▼                                                            ▼
ruby_hit_callback ◀── hitCallback ◀── readCallback/writeCallback ◀┘
```

**配套用例**：见 [`jl-tutorials/ch2/ruby_mesi_two_level.py`](../gem5-study/jl-tutorials/ch2/ruby_mesi_two_level.py)。启用 `RubySequencer` 与 `ProtocolTrace` flag，即可追踪一次 load 从 CPU 进入 Ruby、经协议处理、再回调 CPU 的全过程：

```bash
./build/ARM_MESI_Two_Level/gem5.opt \
    --debug-flags=RubySequencer,ProtocolTrace \
    jl-tutorials/ch2/ruby_mesi_two_level.py 2>&1 | head -200
```

---

## 2.2 Ruby 的性能建模机制：SLICC 协议与状态机

### 2.2.1 SLICC 的核心概念

**SLICC**（Specification Language for Implementing Cache Coherence）用四个要素描述一个一致性协议：

| 要素 | 含义 |
|---|---|
| **State** | 缓存行的稳定状态（M/E/S/I）与瞬态状态（如 IS、IM——"已发请求等数据"） |
| **Event** | 触发状态转换的事件（来自 CPU 的 Load/Store，或来自网络的 Fwd_GETX/Inv） |
| **Action** | 转换时执行的原子动作（发消息、改数据、分配/释放 TBE） |
| **Transition** | `(当前状态, 事件) → (动作序列, 下一状态)` 的规则 |

SLICC 文件（`.sm`）经 SLICC 编译器生成 C++ 状态机类（如 `MESI_Two_Level_L1Cache_Controller`，继承 `AbstractController`），核心是一个 `doTransition()` 方法，按 `(state, event)` 分派到对应动作。

以 **MESI_Two_Level** 为例，协议由以下文件组成：

**源码位置**：[`src/mem/ruby/protocol/`](../gem5-study/src/mem/ruby/protocol/)
- `MESI_Two_Level-L1cache.sm` —— L1 控制器
- `MESI_Two_Level-L2cache.sm` —— L2/LLC 控制器（兼作目录）
- `MESI_Two_Level-dir.sm` —— 内存侧目录
- `MESI_Two_Level-msg.sm` —— 消息类型定义

### 2.2.2 L1 状态机

L1 的稳定状态就是经典的 MESI，外加若干瞬态状态：

**源码位置**：[`MESI_Two_Level-L1cache.sm:86-102`](../gem5-study/src/mem/ruby/protocol/MESI_Two_Level-L1cache.sm)

```
state_declaration(State, desc="Cache states", default="L1Cache_State_I") {
  // 稳定状态
  NP, AccessPermission:Invalid,    desc="Not present in either cache";
  I,  AccessPermission:Invalid,    desc="a L1 cache entry Idle";
  S,  AccessPermission:Read_Only,  desc="a L1 cache entry Shared";
  E,  AccessPermission:Read_Only,  desc="a L1 cache entry Exclusive";
  M,  AccessPermission:Read_Write, desc="a L1 cache entry Modified";
  // 瞬态状态
  IS, AccessPermission:Busy, desc="idle, issued GETS, 等数据";
  IM, AccessPermission:Busy, desc="idle, issued GETX, 等数据";
  SM, AccessPermission:Read_Only, desc="issued GETX from S, 等数据";
  // ...
}
```

一条典型的 **读缺失** 转换：从 `I/NP` 收到 `Load` 事件，分配缓存行与 TBE、向 L2 发 GETS、记一次 miss，然后进入瞬态 `IS` 等数据：

**源码位置**：[`MESI_Two_Level-L1cache.sm:1106-1113`](../gem5-study/src/mem/ruby/protocol/MESI_Two_Level-L1cache.sm)

```
transition({NP,I}, Load, IS) {
  oo_allocateL1DCacheBlock;
  i_allocateTBE;
  a_issueGETS;          // ← 发出一致性请求
  uu_profileDataMiss;
  po_observeMiss;
  k_popMandatoryQueue;
}
```

`a_issueGETS` 动作向 L2 发一条 GETS 控制消息：

**源码位置**：[`MESI_Two_Level-L1cache.sm:586-601`](../gem5-study/src/mem/ruby/protocol/MESI_Two_Level-L1cache.sm)

```
action(a_issueGETS, "a", desc="Issue GETS") {
  peek(mandatoryQueue_in, RubyRequest) {
    enqueue(requestL1Network_out, RequestMsg, l1_request_latency) {
      out_msg.addr := address;
      out_msg.Type := CoherenceRequestType:GETS;
      out_msg.Requestor := machineID;
      out_msg.Destination.add(mapAddressToRange(address, MachineType:L2Cache,
                        l2_select_low_bit, l2_select_num_bits, intToID(0)));
      out_msg.MessageSize := MessageSizeType:Control;
    }
  }
}
```

### 2.2.3 L2 状态机：共享 LLC 兼目录

在 MESI_Two_Level 中，**L2 既是共享的 LLC，又充当片上目录**——它在每个缓存行的 entry 里记录 Sharers（共享者集合）与 Exclusive（独占者）：

**源码位置**：[`MESI_Two_Level-L2cache.sm:144-150`](../gem5-study/src/mem/ruby/protocol/MESI_Two_Level-L2cache.sm)

```
structure(Entry, desc="...", interface="AbstractCacheEntry") {
  State CacheState,          desc="cache state";
  NetDest Sharers,           desc="tracks the L1 shares on-chip";   // ← 目录信息
  MachineID Exclusive,       desc="Exclusive holder of block";
  DataBlock DataBlk,         desc="data for the block";
  bool Dirty, default="false";
}
```

L2 的状态除了 `NP/SS/M`，还有 `MT`（Modified in a local L1，L2 副本可能已陈旧）：

**源码位置**：[`MESI_Two_Level-L2cache.sm:69-99`](../gem5-study/src/mem/ruby/protocol/MESI_Two_Level-L2cache.sm)

```
SS, AccessPermission:Read_Only,  desc="Shared, 同时存在于一个或多个 L1";
M,  AccessPermission:Read_Write, desc="Modified, 不在任何 L1 中";
MT, AccessPermission:Maybe_Stale,desc="Modified in a local L1, L2 副本假定陈旧";
```

这两类多核关键行为正是在 L2 状态机里完成的：

**① Cache-to-cache 传输**（数据在 L1 之间直接搬运）。当某行处于 `MT`（被某个 L1 独占且已修改），另一个 L1 来读/写时，L2 不自己回数据，而是**转发请求给当前独占者**：

**源码位置**：[`MESI_Two_Level-L2cache.sm:1107-1120`](../gem5-study/src/mem/ruby/protocol/MESI_Two_Level-L2cache.sm)

```
transition(MT, L1_GETX, MT_MB) {
  b_forwardRequestToExclusive;   // ← 转发给独占的 L1
  uu_profileMiss;
  set_setMRU;
  jj_popL1RequestQueue;
}
```

```
action(b_forwardRequestToExclusive, "b", desc="Forward request to the exclusive L1") {
  peek(L1RequestL2Network_in, RequestMsg) {
    enqueue(L1RequestL2Network_out, RequestMsg, to_l1_latency) {
      out_msg.Type := in_msg.Type;
      out_msg.Requestor := in_msg.Requestor;
      out_msg.Destination.add(cache_entry.Exclusive);   // 目标=独占者
      out_msg.MessageSize := MessageSizeType:Request_Control;
    }
  }
}
```

**② Invalidation**（写共享行时作废其他共享者）。当某行处于 `SS`（多个 L1 共享），有 L1 发来 `L1_GETX`（写意图）时，L2 把数据发给请求者，同时向**其余所有共享者**发 INV：

**源码位置**：[`MESI_Two_Level-L2cache.sm:1040-1047`](../gem5-study/src/mem/ruby/protocol/MESI_Two_Level-L2cache.sm)

```
transition(SS, L1_GETX, SS_MB) {
  d_sendDataToRequestor;                    // 带上需要的 ack 计数
  fwm_sendFwdInvToSharersMinusRequestor;    // ← 作废其他共享者
  set_setMRU;
  uu_profileHit;
  jj_popL1RequestQueue;
}
```

```
action(fwm_sendFwdInvToSharersMinusRequestor, "fwm", desc="...") {
  peek(L1RequestL2Network_in, RequestMsg) {
    enqueue(L1RequestL2Network_out, RequestMsg, to_l1_latency) {
      out_msg.Type := CoherenceRequestType:INV;
      out_msg.Destination := cache_entry.Sharers;
      out_msg.Destination.remove(in_msg.Requestor);   // 除请求者外全部
      out_msg.MessageSize := MessageSizeType:Request_Control;
    }
  }
}
```

理解这两条路径，就理解了"多核共享同一缓存行"时的全部代价：**写共享 = 一轮 invalidation + 等 ack；读他人修改的行 = 一次 cache-to-cache 转发**。下一节的容量分析与 2.4 的带宽实验都建立在此之上。

> 注：本仓库默认 ARM 二进制构建的是 **CHI** 协议（见 2.4）。CHI 同样用 Ruby/SLICC 框架，但状态空间更大、更贴近 Arm 实际的 AMBA CHI 规范；本节用结构更简洁的 MESI_Two_Level 讲清 SLICC 的基本范式。

**配套用例**：用多线程程序 + `--debug-flags=ProtocolTrace` 观察 MESI 状态转换：

```bash
./build/ARM_MESI_Two_Level/gem5.opt --debug-flags=ProtocolTrace \
    jl-tutorials/ch2/ruby_mesi_two_level.py 2>&1 | grep -E "GETS|GETX|INV|Fwd"
```

---

## 2.3 L1/L2 Cache 的实例化与配置

### 2.3.1 CacheMemory：Ruby 的缓存存储体

Ruby 中真正存放 tag/data 的 SimObject 是 `CacheMemory`（Python 侧名为 `RubyCache`）。它与协议控制器解耦：控制器负责"状态机逻辑"，`CacheMemory` 负责"存储与替换"。

**源码位置**：[`src/mem/ruby/structures/RubyCache.py:33-57`](../gem5-study/src/mem/ruby/structures/RubyCache.py)

```python
class RubyCache(SimObject):
    type = "RubyCache"
    cxx_class = "gem5::ruby::CacheMemory"

    size = Param.MemorySize("capacity in bytes")
    assoc = Param.Int("")
    replacement_policy = Param.BaseReplacementPolicy(TreePLRURP(), "")
    start_index_bit = Param.Int(6, "index start, default 6 for 64-byte line")
    is_icache = Param.Bool(False, "is instruction only cache")
    dataAccessLatency = Param.Cycles(1, "cycles for a data array access")
    tagAccessLatency = Param.Cycles(1, "cycles for a tag array access")
    resourceStalls = Param.Bool(False, "stall if there is a resource failure")
```

构造函数把这些参数落到 C++ 成员：

**源码位置**：[`src/mem/ruby/structures/CacheMemory.cc:69-85`](../gem5-study/src/mem/ruby/structures/CacheMemory.cc)

```cpp
CacheMemory::CacheMemory(const Params &p)
    : SimObject(p),
    dataArray(p.dataArrayBanks, p.dataAccessLatency, p.start_index_bit),
    tagArray(p.tagArrayBanks, p.tagAccessLatency, p.start_index_bit),
    cacheMemoryStats(this)
{
    m_cache_size = p.size;
    m_cache_assoc = p.assoc;
    m_replacementPolicy_ptr = p.replacement_policy;
    m_start_index_bit = p.start_index_bit;
    m_is_instruction_only_cache = p.is_icache;
}
```

关键参数：

| 参数 | 含义 | 调优影响 |
|---|---|---|
| `size` | 容量（字节） | 直接决定工作集是否驻留 |
| `assoc` | 组相联度 | 影响冲突缺失 |
| `replacement_policy` | 替换策略（默认 Tree-PLRU） | 影响复用模式下的命中率 |
| `start_index_bit` | 组索引起始位 | = log2(行大小)；多 bank L2 还要叠加 bank 选择位 |

### 2.3.2 stdlib 的两级 Ruby 层级

手写每个控制器、序列号、端口连接很繁琐。gem5 stdlib 把 MESI_Two_Level 的整套层级封装成一个组件：

**源码位置**：[`src/python/gem5/components/cachehierarchies/ruby/mesi_two_level_cache_hierarchy.py`](../gem5-study/src/python/gem5/components/cachehierarchies/ruby/mesi_two_level_cache_hierarchy.py)

```python
class MESITwoLevelCacheHierarchy(
    AbstractRubyCacheHierarchy, AbstractTwoLevelCacheHierarchy
):
    def __init__(self, l1i_size, l1i_assoc, l1d_size, l1d_assoc,
                 l2_size, l2_assoc, num_l2_banks):
        ...
```

它在 `incorporate_cache()` 中：**为每个核心创建一对私有 L1（I/D）控制器**，**创建 `num_l2_banks` 个共享 L2 bank 控制器**，再为每个内存通道创建目录控制器，最后接入网络。L1 通过 `l2_select_num_bits = log2(num_l2_banks)` 决定某地址归哪个 L2 bank：

**源码位置**：[`.../ruby/caches/mesi_two_level/l2_cache.py:45-66`](../gem5-study/src/python/gem5/components/cachehierarchies/ruby/caches/mesi_two_level/l2_cache.py)

```python
class L2Cache(L2Cache_Controller):
    def __init__(self, l2_size, l2_assoc, network, num_l2Caches, cache_line_size):
        ...
        self.L2cache = RubyCache(
            size=l2_size, assoc=l2_assoc,
            start_index_bit=self.getIndexBit(num_l2Caches),
        )

    def getIndexBit(self, num_l2caches):
        l2_bits = int(math.log(num_l2caches, 2))
        bits = int(math.log(self._cache_line_size, 2)) + l2_bits
        return bits
```

### 2.3.3 inclusive vs exclusive

L2（LLC）与 L1 的包含关系直接影响有效容量与一致性实现：

- **Inclusive（包含）**：L2 必含 L1 的所有行。目录信息天然落在 L2，invalidation 简单；代价是 L1+L2 有冗余，有效容量≈L2。MESI_Two_Level 与 2.4 用的 CHI L2 都偏向 inclusive。
- **Exclusive（互斥）**：L1 与 L2 不重叠，有效容量≈L1+L2；但一致性查询更复杂。

CHI 的 L2 控制器把这组策略显式参数化（见 2.4.2）。

**配套用例**：见 [`jl-tutorials/ch2/ruby_mesi_two_level.py`](../gem5-study/jl-tutorials/ch2/ruby_mesi_two_level.py)（L1 32KiB + L2 256KiB，单核）。运行后在 `stats.txt` 中关注：

```bash
grep -E "L1Cache.*m_demand_(hits|misses)|L2Cache.*m_demand_(hits|misses)" \
    m5out/stats.txt
```

`m_demand_hits` / `m_demand_misses` 由 `CacheMemory` 注册（[`CacheMemory.cc:566-639`](../gem5-study/src/mem/ruby/structures/CacheMemory.cc)），调整 L2 容量即可观察 miss 数变化。

---

## 2.4 多核共享 L2 的一致性与竞争分析（CHI · igemm）

> **本节目标**：用 ARM 的 **CHI** 协议搭建 4 核系统，跑一个 512×512×512 的多线程整数矩阵乘法（igemm），在**相同的 L2 总容量预算**下对比"私有 L2"与"共享 L2"，量化共享 L2 对 **DDR 主存带宽** 的节省，并解释其一致性/容量根因。

### 2.4.1 为什么共享 L2 能省 DDR 带宽

考虑 4 个线程并行计算 `C = A × B`，按 C 的行划分：**每个线程都要读完整的 B**。在 igemm（i-k-j 顺序）里，外层 `i` 每推进一行就把整个 B 重新扫一遍——B 是被 4 个核心反复复用的共享数据。

- **私有 L2**：B 在每个核心的私有 L2 里各存一份（容量被复制 4 次）。若单个私有 L2 装不下 B，B 就会被反复从 DRAM 重取——**4 个核心各自制造冗余 DRAM 读流量**。
- **共享 L2**：B 在共享 L2 里只存一份。一旦驻留，4 个核心的 L1 缺失都由共享 L2 命中服务，**B 只需从 DRAM 取一次**。

为公平隔离"共享"本身的收益（而非单纯堆容量），实验让两种配置的 **L2 总容量相等**：

| 配置 | 每核 L2 | L2 总量 | B(1 MiB) 是否驻留 |
|---|---|---|---|
| 私有 | 512 KiB ×4 | 2 MiB | 否——单核 512 KiB 装不下 1 MiB 的 B |
| 共享 | 2 MiB ×1 | 2 MiB | 是——单一 2 MiB 可容纳整个 B |

> 512×512 的 int32 矩阵 = 512·512·4 B = **1 MiB**。这正好卡在"私有 512 KiB 装不下、共享 2 MiB 装得下"的区间，使对比最直观。读者可改 `--l2-size-per-core` 复现不同临界点。

### 2.4.2 CHI 的层级结构与 L2 控制器

CHI（Coherent Hub Interface）是 Arm 的一致性互连规范。gem5 stdlib 的 CHI 层级把节点抽象为：**L1/L2 CacheController + HNF（Home Node，目录）+ SNF（内存侧）**，请求按 `downstream_destinations` 在节点间转发。

stdlib 自带的 `PrivateL1PrivateL2CacheHierarchy` 是**每核私有 L2**：

**源码位置**：[`src/python/gem5/components/cachehierarchies/chi/private_l1_private_l2_cache_hierarchy.py:259-261`](../gem5-study/src/python/gem5/components/cachehierarchies/chi/private_l1_private_l2_cache_hierarchy.py)

```python
cluster.dcache.downstream_destinations = [cluster.l2]   # 每核一个 L2
cluster.icache.downstream_destinations = [cluster.l2]
cluster.l2.downstream_destinations = [self.directory]
```

CHI 的 L2 控制器是**严格包含（strictly inclusive）的 MOESI** 缓存，包含/分配策略被显式参数化：

**源码位置**：[`src/python/gem5/components/cachehierarchies/chi/nodes/l2_cache.py:59-106`](../gem5-study/src/python/gem5/components/cachehierarchies/chi/nodes/l2_cache.py)

```python
class L2CacheController(AbstractNode):
    """
    Strictly inclusive MOESI L2 controller.
      - alloc_on_* = True     （读到的行都在 L2 分配副本）
      - dealloc_on* = False   （不主动丢弃 → 严格包含）
      - allow_SD = True       （MOESI 的 Owned 状态）
    """
    self.allow_SD = True
    self.alloc_on_readshared = True
    self.alloc_on_readunique = True
    self.dealloc_on_unique = False
    self.dealloc_on_shared = False
```

"严格包含 + 读分配"意味着：任何核心读过的 B 行都会在 L2 留存副本。**共享 L2** 因此天然成为 B 的片上蓄水池，把跨核复用从 DRAM 拦截在片上。

### 2.4.3 构造"共享 L2"层级

gem5 v25.1 的 CHI stdlib **没有现成的共享 L2 层级**，需要自定义。做法很简单：复用同一批 CHI 节点，把"每核一个 L2"改成"全局唯一一个 L2"，并让所有核心 L1 的下游都指向它。

**自定义层级**：[`jl-tutorials/ch2/chi_shared_l2_hierarchy.py`](../gem5-study/jl-tutorials/ch2/chi_shared_l2_hierarchy.py) 中的 `PrivateL1SharedL2CacheHierarchy`。与私有版相比，结构差异仅此：

```python
# ★ 创建唯一的共享 L2（在 per-core 循环之外）
self.l2 = L2CacheController(
    size=self._l2_size, assoc=self._l2_assoc,
    network=self.ruby_system.network,
    cache_line_size=board.get_cache_line_size(),
    clk_domain=board.get_clock_domain(),
)
self.l2.downstream_destinations = [self.directory]

# 每核 L1 的下游统一指向这个共享 L2
cluster.dcache.downstream_destinations = [self.l2]
cluster.icache.downstream_destinations = [self.l2]
```

接入网络时也只接入一个 L2：

```python
self.ruby_system.network.connectControllers(
    list(chain.from_iterable(
        [(cluster.dcache, cluster.icache) for cluster in self.core_clusters]))
    + [self.l2] + self.memory_controllers + [self.directory]
)
```

### 2.4.4 工作负载与运行

工作负载是一个静态链接、pthreads 多线程的整数 GEMM：[`jl-tutorials/ch2/igemm.c`](../gem5-study/jl-tutorials/ch2/igemm.c)。i-k-j 循环顺序让内层对 B 做顺序流式访问，并让整个 B 在外层被反复复用。

gem5 SE 模式支持 pthreads：`pthread_create` 经 clone 系统调用映射到空闲的 thread context（即其他核心）。stdlib 的 `SimpleProcessor(num_cores=4)` + `SimpleBoard` 会自动为各核建立 thread context（这与 gem5 自带的 CHI 多核测试 [`tests/gem5/chi_protocol/configs/chi-with-isa.py`](../gem5-study/tests/gem5/chi_protocol/configs/chi-with-isa.py) 用的是同一套机制）。

实验驱动脚本 [`jl-tutorials/ch2/chi_l2_experiment.py`](../gem5-study/jl-tutorials/ch2/chi_l2_experiment.py) 用 `--l2-mode {shared,private}` 切换层级，并自动保证两者 L2 总容量一致。

```bash
# 0. 构建 CHI 版 gem5（ARM 默认即 CHI）
scons build/ARM/gem5.opt -j$(nproc)

# 1. 交叉编译工作负载（静态 + pthread）
aarch64-linux-gnu-gcc -O2 -static -pthread \
    -DN=512 -DNTHREADS=4 jl-tutorials/ch2/igemm.c -o jl-tutorials/ch2/igemm

# 2. 共享 L2：4×512KiB = 2MiB 共享
./build/ARM/gem5.opt --outdir=m5out/shared \
    jl-tutorials/ch2/chi_l2_experiment.py \
    --l2-mode shared --num-cores 4 \
    --l2-size-per-core 512KiB --binary jl-tutorials/ch2/igemm

# 3. 私有 L2：每核 512KiB（总量同为 2MiB）
./build/ARM/gem5.opt --outdir=m5out/private \
    jl-tutorials/ch2/chi_l2_experiment.py \
    --l2-mode private --num-cores 4 \
    --l2-size-per-core 512KiB --binary jl-tutorials/ch2/igemm
```

> 矩阵规模较大，detailed 仿真可能需要数分钟到十几分钟。可先用 `-DN=256` 快速跑通流程，再放大到 512。

### 2.4.5 从 stats.txt 读出 DDR 带宽

DRAM 字节数与带宽由 `DRAMInterface` 注册：

**源码位置**：[`src/mem/dram_interface.cc:1888-1898`](../gem5-study/src/mem/dram_interface.cc)

```cpp
ADD_STAT(dramBytesRead,  statistics::units::Byte::get(), "Total bytes read"),
ADD_STAT(dramBytesWritten, statistics::units::Byte::get(), "Total bytes written"),
ADD_STAT(avgRdBW, ... "Average DRAM read bandwidth in MiBytes/s"),
ADD_STAT(avgWrBW, ... "Average DRAM write bandwidth in MiBytes/s"),
ADD_STAT(busUtil, statistics::units::Ratio::get(),
         "Data bus utilization in percentage"),
```

对比两次运行的 DRAM 读字节（GEMM 以读为主）：

```bash
echo "== shared ==";  grep -E "dramBytesRead|dramBytesWritten|busUtil " m5out/shared/stats.txt
echo "== private =="; grep -E "dramBytesRead|dramBytesWritten|busUtil " m5out/private/stats.txt
```

衡量"共享收益"的核心指标：

| 指标（stats.txt 中的名字） | 含义 | 期望对比 |
|---|---|---|
| `...dram.dramBytesRead` | 从 DRAM 读出的总字节 | 共享 ≪ 私有 |
| `...dram.dramBytesWritten` | 写回 DRAM 的总字节 | 接近（C 的回写量相当） |
| `...dram.busUtil` | DRAM 数据总线利用率(%) | 共享更低 |
| `system.*.L2*...m_demand_misses` | L2 缺失数 | 共享 L2 缺失大幅减少 |
| `simTicks` / `simSeconds` | 总仿真时间 | 共享通常更快（少等 DRAM） |

**预期结论**：私有配置下，1 MiB 的 B 在每个 512 KiB 私有 L2 中反复颠簸，4 个核心各自向 DRAM 重取 B，`dramBytesRead` 显著偏高；共享配置下 B 在 2 MiB 共享 L2 中整体驻留，DRAM 读字节大幅下降、总线利用率降低、整体执行更快。这就量化地验证了"共享 L2 对 DDR 带宽的节省"。

> **延伸**：把每个线程改成处理**互不相交**的数据（而非共享同一个 B），共享 L2 的收益会明显缩小——这反过来印证：收益来自**跨核数据复用**，而非共享本身。读者可据此设计对照组。

### 2.4.6 共享带来的另一面：竞争与一致性流量

共享 L2 并非只有好处。多核共用同一 L2 时还要权衡：

- **容量竞争**：若各线程工作集互不复用，它们会在共享 L2 里相互驱逐，有效容量被稀释。
- **伪共享（false sharing）**：不同核心写同一缓存行的不同字节，会触发反复的 invalidation 与 cache-to-cache 传输（2.2.3 的 `fwm_sendFwdInvToSharers...` / `b_forwardRequestToExclusive` 路径），即使逻辑上无数据依赖。igemm 中 C 按行划分、缓存行不跨线程边界（512 列 ×4 B 整行对齐），基本规避了伪共享；若按列或分块不对齐，则会观察到一致性流量飙升。
- **访问端口/bank 争用**：单一共享 L2 的端口成为 4 核的串行化点，可通过多 bank（CHI 中即多个 L2/HNF 节点 + 地址交织）缓解。

这些权衡正是片上网络（NoC）要承载和调度的——下一节展开。

---

## 2.5 片上网络（NoC）

缓存控制器之间的一致性消息（GETS/GETX/INV/DATA…）都要经过 **片上网络**。gem5 Ruby 提供两套网络模型：**Simple Network** 与 **Garnet**。

### 2.5.1 Simple vs Garnet

| | Simple Network | Garnet |
|---|---|---|
| 建模粒度 | 链路延迟 + 带宽抽象，不建模 router 微结构 | flit 级，建模 VC、buffer、流控、router 流水线 |
| 适用 | 快速估算、对网络不敏感的研究 | NoC 拓扑/路由/流控研究 |
| 关键参数 | `link latency`、`bandwidth_factor`、`buffer_size` | `vcs_per_vnet`、`ni_flit_size`、`router_latency`、`routing_algorithm` |

**源码位置**：[`src/mem/ruby/network/simple/SimpleNetwork.py`](../gem5-study/src/mem/ruby/network/simple/SimpleNetwork.py)、[`src/mem/ruby/network/garnet/GarnetNetwork.py`](../gem5-study/src/mem/ruby/network/garnet/GarnetNetwork.py)

Garnet router 的核心参数：

```python
class GarnetNetwork(RubyNetwork):
    num_rows = Param.Int(0, "number of rows if 2D (mesh/torus/..) topology")
    ni_flit_size = Param.UInt32(16, "network interface flit size in bytes")
    vcs_per_vnet = Param.UInt32(4, "virtual channels per virtual network")
    routing_algorithm = Param.Int(0, "0: Weight-based Table, 1: XY, 2: Custom")
```

链路/路由延迟来自基础链路类：

**源码位置**：[`src/mem/ruby/network/BasicLink.py:33-49`](../gem5-study/src/mem/ruby/network/BasicLink.py)

```python
class BasicLink(SimObject):
    latency = Param.Cycles(1, "latency")
    bandwidth_factor = Param.Int("generic bandwidth factor, usually in bytes")
    weight = Param.Int(1, "used to restrict routing in shortest path analysis")
```

### 2.5.2 拓扑：以 Mesh_XY 为例

拓扑在 `configs/topologies/` 下用 Python 描述。`Mesh_XY` 为每个 CPU 建一个 router，按行列布点，East/West 链路 `weight=1`、North/South 链路 `weight=2`，从而强制 **XY 维序路由**（先走完 X 再走 Y），天然无死锁：

**源码位置**：[`configs/topologies/Mesh_XY.py:40-72`](../gem5-study/configs/topologies/Mesh_XY.py)

```python
def makeTopology(self, options, network, IntLink, ExtLink, Router):
    num_routers = options.num_cpus
    num_rows = options.mesh_rows
    num_columns = int(num_routers / num_rows)
    routers = [Router(router_id=i, latency=router_latency)
               for i in range(num_routers)]
    network.routers = routers
    # East↔West 链路 weight=1，North↔South 链路 weight=2 → XY 路由
```

```
    4×4 Mesh（router 编号）
    R0 ── R1 ── R2 ── R3      横向(East/West) weight=1
    │     │     │     │
    R4 ── R5 ── R6 ── R7      纵向(North/South) weight=2
    │     │     │     │
    R8 ── R9 ──R10 ──R11
    │     │     │     │
   R12 ──R13 ──R14 ──R15
```

### 2.5.3 网络选择与运行

网络类型与拓扑在配置层耦合选择：

**源码位置**：[`configs/network/Network.py:128-165`](../gem5-study/configs/network/Network.py)

```python
def create_network(options, ruby):
    if options.network == "garnet":
        NetworkClass = GarnetNetwork; RouterClass = GarnetRouter; ...
    else:
        NetworkClass = SimpleNetwork; RouterClass = Switch; ...
```

用经典（classic config）路径搭一个 4 核 Garnet Mesh，并调链路延迟观察影响：

```bash
# 注：Garnet/Mesh 经典脚本需 Ruby 协议二进制（如 MESI_Two_Level）
./build/ARM_MESI_Two_Level/gem5.opt \
    configs/example/se.py --ruby \
    --num-cpus=4 --cpu-type=TimingSimpleCPU \
    --network=garnet --topology=Mesh_XY --mesh-rows=2 \
    --link-latency=1 --router-latency=1 \
    -c tests/.../threads   # 任意多线程 SE 程序

# 把 --link-latency 调到 4，对比一致性消息延迟敏感的多线程负载性能
```

> stdlib 的 Ruby 层级（含 2.4 用的 CHI 层级）默认使用点对点拓扑 `SimplePt2Pt`（[`.../ruby/topologies/simple_pt2pt.py`](../gem5-study/src/python/gem5/components/cachehierarchies/ruby/topologies/simple_pt2pt.py)）。要在 stdlib 中换成 Garnet Mesh，需要把 `self.ruby_system.network` 替换为 `GarnetNetwork` 并提供 Mesh 拓扑——结构上与 2.4.3 自定义层级同理。

### 2.5.4 网络统计

每个 MessageBuffer / Throttle 都注册了消息计数，可据此量化一致性流量：

**源码位置**：[`src/mem/ruby/network/MessageBuffer.cc:71-85`](../gem5-study/src/mem/ruby/network/MessageBuffer.cc)、[`src/mem/ruby/network/simple/Throttle.cc:344-396`](../gem5-study/src/mem/ruby/network/simple/Throttle.cc)

```bash
# 按消息大小类型（Control / Data）统计转发的消息数与字节数
grep -E "msg_count|msg_bytes|m_msg_count" m5out/stats.txt
```

控制消息（Control）数反映一致性事务密度，数据消息（Data）字节反映 cache-to-cache + 填充流量——把它与 2.4 的 DRAM 字节并看，就能区分"片上一致性流量"与"片外主存流量"。

**配套用例**：用上面的经典 Garnet Mesh 命令，分别设 `--link-latency=1` 与 `4`，对比多线程程序的执行时间与 `network.*.*_latency` 统计，量化链路延迟对一致性敏感负载的影响。

---

## 2.6 本章小结

| 主题 | 核心要点 | 关键源码 |
|---|---|---|
| Core↔Ruby 连接 | RubyPort/Sequencer 把 Packet 翻译成 RubyRequest，按行地址在 `m_RequestTable` 中排队/合并，经 mandatoryQueue 进入协议 | `src/mem/ruby/system/{RubyPort,Sequencer}.{hh,cc}` |
| SLICC 状态机 | State/Event/Action/Transition 编译成 `doTransition`；L2 兼作目录，承载 cache-to-cache 转发与 invalidation | `src/mem/ruby/protocol/MESI_Two_Level-*.sm` |
| 缓存实例化 | `CacheMemory`(size/assoc/替换策略) 与控制器解耦；stdlib 一键搭两级层级；inclusive vs exclusive 影响有效容量 | `src/mem/ruby/structures/CacheMemory.*`、stdlib `mesi_two_level_*` |
| **共享 L2 分析（CHI）** | 等容量预算下，共享 L2 让跨核复用的 B 整体驻留片上，DRAM 读字节大幅下降；私有 L2 容量被复制、B 颠簸重取 | stdlib `chi/...`、本章 `chi_shared_l2_hierarchy.py` |
| 片上网络 | Simple(抽象) vs Garnet(flit 级)；Mesh_XY 用链路 weight 实现 XY 无死锁路由；网络统计区分片上一致性流量与片外带宽 | `src/mem/ruby/network/*`、`configs/topologies/Mesh_XY.py` |

2.4 的实验把前三节的机制串成了一个可量化的结论：**一致性协议（CHI）+ 缓存包含策略 + 共享拓扑** 共同决定了多核访存到底有多少落到片外 DRAM。下一章进入 DRAM 控制器本身，分析这些落到片外的请求如何被 rank/bank/row-buffer 与调度策略进一步塑形。
