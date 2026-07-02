# 第一章 · Core：O3CPU 流水线各阶段详解

第零章从宏观上勾勒了 O3CPU 的骨架：`CPU::tick()` 每周期顺序驱动 `BAC → Fetch → Decode → Rename → IEW → Commit` 六个阶段，阶段之间通过 `TimeBuffer` 环形缓冲区传递数据。本章沿着一条指令的旅程，逐个阶段拆开它们的内部实现——每个阶段的**状态机**、**关键参数**、以及它们与相邻阶段的**握手时序**。

> 本章所有源码引用基于 **gem5 v25.1**，路径相对仓库根目录的 `gem5-study/` 子模块。

> **v25.1 的前端变化**：从前的 O3CPU 只有一个 Fetch 阶段同时负责"预测下一个取指地址"和"从 I-Cache 取字节"。v25.1 把**分支预测与地址计算**拆分成独立的 **BAC（Branch and Address Calculation）** 阶段，并引入 **FTQ（Fetch Target Queue）** 作为 BAC 与 Fetch 之间的解耦缓冲。这使得预测器可以"跑在取指前面"，是现代解耦前端（decoupled front-end）的标准做法。本章 1.1 会先讲清这条前端链路，再逐级向后。

---

## 本章全景：一条指令的流水线视图

```
        反向通信 timeBuffer（squash / stall / redirect 信号，逆流而上）
   ◀───────────────────────────────────────────────────────────────────────
   │        │            │            │              │              │
┌─────┐  ┌───────┐   ┌────────┐   ┌────────┐    ┌──────────┐    ┌────────┐
│ BAC │─▶│ Fetch │──▶│ Decode │──▶│ Rename │───▶│   IEW    │───▶│ Commit │
└─────┘  └───────┘   └────────┘   └────────┘    └──────────┘    └────────┘
  预测      取指         解码       逻辑→物理      Issue/Exec/WB    按序提交
  +地址   +建 DynInst  +微指令拆分   寄存器映射     +LSQ +ROB约束    +squash
   │                                                              释放物理寄存器
   └─▶ FTQ（fetch target queue）
         ▲                         forwardComSize=5     backComSize=5
       预测跑在取指前              （前向 TimeBuffer 深度）（反向 TimeBuffer 深度）
```

每个阶段都实现为一个独立的 C++ 类（`o3::Fetch`、`o3::Decode`……），持有一个**总体状态**（`Active`/`Inactive`，决定该阶段是否请求 CPU 继续 tick）和**每线程状态**（`Running`/`Blocked`/`Squashing`……，驱动本阶段的具体行为）。理解这两级状态机，是读懂每个阶段的钥匙。

---

## 1.1 Fetch 阶段（含 BAC / FTQ 解耦前端）

Fetch 阶段负责取指并驱动流水线前端。它的复杂性在于要与分支预测器、I-Cache 以及来自后端的重定向（redirect）信号协同工作。v25.1 中，"预测"这件事已经从 Fetch 剥离到了 BAC。

### 1.1.1 前端的三段式结构：BAC → FTQ → Fetch

**源码位置**：[`src/cpu/o3/bac.hh:66-90`](../gem5-study/src/cpu/o3/bac.hh) 的头注释精确描述了 BAC 的职责：

> BAC: Branch and Address Calculation。BAC 阶段负责分支预测和下一 PC 地址计算，由两部分组成：
> (1) **分支预测部分**——管理分支预测器，检查来自流水线的反向通信信号以更新预测器。当**解耦（decoupling）启用**时，这部分作为独立流水级运行，向 FTQ 填充 fetch target，供 Fetch 阶段消费。
> (2) **PC 计算部分**——与 Fetch 紧耦合。Fetch 每预解码一条指令后调用 `updatePC()` 推进 PC。

换言之：

- **BAC（预测部分）**：不断向前预测"接下来该取哪些地址"，把结果打包成 **FetchTarget** 塞进 **FTQ**。它可以领先 Fetch 若干个周期。
- **FTQ（Fetch Target Queue）**：一个先进先出的目标队列，解耦"预测速度"和"取指速度"。预测器领先时 FTQ 变满（`FTQFull`），预测器被后端 squash 时 FTQ 被清空。
- **Fetch**：从 FTQ 头部取出一个 fetch target，向 I-Cache 发起访问，拿到字节流后预解码、切分成指令、创建 `DynInst`。

### 1.1.2 BAC 与 Fetch 的状态机

**BAC 每线程状态**（[`src/cpu/o3/bac.hh:106-118`](../gem5-study/src/cpu/o3/bac.hh)）：

```cpp
enum ThreadStatus
{
    Idle,        // 无工作
    Running,     // 正常预测、填充 FTQ
    Squashing,   // 被后端重定向，正在清理
    Blocked,     // 被下游阻塞
    FTQFull,     // FTQ 已满，预测暂停（预测跑得太快）
    FTQLocked,   // FTQ 被锁定
    ThreadStatusMax
};
```

**Fetch 每线程状态**（[`src/cpu/o3/fetch.hh:166-188`](../gem5-study/src/cpu/o3/fetch.hh)）：

```cpp
enum ThreadStatus
{
    Running,               // 正常取指
    Idle,                  // 空闲
    Squashing,             // 处理 squash，丢弃在途取指
    Blocked,               // 被下游（Decode）反压，无法前进
    Fetching,              // 正在取指
    TrapPending,           // 有 trap 待处理
    QuiescePending,        // quiesce 指令待处理
    ItlbWait,              // 等待 I-TLB 地址翻译
    IcacheWaitResponse,    // 已发出 I-Cache 请求，等待响应
    IcacheWaitRetry,       // I-Cache 拒收，等待重试
    IcacheAccessComplete,  // I-Cache 响应已到，可继续
    FtqWait,               // FTQ 为空，等 BAC 供给 fetch target
    NoGoodAddr,            // 没有有效取指地址
    ThreadStatusMax
};
```

这个状态列表本身就是一份"取指会卡在哪里"的清单：`ItlbWait`（翻译慢）、`IcacheWaitResponse`（I-Cache miss）、`Blocked`（后端反压）、`FtqWait`（预测器供不上）。stats 里的 `fetch.status`（按周期统计各状态占比）正是据此产生，是前端瓶颈定位的第一手材料。

### 1.1.3 取指主流程与 I-Cache 交互时序

Fetch 每个 tick 的核心逻辑：从 FTQ 拿到取指目标 → 通过 I-TLB 翻译地址 → 向 I-Cache 端口发请求 → 收到响应后从 fetch buffer 中预解码出指令 → 创建 `DynInst` → 写入 `fetchQueue`（供 Decode 下一周期读取）。

I-Cache 交互是异步的，通过 `IcachePort`（[`src/cpu/o3/fetch.hh:88`](../gem5-study/src/cpu/o3/fetch.hh)）完成：

```
Fetch 发起访问                 I-Cache
    │  sendTimingReq(pkt)         │
    ├────────────────────────────▶│  命中 → 数周期后回响应
    │  status = IcacheWaitResponse│  缺失 → 下沉到 L2/内存，延迟很大
    │                             │
    │◀────────────────────────────┤  recvTimingResp(pkt)
    │  status = IcacheAccessComplete
    │  → 下一 tick 从 fetchBuffer 预解码
```

若 I-Cache 当前无法接收（返回 false），Fetch 进入 `IcacheWaitRetry`，等待 `recvReqRetry` 回调后重发——这就是 gem5 端口层的标准"重试握手"。

### 1.1.4 关键参数：fetchWidth 与 fetchBufferSize

**源码位置**：[`src/cpu/o3/BaseO3CPU.py:86-101`](../gem5-study/src/cpu/o3/BaseO3CPU.py)

```python
fetchWidth      = Param.Unsigned(8, "Fetch width")              # 每周期最多取几条指令
fetchBufferSize = Param.Unsigned(64, "Fetch buffer size in bytes")  # 取指缓冲字节数
```

- **`fetchWidth`**：每周期从 fetch buffer 中最多预解码出多少条指令，是前端带宽的上限。它必须与 `decodeWidth`/`renameWidth`/`issueWidth` 匹配——任何一级偏窄都会成为整条流水线的瓶颈。
- **`fetchBufferSize`**：一次 I-Cache 访问取回的字节窗口（通常等于或接近一条 cache line）。它决定一次取指能覆盖多少条指令；对 ARM 定长 4 字节指令，64 字节可容纳 16 条，通常不成瓶颈；但当取指跨越 buffer 边界或遇到取指目标不对齐时，可能需要额外一次访问。

> **参数联动的直觉**：把 `fetchWidth` 从 8 降到 2，前端每周期最多喂 2 条指令，无论后端多宽 IPC 也压不过 2。stats 中会看到 `fetch.rate`（每周期取指数）逼近 2，而 `idleRate` 上升——这是"前端受限（Frontend Bound）"的典型信号，正是第五章 TopDown 分析的入口。

### 1.1.5 与分支预测的交互时序

预测结果的传递与误预测恢复，在 v25.1 中沿着 BAC/FTQ 链路发生：

1. **正向**：BAC 调用分支预测器 `predict()`，得到下一取指地址，生成 FetchTarget 入 FTQ。命中的分支目标来自 BTB。
2. **误预测检测**：分支的真实方向/目标在 IEW 执行后才知道。若与预测不符，IEW/Commit 通过反向 `timeBuffer` 发出 **redirect** 信号。
3. **恢复（squash）**：Fetch 进入 `Squashing`，丢弃所有比误预测分支更年轻的在途指令；BAC 用正确地址重启预测，清空并重填 FTQ；分支预测器调用 `squash()` 回滚其推测性历史（见 1.6）。

误预测的代价 = 从重定向到新指令抵达执行阶段所经历的全部前端周期。这正是 `commit.branchMispredicts`（[`src/cpu/o3/commit.cc:177`](../gem5-study/src/cpu/o3/commit.cc)）统计的事件，也是 TopDown "Bad Speculation" 类别的核心来源。

---

## 1.2 Decode 阶段

Decode 阶段完成从二进制编码到 gem5 内部指令表示的转换，是"functional model（功能模型）"的入口所在。理解 Decode，关键是理解 gem5 如何**从 ISA 描述生成解码器**，以及 **StaticInst 与 DynInst 的分工**。

### 1.2.1 ISA 描述语言到 C++ 解码器的代码生成

gem5 不手写解码器，而是用一套领域语言（ISA description language）描述指令集，在**构建期**由 `src/arch/isa_parser/` 的解析器生成 C++ 解码函数与指令类。对 ARM，描述文件位于 [`src/arch/arm/isa/`](../gem5-study/src/arch/arm/isa/)（`.isa` 文件按格式/操作码组织），生成产物落在 `build/ARM/arch/arm/generated/`。

生成的解码器本质是一棵按 opcode 位段逐层 `switch` 的决策树：`decode()` 接收 32 位（或 Thumb 的 16 位）机器码，逐段匹配，最终返回一个具体的 `StaticInst` 子类实例。

### 1.2.2 StaticInst 与 DynInst：静态属性 vs 动态上下文

这是理解整个 O3 模型的核心二分：

| | **StaticInst** | **DynInst**（`o3::DynInst`） |
|---|---|---|
| 描述什么 | 指令的**静态属性** | 指令的**动态执行上下文** |
| 包含 | 操作码、操作数的**架构**编号、`OpClass`、`execute()` 函数 | PC 值、**物理**寄存器映射、序列号 `seqNum`、执行状态、ROB/LSQ 位置 |
| 生命周期 | 每种指令编码一份，可被多个动态实例共享 | 每次取指创建一个新对象 |
| 源码 | `src/cpu/static_inst.hh` | [`src/cpu/o3/dyn_inst.hh`](../gem5-study/src/cpu/o3/dyn_inst.hh) |

一条 `ADD X0, X1, X2` 在程序中出现在某个地址，其 StaticInst 描述了"这是一个整数加法，读两个整型架构寄存器、写一个"；而循环里它被执行 1000 次，就产生 1000 个 DynInst，每个携带不同的物理寄存器映射和序列号。

### 1.2.3 execute() 调用链：functional model 的核心入口

指令的**功能语义**（真正把 `X1+X2` 算出来）由 StaticInst 的 `execute(ExecContext *, Trace *)` 方法实现，其代码由 ISA 描述中的 C++ 语义块生成。在 O3 中，这个方法在 **IEW 的执行阶段**被调用（见 1.4.3）——注意：**Decode 阶段本身不执行指令**，它只完成"识别指令是什么"。DynInst 实现了 `ExecContext` 接口，把 `execute()` 中对"读寄存器/写寄存器/访存"的抽象请求，转接到物理寄存器堆与 LSQ 上。

### 1.2.4 指令时延配置：OpClass、opLat、issueLat

指令要在哪种功能单元上执行、执行多少周期，由 **OpClass** 和功能单元描述决定：

**源码位置**：[`src/cpu/FuncUnit.py:137-156`](../gem5-study/src/cpu/FuncUnit.py)

```python
class OpDesc(SimObject):
    opClass  = Param.OpClass("type of operation")           # 如 IntAlu, IntMult, FloatAdd, MemRead
    opLat    = Param.Cycles(1, "cycles until result is available")   # 执行时延
    pipelined = Param.Bool(True, "...")                     # 是否流水化

class FUDesc(SimObject):
    opList = VectorParam.OpDesc("operations供该 FU 处理")
    count  = Param.Int("number of these FU's available")    # 该类 FU 的数量
```

- **`opLat`**：结果就绪前的执行周期数——这是"执行时延"。例如整数乘法 `opLat=3`。
- **`issueLat`**（在非流水化 FU 上体现）：`pipelined=False` 时，一条长指令会**独占** FU 直到完成，后续同类指令必须等待，等效于发射间隔约束。
- 每条 StaticInst 的 `opClass()` 决定它匹配哪种 FU；Decode 阶段确定 opClass，IEW 据此做 FU 分配（见 1.4.4）。

### 1.2.5 Micro-op 拆分

ARM 的许多复杂指令（如 `LDP`/`STP` 加载/存储一对寄存器、带写回的访存、部分 SIMD 指令）无法用单个操作表达，会被拆分为多个 **micro-op（微操作）**。拆分逻辑由 StaticInst 描述，通过 `isMacroop()`/`isMicroop()` 标记与 `fetchMicroop()` 接口在 Decode/Fetch 侧展开：一条宏指令（macroop）在流水线中变成一串微指令，每个微指令有独立的 DynInst、独立占用 ROB entry、独立提交。这就是为什么 stats 里 `committedOps`（微操作数）通常大于 `committedInsts`（宏指令数）。

---

## 1.3 Rename 阶段

Rename 阶段将指令的逻辑（架构）寄存器映射到物理寄存器，从而消除 **WAW**（写后写）和 **WAR**（写后读）假依赖，只保留真正的 **RAW**（读后写）数据依赖——这是乱序执行成为可能的前提。

### 1.3.1 状态机

**源码位置**：[`src/cpu/o3/rename.hh:98-110`](../gem5-study/src/cpu/o3/rename.hh)

```cpp
enum ThreadStatus
{
    Running,         // 正常重命名
    Idle,            // 空闲
    StartSquash,     // 开始 squash
    Squashing,       // 回滚映射
    Blocked,         // 下游（IEW/ROB）反压
    Unblocking,      // 从阻塞恢复，先排空 skid buffer
    SerializeStall,  // 遇到串行化指令，等流水线排空
    ThreadStatusMax
};
```

`Blocked` 和 `SerializeStall` 是 Rename 最常见的两类停顿源，直接对应资源耗尽和内存屏障类指令。

### 1.3.2 Rename Map：架构寄存器 → 物理寄存器

**源码位置**：[`src/cpu/o3/rename_map.hh:71-142`](../gem5-study/src/cpu/o3/rename_map.hh)

```cpp
class SimpleRenameMap
{
    // 核心操作：为一个架构寄存器分配新物理寄存器
    // 返回 <新物理寄存器, 上一个物理寄存器> —— 后者用于 commit 时释放/squash 时回滚
    RenameInfo rename(const RegId& arch_reg);

    // 查询架构寄存器当前映射到哪个物理寄存器（供源操作数使用）
    PhysRegIdPtr lookup(const RegId& arch_reg) const;

    // 直接设置映射（squash 恢复时使用）
    void setEntry(const RegId& arch_reg, PhysRegIdPtr phys_reg);

    unsigned numFreeEntries() const { return freeList->numFreeRegs(); }
};
```

重命名一条指令的流程：
1. **源操作数**：对每个源架构寄存器调用 `lookup()`，得到它当前对应的物理寄存器（即"最近一次写它的指令写到了哪"）。
2. **目的操作数**：对每个目的架构寄存器调用 `rename()`，从 Free List 取一个新物理寄存器建立新映射，同时记下**旧映射**。旧映射在该指令 commit 后才能释放（因为在此之前可能需要 squash 回滚，或有更老的指令仍在读旧值）。

`rename()` 返回的 `RenameInfo = <new, prev>`（[`src/cpu/o3/rename_map.hh:105`](../gem5-study/src/cpu/o3/rename_map.hh)）这个"新旧对"是精确恢复架构状态的关键——第 1.5 节的 Commit 释放旧物理寄存器，squash 则用旧映射回滚。

### 1.3.3 Free List：物理寄存器的分配与回收

**源码位置**：[`src/cpu/o3/free_list.hh:71-104`](../gem5-study/src/cpu/o3/free_list.hh)

```cpp
class SimpleFreeList
{
    std::queue<PhysRegIdPtr> freeRegs;   // 空闲物理寄存器队列
  public:
    void addReg(PhysRegIdPtr reg) { freeRegs.push(reg); }  // commit 释放旧映射时归还
    PhysRegIdPtr getReg();                                  // rename 分配时取出
    unsigned numFreeRegs() const { return freeRegs.size(); }
};
```

**物理寄存器耗尽 → 流水线阻塞**：当 `numFreeRegs()` 不足以满足本周期要重命名的目的寄存器数时，Rename 进入 `Blocked`，停止接收新指令，反压 Decode/Fetch。物理寄存器只有在**写它的指令的旧映射被 commit 释放**后才回到 Free List。因此物理寄存器数决定了乱序窗口能"在飞"多少个写。

### 1.3.4 分类型寄存器池与关键参数

不同寄存器类别（整型、浮点、向量、向量谓词、矩阵、条件码）各有**独立**的物理寄存器池与独立的 rename map / free list：

**源码位置**：[`src/cpu/o3/BaseO3CPU.py:174-188`](../gem5-study/src/cpu/o3/BaseO3CPU.py)

```python
numPhysIntRegs     = Param.Unsigned(256, "Number of physical integer registers")
numPhysFloatRegs   = Param.Unsigned(256, "Number of physical floating point registers")
numPhysVecRegs     = Param.Unsigned(256, "Number of physical vector registers")
numPhysVecPredRegs = Param.Unsigned(32,  "...predicate registers")
numPhysMatRegs     = Param.Unsigned(2,   "...matrix registers")
numPhysCCRegs      = Param.Unsigned(0,   "...cc registers")
numROBEntries      = Param.Unsigned(192, "Number of reorder buffer entries")
renameWidth        = Param.Unsigned(8,   "Rename width")
```

**调优直觉**：物理寄存器数必须 ≥ 架构寄存器数 + 你希望在飞的同类型写的数量。若 `numPhysIntRegs` 偏小，整数密集负载会频繁在 Rename 阻塞（stats 中 `rename.fullRegistersEvents` 升高，见 [`src/cpu/o3/rename.cc:134`](../gem5-study/src/cpu/o3/rename.cc)）；但盲目加大物理寄存器并不会提升 IPC，除非 ROB / IQ / LSQ 也同步放大——乱序窗口的有效大小由这几者中的**最小值**决定。

### 1.3.5 串行化指令

某些指令（内存屏障、部分系统寄存器访问）标记为 `serializeBefore`/`serializeAfter`，要求它前/后的指令不得与它并发乱序。Rename 遇到这类指令会进入 `SerializeStall`，等待流水线排空后再放行——这解释了为何屏障密集的代码在 O3 上也会显著变慢。

---

## 1.4 IEW（Issue / Execute / Writeback）阶段

IEW 是 O3CPU 的核心执行引擎，一个阶段内包含三件事：把指令**发射（Issue）**到就绪队列并选出可执行者、在功能单元上**执行（Execute）**、把结果**写回（Writeback）**并唤醒依赖者。它还托管 **LSQ**（Load/Store Queue）与对 **ROB** 的协调。

### 1.4.1 IEW 的多重状态

**源码位置**：[`src/cpu/o3/iew.hh:99-111`](../gem5-study/src/cpu/o3/iew.hh)

IEW 为它内部的三个子阶段各维护一个状态（`dispatchStatus`/`exeStatus`/`wbStatus`）：

```cpp
enum StageStatus
{
    Running, Blocked, Idle,
    StartSquash, Squashing, Unblocking,
    ThreadStatusMax
};
```

`dispatchStatus == Blocked` 通常意味着下游资源（IQ、ROB、LSQ）满；`exeStatus`/`wbStatus` 反映执行与写回带宽是否打满。

### 1.4.2 Issue Queue：入队、就绪判定与发射选择

指令从 Rename 到达后被"分派（dispatch）"进 **Instruction Queue（IQ）**（[`src/cpu/o3/inst_queue.hh`](../gem5-study/src/cpu/o3/inst_queue.hh)）。IQ 中的指令并不按程序序，而是等待各自的源操作数就绪：

- **入队**：分派时把指令插入 IQ，并向依赖图登记它在等待哪些物理寄存器。
- **就绪判定**：当一条指令的**所有**源操作数就绪，它变为 ready，进入可发射集合。
- **发射选择**：每周期从 ready 指令中，按可用 FU 与 `issueWidth` 上限选出一批发射。选择策略通常为 oldest-first（偏向更老的指令以推进 ROB 头部）。

`numIQEntries` 与 `issueWidth`（默认 8）限制了 IQ 容量与每周期发射数。IQ 满时 Rename 被反压（`rename.IQFullEvents`）。

### 1.4.3 操作数就绪检查：Scoreboard

**源码位置**：[`src/cpu/o3/scoreboard.hh:66-132`](../gem5-study/src/cpu/o3/scoreboard.hh)

```cpp
class Scoreboard
{
    // 物理寄存器是否已就绪（其值已被写回）
    bool getReg(PhysRegIdPtr phys_reg) const;
    void setReg(PhysRegIdPtr phys_reg);     // writeback 时置位 → 结果可用
    void unsetReg(PhysRegIdPtr phys_reg);   // 分配新映射时清位 → 结果待产
};
```

Scoreboard 是一个"物理寄存器 → 是否就绪"的位图。一条指令写回时 `setReg` 其目的物理寄存器；IQ 据此把等待该寄存器的消费者标记为"少一个未就绪源"。当消费者的所有源都 `getReg()==true`，它就 ready。这套 **producer writeback → wakeup consumer** 的链条，就是乱序数据流的引擎。

### 1.4.4 Functional Unit 分配

**源码位置**：[`src/cpu/o3/FUPool.py`](../gem5-study/src/cpu/o3/FUPool.py) + [`src/cpu/FuncUnit.py`](../gem5-study/src/cpu/FuncUnit.py)

`FUPool` 持有若干 `FUDesc`，每个 `FUDesc` 声明"这种 FU 有几个（`count`）、能处理哪些 `OpClass`、各自 `opLat`"。发射时，IEW 为选中指令按其 `opClass` 请求一个空闲 FU：

- 找不到空闲的匹配 FU → 该指令本周期无法发射，留在 IQ（结构性冒险，structural hazard）。
- 非流水化 FU（如某些长除法）会被独占 `opLat` 个周期，期间同类指令排队。

因此 FU 的**数量**和**时延**共同塑造执行带宽：计算密集负载对 ALU/乘法 FU 数量敏感，长延迟指令（除法、浮点）多时对 FU 独占敏感。

### 1.4.5 ROB 的协调作用与反压

**源码位置**：[`src/cpu/o3/rob.hh:71-202`](../gem5-study/src/cpu/o3/rob.hh)

```cpp
class ROB
{
    void insertInst(const DynInstPtr &inst);  // Rename 阶段按程序序尾插
    void retireHead(ThreadID tid);            // Commit 阶段从头部按序退休
    unsigned numFreeEntries();
    void doSquash(ThreadID tid);              // 从尾部回滚到误预测点
};
```

**ROB（Reorder Buffer）** 按**程序序**记录所有在飞指令，是维护"乱序执行、按序退休"的账本。它在 Rename 阶段被分配 entry（因此 ROB 满会反压到 Rename，见 `rename.ROBFullEvents`），在 IEW 执行完成后标记指令 done，在 Commit 阶段从头部退休。ROB 容量（`numROBEntries=192`）是乱序窗口大小的上界之一。

### 1.4.6 Load/Store Queue：内存乱序与转发

**源码位置**：[`src/cpu/o3/lsq_unit.hh`](../gem5-study/src/cpu/o3/lsq_unit.hh)（每线程一个 `LSQUnit`，含独立的 `loadQueue`/`storeQueue`）

访存指令除进 IQ/ROB 外，还进 **LSQ**。LSQ 负责三件与内存序相关的事：

1. **地址消歧（disambiguation）**：load 需要知道它是否与更老的、地址未知的 store 冲突。`checkViolations()`（[`src/cpu/o3/lsq_unit.hh:253`](../gem5-study/src/cpu/o3/lsq_unit.hh)）检测"load 提前执行后，发现更老 store 命中同地址"的内存序违例，触发 squash 重放。
2. **Store-to-Load Forwarding**：若一个 load 命中一个更老、同地址、已知数据的 store，LSQ 直接把 store 的数据**转发**给 load，无需访问缓存。头注释（[`src/cpu/o3/lsq_unit.hh:81`](../gem5-study/src/cpu/o3/lsq_unit.hh)）指出它还处理**部分转发**（store 只覆盖 load 的一部分字节）的情形。
3. **按序提交 store**：store 在 Commit 之前不能真正写入缓存（可能被 squash）；只有提交后才从 store buffer 排出到内存系统。

`LQEntries`/`SQEntries`（默认各 32）限制在飞 load/store 数；满时反压 Rename（`rename.LQFullEvents`/`SQFullEvents`）。访存密集负载对 LSQ 深度极其敏感。

---

## 1.5 Commit 阶段

Commit 阶段按**程序序**提交指令结果，是维护架构状态一致性的关键环节，也是异常处理与流水线冲刷（squash）的发起点。

### 1.5.1 状态机

**源码位置**：[`src/cpu/o3/commit.hh:104-115`](../gem5-study/src/cpu/o3/commit.hh)

```cpp
enum ThreadStatus
{
    Running,
    Idle,
    ROBSquashing,        // 正在冲刷 ROB（squash 进行中）
    TrapPending,         // 等待 trap 处理
    FetchTrapPending,
    SquashAfterPending,  // 提交完某条指令后再 squash
    ThreadStatusMax
};
```

### 1.5.2 ROB entry 的完整生命周期

一个 ROB entry 从 Rename 分配到 Commit 释放，贯穿指令一生：

```
Rename:  insertInst()  → 按程序序在 ROB 尾部占一个 entry，记录 <目的架构寄存器, 旧物理寄存器>
  │
IEW:     执行完成后标记该 entry 的指令为 completed（可能乱序完成）
  │
Commit:  每周期检查 ROB 头部指令是否 completed
  │        ├─ 是且无异常 → retireHead()：提交，释放旧物理寄存器映射回 Free List
  │        └─ 有异常/误预测 → 发起 squash，doSquash() 从尾部回滚
```

**释放旧物理寄存器**是 Commit 的关键动作：指令 commit 意味着"它写的架构寄存器的新值已成为体系结构状态"，那么该架构寄存器的**上一个**物理映射（Rename 时记下的 `prev`）再也不会被任何指令读取，可以归还 Free List。这就是物理寄存器回收的时机（呼应 1.3.3）。

### 1.5.3 commitWidth

`commitWidth = Param.Unsigned(8)`（[`src/cpu/o3/BaseO3CPU.py:127`](../gem5-study/src/cpu/o3/BaseO3CPU.py)）限制每周期最多退休多少条指令。它是**退休带宽**上限：即便执行阶段每周期完成很多指令，Commit 也只能按序、按此宽度退休。`commit.numCommittedDist`（[`src/cpu/o3/commit.cc:179`](../gem5-study/src/cpu/o3/commit.cc)）按周期采样"本周期退休了几条"，其分布是 TopDown 分析的核心数据：某周期退休 0 条即为一个"停顿周期"，退休满 `commitWidth` 即"Retiring"周期（见第五章）。

### 1.5.4 异常与 squash：流水线回滚

当 Commit 头部指令携带 fault（异常/中断/误预测确认）时，触发 **squash**：

1. Commit 通过反向 `timeBuffer` 向所有更早阶段广播 squash 信号，携带出错指令的序列号 `seqNum`。
2. 各阶段丢弃所有**比该序列号年轻**的在途指令（Fetch 丢弃在途取指，IQ/LSQ 移除相应 entry）。
3. **ROB** `doSquash()` 从尾部回滚到出错点；**Rename Map** 用每个被回滚指令记下的旧物理映射逐条 `setEntry()` 恢复架构映射；被回滚指令分配的物理寄存器归还 Free List。
4. 分支预测器 `squash()` 回滚推测历史；BAC 用正确地址重启前端，重填 FTQ。

误预测触发的 squash 与异常触发的 squash 走同一套机制，区别只在"从哪条指令的下一条重新取指"。`squashWidth` 限制每周期能冲刷多少 entry，深 ROB 的完整冲刷可能跨多个周期。

---

## 1.6 分支预测器

分支预测准确率直接决定前端有效取指率——每一次误预测都要冲刷整条前端流水线并重取。gem5 在 [`src/cpu/pred/`](../gem5-study/src/cpu/pred/) 下提供了从教学级到工业级的多种预测器实现，统一挂在 `BPredUnit` 接口之下。

### 1.6.1 BPredUnit 接口：predict / update / squash

**源码位置**：[`src/cpu/pred/bpred_unit.hh:64-199`](../gem5-study/src/cpu/pred/bpred_unit.hh)。头注释点明它是"方向预测器 + BTB 的封装"。三个核心方法定义了预测器与流水线的握手时序：

```cpp
// 前端预测：给定指令与序列号，产出预测 PC；内部查方向预测器 + BTB + RAS
bool predict(const StaticInstPtr &inst, const InstSeqNum &seqNum,
             PCStateBase &pc, ThreadID tid);

// Commit 时确认：提交到 done_sn 为止的所有推测更新，转为架构性历史
void update(const InstSeqNum &done_sn, ThreadID tid);

// 误预测时回滚：丢弃比 squashed_sn 年轻的推测更新
void squash(const InstSeqNum &squashed_sn, ThreadID tid);
// 带纠正的重载：同时用正确 target / taken 修正该 sn 的更新
void squash(const InstSeqNum &squashed_sn, const PCStateBase &corr_target,
            bool actually_taken, ThreadID tid, ...);
```

**时序职责划分**：`predict()` 在 BAC 阶段调用（推测地更新历史）；`squash()` 在误预测确认时回滚推测历史；`update()` 在 Commit 时把已确认为正确的历史"落定"。这套"推测更新—回滚/落定"的三段式，使得预测器能在深流水、多条在飞分支的情形下维护正确的历史寄存器。

### 1.6.2 主要预测器实现

| 预测器 | 源码 | 核心数据结构 / 算法 |
|---|---|---|
| **2bit Local** | [`pred/2bit_local.cc`](../gem5-study/src/cpu/pred/2bit_local.cc) | 按 PC 索引的 2-bit 饱和计数器表，无全局历史 |
| **BiMode** | [`pred/bi_mode.cc`](../gem5-study/src/cpu/pred/bi_mode.cc) | 两张方向表 + 选择表，缓解不同分支的负相干（destructive aliasing） |
| **GShare** | [`pred/gshare.cc`](../gem5-study/src/cpu/pred/gshare.cc) | 全局历史 XOR PC 索引单张计数器表 |
| **TAGE / LTAGE** | [`pred/ltage.cc`](../gem5-study/src/cpu/pred/ltage.cc) | 多张不同历史长度的带标签表，几何级数历史 + 部分标签匹配，选最长命中；LTAGE 叠加 loop predictor | 
| **Multiperspective Perceptron** | [`pred/multiperspective_perceptron*.cc`](../gem5-study/src/cpu/pred/multiperspective_perceptron.cc) | 感知机（perceptron）系列，多种特征线性组合 |

TAGE 系列（`TAGE`/`LTAGE`/`Multiperspective-Perceptron-TAGE`）是当前准确率最高的方案，接近工业级处理器；`LocalBP`（2bit）则适合教学与快速实验。

### 1.6.3 BTB 与 RAS

- **BTB（Branch Target Buffer）**：[`src/cpu/pred/btb.hh`](../gem5-study/src/cpu/pred/btb.hh)、`simple_btb.cc`。以 PC 为索引缓存"这是一个分支、它的目标是……"。`BTBValid()`/`BTBLookup()`（[`bpred_unit.hh:136-150`](../gem5-study/src/cpu/pred/bpred_unit.hh)）在预测时查询：BTB miss 意味着连"这是不是分支、跳到哪"都不知道，前端只能顺序取指。BTB 还与方向预测协作——方向说"taken"、BTB 给"目标地址"。
- **RAS（Return Address Stack）**：[`src/cpu/pred/ras.hh`](../gem5-study/src/cpu/pred/ras.hh)。专为函数调用/返回设计的小栈：`call` 压入返回地址，`ret` 弹出作为预测目标。它解决了间接跳转中最规律的一类（返回地址），命中率极高。RAS 深度不足会在深调用链上溢出，导致返回预测失效。
- **间接分支预测**：[`pred/indirect.cc`](../gem5-study/src/cpu/pred/indirect.cc)、`simple_indirect.cc`，处理 `br Xn` 这类目标随数据变化的间接跳转（如虚函数、switch 跳转表）。

### 1.6.4 与前端的协作回顾

把 1.1.5 与本节合起来看，一次分支的完整闭环是：

```
BAC.predict()  ──▶ 用方向预测 + BTB + RAS 得到预测 PC，推测更新历史，生成 FetchTarget 入 FTQ
     │
Fetch          ──▶ 沿预测路径取指、建 DynInst
     │
IEW.execute()  ──▶ 算出分支真实方向/目标；与预测比对
     │  匹配 → 继续
     │  不匹配 → 反向 timeBuffer 发 redirect
     ▼
Commit         ──▶ 正确路径指令 update() 落定历史；误预测确认则 squash() 回滚历史
                   前端用正确地址重启
```

`fetch.predictedBranches`（[`src/cpu/o3/fetch.cc:200`](../gem5-study/src/cpu/o3/fetch.cc)）记录预测的分支数，`commit.branchMispredicts` 记录被证实的误预测数，二者之比给出准确率——这是评估预测器优劣、以及量化 TopDown "Bad Speculation" 的直接依据。

---

## 1.7 本章小结

| 阶段 | 核心职责 | 关键结构 / 参数 | 主要停顿源（stats 信号） |
|---|---|---|---|
| **BAC + FTQ** | 分支预测、地址计算、解耦前端 | 分支预测器、FTQ、`fetchTargetWidth` | `FTQFull`、`FtqWait` |
| **Fetch** | 取指、建 DynInst | `fetchWidth`、`fetchBufferSize`、`IcachePort` | `IcacheWaitResponse`、`ItlbWait`、`Blocked` |
| **Decode** | 识别指令、微指令拆分 | ISA 生成解码器、StaticInst/DynInst、OpClass | 前端反压 |
| **Rename** | 逻辑→物理寄存器映射 | Rename Map、Free List、分类型物理寄存器池 | `ROBFullEvents`、`IQFullEvents`、`fullRegistersEvents`、`SerializeStall` |
| **IEW** | 发射/执行/写回、访存序 | IQ、Scoreboard、FUPool、ROB、LSQ | `dispatchStatus==Blocked`、FU 结构冒险、内存序违例 |
| **Commit** | 按序退休、异常/squash | ROB、`commitWidth`、`numCommittedDist` | `ROBSquashing`、`branchMispredicts`、退休 0 条周期 |
| **分支预测** | 提高前端有效取指率 | BPredUnit、BTB、RAS、TAGE | `commit.branchMispredicts` / `fetch.predictedBranches` |

贯穿全章的两条主线值得记住：

1. **反压链**：任何后端资源耗尽（物理寄存器 / ROB / IQ / LSQ 满）都会沿 `Blocked` 状态逐级向前反压到 Fetch，最终表现为前端停顿——所以"前端受限"未必是前端的错，可能是后端窗口太小。第五章的 TopDown 分析正是为区分这些情形而生。
2. **推测—回滚链**：预测器推测更新历史、Rename 记录新旧物理映射对、ROB 记录程序序，三者协同，使得一次 squash 能把整个机器精确回滚到误预测/异常那一刻的架构状态。这是乱序处理器正确性的基石。

下一章（已完成）转向内存子系统 Ruby，分析这些访存请求离开 Core 之后的旅程。
