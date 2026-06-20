# 第零章 · gem5 仿真框架概述

gem5 是一个模块化的、事件驱动的全系统体系结构仿真器。本章介绍其三个核心抽象——**事件驱动引擎**、**SimObject 体系**和 **O3CPU 流水线全景**——为后续各模块的深入分析提供基础。

> 本章所有源码引用基于 **gem5 v25.1**。

---

## 0.1 事件驱动仿真的核心机制

### 0.1.1 为什么是事件驱动？

体系结构仿真有两种基本范式：

| | 周期驱动 (Cycle-driven) | 事件驱动 (Event-driven) |
|---|---|---|
| **推进方式** | 每个周期遍历所有组件 | 只在有事件发生时推进仿真时间 |
| **优势** | 实现简单 | 空闲周期零开销，适合异构时钟域 |
| **劣势** | 空闲周期也消耗 CPU 时间 | 事件管理引入额外复杂度 |

gem5 采用事件驱动架构。这意味着：仿真时间不是均匀流逝的，而是从一个事件"跳跃"到下一个事件。当没有事件需要处理时，仿真时间可以直接快进。

### 0.1.2 Event 类：仿真世界的基本行为单元

每一个需要在未来某个时刻发生的动作，都被封装为一个 `Event` 对象。

**源码位置**：[`src/sim/eventq.hh:254-517`](../gem5-study/src/sim/eventq.hh)

```cpp
class Event : public EventBase, public Serializable
{
  private:
    // 指向同一时刻的下一个事件（按优先级排序的链表）
    Event *nextBin;
    // 指向同优先级的下一个事件（栈结构）
    Event *nextInBin;

    Tick _when;           // 该事件被调度在哪个 tick 执行
    Priority _priority;   // 优先级（同一 tick 内的执行顺序）

  public:
    // 子类必须实现此方法——定义事件发生时的具体行为
    virtual void process() = 0;
};
```

`Event` 是一个纯虚类，使用者通过继承并实现 `process()` 来定义具体行为。例如，O3CPU 的 tick 事件在每个时钟周期触发一次流水线推进。

### 0.1.3 事件优先级体系

当多个事件被调度在同一个 tick 时，**优先级**决定它们的执行顺序。优先级为 `int8_t` 类型，数值越小优先级越高。

**源码位置**：[`src/sim/eventq.hh:126-244`](../gem5-study/src/sim/eventq.hh)

```
优先级值    常量名                    用途
───────────────────────────────────────────────────────────
-128       Minimum_Pri               最高优先级
-101       Debug_Enable_Pri          调试追踪开关
-100       Debug_Break_Pri           调试断点
 -31       CPU_Switch_Pri            CPU 切换事件
  -1       Delayed_Writeback_Pri     延迟写回
   0       Default_Pri               默认优先级
  31       DVFS_Update_Pri           DVFS 更新
  32       Serialize_Pri             序列化/Checkpoint
  50       CPU_Tick_Pri              CPU tick 事件
  64       CPU_Exit_Pri              CPU 退出
  90       Stat_Event_Pri            统计量 dump/reset
  95       Progress_Event_Pri        进度报告
 100       Sim_Exit_Pri              仿真退出
 127       Maximum_Pri               最低优先级
```

设计意图：**CPU 的 tick 优先级 (50) 刻意低于写回优先级 (-1)**。这确保在同一个 tick 中，上一周期的写回结果先完成，CPU 再开始新周期的处理——否则 CPU 可能读到过时的数据。

### 0.1.4 EventQueue：事件的组织与调度

`EventQueue` 维护一个按时间排序的事件链表，是整个仿真引擎的心脏。

**源码位置**：[`src/sim/eventq.hh:615-969`](../gem5-study/src/sim/eventq.hh)

**数据结构——两层链表**：

```
EventQueue::head
│
├── tick=100 ──→ [Event A (pri=-1)] → [Event B (pri=0)] → [Event C (pri=50)]
│                    nextInBin ─────→    nextInBin ────→     nextInBin → NULL
│
├── tick=150 ──→ [Event D (pri=0)]
│   nextBin
│
└── tick=200 ──→ [Event E (pri=0)] → [Event F (pri=90)]
    nextBin
```

- **外层链表** (`nextBin`)：按 tick 值排序，每个节点代表一个时间点
- **内层链表** (`nextInBin`)：同一 tick 内的事件按优先级排序（栈结构）

**插入操作** ([`src/sim/eventq.cc:138-158`](../gem5-study/src/sim/eventq.cc))：

```cpp
void EventQueue::insert(Event *event)
{
    // 如果队列为空，或新事件应排在队首
    if (!head || *event <= *head) {
        head = Event::insertBefore(event, head);
        return;
    }

    // 沿外层链表查找正确的 tick 位置
    Event *prev = head;
    Event *curr = head->nextBin;
    while (curr && *curr < *event) {
        prev = curr;
        curr = curr->nextBin;
    }

    // 在找到的位置插入（可能创建新的 tick 节点，或加入已有 tick 的栈）
    prev->nextBin = Event::insertBefore(event, curr);
}
```

**三个基本操作**：

| 操作 | 含义 |
|---|---|
| `schedule(event, when)` | 将事件插入队列，在 `when` 这个 tick 执行 |
| `deschedule(event)` | 将事件从队列中移除（取消） |
| `reschedule(event, when)` | 先移除、再重新插入（修改执行时间） |

### 0.1.5 仿真主循环：doSimLoop

整个仿真的推进就是一个不断从 EventQueue 中取出并执行事件的循环。

**源码位置**：[`src/sim/simulate.cc:292-346`](../gem5-study/src/sim/simulate.cc)

```cpp
Event *doSimLoop(EventQueue *eventq)
{
    curEventQueue(eventq);
    eventq->handleAsyncInsertions();

    while (1) {
        assert(!eventq->empty());

        // 处理异步信号（统计量 dump、用户中断等）
        if (mainQueue && async_event) {
            // ... 处理各类异步事件 ...
        }

        // 核心：从队列头部取出一个事件并执行
        Event *exit_event = eventq->serviceOne();
        if (exit_event != NULL) {
            return exit_event;  // 遇到退出事件，仿真结束
        }
    }
}
```

**`serviceOne()` 的实现** ([`src/sim/eventq.cc:224-262`](../gem5-study/src/sim/eventq.cc))：

```cpp
Event *EventQueue::serviceOne()
{
    std::lock_guard<EventQueue> lock(*this);
    Event *event = head;
    event->flags.clear(Event::Scheduled);

    // 从链表头部弹出事件（更新 head 指针）
    if (next) {
        next->nextBin = head->nextBin;
        head = next;
    } else {
        head = head->nextBin;
    }

    if (!event->squashed()) {
        setCurTick(event->when());   // 推进仿真时间到该事件的时刻
        event->process();            // 执行事件的具体行为
        if (event->isExitEvent())
            return event;            // 退出事件 → 结束仿真
    }

    event->release();
    return NULL;
}
```

**仿真时间推进的本质**：`setCurTick(event->when())` 这一行是关键——**仿真时间不是自动流逝的，而是被事件"拉动"到下一个需要处理的时间点**。如果当前事件在 tick 100，下一个事件在 tick 200，那么仿真时间将直接跳到 200，中间的 tick 不会被遍历。

### 0.1.6 事件驱动机制小结

```
┌──────────────────────────────────────────────────────┐
│                    仿真主循环                         │
│                                                      │
│  while (1) {                                         │
│      event = eventq->serviceOne();                   │
│               │                                      │
│               ├─→ setCurTick(event->when())           │
│               │      推进仿真时间                     │
│               │                                      │
│               └─→ event->process()                   │
│                      执行事件行为                     │
│                      （可能调度新事件）               │
│  }                                                   │
│                                                      │
│  EventQueue (两层链表)                                │
│  ┌──────┐   ┌──────┐   ┌──────┐                      │
│  │t=100 │──→│t=150 │──→│t=200 │──→ ...               │
│  │pri=-1│   │pri=0 │   │pri=0 │                      │
│  │pri= 0│   └──────┘   │pri=90│                      │
│  │pri=50│               └──────┘                      │
│  └──────┘                                            │
└──────────────────────────────────────────────────────┘
```

---

## 0.2 SimObject 体系

### 0.2.1 SimObject：一切仿真组件的基类

gem5 中的每一个功能组件——CPU、缓存、内存控制器、总线——都是 `SimObject` 的子类。`SimObject` 提供了统一的构造、初始化、统计量注册、序列化和端口连接接口。

**源码位置**：[`src/sim/sim_object.hh:146-356`](../gem5-study/src/sim/sim_object.hh)

```cpp
class SimObject : public EventManager,    // 可以调度事件
                  public Serializable,     // 可以序列化（checkpoint）
                  public Drainable,        // 可以排空（CPU 切换时）
                  public statistics::Group, // 可以注册统计量
                  public Named             // 拥有层次化名称
{
  protected:
    const SimObjectParams &_params;

  public:
    // 通过 Params 结构体构造
    SimObject(const SimObjectParams &params);

    // 生命周期方法（按调用顺序）
    virtual void init();
    virtual void regStats();
    virtual void initState();   // 全新启动
    virtual void loadState();   // 从 checkpoint 恢复
    virtual void resetStats();
    virtual void startup();     // 调度初始事件

    // 端口连接
    virtual Port &getPort(const std::string &name, PortID idx);
};
```

`SimObject` 的五重继承设计精妙：
- **EventManager**：每个 SimObject 都绑定一个 EventQueue，可以独立调度事件
- **Serializable**：所有 SimObject 都可以被序列化/反序列化，支持 checkpoint 机制
- **Drainable**：支持"排空"操作，确保 CPU 切换或 checkpoint 时流水线中没有未完成的事务
- **statistics::Group**：统一的统计量注册与层次化命名
- **Named**：提供 `system.cpu0.dcache` 这样的层次化名称，对应 Python 配置中的对象路径

### 0.2.2 SimObject 的生命周期

每个 SimObject 从创建到仿真运行，经历一个严格的初始化序列：

**源码位置**：[`src/sim/sim_object.hh:79-89`](../gem5-study/src/sim/sim_object.hh)

```
  Python 配置脚本
       │
       ▼
  ┌─────────────┐
  │ 1. 构造函数  │  SimObject(params) — Python Params 映射到 C++ 构造参数
  └──────┬──────┘
         ▼
  ┌─────────────┐
  │ 2. init()    │  端口已连接，对象图完整；执行依赖其他对象的初始化
  └──────┬──────┘
         ▼
  ┌─────────────┐
  │ 3. regStats()│  注册统计量计数器
  └──────┬──────┘
         ▼
    ┌────┴────┐
    │         │
  新启动    从 Checkpoint 恢复
    │         │
    ▼         ▼
initState() loadState()
    │         │
    └────┬────┘
         ▼
  ┌──────────────┐
  │ 4. resetStats│  清零统计量
  └──────┬───────┘
         ▼
  ┌─────────────┐
  │ 5. startup() │  调度初始事件（如 CPU 的第一个 tick 事件）
  └──────┬──────┘
         ▼
  ┌──────────────┐
  │ 6. 仿真运行   │  doSimLoop() 开始事件循环
  └──────────────┘
```

注意事项：
- 遍历顺序是**前序深度优先**（先父节点，再子节点）
- `init()` 在所有对象的端口连接完成后才被调用，因此可以安全地访问相邻对象
- `startup()` 是调度初始事件的正确位置——不要在构造函数中调度事件

### 0.2.3 Python 与 C++ 的桥接

gem5 的配置层用 Python 编写，仿真引擎用 C++ 实现。两者通过 **Params 结构体**和 **pybind11** 桥接。

**映射关系**：

```
Python 端                              C++ 端
──────────                             ──────────
class O3CPU(BaseCPU):                  class O3CPU : public BaseCPU {
    fetchWidth = Param.Unsigned(8)         const unsigned fetchWidth;
    decodeWidth = Param.Unsigned(8)        const unsigned decodeWidth;
    ...                                    O3CPU(const O3CPUParams &p);
                                       };

# 用户配置脚本中：
cpu = O3CPU()                          // 框架自动调用：
cpu.fetchWidth = 4                     // O3CPUParams params;
                                       // params.fetchWidth = 4;
                                       // auto *obj = params.create();
```

**工作流程**：

1. Python 脚本实例化 SimObject（如 `cpu = O3CPU()`），设置参数
2. 框架收集所有参数到 `O3CPUParams` 结构体
3. 调用 `O3CPUParams::create()` 创建 C++ 对象
4. C++ 构造函数从 params 中读取配置值

**pybind11 绑定**（[`src/python/pybind11/core.cc`](../gem5-study/src/python/pybind11/core.cc)）负责将 C++ 的类、方法和属性暴露给 Python，使得 Python 端可以直接操作 C++ 对象。

### 0.2.4 Port 连接机制

SimObject 之间的数据传输通过 **Port** 接口完成。Port 分为两类：

- **RequestPort**（主动方）：发起内存请求（如 CPU 的 dcache port）
- **ResponsePort**（被动方）：接收并响应请求（如 Cache 的 cpu_side port）

```
  ┌─────────┐  RequestPort ──→ ResponsePort  ┌─────────┐
  │   CPU   │ ◀────────────────────────────── │  Cache  │
  └─────────┘  ResponsePort ←── RequestPort  └─────────┘
                                                  │
                                           RequestPort ──→ ResponsePort
                                                  │          ┌─────────┐
                                                  └────────→ │MemCtrl  │
                                                             └─────────┘
```

连接在 Python 配置脚本中完成：
```python
cpu.dcache_port = cache.cpu_side
cache.mem_side = membus.cpu_side_ports
```

---

## 0.3 O3CPU 流水线全景

### 0.3.1 流水线架构

gem5 的 O3CPU（Out-of-Order CPU）实现了一个完整的乱序超标量处理器模型。在 v25.1 中，流水线分为以下几个阶段：

**源码位置**：[`src/cpu/o3/cpu.hh:413-433`](../gem5-study/src/cpu/o3/cpu.hh)

```
┌─────┐   ┌───────┐   ┌────────┐   ┌────────┐   ┌─────┐   ┌────────┐
│ BAC │──→│ Fetch  │──→│ Decode │──→│ Rename │──→│ IEW │──→│ Commit │
└─────┘   └───────┘   └────────┘   └────────┘   └─────┘   └────────┘
  分支       取指        解码         寄存器       发射/      按序
  地址                               重命名       执行/      提交
  计算                                            写回
```

各阶段在 CPU 类中作为成员变量直接持有（不是指针，是值语义）：

```cpp
// src/cpu/o3/cpu.hh
class CPU : public BaseCPU
{
    BAC bac;          // 分支地址计算
    FTQ ftq;          // Fetch Target Queue
    Fetch fetch;      // 取指
    Decode decode;    // 解码
    Rename rename;    // 寄存器重命名
    IEW iew;          // 发射/执行/写回
    Commit commit;    // 提交
};
```

### 0.3.2 CPU::tick()——流水线的心跳

O3CPU 的 tick 事件是一个以 `CPU_Tick_Pri` (50) 优先级调度的周期性事件。每次执行时，它按顺序驱动所有流水线阶段。

**源码位置**：[`src/cpu/o3/cpu.cc:368-425`](../gem5-study/src/cpu/o3/cpu.cc)

```cpp
void CPU::tick()
{
    ++baseStats.numCycles;

    // 按顺序驱动各流水线阶段
    bac.tick();
    fetch.tick();
    decode.tick();
    rename.tick();
    iew.tick();
    commit.tick();

    // 推进所有 TimeBuffer（模拟流水线寄存器的时钟边沿）
    timeBuffer.advance();
    fetchQueue.advance();
    decodeQueue.advance();
    renameQueue.advance();
    iewQueue.advance();

    activityRec.advance();

    // 清理已提交/已 squash 的指令
    if (removeInstsThisCycle)
        cleanUpRemovedInsts();

    // 决定是否调度下一个 tick
    if (!tickEvent.scheduled()) {
        if (!activityRec.active() || _status == Idle) {
            // CPU 空闲，不再调度 tick（节省仿真时间）
        } else {
            schedule(tickEvent, clockEdge(Cycles(1)));  // 调度下一周期
        }
    }
}
```

关键设计要点：
1. **所有阶段在同一个 tick 中顺序执行**：这不意味着它们在硬件中是串行的——它们模拟的是同一个时钟周期内各阶段的并行操作，通过 TimeBuffer 保证数据可见性的正确时序
2. **活动追踪**：如果所有阶段都没有活跃的工作（`activityRec.active()` 为 false），CPU 将停止调度 tick 事件，直到外部事件（如 cache 响应）重新唤醒它

### 0.3.3 TimeBuffer：流水线阶段间的通信机制

在真实硬件中，流水线各阶段通过**流水线寄存器 (Pipeline Register)** 在时钟边沿传递数据。gem5 用 `TimeBuffer` 模板类实现这一机制。

**源码位置**：[`src/cpu/timebuf.hh:39-260`](../gem5-study/src/cpu/timebuf.hh)

```cpp
template <class T>
class TimeBuffer
{
  protected:
    int past;      // 可以回溯多少个周期
    int future;    // 可以前瞻多少个周期
    unsigned size; // past + future + 1

    char *data;              // 环形缓冲区
    std::vector<char *> index;
    unsigned base;           // 当前周期的位置指针
};
```

**核心思想**：TimeBuffer 是一个环形缓冲区，每个槽位代表一个时钟周期的数据。通过相对偏移量访问：
- `buffer[0]`：当前周期（写入端）
- `buffer[-1]`：上一个周期的数据（读取端）
- `buffer[-2]`：两个周期前的数据

**Wire：便捷访问器**

各阶段通过 `wire` 对象访问 TimeBuffer 中特定偏移量的数据：

```cpp
class wire {
    TimeBuffer<T> *buffer;
    int index;       // 固定的偏移量
public:
    T *operator->() { return &(*buffer)[index]; }
};
```

**CPU 中的 TimeBuffer 实例**（[`src/cpu/o3/cpu.hh:481-494`](../gem5-study/src/cpu/o3/cpu.hh)）：

```cpp
// 各阶段间的数据传递队列
TimeBuffer<TimeStruct>  timeBuffer;    // 反向通信（squash 信号等）
TimeBuffer<FetchStruct> fetchQueue;    // Fetch → Decode
TimeBuffer<DecodeStruct> decodeQueue;  // Decode → Rename
TimeBuffer<RenameStruct> renameQueue;  // Rename → IEW
TimeBuffer<IEWStruct>   iewQueue;     // IEW → Commit
```

**数据流示意**：

```
           前向数据流（指令传递）
    ┌──────────────────────────────────────────┐
    │                                          │
    │  fetchQueue   decodeQueue   renameQueue   iewQueue
    │  ┌──┬──┬──┐  ┌──┬──┬──┐  ┌──┬──┬──┐   ┌──┬──┬──┐
    │  │-2│-1│ 0│  │-2│-1│ 0│  │-2│-1│ 0│   │-2│-1│ 0│
    │  └──┴──┴──┘  └──┴──┴──┘  └──┴──┴──┘   └──┴──┴──┘
    │   ↑    ↑      ↑    ↑      ↑    ↑       ↑    ↑
    │   │   写入     │   写入     │   写入     │   写入
    │  读取  │      读取  │      读取  │      读取  │
    │   │    │       │    │       │    │       │    │
    │ Decode Fetch Rename Decode  IEW Rename Commit IEW
    │
    │          反向通信（squash/stall 信号）
    │  timeBuffer
    │  ┌──┬──┬──┬──┬──┐
    │  │-4│-3│-2│-1│ 0│  各阶段都可以通过 timeBuffer 发送反向信号
    │  └──┴──┴──┴──┴──┘
    └──────────────────────────────────────────┘
```

每个 `tick()` 结束后，所有 TimeBuffer 调用 `advance()`：
- 环形缓冲区的 base 指针前移一位
- 最老的槽位被清空，复用为新的"当前周期"写入位置
- **效果**：本周期 Fetch 写入 `fetchQueue[0]` 的数据，在下一周期变为 `fetchQueue[-1]`，可被 Decode 读取

### 0.3.4 一条指令的生命周期概览

以一条 ARM `ADD X0, X1, X2` 指令为例，概述它在 O3CPU 中从取指到提交的完整旅程：

```
周期 N:    BAC     — 计算下一个取指目标地址，查询分支预测器
周期 N:    Fetch   — 从 I-Cache 获取指令字节，创建 DynInst 对象
                     ↓ fetchQueue
周期 N+1:  Decode  — 验证指令编码，检查是否需要微操作拆分
                     ↓ decodeQueue
周期 N+2:  Rename  — 将逻辑寄存器 (X0,X1,X2) 映射到物理寄存器
                     分配 ROB entry
                     ↓ renameQueue
周期 N+3:  IEW     — Issue: 等待源操作数 (X1,X2) 就绪
                     Execute: 在 ALU FU 上执行加法
                     Writeback: 将结果写入物理寄存器，唤醒依赖指令
                     ↓ iewQueue
周期 N+4+: Commit  — 按程序序检查 ROB 头部指令
                     确认无异常后，提交结果到架构状态
                     释放旧的物理寄存器映射
```

**两种指令表示**：
- **StaticInst**：描述指令的静态属性（操作码、操作数类型、execute 函数）。同一条指令的不同动态实例共享同一个 StaticInst
- **DynInst**：承载指令的动态执行上下文（PC 值、物理寄存器映射、执行状态、序列号）。每次取指都创建一个新的 DynInst

### 0.3.5 活动管理与节能

O3CPU 使用 `ActivityRecorder` 追踪各阶段每周期的活动状态。当所有阶段都进入空闲（例如等待 I-Cache 的响应），CPU 将**停止调度 tick 事件**：

```cpp
// cpu.cc:tick() 末尾
if (!tickEvent.scheduled()) {
    if (!activityRec.active() || _status == Idle) {
        lastRunningCycle = curCycle();
        cpuStats.timesIdled++;
        // 不调度下一个 tick → CPU 停止消耗仿真时间
    } else {
        schedule(tickEvent, clockEdge(Cycles(1)));
    }
}
```

当外部事件到达（如 cache 响应），会通过 `wakeCPU()` 重新调度 tick 事件。这是事件驱动架构的核心优势——空闲的 CPU 不消耗仿真资源。

---

## 0.4 配套用例：ARM O3CPU + 私有 L1 缓存系统

### 0.4.1 系统配置

本用例搭建一个最小化的 ARM 乱序处理器系统：

| 组件 | 配置 |
|---|---|
| CPU | O3CPU, 单核, 2 GHz |
| L1 I-Cache | 32 KiB, 8-way |
| L1 D-Cache | 32 KiB, 8-way |
| 内存 | DDR3-1600, 单通道, 256 MiB |
| 工作负载 | arm-hello64-static (SE 模式) |

### 0.4.2 配置脚本

配置脚本位于 [`jl-tutorials/ch0/arm_o3_simple.py`](../gem5-study/jl-tutorials/ch0/arm_o3_simple.py)。

使用 gem5 的 **stdlib**（标准库）组件：

```python
from gem5.components.boards.simple_board import SimpleBoard
from gem5.components.cachehierarchies.classic.private_l1_cache_hierarchy import (
    PrivateL1CacheHierarchy,
)
from gem5.components.memory import SingleChannelDDR3_1600
from gem5.components.processors.cpu_types import CPUTypes
from gem5.components.processors.simple_processor import SimpleProcessor
from gem5.isas import ISA
from gem5.resources.resource import obtain_resource
from gem5.simulate.simulator import Simulator

# 缓存层级：私有 L1
cache_hierarchy = PrivateL1CacheHierarchy(
    l1d_size="32KiB", l1i_size="32KiB",
    l1d_assoc=8, l1i_assoc=8,
)

# 内存
memory = SingleChannelDDR3_1600(size="256MiB")

# 处理器：O3CPU, 单核
processor = SimpleProcessor(
    cpu_type=CPUTypes.O3, isa=ISA.ARM, num_cores=1,
)

# 板级：连接所有组件
board = SimpleBoard(
    clk_freq="2GHz",
    processor=processor,
    memory=memory,
    cache_hierarchy=cache_hierarchy,
)

# 工作负载：ARM hello world
board.set_se_binary_workload(
    obtain_resource("arm-hello64-static", resource_version="1.0.0")
)

# 运行
simulator = Simulator(board=board)
simulator.run()
```

### 0.4.3 编译与运行

> 可运行的配置脚本已归档在 gem5 仓库内的 `jl-tutorials/ch0/`（分支 `gem5-tutorial-dev`）。以下命令均假定**工作目录为 gem5 仓库根目录**（即本仓库的 `gem5-study/` 子模块）。

```bash
# 1. 编译 gem5（仅首次需要，约 20-40 分钟）
scons build/ARM/gem5.opt -j$(nproc)

# 2. 运行仿真
./build/ARM/gem5.opt jl-tutorials/ch0/arm_o3_simple.py

# 3. 查看统计结果
less m5out/stats.txt
```

### 0.4.4 理解 stats.txt 中的关键统计量

仿真完成后，`m5out/stats.txt` 包含所有 SimObject 注册的统计量。以下是与本章内容最相关的统计量：

#### 仿真全局统计量

| 统计量 | 含义 |
|---|---|
| `simTicks` | 仿真经过的总 tick 数（1 tick = 1 ps @ 1 THz） |
| `simOps` | 执行的总操作数（包括微操作） |
| `simInsts` | 提交的总指令数（宏指令） |
| `hostSeconds` | 宿主机实际运行时间（秒） |
| `simFreq` | 仿真频率（tick/秒），默认 10^12 |

#### CPU 核心统计量

| 统计量 | 含义 |
|---|---|
| `board.processor.cores.core.numCycles` | CPU 运行的总周期数 |
| `board.processor.cores.core.ipc` | IPC (Instructions Per Cycle) |
| `board.processor.cores.core.cpi` | CPI (Cycles Per Instruction) |
| `board.processor.cores.core.committedInsts` | 提交的指令数 |
| `board.processor.cores.core.committedOps` | 提交的操作数（含微操作） |

#### 缓存统计量

| 统计量 | 含义 |
|---|---|
| `*.overallHits::total` | 缓存命中总次数 |
| `*.overallMisses::total` | 缓存缺失总次数 |
| `*.overallMissRate::total` | 缓存缺失率 |
| `*.overallAvgMissLatency::total` | 平均缺失延迟 (tick) |

#### 简单换算

```
仿真时间(秒) = simTicks / simFreq
CPU周期数   = simTicks / (simFreq / CPU频率)
             = simTicks / (10^12 / 2×10^9) = simTicks / 500
```

### 0.4.5 启用 Debug Flag 观察事件驱动过程

gem5 提供了丰富的 debug flag，可以输出仿真过程的详细追踪信息。要观察本章介绍的核心机制：

```bash
# 观察事件调度与执行
./build/ARM/gem5.opt --debug-flags=Event \
    jl-tutorials/ch0/arm_o3_simple.py 2>&1 | head -100

# 观察 O3CPU 各阶段的活动
./build/ARM/gem5.opt --debug-flags=O3CPU \
    jl-tutorials/ch0/arm_o3_simple.py 2>&1 | head -200

# 观察取指过程
./build/ARM/gem5.opt --debug-flags=Fetch \
    jl-tutorials/ch0/arm_o3_simple.py 2>&1 | head -200

# 组合多个 flag
./build/ARM/gem5.opt --debug-flags=Fetch,Decode,Rename \
    jl-tutorials/ch0/arm_o3_simple.py 2>&1 | head -500
```

> **提示**：debug 输出量可能非常大。建议使用 `--debug-start=<tick>` 和 `--debug-end=<tick>` 限制输出范围，或重定向到文件后用 grep 过滤。

---

## 0.5 本章小结

| 概念 | 核心要点 | 关键源码 |
|---|---|---|
| 事件驱动引擎 | EventQueue 维护按时间排序的事件链表，`serviceOne()` 逐个执行事件并推进仿真时间 | `src/sim/eventq.{hh,cc}`, `src/sim/simulate.cc` |
| 事件优先级 | 同一 tick 内的事件通过 `int8_t` 优先级排序，确保写回先于 CPU tick | `src/sim/eventq.hh:126-244` |
| SimObject | 所有仿真组件的基类，提供统一的生命周期（init→regStats→startup）和 Port 连接接口 | `src/sim/sim_object.{hh,cc}` |
| Python-C++ 桥接 | Python 定义参数和拓扑，C++ 实现仿真逻辑，通过 Params 结构体和 pybind11 连接 | `src/python/pybind11/core.cc` |
| O3CPU 流水线 | 6 阶段乱序流水线（BAC→Fetch→Decode→Rename→IEW→Commit），通过 TimeBuffer 环形缓冲区传递数据 | `src/cpu/o3/cpu.{hh,cc}`, `src/cpu/timebuf.hh` |
| 活动管理 | 空闲 CPU 停止调度 tick 事件，外部事件到达时通过 `wakeCPU()` 唤醒 | `src/cpu/o3/cpu.cc:406-418` |

下一章将深入 O3CPU 的各个流水线阶段，从 Fetch 开始逐一分析其实现细节。
