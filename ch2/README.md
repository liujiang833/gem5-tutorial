# 第二章 · Ruby 内存子系统

gem5 提供两套缓存/内存子系统：**Classic** 与 **Ruby**。Classic 用一组通用的 `Cache` SimObject 拼装层级，一致性由总线 snooping 隐式完成，适合快速搭建；**Ruby** 则把缓存一致性协议作为"一等公民"——协议用专门的领域语言 **SLICC** 描述，编译成 cycle 级的状态机，可以精确建模 cache-to-cache 传输、目录、invalidation、片上网络等多核行为。研究多核访存与一致性时，Ruby 是必需的工具。

本章自底向上分析 Ruby：先看一次访存请求如何从 Core 进入 Ruby（2.1），再看 Ruby 的两种访存建模——**functional（只保证正确性）与 timing/performance（cycle 级状态机）**，以及协议状态机如何工作（2.2），然后是缓存的实例化与配置（2.3）。在此基础上，**2.4 以 ARM 的 CHI 协议为例，用一个多线程整数矩阵乘法（igemm）量化"共享 L2 相对私有 L2"对 DDR 带宽的节省**；最后分析承载一致性消息的片上网络（2.5）。

> 本章所有源码引用基于 **gem5 v25.1**，路径相对仓库根目录的 `gem5-study/` 子模块。

> **构建提示**：本仓库 `gem5-study/build_opts/ARM` 默认 `PROTOCOL="CHI"`，即 `scons build/ARM/gem5.opt` 直接得到 **CHI** 协议二进制（用于 2.4）。2.1–2.3 的示例使用 **MESI_Two_Level** 教学协议，需额外构建：`scons build/ARM_MESI_Two_Level/gem5.opt PROTOCOL=MESI_Two_Level`。

> **运行约定**：可运行的配置脚本已归档在 gem5 仓库内的 `jl-tutorials/ch2/`（分支 `gem5-tutorial-dev`）。本章所有 `scons` / `./build/...` 命令均假定**工作目录为 gem5 仓库根目录**（即本仓库的 `gem5-study/` 子模块）。

### 本章全景：Ruby 子系统的组件关系

下图先给出整章的"骨架"——一次访存如何从 CPU 逐层下沉，以及四类核心组件（**Sequencer/RubyPort、SLICC Controller、CacheMemory、Network**）各自的职责与从属关系。后续各节就是对这张图逐块展开。

![Ruby 子系统组件关系：O3CPU 经 Sequencer/RubyPort 进入 SLICC 生成的 AbstractController，控制器拥有 CacheMemory(RubyCache) 作存储，并经网络与其它控制器交换一致性消息；网络有 SimpleNetwork(Switch) 与 GarnetNetwork(GarnetRouter) 两种实现](./figs/ruby-components-overview.svg)

<p align="center"><sub>图 2.0　Ruby 子系统组件关系。<b>控制器 = 逻辑、CacheMemory = 存储</b>（解耦，§2.3）；一致性消息经网络在各控制器间传送（§2.5）。网络层的 <code>Switch</code>（SimpleNetwork）与 <code>GarnetRouter</code>（GarnetNetwork）是 <code>BasicRouter</code> 的两个<b>并列</b>子类；§2.5.6 那张 crossbar 图画的是 <code>GarnetRouter</code> 内部的 <code>CrossbarSwitch</code> + <code>SwitchAllocator</code>，并非独立的网络。</sub></p>

---

## 2.1 Core 与 Ruby 的连接机制

O3CPU（第一章）的访存请求以 classic 的 `Packet` 形式从 dcache/icache port 发出。Ruby 内部却是消息驱动的协议世界。连接两者的桥梁是 **RubyPort** 与 **Sequencer**。

### 2.1.1 连接拓扑

![Core 与 Ruby 的连接拓扑：O3CPU 的 Packet 经 RubyPort/Sequencer 翻译为 RubyRequest 进入 L1Cache Controller，再由 hitCallback/ruby_hit_callback 回调 CPU](./figs/ruby-connection-topology.svg)

<p align="center"><sub>图 2.1.1　Core↔Ruby 的连接拓扑。请求下行（蓝）：<code>O3CPU Packet → recvTimingReq → makeRequest → issueRequest/m_RequestTable → RubyRequest → L1Cache Controller</code>；响应上行（绿）：<code>hitCallback → ruby_hit_callback → CPU</code>。<code>Sequencer</code> 继承自 <code>RubyPort</code>，承担请求排队、状态追踪与回调。</sub></p>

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

### 2.1.6 Core↔L1 的访存端口带宽：2 load / 1 store

2.1.1–2.1.5 描述的是**一次**请求如何在 Ruby 里走完闭环；但"每周期能有几个 load/几个 store 进入 L1"这个**端口带宽**问题，答案不在 Ruby——它在 **CPU 上游的 Load/Store Queue（LSQ）**里。很多真实处理器是"**2 load + 1 store**/cycle"的配置（两个读端口、一个写端口），gem5 用 O3 CPU 的两个独立参数表达：

**源码位置**：[`src/cpu/o3/BaseO3CPU.py:75-78`](../gem5-study/src/cpu/o3/BaseO3CPU.py)

```python
cacheStorePorts = Param.Unsigned(200, "Cache Ports. Constrains stores only.")
cacheLoadPorts  = Param.Unsigned(200, "Cache Ports. Constrains loads only.")
```

LSQ 每周期用两个独立计数器分别给 load 与 store 计端口，端口耗尽的访存被挡在 LSQ、下一周期重发，`Packet` 根本不会进入 Ruby：

**源码位置**：[`src/cpu/o3/lsq.cc:244-265`](../gem5-study/src/cpu/o3/lsq.cc)

```cpp
bool LSQ::cachePortAvailable(bool is_load) const {
    if (is_load) return usedLoadPorts  < cacheLoadPorts;   // load 端口预算
    else         return usedStorePorts < cacheStorePorts;  // store 端口预算（彼此独立）
}
void LSQ::cachePortBusy(bool is_load) {
    if (is_load) usedLoadPorts++; else usedStorePorts++;
}
// 每个 tick 清零，重新计这一拍能发几个 load / 几个 store（lsq.cc:228-229）
void LSQ::tick() { ... usedLoadPorts = 0; usedStorePorts = 0; }
```

于是"2 load / 1 store"就是：

```python
cpu.cacheLoadPorts  = 2     # 每周期最多 2 个 load 发往 L1 dcache port
cpu.cacheStorePorts = 1     # 每周期最多 1 个 store
```

**这道闸在 Ruby 上游**。把它和 2.1.2–2.1.4 的 Sequencer/CacheMemory 限制并排，就能看清 Core↔L1 流控的分工：

```
LSQ（2 load / 1 store 端口在此限流，区分读写）
   │  cachePortAvailable() 通过后，才发 Packet
   ▼
RubyPort/Sequencer  ← Ruby 从这里开始，只看到被 LSQ 限过流的单一请求流
   │  max_outstanding_requests=16（统一在途上限，不区分读写）
   ▼
L1 CacheMemory  ← dataArrayBanks/tagArrayBanks + resourceStalls（建 bank 冲突，仍不区分读写端口）
```

| 层 | 旋钮 | 是否区分 load/store |
|---|---|---|
| **CPU / LSQ** | `cacheLoadPorts` / `cacheStorePorts` | **是**——这是唯一能表达"2 取 1 存"非对称端口的地方 |
| Ruby / Sequencer | `max_outstanding_requests`（默认 16） | 否，统一在途上限 |
| Ruby / CacheMemory | `dataArrayBanks` / `tagArrayBanks` + `resourceStalls` | 否，按 bank 冲突建模 |

**两个前提**：

1. **必须用 O3 CPU。** `TimingSimpleCPU`（顺序单发射）没有 LSQ 端口模型，设 `cacheLoadPorts` 无效。建模 2L/1S 需把核换成 O3。
2. **默认 200 ≈ 不限。** gem5 默认不建模端口瓶颈；要"2 load 1 store"必须显式改小这两个值。

> Ruby 自身**无法**表达读写非对称端口——`CacheMemory` 的 bank 模型只建 bank 冲突、不分读写。因此"2 load / 1 store"必须由 O3 LSQ 承担，它正是 Core↔L1 流控里属于 **CPU 侧、且比 Sequencer 统一在途上限更细**的那一半。

**配套用例**：用 stdlib O3 核搭 4 核系统，把每个底层 core 的端口设成 2 load / 1 store（其余沿用 2.4 的 CHI 共享 L2），即可在 `stats.txt` 里观察因 load 端口耗尽导致的重发（`system.cpu*.lsq0.blockedByCache` 等）：

```python
from gem5.components.processors.simple_processor import SimpleProcessor
from gem5.components.processors.cpu_types import CPUTypes
from gem5.isas import ISA

processor = SimpleProcessor(cpu_type=CPUTypes.O3, num_cores=4, isa=ISA.ARM)
for core in processor.get_cores():
    core.core.cacheLoadPorts  = 2     # core.core 即底层 BaseO3CPU SimObject
    core.core.cacheStorePorts = 1
```

> 把端口放宽（如 4 load / 2 store）再跑同一负载，对比 `numCycles` 与 LSQ 阻塞计数，即可量化 L1 访存端口对这条流水线的影响。

---

## 2.2 Ruby 的两种访存建模：functional 与 timing(performance)

gem5（不止 Ruby）对每一次访存都区分两条语义独立的路径：

- **timing（性能/performance）建模**：cycle 级，建模真实延迟与竞争。这正是 2.1 走过的 `recvTimingReq → makeRequest → mandatoryQueue → SLICC 状态机` 路径，本节 2.2.3 起会展开它背后的 SLICC 状态机。
- **functional（功能）建模**：只保证**数据正确性**，瞬时完成、不消耗仿真时间、不经过协议状态机。用于：SE 模式把二进制载入内存、`m5` 伪指令、远程 GDB/调试器读内存、checkpoint 存取、KVM 同步等"需要立刻拿到/写入正确数据、但不计时"的场合。

### 2.2.1 三个入口与 `access_backing_store`

三条路径都从同一个 `RubyPort` 进入，是 `recvTimingReq()`（2.1.2）的兄弟方法：

| 入口 | 路径 | 用途 |
|---|---|---|
| `recvTimingReq()` | timing | 正常的 cycle 级仿真 |
| `recvFunctional()` | functional | 瞬时读/写正确数据，不计时 |
| `recvAtomic()` | atomic | 仅 `atomic_noncaching` 模式可用，caching 模式下 Ruby 直接 panic |

**源码位置**：[`src/mem/ruby/system/RubyPort.cc:414`](../gem5-study/src/mem/ruby/system/RubyPort.cc)（`recvFunctional`）、[`RubyPort.cc:344`](../gem5-study/src/mem/ruby/system/RubyPort.cc)（`recvAtomic`，开头即断言 `bypassCaches()`）

一个关键开关决定"功能数据到底存在哪"——`RubySystem.access_backing_store`：

**源码位置**：[`src/mem/ruby/system/RubySystem.py:55-59`](../gem5-study/src/mem/ruby/system/RubySystem.py)

```python
access_backing_store = Param.Bool(
    False,
    "Use phys_mem as the functional store and only use ruby for timing.",
)
```

- `access_backing_store = True`：另设一块 `phys_mem`（`SimpleMemory`）作为**唯一权威数据副本**，Ruby 的缓存**只建模 timing**，其 SLICC `DataBlock` 不参与功能正确性。此时 functional 访问直接打到 `phys_mem`：

  **源码位置**：[`src/mem/ruby/system/RubyPort.cc:441-446`](../gem5-study/src/mem/ruby/system/RubyPort.cc)
  ```cpp
  if (access_backing_store) {
      // The attached physmem contains the official version of data.
      rs->getPhysMem()->functionalAccess(pkt);
  } else {
      // 在 Ruby 缓存层级中搜索/更新真实数据
      if (pkt->isRead())  accessSucceeded = rs->functionalRead(pkt);
      else if (pkt->isWrite()) accessSucceeded = rs->functionalWrite(pkt);
  }
  ```

- `access_backing_store = False`（默认，2.4 的 CHI 实验即此）：真实数据就**散落在各控制器的 SLICC `DataBlock` 里**，functional 访问必须在分布式状态中找出最新副本——见 2.2.2。

> 一句话区分：**timing 建模回答"这次访存要花多少周期"，functional 建模回答"这次访存读到/写下的字节是什么"。** `access_backing_store` 决定后者的数据是托管在独立 backing store，还是就用 Ruby 缓存里的 `DataBlock`。

### 2.2.2 functional 访问：在分布式状态中找最新副本

`access_backing_store=False` 时，一行数据可能同时存在于多个 L1/L2/目录，或正躺在网络里、消息缓冲里传输中。一次 functional **读**必须在这些副本里挑出唯一最新的那份；一次 functional **写**则必须更新**所有**副本以维持一致。

`RubySystem::simpleFunctionalRead()` 先遍历同一网络内的所有控制器，按 `AccessPermission` 给副本分类，再按优先级取数：

**源码位置**：[`src/mem/ruby/system/RubySystem.cc:516-655`](../gem5-study/src/mem/ruby/system/RubySystem.cc)

```cpp
for (auto& cntrl : netCntrls[request_net_id]) {
    access_perm = cntrl->getAccessPermission(line_address);
    // 统计 Read_Only / Read_Write / Busy / Maybe_Stale / Backing_Store / Invalid 各有几份
}

// 取数优先级：
// ① 全网仅 backing store 有 → 读它（Broadcast/Snoop 协议下内存可能是唯一副本）
// ② 有 RW 或 RO 副本 → 优先读 RW（最可能是 dirty 的那份），否则读任一 RO
//    （>1 份 RW 会 warn：理论上同一行至多一个写者）
// ③ 否则若有 Busy/Maybe_Stale → 数据正在途中：
//      依次查各控制器的消息缓冲 functionalReadBuffers()、再查网络 network->functionalRead()，
//      最后回退到 Maybe_Stale 的控制器（说明它其实是最新的，只在等一个无数据的 Ack）
```

这里的 `AccessPermission` 正是每个 SLICC 状态在 `state_declaration` 里标注的那个字段（回看 2.2.4 的 `M=Read_Write`、`S/E=Read_Only`、瞬态=`Busy`，以及 2.2.5 L2 的 `MT=Maybe_Stale`）——**它把协议状态翻译成"这份副本能不能作为功能数据来源"**：

**源码位置**：[`src/mem/ruby/protocol/RubySlicc_Exports.sm:100-124`](../gem5-study/src/mem/ruby/protocol/RubySlicc_Exports.sm)

```
enumeration(AccessPermission, default="AccessPermission_NotPresent") {
  Read_Only;   Read_Write;          // 可作为功能读来源
  Maybe_Stale;                      // 可能陈旧，需先查在途消息
  Backing_Store;                    // Broadcast/Snoop 下的内存副本
  Invalid;  NotPresent;  Busy;      // 不可直接读
}
```

而 functional **写**则相反——它要"广播"到每一处副本，并统计改了多少份：

**源码位置**：[`src/mem/ruby/system/RubySystem.cc:759-799`](../gem5-study/src/mem/ruby/system/RubySystem.cc)

```cpp
for (auto& cntrl : netCntrls[request_net_id]) {
    num_functional_writes += cntrl->functionalWriteBuffers(pkt);     // 在途消息
    if (有效副本) num_functional_writes += cntrl->functionalWrite(line_addr, pkt); // 缓存副本
    if (cntrl->getCPUSequencer()) ... // 还有 sequencer 里待处理的请求
}
for (auto& network : m_networks)
    num_functional_writes += network->functionalWrite(pkt);          // 网络里的消息
```

> **读 vs 写的不对称**正是分布式一致性状态的体现：读只需找**一份**最新的（按权限择优），写必须命中**所有**副本（缓存 + 在途消息 + sequencer），否则会留下不一致的陈旧数据。

**配套观察**：用 `--debug-flags=RubySystem` 可看到 `Functional Read/Write request for ...` 与命中的副本类型；SE 模式加载静态二进制、以及 `m5` 伪指令的内存读写，走的都是这条 functional 路径。

---

下面 2.2.3–2.2.5 转入 **timing/performance** 一侧：协议状态机如何用 SLICC 描述、并在 cycle 级驱动 2.1 的请求。

### 2.2.3 SLICC 的核心概念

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

### 2.2.4 L1 状态机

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

### 2.2.5 L2 状态机：共享 LLC 兼目录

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
- **伪共享（false sharing）**：不同核心写同一缓存行的不同字节，会触发反复的 invalidation 与 cache-to-cache 传输（2.2.5 的 `fwm_sendFwdInvToSharers...` / `b_forwardRequestToExclusive` 路径），即使逻辑上无数据依赖。igemm 中 C 按行划分、缓存行不跨线程边界（512 列 ×4 B 整行对齐），基本规避了伪共享；若按列或分块不对齐，则会观察到一致性流量飙升。
- **访问端口/bank 争用**：单一共享 L2 的端口成为 4 核的串行化点，可通过多 bank（CHI 中即多个 L2/HNF 节点 + 地址交织）缓解。

这些权衡正是片上网络（NoC）要承载和调度的——下一节展开。

### 2.4.7 实测：一次 load miss 在 CHI 节点间的全链路 trace

2.4.1–2.4.6 量化了"共享省了多少带宽"，但那些数字背后的**请求到底怎么在 CHI 节点间流动**，最好的方式是直接看一条真实的 `ProtocolTrace`。本节用一个**单核、最小**的 CHI 配置（便于 trace 干净可读）跑预编译的 `hello`，抓取**一次首访 load 从 L1 缺失一路打到 DRAM、再逐级回填**的完整序列。

**配套配置**：[`jl-tutorials/ch2/chi_trace_demo.py`](../gem5-study/jl-tutorials/ch2/chi_trace_demo.py)（单核 TIMING + `PrivateL1PrivateL2CacheHierarchy`，L1 32KiB / L2 256KiB）。运行：

```bash
./build/ARM/gem5.opt --outdir=m5out/trace \
    --debug-flags=ProtocolTrace --debug-file=protocol_trace.txt \
    jl-tutorials/ch2/chi_trace_demo.py
```

ProtocolTrace 每行的格式与机器辨认方式：

```
<tick>  <version>  <MachineType>  <Event/Action>  <curState>><nextState>  [<addr>, line <lineAddr>]
```
机器**不打 "L1/L2/HNF" 字样**，靠 `version` 列辨认（取自 `config.json`）：`v1=L1d`、`v2=L1i`、`v3=L2`、`v0+Cache=HNF/directory`、`v0+Memory=SNF/内存`。

下面是从中筛出的 **line 0x77e80**（一次普通数据 LD，全程 miss 到 DRAM，共 91 cycle）的核心序列（完整逐行注释见 [`ch2/sample_chi_load_miss_trace.txt`](./sample_chi_load_miss_trace.txt)）：

```
122000  0  Seq    Begin                >          [line 0x77e80] LD     # CPU 发起 load
123000  1  Cache  AllocSeqRequest      I>I        [line 0x77e80]        # ① seqInPort 接住→先分配 TBE
123000  1  Cache  Load                 I>BUSY_BLKD [line 0x77e80]       # ② reqRdyPort 触发 Load；起始 I = miss
123000  1  Cache  TagArrayRead         BUSY_BLKD>… [line 0x77e80]       #    查 CacheMemory（一次 tag 访问）
123000  1  Cache  SendReadShared       BUSY_BLKD>BUSY_INTR              # ↓下行第1跳 L1d→L2
130000  3  Cache  ReadShared/ReadMissPipe  I>BUSY_BLKD                  #    L2 也 miss
130000  3  Cache  SendReadShared       BUSY_BLKD>BUSY_INTR              # ↓下行第2跳 L2→HNF
136000  0  Cache  ReadShared/ReadMissPipe  I>BUSY_BLKD                  #    HNF 目录 miss
136000  0  Cache  SendReadNoSnpDMT     BUSY_BLKD>BUSY_INTR              # ↓下行第3跳 HNF→SNF（仅 is_HN 发 ReadNoSnp）
141000  0  Memory ReadNoSnp            READY>READING_MEM                #    SNF 向 DDR4 发读命令
195000  0  Memory MemoryData           READING_MEM>SENDING_NET_DATA     # ↑54 cycle 后 DRAM 数据就绪（片外代价）
204000  3  Cache  CompData_UC/SendCompData/TX_Data                     # ↑上行：SNF 直传 L2，再转发 L1
205000  0  Cache  Final                BUSY_INTR>RU   [line 0x77e80]    #    HNF 仅记账，目录落 RU（不缓存数据）
209000  1  Cache  CompData_SC          BUSY_INTR>BUSY_BLKD              # ↑数据到 L1d
213000  1  Cache  DataArrayWriteOnFill BUSY_INTR>…    [line 0x77e80]    #    把数据写进 L1 的 data array
213000  1  Cache  Final                BUSY_INTR>SC   [line 0x77e80]    #    L1d 落稳定态 SC
213000  0  Seq    Done                 >          [line 0x77e80] 91 cycles  # CPU 拿到数据
```

这条 trace 把前几节的机制逐一坐实：

1. **miss 不是被"判断"的，起始状态 `I` 就是 miss**（第 123000 行 `Load I>BUSY_BLKD`）——全程没有 "MISS" 字样。这正是 2.2.2 讲的：请求进来时 `cache.lookup()` 查无此行 → `getState` 返回 `I` → `(I, Load)` 这一格即 miss 转换。
2. **两段式接收**：`AllocSeqRequest`（`seqInPort` 接住请求、先分配 TBE）→ 才 `Load`（`reqRdyPort` 触发真正事件）——即 2.1 末尾讨论的 Sequencer→mandatoryQueue→`seqInPort`→`reqRdyPort` 入口。
3. **三跳下行同形**：L1d/L2/HNF 的 miss 段都是 `I>BUSY_BLKD → TagArrayRead → Send…`，因为它们是**同一个生成类 `Cache_Controller` 的不同实例**（2.4.2、L1 I/D 各一实例）。
4. **只有 HNF 发 `ReadNoSnp`**（`SendReadNoSnpDMT`，对应 `Send_ReadNoSnp` 里的 `assert(is_HN)`）；且用 **DMT** 直传，HNF 只把目录写成 `RU`、从不缓存数据——印证 HNF（一致性点）/ SNF（内存）的角色分工。
5. **CacheMemory 的动作可见**：`TagArrayRead`（查找+计时）、`DataArrayWriteOnFill`（把 `CompData` 写进 Entry 的 `DataBlk`）——即 2.2.2 / 2.3.1 讲的存储侧职责。

> **hit vs miss 对照**：同一行稍后再次 LD 时已在 L1d（`UD` 态），直接 `Load UD>BUSY_BLKD → LoadHit`，**仅 2 cycle**（vs 此处 91 cycle）。同一段状态机、同一个 `Load` 事件，仅因起始状态不同就自动分流 hit/miss——这就是 2.2"状态机的意义"的最直观体现：命中/缺失被**编码进状态、由转换表分流**。

### 2.4.8 这 91 个 cycle 由谁建模：时延构成分解

上面的 trace 把"发生了什么"逐行铺开，但一个常被误解的问题是——**"L2 的访问时延"到底由谁实现？是 Garnet 吗？** 不是。一次访存的端到端时延是**几段各自独立建模**的延迟相加，Garnet（或 SimpleNetwork）只负责其中"过网络"的那两段；L2 阵列访问、控制器处理、L1 回填都与网络无关。

![L1 缺失命中 L2 的时延构成：① L1 控制器+tag、② 网络 L1→L2、③ L2 阵列访问(tag2+data6=8cyc)、④ 网络 L2→L1、⑤ L1 回填——分别由 CacheMemory、网络模型、控制器建模；Garnet 只占②④两段](./figs/l2-hit-latency-breakdown.svg)

<p align="center"><sub>图 2.4.8　L1 缺失命中 L2 的时延构成。<b>L2 的"访问时延"内核 = <code>CacheMemory</code> 的 <code>tagAccessLatency(2)+dataAccessLatency(6)=8 cyc</code>（CHI 默认），与网络无关</b>；Garnet 只替换②④两段"网络穿越"的算法（§2.4 实际用的是 SimpleNetwork）。没有单一 "L2 latency=X" 参数——它是各段之和，由 Sequencer 的 <code>Begin→Done</code> 计量。L2 也 miss 时，在③之后插入 <code>L2→HNF→SNF→DRAM</code>，DRAM 片外 ~54 cyc 即上面 trace 91 cyc 的大头。</sub></p>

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

### 2.5.5 在 Ruby 里加一个 crossbar（拓扑层）

**追问**：2.4 的共享 L2 实验里，4 个核心、共享 L2、目录、内存控制器之间到底用什么网络互联？怎么换成一个 crossbar？

答案落在**拓扑层**——也就是 2.5.2 讲的 `makeTopology()`/`connectControllers()`。crossbar 不是一种新的网络模型（它仍跑在 Simple 或 Garnet 之上），而是一种**拓扑**：所有节点都挂到**唯一一个中心交换器**上，任意两点单跳可达，但都共享这个中心点的带宽与仲裁。

**先认清现状**：stdlib 的 Ruby 层级（含 2.4 的 CHI）默认拓扑是 `SimplePt2Pt`，它其实是 **all-to-all 全互联**——给*每一对*控制器都拉一条私有内部链路：

**源码位置**：[`.../ruby/topologies/simple_pt2pt.py`](../gem5-study/src/python/gem5/components/cachehierarchies/ruby/topologies/simple_pt2pt.py)

```python
for ri in self.routers:
    for rj in self.routers:
        if ri == rj: continue
        int_links.append(SimpleIntLink(link_id=..., src_node=ri, dst_node=rj))  # 每对一条私有链路
```

全互联意味着**没有共享瓶颈**——这是"理想网络"，刻意不建模争用。要研究"所有流量挤过一个中心点"的竞争，就得换成 crossbar。

**gem5 已自带 crossbar 拓扑**（用于经典 config 路径）：

**源码位置**：[`configs/topologies/Crossbar.py`](../gem5-study/configs/topologies/Crossbar.py)、[`configs/topologies/CrossbarGarnet.py`](../gem5-study/configs/topologies/CrossbarGarnet.py)

```python
class Crossbar(SimpleTopology):
    def makeTopology(self, options, network, IntLink, ExtLink, Router):
        # 每个控制器一个 router，再加 1 个中心 crossbar router
        routers = [Router(router_id=i) for i in range(len(self.nodes) + 1)]
        xbar = routers[len(self.nodes)]          # 最后一个 = 中心交换器
        # 每个控制器 router 与 xbar 之间，双向各一条内部链路
        for i in range(len(self.nodes)):
            int_links.append(IntLink(src_node=routers[i], dst_node=xbar, ...))
        for i in range(len(self.nodes)):
            int_links.append(IntLink(src_node=xbar, dst_node=routers[i], ...))
```

经典 config 路径直接 `--topology=Crossbar` 即可（对照 2.5.3 的 Garnet Mesh 命令）：

```bash
./build/ARM_MESI_Two_Level/gem5.opt configs/example/se.py --ruby \
    --num-cpus=4 --cpu-type=TimingSimpleCPU \
    --network=simple --topology=Crossbar \
    -c <多线程 SE 程序>
# Garnet 版用 --network=garnet --topology=CrossbarGarnet（单 router 内部即建模 crossbar 与 allocator）
```

**关键设计点：为什么要"N+1 个 router"而不是 1 个？** 注意 `Crossbar.py` 给每个控制器都配了一个 router，外加 1 个中心 xbar——共 N+1 个。原因藏在 Simple Network 的带宽建模里：**外部链路（ExtLink）不建模出向带宽，只有内部链路（IntLink）建模。** 因此必须让每个控制器的流量经由 `int_link` 进出中心 xbar，争用才会被记账。Garnet 则不同——它一个 router 内部就建模了 crossbar 与 allocator，所以 `CrossbarGarnet.py` 只需 1 个 router。

**回到 2.4 的 stdlib CHI**：2.4 用的不是经典 config，而是 stdlib 层级，网络是 `self.ruby_system.network = SimplePt2Pt(...)`。`--topology` 选项在这里**无效**。要换 crossbar，就照着 `Crossbar.py` 的结构、套上 `SimplePt2Pt` 的 `connectControllers()` 接口，写一个 stdlib 拓扑类即可。

**配套用例**：[`jl-tutorials/ch2/simple_xbar.py`](../gem5-study/jl-tutorials/ch2/simple_xbar.py) 中的 `SimpleXbar`——与 `SimplePt2Pt` 接口完全一致（同样的 `connectControllers(controllers)`），但内部按"N 个控制器 router + 1 个中心 xbar"组网：

```python
class SimpleXbar(SimpleNetwork):
    def connectControllers(self, controllers):
        n = len(controllers)
        self.routers = [Switch(router_id=i) for i in range(n + 1)]   # +1 中心 xbar
        xbar = self.routers[n]
        self.ext_links = [SimpleExtLink(link_id=i, ext_node=c, int_node=self.routers[i])
                          for i, c in enumerate(controllers)]
        int_links = []                                               # 每个 router ↔ xbar 双向
        for i in range(n):
            int_links += [SimpleIntLink(..., src_node=self.routers[i], dst_node=xbar),
                          SimpleIntLink(..., src_node=xbar, dst_node=self.routers[i])]
        self.int_links = int_links
```

在 2.4.3 的自定义层级（[`chi_shared_l2_hierarchy.py`](../gem5-study/jl-tutorials/ch2/chi_shared_l2_hierarchy.py)）里，只需把建网的那一行换掉：

```python
# 原来：from ....ruby.topologies.simple_pt2pt import SimplePt2Pt
#       self.ruby_system.network = SimplePt2Pt(self.ruby_system)
from simple_xbar import SimpleXbar
self.ruby_system.network = SimpleXbar(self.ruby_system)   # ← 唯一改动
# 其余 connectControllers([...]) / setup_buffers() 调用完全不变
```

**能观察到什么**：把 2.4 的共享 L2 实验分别用 `SimplePt2Pt` 与 `SimpleXbar` 跑一遍，对比 `stats.txt` 里的网络统计（2.5.4 的 `msg_count`/`msg_bytes`）与中心链路的排队延迟。全互联下各路径互不干扰；crossbar 下所有 L1↔L2↔目录↔内存的一致性消息都挤过中心 xbar，在多核高一致性流量时会暴露出全互联拓扑刻意隐藏的**中心点争用**。这正是"拓扑选择如何塑形片上流量"的最小可控对照。

> **延伸**：crossbar 是面积/功耗随端口数平方增长的结构，真实多核很少做成单一大 crossbar，而是多 bank/多 HNF + Mesh（2.5.2）。把这里的 `SimpleXbar` 与 `Mesh_XY` 对照，就能在同一负载上看清"低延迟但难扩展的 crossbar" vs "可扩展但多跳的 mesh"的权衡。

### 2.5.6 Garnet 路由器内部：仲裁器与 crossbar 的分工

2.5.5 的 `SimpleXbar` 把 crossbar 当作一个**带宽+延迟的抽象**；而 Garnet（`CrossbarGarnet` 或 Mesh 中的每个 router）把 crossbar 建模到**微结构**级别。这里有一个常见误区需要先澄清：**Garnet 的 crossbar（`CrossbarSwitch`）自己不做仲裁**——它只是把"已经胜出"的 flit 搬到输出端口。真正的仲裁器是另一个独立模块 **`SwitchAllocator`**。

`Router::wakeup()` 每周期依次唤醒二者，分工清晰——**SwitchAllocator 决定"谁能过"（控制面），CrossbarSwitch 负责"把它搬过去"（数据面）**：

**源码位置**：[`src/mem/ruby/network/garnet/Router.cc:91-96`](../gem5-study/src/mem/ruby/network/garnet/Router.cc)

```cpp
Router::wakeup() {
    // ... 唤醒各 InputUnit / OutputUnit ...
    switchAllocator.wakeup();   // ← 所有仲裁在这里发生
    crossbarSwitch.wakeup();    // ← 只搬运已授权的 flit
}
```

![Garnet 路由器中 SwitchAllocator（仲裁器）与 CrossbarSwitch（数据通路）的分工](./figs/garnet-switch-allocator.svg)

<p align="center"><sub>图 2.5.6　Garnet 路由器一周期内的分工：SwitchAllocator 仲裁（控制面，橙色），CrossbarSwitch 搬运（数据面，蓝色），二者只经 <code>grant_switch()</code> 交接。</sub></p>

**逐周期解读：**

1. `SwitchAllocator` 读取各 `InputUnit` 的 VC 状态（纯控制，flit 还不动）。
2. **SA-I**（`arbitrate_inports`，[`SwitchAllocator.cc:111`](../gem5-study/src/mem/ruby/network/garnet/SwitchAllocator.cc)）：**每个输入端口一个独立轮转仲裁器**，从 `m_round_robin_invc[inport]` 起扫描，挑第一个处于 `SA_` 阶段且 `send_allowed`（有空闲 out VC / 有 credit）的 VC，登记 `m_port_requests[inport]`、`m_vc_winners[inport]`——**每个输入端口每周期至多发 1 个输出请求**。
3. **SA-II**（`arbitrate_outports`，[`SwitchAllocator.cc:163`](../gem5-study/src/mem/ruby/network/garnet/SwitchAllocator.cc)）：**每个输出端口一个独立轮转仲裁器**，从 `m_round_robin_inport[outport]` 起扫描，授予第一个 `m_port_requests[inport]==outport` 的输入——**多个输入争同一输出时，这一步决出唯一赢家**（争用化解点）。
4. `grant_switch(inport, flit)`（[`SwitchAllocator.cc:221`](../gem5-study/src/mem/ruby/network/garnet/SwitchAllocator.cc)）是**唯一的交接口**：仲裁器把胜出 flit 交给 crossbar。其内部链路是 `Router::grant_switch` → `crossbarSwitch.update_sw_winner(inport, flit)`（[`Router.cc:168-170`](../gem5-study/src/mem/ruby/network/garnet/Router.cc)）。
5. 胜出 flit 从其输入 VC 取出（`getTopFlit`），并回送一个 credit 给上游（TAIL 时附带 VC 释放信号）。
6. `CrossbarSwitch::wakeup()`（[`CrossbarSwitch.cc:66`](../gem5-study/src/mem/ruby/network/garnet/CrossbarSwitch.cc)）把 flit 从 `switchBuffer[inport]` 按 `flit->get_outport()` 送上对应输出链路，并累加 `m_crossbar_activity`（供功耗模型用）。**crossbar 全程不做任何判断**。

轮转的**公平性**由两个指针保证，且**只在赢家身上推进**（[`SwitchAllocator.cc:246-256`](../gem5-study/src/mem/ruby/network/garnet/SwitchAllocator.cc)）：`m_round_robin_inport[outport]` 让下一个输入下周期优先，`m_round_robin_invc[inport]` 让下一个 VC 优先。

> **一句话**：`SwitchAllocator` 是大脑（决定谁能过），`CrossbarSwitch` 是肌肉（把 flit 搬过去），`grant_switch()` 是二者之间唯一的连线。这套"分离式输入优先分配器（SA-I 按输入 + SA-II 按输出）"正是 Garnet 相对 2.5.5 简单网络 crossbar 多建模出来的东西——它把"争用"从一个抽象的带宽饱和标志，细化成**每输出端口每周期只放行一个 flit**的真实仲裁。

---

## 2.6 本章小结

| 主题 | 核心要点 | 关键源码 |
|---|---|---|
| Core↔Ruby 连接 | RubyPort/Sequencer 把 Packet 翻译成 RubyRequest，按行地址在 `m_RequestTable` 中排队/合并，经 mandatoryQueue 进入协议；Core↔L1 的端口带宽（如 2 load / 1 store）由 **CPU 上游的 O3 LSQ**（`cacheLoadPorts`/`cacheStorePorts`）限流，Ruby 只有不分读写的 `max_outstanding_requests` | `src/mem/ruby/system/{RubyPort,Sequencer}.{hh,cc}`、`src/cpu/o3/{BaseO3CPU.py,lsq.cc}` |
| functional vs timing 建模 | 每次访存分两条路径：functional（瞬时、保证正确性，`recvFunctional`→`RubySystem::functionalRead/Write`，读取一份最新副本/写更新全部副本）与 timing（cycle 级 SLICC 状态机）；`access_backing_store` 决定功能数据托管在独立 phys_mem 还是 Ruby 的 `DataBlock` | `src/mem/ruby/system/{RubyPort,RubySystem}.cc` |
| SLICC 状态机（timing） | State/Event/Action/Transition 编译成 `doTransition`；L2 兼作目录，承载 cache-to-cache 转发与 invalidation；`AccessPermission` 同时供 functional 读判断副本可用性 | `src/mem/ruby/protocol/MESI_Two_Level-*.sm` |
| 缓存实例化 | `CacheMemory`(size/assoc/替换策略) 与控制器解耦；stdlib 一键搭两级层级；inclusive vs exclusive 影响有效容量 | `src/mem/ruby/structures/CacheMemory.*`、stdlib `mesi_two_level_*` |
| **共享 L2 分析（CHI）** | 等容量预算下，共享 L2 让跨核复用的 B 整体驻留片上，DRAM 读字节大幅下降；私有 L2 容量被复制、B 颠簸重取 | stdlib `chi/...`、本章 `chi_shared_l2_hierarchy.py` |
| **CHI load-miss 实测** | 真实 ProtocolTrace：`Load(起始 I=miss) → 三跳 ReadShared 下行(L1d/L2/HNF 同形) → HNF 发 ReadNoSnp(DMT) → SNF 读 DRAM → CompData 逐级回填 → 91 cycle`；hit 仅 2 cycle，印证 hit/miss 由状态分流 | 本章 `chi_trace_demo.py`、`sample_chi_load_miss_trace.txt`、`chi/CHI-cache*.sm` |
| 片上网络 | Simple(抽象) vs Garnet(flit 级)；Mesh_XY 用链路 weight 实现 XY 无死锁路由；**crossbar 是拓扑层概念**——所有节点挂一个中心交换器（`Crossbar.py`，简单网络需 N+1 router 才能让中心链路计带宽；stdlib 用 `SimpleXbar` 一行替换 `SimplePt2Pt`）；网络统计区分片上一致性流量与片外带宽 | `src/mem/ruby/network/*`、`configs/topologies/Crossbar.py`、本章 `simple_xbar.py` |

2.4 的实验把前三节的机制串成了一个可量化的结论：**一致性协议（CHI）+ 缓存包含策略 + 共享拓扑** 共同决定了多核访存到底有多少落到片外 DRAM。下一章进入 DRAM 控制器本身，分析这些落到片外的请求如何被 rank/bank/row-buffer 与调度策略进一步塑形。
