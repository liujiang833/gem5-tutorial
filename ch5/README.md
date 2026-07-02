# 第五章 · TopDown 性能分析

前四章教会我们**搭建**并**加速**一个精确的 O3 系统。但仿真跑完、`stats.txt` 摆在面前时，真正的问题才开始：**IPC 只有 1.2，瓶颈到底在哪？** 是前端喂不上指令、后端窗口太小、还是分支误预测在反复冲刷流水线？漫无目的地翻几百个统计量效率极低。**TopDown** 方法论提供了一套自顶向下、逐层收敛的框架，把"性能损失"归因到少数几个明确的类别。

本章 5.1 讲 TopDown 的四大类别、它们与 gem5 统计量的映射、以及如何从 `stats.txt` 计算；5.2 深入 gem5 在流水线各阶段**记录**这些事件的源码实现，并讨论如何扩展出更细粒度的采样点。

> 本章所有源码引用基于 **gem5 v25.1**，路径相对仓库根目录的 `gem5-study/` 子模块。

> **重要前提**：TopDown 最初是 Intel 为**真实硬件 PMU**（性能计数器）设计的方法（Ahmad Yasin, ISPASS 2014）。gem5 **没有**内建一套与 Intel PMU 完全对应的 TopDown 计数器；本章的做法是**用 gem5 已有的流水线统计量重建 TopDown 的四类归因**。因此命名和边界与 Intel 定义不完全一致，5.1.4 会专门讨论这个对齐问题。

---

## 5.1 TopDown 关键指标的获取

### 5.1.1 方法论概述：Slot（发射槽）与四大类别

TopDown 的核心抽象是 **issue slot（发射槽）**。设流水线发射宽度为 `W`（在 gem5 中对应 `issueWidth` / `commitWidth`，默认 8），那么每个周期就有 `W` 个"槽位"可以让一条微操作前进。程序运行 `C` 个周期，总槽位数 = `W × C`。每个槽位在每个周期只有四种归宿：

```
                       每个发射槽 (共 W×C 个)
                              │
              ┌───────────────┴───────────────┐
        该槽被使用了吗？                    该槽为什么空着？
              │                                │
        ┌─────┴─────┐               ┌──────────┴──────────┐
     Retiring   Bad Speculation  Frontend Bound     Backend Bound
     (有用退休)  (错误路径浪费)    (前端没送来指令)   (后端接不下)
```

| 类别 | 含义 | 责任方 |
|---|---|---|
| **Retiring** | 槽位被最终成功退休的有用微操作占用 | 理想情况——越高越好 |
| **Bad Speculation** | 槽位被后来因误预测/异常而 squash 的指令占用（白干） | 分支预测器 / 推测 |
| **Frontend Bound** | 槽位空着，因为**前端没能提供指令**（取指/解码断供） | 前端（Fetch/BAC/I-Cache） |
| **Backend Bound** | 槽位空着，因为**后端没有资源接收指令**（ROB/IQ/LSQ/物理寄存器满） | 后端（执行/访存/窗口） |

四类占比之和为 100%。TopDown 的价值在于**先看 Level-1 四类谁最大，再只对那一类下钻**——避免在无关统计量上浪费精力。

### 5.1.2 gem5 统计量到 TopDown 的映射

gem5 没有直接吐出这四个百分比，但每一类都能由现成的流水线统计量重建。以下是关键映射（统计量前缀 `board.processor.cores.core.` 视配置而定）：

**总槽位基数**：
```
总周期数 C   = cpu.numCycles
发射宽度 W   = 配置参数 issueWidth（或用 commitWidth 做退休侧口径）
总槽位      = W × numCycles
```

**Retiring**——由 Commit 退休分布直接给出：
- `commit.numCommittedDist`（[`src/cpu/o3/commit.cc:179`](../gem5-study/src/cpu/o3/commit.cc)）：每周期退休微操作数的**分布直方图**。它对每个周期采样 `sample(num_committed)`（[`commit.cc:1103`](../gem5-study/src/cpu/o3/commit.cc)）。
- `Retiring 槽位 = committedOps`（成功退休的微操作总数）。
- `Retiring 占比 = committedOps / (W × numCycles)`。

**Bad Speculation**——白干的槽位：
- `commit.branchMispredicts`（[`commit.cc:177`](../gem5-study/src/cpu/o3/commit.cc)）：被证实的分支误预测次数。
- `commit.commitSquashedInsts` / `rename.squashedInsts`（[`rename.cc:124`](../gem5-study/src/cpu/o3/rename.cc)）：被 squash 丢弃的指令数——这些指令占用过发射槽却从未退休，正是 Bad Speculation 的槽位来源。
- `Bad-Spec 槽位 ≈ 被 squash 的（进入过发射的）微操作数`。

**Frontend / Backend Bound**——空槽的两种成因，由停顿原因区分：
- **Backend Bound 信号**（Rename 因**后端资源满**而阻塞的事件，[`rename.cc:126-134`](../gem5-study/src/cpu/o3/rename.cc)）：
  ```
  rename.ROBFullEvents          ROB 满 → 后端窗口不足
  rename.IQFullEvents           发射队列满 → 执行调度不足
  rename.LQFullEvents           load 队列满 → 访存受限
  rename.SQFullEvents           store 队列满 → 访存受限
  rename.fullRegistersEvents    物理寄存器耗尽 → 重命名受限
  ```
  这些事件发生时的空槽归 **Backend Bound**。进一步下钻：若主要是 `LQ/SQFullEvents` 且 D-Cache/内存延迟高，则是 **Memory Bound**；若是 `IQFullEvents` 且 FU 忙，则是 **Core Bound**。
- **Frontend Bound 信号**（前端未能供指，而后端**并未**反压）：
  ```
  fetch.idleRate                前端空闲周期占比（fetch.cc:218）
  fetch.status（Blocked/IcacheWaitResponse/ItlbWait/FtqWait 各状态周期）
  fetch.icacheStallCycles       I-Cache 缺失导致的取指停顿
  ```
  当发射槽为空、Rename 并未报告后端满、且 Fetch 处于 `IcacheWaitResponse`/`ItlbWait`/`FtqWait` 等状态时，空槽归 **Frontend Bound**。

> **区分 Frontend vs Backend 的判据**：同样是"发射槽空着"，关键看**谁在等谁**。若 Rename/Dispatch 报告下游资源满（ROB/IQ/LSQ/物理寄存器），是 Backend；若下游有空位但前端没送来指令，是 Frontend。gem5 中这体现为：Backend 看 `rename.*FullEvents` 与 `iew.dispatchStatus==Blocked`，Frontend 看 `fetch.status` 停顿分解且此时 IQ/ROB 未满。

### 5.1.3 从 stats.txt 计算 Level-1 占比

给定一次仿真的 `stats.txt`，计算流程如下（伪代码）：

```
W  = issueWidth                       # 例如 8
C  = numCycles
total_slots = W * C

retiring   = committedOps / total_slots
bad_spec   = squashed_uops / total_slots          # 由 squashedInsts/commitSquashedInsts 估计
# 空槽 = total_slots - 已用槽 = total_slots - committedOps - squashed_uops
empty_slots = total_slots - committedOps - squashed_uops
# 用停顿归因把空槽拆给前端/后端：
backend_bound  = empty_slots * (后端阻塞周期 / 总停顿周期)
frontend_bound = empty_slots * (前端断供周期 / 总停顿周期)

assert retiring + bad_spec + frontend_bound + backend_bound ≈ 1.0
```

**读图的直觉**：
- `Retiring` 高（>0.6）：机器工作良好，若还要提速需从算法/ILP 本身入手。
- `Backend Bound` 高：加大 ROB/IQ/LSQ/物理寄存器，或改善访存（缓存/预取/内存带宽——回到第二、三章）。
- `Frontend Bound` 高：改善 I-Cache 命中、取指带宽（`fetchWidth`）、或前端解耦深度（FTQ）。
- `Bad Speculation` 高：换更强的分支预测器（第一章 1.6 的 TAGE 系列），或减少难预测分支。

### 5.1.4 gem5 命名与工业界 TopDown 定义的差异与对齐

必须清醒认识到几处不完全对齐：

1. **Slot 口径**：Intel 在**发射（allocation/issue）**边界数槽；gem5 有多个可选口径（`renameWidth`/`issueWidth`/`commitWidth`）。选用哪个会影响绝对数值，重要的是**全程一致**。退休侧用 `commitWidth`、供给侧用 `renameWidth` 都可，但一次分析里不要混用。
2. **Bad Speculation 的计入点**：Intel 用"被分配但未退休的槽"；gem5 里对应"进入过流水线但被 squash 的微操作"。gem5 的 squash 可能发生在不同阶段，精确计数需要区分"已占发射槽"与"仅在前端被丢弃"的指令。
3. **Memory vs Core 的二级拆分**：Intel 有精细的 Memory Bound（L1/L2/L3/DRAM Bound）子类；gem5 需要结合 Ruby/Classic 缓存与 DRAM 统计量（第二、三章的 miss 分解、平均访存延迟）自行拆分，没有现成的一行结论。
4. **微操作 vs 宏指令**：TopDown 以微操作为单位。gem5 用 `committedOps` 而非 `committedInsts`——ARM 的 `LDP` 等宏指令拆成多个微操作（回顾 1.2.5），必须用 Ops 口径才与 slot 模型自洽。

**对齐建议**：把上述口径选择在分析脚本里固定下来，并在报告中显式声明"槽宽取 `commitWidth=8`、单位为 uop、Bad-Spec 以被 squash 的已发射 uop 计"。这样即便与 Intel 绝对值不同，**同一套 gem5 配置下不同实验之间的相对比较是自洽且可信的**——这恰恰是仿真研究最常见的用法（扫参数看瓶颈如何迁移）。

---

## 5.2 TopDown 信息的采样与记录机制

要理解上面这些统计量从哪来、能否更细，需要看 gem5 在流水线各阶段**记录**它们的源码。

### 5.2.1 退休侧：Commit 的每周期采样

TopDown 的 Retiring 基准来自 Commit。每周期 Commit 结束时采样退休数量：

**源码位置**：[`src/cpu/o3/commit.cc:1103`](../gem5-study/src/cpu/o3/commit.cc)

```cpp
// commitInsts() 末尾，num_committed 为本周期退休的微操作数
stats.numCommittedDist.sample(num_committed);
```

`numCommittedDist` 是一个 `statistics::Distribution`（[`commit.cc:179-201`](../gem5-study/src/cpu/o3/commit.cc)），落在 `[0, commitWidth]`。它的意义超出一个平均值：
- `numCommittedDist::0`（退休 0 条的周期数）= **完全停顿周期**，是所有非-Retiring 类别的总和。
- `numCommittedDist::<commitWidth>`（退休满宽度的周期数）= **满带宽退休周期**。
- 分布形状本身就透露瓶颈性质：双峰（要么 0 要么满）暗示间歇性长停顿（如 cache miss 串），中间集中暗示持续的窄瓶颈。

### 5.2.2 停顿侧：Rename 的资源满事件记录

Backend Bound 的核心信号在 Rename 记录。Rename 是最先感知后端资源枯竭的阶段（它要分配 ROB/IQ/LSQ entry 和物理寄存器）：

**源码位置**：[`src/cpu/o3/rename.cc:126-134`](../gem5-study/src/cpu/o3/rename.cc)

```cpp
ADD_STAT(ROBFullEvents,       ..., "Number of times rename blocked by ROB full"),
ADD_STAT(IQFullEvents,        ..., "Number of times rename blocked by IQ full"),
ADD_STAT(LQFullEvents,        ..., "Number of times rename blocked by LQ full"),
ADD_STAT(SQFullEvents,        ..., "Number of times rename blocked by SQ full"),
ADD_STAT(fullRegistersEvents, ..., "Number of times there were no free registers"),
```

Rename 在尝试分配资源失败时递增对应计数并进入 `Blocked` 状态。这几个计数器的**相对大小**直接指出后端瓶颈的具体位置：ROB 满 → 加深 ROB；物理寄存器满 → 加物理寄存器；LQ/SQ 满 → 访存受限。

### 5.2.3 前端侧：Fetch 的状态周期分解

Frontend Bound 由 Fetch 的状态统计刻画。Fetch 每周期把自己处于哪个 `ThreadStatus`（回顾 1.1.2）累加：

**源码位置**：[`src/cpu/o3/fetch.cc:199-218`](../gem5-study/src/cpu/o3/fetch.cc)

```cpp
ADD_STAT(status, ..., "Fetch status cycles"),   // 按状态统计周期数（向量）
ADD_STAT(idleRate, ..., "Ratio of cycles fetch was idle"),   // fetch.cc:218
```

`fetch.status` 是一个按 `ThreadStatus` 维度的向量统计，让你看到取指停顿在 `IcacheWaitResponse`（I-Cache miss）、`ItlbWait`（翻译慢）、`Blocked`（后端反压）、`FtqWait`（预测供不上）各占多少周期。**注意** `Blocked` 那部分虽记在 Fetch，其根因是后端反压——这印证了 5.1.2 的判据：不能只看 Fetch 空闲就判前端受限，要交叉验证 Rename 是否同时报告资源满。

### 5.2.4 Stall 原因分类体系

综合 5.2.1–5.2.3，gem5 的停顿归因是**跨阶段分布**的，而非单一计数器：

```
停顿周期 (numCommittedDist::0)
    │
    ├── 后端反压？   查 rename.{ROB,IQ,LQ,SQ}FullEvents、fullRegistersEvents
    │                 iew.dispatchStatus==Blocked 的周期
    │                 └─ 是 → Backend Bound（再分 Memory / Core）
    │
    ├── 前端断供？   查 fetch.status（IcacheWaitResponse/ItlbWait/FtqWait）
    │                 且此时 ROB/IQ 未满
    │                 └─ 是 → Frontend Bound
    │
    └── 正在 squash？ 查 commit.branchMispredicts、rename.squashedInsts
                      commitStatus==ROBSquashing 的周期
                      └─ 是 → Bad Speculation
```

这套分类的边界并不总是干净的（一个空槽周期可能同时有前端未供和后端未满），因此实践中常按"优先级"归因（如：只要后端满就先记 Backend），并接受少量重叠误差。

### 5.2.5 扩展 gem5 以支持更细粒度的 TopDown

若现成统计量不够（例如想区分 L2 Bound 与 DRAM Bound、或想按指令类型拆分 Backend 停顿），可以自定义采样点。基本套路：

1. **加统计量**：在目标阶段的 `Stats` 结构里用 `ADD_STAT` 注册新计数器（仿照 [`rename.cc`](../gem5-study/src/cpu/o3/rename.cc) 的 `*FullEvents`）。
2. **加记录点**：在合适的代码路径埋 `stats.myCounter++` 或 `.sample(x)`。例如在 IEW 的 dispatch 停顿处，根据"是哪个资源满"分别累加，就能把 Backend Bound 拆得更细。
3. **交叉关联**：把 O3 的停顿计数与内存系统统计量（Ruby 的 L2 miss 分解、平均访存延迟；DRAM 的 bank 冲突/row miss——见第二、三章）对齐，才能把"Backend Bound"进一步判成"DRAM Bound"还是"L2 Bound"。
4. **可选：借 Probe Point**：O3 提供 [`src/cpu/o3/probe/`](../gem5-study/src/cpu/o3/probe) 探针机制，可在不改核心逻辑的前提下挂载监听器，收集事件流做离线 TopDown 分析，侵入性更低。

关键工程注意：新增记录点要放在**每周期恰好统计一次**的路径上，避免重复计数导致占比之和偏离 100%；并且要同时用退休侧（`committedOps`）与供给侧（`renameWidth×cycles`）做**闭合校验**（四类之和 ≈ 1.0），这是验证自定义 TopDown 正确性的黄金标准。

---

## 5.3 本章小结

| 步骤 | 做什么 | 关键 gem5 统计量 / 源码 |
|---|---|---|
| 定基数 | 总槽位 = W × numCycles | `issueWidth`/`commitWidth` × `numCycles` |
| Retiring | 有用退休占比 | `committedOps`、`commit.numCommittedDist`（`commit.cc:1103`） |
| Bad Speculation | 白干的槽位 | `commit.branchMispredicts`、`rename.squashedInsts` |
| Backend Bound | 后端资源满导致的空槽 | `rename.{ROB,IQ,LQ,SQ}FullEvents`、`fullRegistersEvents`（`rename.cc:126`） |
| Frontend Bound | 前端断供导致的空槽 | `fetch.status`、`fetch.idleRate`（`fetch.cc:199`） |
| 下钻 | 对最大类别继续拆分 | Backend→Memory/Core；Memory→缓存/DRAM 统计（第二、三章） |
| 校验 | 四类之和 ≈ 100% | 闭合校验，退休侧 vs 供给侧口径一致 |

TopDown 的精髓不在于精确复刻 Intel 的百分比，而在于**用一套自洽的归因框架，把一次仿真的性能损失快速定位到"前端 / 后端 / 推测 / 有用工作"四象限，再沿最大项下钻**。掌握它，前四章搭建的所有旋钮（`fetchWidth`、物理寄存器数、ROB 深度、缓存容量、DRAM 时序、分支预测器）就有了统一的评判坐标系：改一个参数，看瓶颈在四象限中如何迁移，即知这次改动是否触及了真正的瓶颈。
