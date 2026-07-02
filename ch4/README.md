# 第四章 · 仿真加速技术

前三章分析的都是 **detailed（精确）** 模型：O3CPU 逐周期推进、Ruby 逐消息建模一致性、DRAM 逐 burst 计算时序。精确的代价是慢——detailed 全系统仿真通常只有 **KIPS（每秒千条指令）** 量级，仿真几秒真实系统行为可能耗费宿主机数小时。可要研究的"关注区间（Region of Interest, ROI）"往往只占整个程序的一小段，前面的 OS 启动、库加载、workload 初始化并不需要周期精度。

本章介绍三件把仿真"该快时快、该准时准"的工具：**Checkpoint**（4.1，保存/恢复仿真状态）、**KVM**（4.2，用宿主机硬件虚拟化以近乎原生速度快进）、以及把二者结合的标准工作流——**KVM 与 O3CPU 的运行时切换**（4.3）。它们共同的技术基座是 gem5 的 **Drain（排空）** 与 **Serialize（序列化）** 机制。

> 本章所有源码引用基于 **gem5 v25.1**，路径相对仓库根目录的 `gem5-study/` 子模块。

---

## 4.1 Checkpoint 机制

### 4.1.1 原理：仿真状态的完整序列化

Checkpoint 的本质是把**整个仿真世界在某一 tick 的状态**完整写到磁盘，之后可以从这一点原样恢复，避免重复执行到达该点的漫长过程。回顾第零章：每个 `SimObject` 都继承 `Serializable`，这正是 checkpoint 能工作的前提——每个组件都知道如何把自己的状态写出/读回。

`m5.checkpoint(dir)` 的实现清楚地展示了三步（[`src/python/m5/simulate.py:401-415`](../gem5-study/src/python/m5/simulate.py)）：

```python
def checkpoint(dir):
    root = Root.getInstance()
    drain()                    # 1. 排空：让所有在途事务完成，进入稳定状态
    memWriteback(root)         # 2. 把缓存中的脏数据写回内存（保证内存镜像一致）
    os.makedirs(dir, exist_ok=True)
    _m5_core.serializeAll(dir) # 3. 递归序列化所有 SimObject 到 dir/m5.cpt
```

- **`drain()`**（[`simulate.py:355`](../gem5-study/src/python/m5/simulate.py)）：反复调用 `_drain_manager.tryDrain()`，必要时继续 `simulate()` 直到出现 `"Finished drain"` 事件。**排空的意义**：流水线里有半执行的指令、网络里有在途消息、DRAM 里有未完成的 burst——这些"飞行中"的状态难以干净地序列化。Drain 让每个 `Drainable` 对象把在途事务处理完、停在一个可序列化的边界上。
- **`memWriteback()`**：递归对每个对象调用 `memWriteback()`，把缓存脏行刷回后备内存，使内存镜像自洽——恢复时即便换用不同的缓存配置，内存内容也正确。
- **`serializeAll()`**：前序遍历对象树，每个对象把自己的状态（寄存器、队列、计数器……）写成 `.ini` 风格的键值对，汇集成 checkpoint 目录下的 `m5.cpt`。

### 4.1.2 创建与恢复

**创建**：在配置脚本运行到目标点时调用（或让 workload 里的 `m5 checkpoint` 伪指令触发退出事件，脚本再调 `m5.checkpoint(dir)`）。

**恢复**：在 `m5.instantiate()` 时传入 checkpoint 目录（[`simulate.py:220`](../gem5-study/src/python/m5/simulate.py) `def instantiate(ckpt_dir=None)`）。此时 SimObject 的生命周期走 `loadState()` 而非 `initState()`（回顾第零章 0.2.2 的生命周期分叉）——对象不是全新初始化，而是从 `m5.cpt` 反序列化恢复。

标准使用形态：**一次运行到 ROI 前存 checkpoint，之后反复从 checkpoint 出发**，用不同 CPU 模型或参数只仿真 ROI，省去每次都重跑启动阶段。

### 4.1.3 适用范围与限制

- **可序列化边界**：只有被 `Serializable` 覆盖的架构状态会被保存。未被建模进 checkpoint 的瞬态微架构状态（如某些预测器的推测历史、在途队列内容）会因 `drain()` 而清空——这正是 drain 的目的，也意味着 checkpoint 保存的是**架构状态**，不是"某一微架构周期的快照"。
- **跨配置恢复**：因为内存已 writeback、缓存状态未强绑定，通常可以**从简单 CPU 的 checkpoint 恢复到 detailed CPU**、或更换缓存层级——这正是 4.3 工作流的基础。但更换 ISA、改变内存大小/地址空间等破坏基本假设的改动无法恢复。
- **恢复后缓存是冷的**：checkpoint 一般不保留详细的 cache line 状态，恢复到 detailed 模式后需要一段 **warm-up** 让缓存/预测器回温，否则 ROI 早期的 miss 率会虚高。采样方法学（见 4.3.4）会专门处理这个问题。

---

## 4.2 KVM 加速

### 4.2.1 工作原理：借宿主机硬件直接执行

**KVM CPU**（[`src/cpu/kvm/`](../gem5-study/src/cpu/kvm/)）不模拟任何微架构，而是通过 Linux 的 **KVM（Kernel-based Virtual Machine）** 接口，把目标程序的指令**直接交给宿主机 CPU 硬件执行**。gem5 只在需要时（MMIO、设备访问、时间同步）介入。这使 KVM 模式达到接近原生的速度——比 `AtomicSimpleCPU` 快一到两个数量级，比 O3CPU 快好几个数量级。

关键参数（[`src/cpu/kvm/BaseKvmCPU.py:43-80`](../gem5-study/src/cpu/kvm/BaseKvmCPU.py)）：

```python
class BaseKvmCPU(BaseCPU):
    hostFreq   = Param.Clock("2GHz", "Host clock frequency")
    hostFactor = Param.Float(1.0, "Cycle scale factor")   # 宿主/目标时间缩放
    alwaysSyncTC = Param.Bool(False, ...)                 # 每次退出都同步线程上下文
    useCoalescedMMIO = Param.Bool(False, ...)
```

`hostFactor` 用于把宿主机实际耗时映射回仿真时间（因为 KVM 下"仿真时间"不再来自逐周期建模，而是按宿主执行速率折算）。

### 4.2.2 使用前提

- **宿主与目标架构一致**：KVM 让硬件直接跑目标指令，因此宿主机 ISA 必须能执行目标 ISA。研究 ARM 目标时，需在 **ARM 宿主机**上运行（ARM on ARM）；x86 宿主机无法用 KVM 加速 ARM 目标。
- **KVM 内核模块可用**：宿主机需加载 `kvm` 模块、`/dev/kvm` 可访问，且开启硬件虚拟化扩展。
- **必须是全系统（FS）模式**：KVM 直接执行特权指令并需要真实的地址翻译/设备，只在 Full System 模式下有意义（SE 模式无 OS、无设备，无法用 KVM）。

### 4.2.3 能力边界：功能正确，但无时序精度

KVM 保证**功能正确性**（指令语义、内存内容、OS 行为都对），但**不具备微架构时序精度**：它没有流水线、没有 cache 建模、没有分支预测——所以 KVM 阶段产出的 IPC、cache miss 率等性能统计**没有意义**。KVM 的定位是"快进器"：用它跨过你不关心的阶段（OS 启动、workload 预热），到达 ROI 边界后，再切换到 detailed 模型做精确测量。这就引出 4.3。

---

## 4.3 KVM 与 O3CPU 的运行时切换

这是把"KVM 快进"与"O3 精确"结合的标准工作流：用 KVM 极速跳过非关注阶段，在 ROI 边界**运行时切换**到 O3CPU 做 detailed 仿真，只为最关心的那段代码付出精确建模的代价。

### 4.3.1 CPU 切换 API：switchCpus()

**源码位置**：[`src/python/m5/simulate.py:430-509`](../gem5-study/src/python/m5/simulate.py)

```python
def switchCpus(system, cpuList, verbose=True):
    # cpuList: [(old_cpu, new_cpu), ...]
    # ...校验：new_cpu 必须处于 switchedOut 状态、支持 take-over ...
    memory_mode_name = new_cpus[0].memory_mode()   # 新 CPU 可能要求不同内存模式
    drain()                                        # 1. 排空当前 CPU
    # 2. 必要时切换系统内存模式（atomic ↔ timing）
    for old_cpu, new_cpu in cpuList:
        new_cpu.takeOverFrom(old_cpu)              # 3. 状态迁移
```

配置阶段两个（或多个）CPU 同时实例化：一个活跃、其余标记为 `switchedOut()`。切换时调用 `switchCpus(system, [(kvm_cpu, o3_cpu)])`，让 O3CPU 接管 KVM CPU 的位置。

### 4.3.2 切换时的状态迁移：takeOverFrom()

**源码位置**：[`src/cpu/base.cc:634-696`](../gem5-study/src/cpu/base.cc)

`BaseCPU::takeOverFrom()` 负责把旧 CPU 的可迁移状态搬到新 CPU：

```cpp
void BaseCPU::takeOverFrom(BaseCPU *oldCPU)
{
    // 逐个 ThreadContext 迁移：寄存器、PC 等架构状态
    newTC->takeOverFrom(oldTC);
    // 迁移 MMU / TLB 内容
    newTC->getMMUPtr()->takeOverFrom(oldTC->getMMUPtr());
    // 接管 I/D 端口连接（把缓存/内存系统"过户"给新 CPU）
    getInstPort().takeOverFrom(&oldCPU->getInstPort());
    getDataPort().takeOverFrom(&oldCPU->getDataPort());
}
```

三类状态的处理方式：

- **寄存器/架构状态**：通过 `ThreadContext::takeOverFrom()` 逐寄存器复制——这是切换正确性的核心，新 CPU 从旧 CPU 停下的确切架构状态继续。
- **TLB 内容**：`MMU::takeOverFrom()` 迁移地址翻译状态。
- **Cache 状态**：缓存并不属于 CPU，而是挂在端口另一侧的独立 SimObject。切换只是把**端口连接**过户给新 CPU（`getDataPort().takeOverFrom`），缓存本身及其内容原地保留——所以从 KVM 切到 O3 后，缓存里已有 KVM 阶段的内容（但注意：KVM 通常不经详细缓存建模，切换后 O3 面对的往往是**冷缓存**，需 warm-up）。

> **内存模式切换**：KVM/AtomicSimpleCPU 用 **atomic** 内存模式，O3CPU 用 **timing** 模式。`switchCpus()` 检测到 `new_cpu.memory_mode()` 不同会调用 `_changeMemoryMode()`（[`simulate.py:416`](../gem5-study/src/python/m5/simulate.py)）切换整个系统的内存访问模式。

### 4.3.3 标准工作流

把 4.1–4.3 串起来，完整的采样式 detailed 仿真流水线是：

```
┌──────────┐  KVM 快进   ┌───────────┐  drain+  ┌──────────┐  从 ckpt   ┌──────────┐  detailed  ┌────────┐
│ KVM boot │──────────▶ │ 到 ROI 前  │ writeback│checkpoint│ ───────▶  │ O3 restore│ ─────────▶ │ 收集    │
│  Linux   │  OS 启动    │  workload  │─────────▶│（可选）  │ instantiate│ +switchCpus│  仿真 ROI  │ stats  │
└──────────┘  库加载     └───────────┘          └──────────┘  (ckpt_dir) └──────────┘  10M 指令   └────────┘
```

两种常见变体：

1. **纯运行时切换**：一次运行内 `KVM → switchCpus(O3) → 仿真 N 指令 → dump stats`，不落 checkpoint。适合单点 ROI。
2. **checkpoint + 恢复**：先 `KVM boot → checkpoint`，之后每次实验从 checkpoint `instantiate` 出来，直接以 O3 仿真 ROI。适合对同一 ROI 反复扫参数——只需付一次启动成本。

### 4.3.4 采样方法论简介：SimPoint 与 SMARTS

对完整程序做 detailed 仿真通常不可行，采样方法在"只测一小部分"和"代表整体"之间取平衡：

- **SimPoint**：基于程序的**阶段行为（phase behavior）**。用 Basic Block Vector（BBV）刻画程序不同区间的执行特征，聚类找出少数几个有代表性的区间（simpoints）及其权重，只对这些区间做 detailed 仿真，加权外推到整体。gem5 内置 BBV 生成与 SimPoint 支持，配合 checkpoint 在每个 simpoint 处存点。
- **SMARTS**：**系统化的周期性采样**——每隔固定间隔取一小段 detailed 测量，中间用 functional/快进跳过，并在每个采样窗口前做缓存/预测器 **warm-up** 以消除冷启动偏差。它给出带统计置信区间的估计。

两者都依赖本章的基础设施：KVM/functional 快进跳过非采样区间，checkpoint 固定采样点，switchCpus 在采样窗口切到 detailed，warm-up 抵消 4.1.3 提到的冷缓存问题。

---

## 4.4 本章小结

| 技术 | 解决什么问题 | 核心机制 | 关键源码 |
|---|---|---|---|
| **Drain** | 让仿真停在可序列化/可切换的稳定边界 | `tryDrain()` 反复排空在途事务 | `simulate.py:355`, `Drainable` 接口 |
| **Checkpoint** | 免去重复执行到达 ROI 的漫长过程 | `drain → memWriteback → serializeAll` | `simulate.py:401`, `Serializable` |
| **KVM** | 以近原生速度快进非关注阶段 | 宿主硬件虚拟化直接执行目标指令 | `src/cpu/kvm/`, `BaseKvmCPU.py` |
| **switchCpus** | ROI 边界从快进模型切到精确模型 | `takeOverFrom` 迁移架构/TLB 状态、过户端口、切内存模式 | `simulate.py:430`, `base.cc:634` |
| **采样方法** | 用一小部分代表整体 | SimPoint（阶段聚类）/ SMARTS（周期采样 + warm-up） | 配合 checkpoint 与 switchCpus |

核心心法一句话：**该快的地方用 KVM/functional 快进并 checkpoint，该准的地方用 switchCpus 切到 O3 做 detailed，并记得给 ROI 留出 warm-up**。掌握这套工作流，才能在可接受的仿真时间内对真实规模的 workload 做出可信的微架构评估。下一章将基于 detailed 仿真产出的统计量，用 **TopDown** 方法系统地定位性能瓶颈。
