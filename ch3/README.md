# 第三章 · Memory Models：DRAM 控制器与内存建模

第二章末尾，一次多核 load miss 最终"落到片外 DRAM"。本章就接住这些请求，分析它们进入内存子系统之后如何被 **控制器排队/调度** 与 **DRAM 器件时序** 进一步塑形。

gem5 的内存模型采用清晰的两层分工：**`MemCtrl`（控制器）** 负责与协议无关的排队、仲裁、读写掉头；**`DRAMInterface`（器件模型）** 负责与介质相关的 rank/bank/row-buffer 状态与 JEDEC 时序（tCL/tRCD/tRP/tRAS…）。这套模型是事件驱动的（不是每周期轮询），源自 Hansson 等人 ISPASS 2014 的工作。本章 3.1 自顶向下拆解这套 DDR 模型：控制器与器件的分工（3.1.1）、请求入口与读写队列（3.1.2）、FR-FCFS 行命中调度（3.1.3）、row buffer 与页策略（3.1.4）、器件时序与 activate/precharge（3.1.5）、地址映射与 bank 并行度（3.1.6）、读写掉头与刷新状态机（3.1.7），最后用一个合成流量实验把这些机制量化出来（3.1.8）。3.2 转向 HBM，重点是 **HBMCtrl 如何用一个控制器管理两个伪通道**，以及它与 DDR 的架构差异。

> 本章所有源码引用基于 **gem5 v25.1**，路径相对仓库根目录的 `gem5-study/` 子模块。

> **构建/运行约定**：DRAM 模型与一致性协议无关，`scons build/ARM/gem5.opt` 得到的任意 ARM 二进制均可运行本章用例。可运行脚本已归档在 gem5 仓库内的 `jl-tutorials/ch3/`（分支 `gem5-tutorial-dev`）。本章用 **合成流量发生器（Traffic Generator）** 直接压测内存——撇开 CPU 与缓存，从而干净地隔离出 DRAM 本身的行为。所有 `scons` / `./build/...` 命令均假定**工作目录为 gem5 仓库根目录**。

### 本章全景：一次 burst 在内存子系统中的旅程

![内存子系统组件关系：Packet 经 MemoryPort 进入 MemCtrl，被拆成 burst 后按 QoS 优先级进入 readQueue/writeQueue；FR-FCFS 从队列中优选 row-hit 请求；processNextReqEvent 状态机在读/写之间掉头；选中的 burst 交给 DRAMInterface，由其 Rank/Bank 状态与时序模型决定 readyTime](./figs/mem-ctrl-overview.svg)

<p align="center"><sub>图 3.0　内存子系统组件关系。<b>MemCtrl = 排队/仲裁/掉头（协议无关）、DRAMInterface = rank/bank/row-buffer + JEDEC 时序（介质相关）</b>。请求下行：<code>Packet → recvTimingReq → 拆 burst → readQueue/writeQueue[qos] → chooseNext(FR-FCFS) → doBurstAccess</code>；<code>DRAMInterface</code> 决定该 burst 的 <code>readyTime</code>，到点由 <code>respondEvent</code> 回送响应。</sub></p>

---

## 3.1 DDR 模型

### 3.1.1 控制器与器件的分工：MemCtrl vs DRAMInterface

`MemCtrl` 是一个**单通道、单端口**的内存控制器，建模当代控制器的系统级时序。它继承自 `qos::MemCtrl`（提供 QoS 调度/掉头策略）：

**源码位置**：[`src/mem/mem_ctrl.hh:223-246`](../gem5-study/src/mem/mem_ctrl.hh)

```cpp
// 事件驱动（非每周期回调）的内存控制器；参考 Hansson et al. ISPASS 2014
class MemCtrl : public qos::MemCtrl
{
  protected:
    MemInterface *dram;   // 介质无关的器件接口指针（可指向 DRAMInterface / NVMInterface）
```

分工的关键在于：**控制器只做队列管理、仲裁与读写掉头，一切与介质相关的时序都委托给 `dram`（一个 `DRAMInterface`）**。连 `readBufferSize` / `writeBufferSize` 都是构造时**从器件接口读出**的，而不是控制器自己的参数：

**源码位置**：[`src/mem/mem_ctrl.cc:60-93`](../gem5-study/src/mem/mem_ctrl.cc)

```cpp
MemCtrl::MemCtrl(const MemCtrlParams &p) :
    qos::MemCtrl(p),
    // ... 事件绑定 ...
    readBufferSize(dram->readBufferSize),         // 缓冲深度来自器件
    writeBufferSize(dram->writeBufferSize),
    writeHighThreshold(writeBufferSize * p.write_high_thresh_perc / 100.0),
    writeLowThreshold(writeBufferSize * p.write_low_thresh_perc / 100.0),
    minWritesPerSwitch(p.min_writes_per_switch),
    minReadsPerSwitch(p.min_reads_per_switch)
{
    readQueue.resize(p.qos_priorities);           // 每个 QoS 优先级一条队列
    writeQueue.resize(p.qos_priorities);
    dram->setCtrl(this, commandWindow);           // 器件反向持有控制器
    fatal_if(writeLowThreshold >= writeHighThreshold, ...);
}
```

这个分层的意义：**换介质（DDR3→DDR4→HBM→NVM）只需换 `dram` 指向的接口类，控制器的排队/调度逻辑完全复用**。3.2 的 HBM 正是靠再挂一个 `dram_2` 接口实现的。

`MemCtrl.py` 里控制器自己的参数很少（都是与介质无关的策略量）：

**源码位置**：[`src/mem/MemCtrl.py:57-103`](../gem5-study/src/mem/MemCtrl.py)

| 参数 | 默认值 | 含义 |
|---|---|---|
| `dram` | — | DRAM/NVM 器件接口（`MemInterface`） |
| `mem_sched_policy` | `frfcfs` | 调度策略（`fcfs` / `frfcfs`） |
| `write_high_thresh_perc` | `85` | 写队列占比超过此值 → 强制排空写 |
| `write_low_thresh_perc` | `50` | 读队列空且写队列超过此值 → 开始写 |
| `min_writes_per_switch` | `16` | 掉头去读之前至少发这么多个写 burst |
| `min_reads_per_switch` | `16` | 掉头去写之前至少发这么多个读 burst |
| `static_frontend_latency` | `10ns` | 前端固定流水延迟 |
| `static_backend_latency` | `10ns` | 后端/PHY 固定延迟 |
| `command_window` | `10ns` | 命令带宽窗口 |

> 注意 `read_buffer_size` / `write_buffer_size` **不是** `MemCtrl` 的参数，而是定义在 `DRAMInterface` 上（如 DDR4 为 64/128），由控制器构造时读取——这正体现了"缓冲深度是器件属性"的分层思想。

### 3.1.2 请求入口：Packet → burst → 读写队列

一个 `Packet` 从上游（缓存或直连的生成器）经 `MemoryPort` 进入 `MemCtrl::recvTimingReq()`。它做的第一件事是**把请求按器件的 burst 粒度切分**：

**源码位置**：[`src/mem/mem_ctrl.cc:406-485`](../gem5-study/src/mem/mem_ctrl.cc)

```cpp
bool
MemCtrl::recvTimingReq(PacketPtr pkt)
{
    // ... 到达间隔统计（prevArrival）...

    // 计算这个请求要拆成几个 burst
    unsigned size = pkt->getSize();
    uint32_t burst_size = dram->bytesPerBurst();          // 例如 DDR4 = 64B
    unsigned offset = pkt->getAddr() & (burst_size - 1);
    unsigned int pkt_count = divCeil(offset + size, burst_size);

    qosSchedule({&readQueue, &writeQueue}, burst_size, pkt);  // 赋 QoS 优先级

    if (pkt->isWrite()) {
        if (writeQueueFull(pkt_count)) {                  // 写队列满 → 反压
            retryWrReq = true;  stats.numWrRetry++;  return false;
        }
        addToWriteQueue(pkt, pkt_count, dram);
        // ... 调度 nextReqEvent ...
    } else {                                              // 读
        if (readQueueFull(pkt_count)) {
            retryRdReq = true;  stats.numRdRetry++;  return false;
        }
        addToReadQueue(pkt, pkt_count, dram);
    }
    return true;
}
```

**读写队列的组织**是"每个 QoS 优先级一条 deque"：

**源码位置**：[`src/mem/mem_ctrl.hh:472-492`](../gem5-study/src/mem/mem_ctrl.hh)

```cpp
std::vector<MemPacketQueue> readQueue;    // readQueue[优先级] = deque<MemPacket*>
std::vector<MemPacketQueue> writeQueue;
std::unordered_set<Addr> isInWriteQueue;  // 已入队的写 burst 地址（用于合并/转发）
std::deque<MemPacket*> respQueue;         // 已完成、等待 readyTime 的读
```

`addToReadQueue()` 逐个 burst 处理，每个 burst 先看**写队列里有没有能满足它的在途写**（写转发 / read-after-write forwarding），命中则直接就地返回数据；否则调用 `dram->decodePacket()` 把地址解码成 rank/bank/row/col，构造一个 `MemPacket` 压入对应优先级队列：

**源码位置**：[`src/mem/mem_ctrl.cc:188-301`](../gem5-study/src/mem/mem_ctrl.cc)

```cpp
// 写转发：该读 burst 的数据正躺在写队列里 → 直接服务，不必下发到器件
if (isInWriteQueue.count(burstAlign(addr, mem_intr))) {
    // ... 扫描 writeQueue 找到覆盖它的写，拷数据 ...
    stats.servicedByWrQ++;  stats.bytesReadWrQ += burst_size;
} else {
    MemPacket *mem_pkt = mem_intr->decodePacket(pkt, addr, size, true, true);
    mem_pkt->readyTime = MaxTick;
    readQueue[mem_pkt->qosValue()].push_back(mem_pkt);   // 按优先级入队
}
```

`addToWriteQueue()` 对称，但多一步**写合并**：若同一 burst 地址已在写队列，则合并（`mergedWrBursts++`）而不新建条目。写还有一个特点——**写投递（write-posting）**：一入队就立即向上游回 ack（`accessAndRespond(..., frontendLatency, ...)`），真正写入 DRAM 是后台异步完成的。

### 3.1.3 FR-FCFS 调度：为什么"行命中"能插队

当控制器要从队列里挑下一个请求下发时，走 `chooseNext()`。对默认的 `frfcfs` 策略，它委托给器件接口——因为"是不是 row hit"只有器件才知道：

**源码位置**：[`src/mem/mem_ctrl.cc:556-619`](../gem5-study/src/mem/mem_ctrl.cc)

```cpp
MemPacketQueue::iterator
MemCtrl::chooseNext(MemPacketQueue &queue, Tick extra_col_delay, ...)
{
    if (memSchedPolicy == enums::fcfs) {
        // 严格先到先服务：返回第一个 packetReady 的
    } else if (memSchedPolicy == enums::frfcfs) {
        std::tie(ret, col_allowed_at) =
            chooseNextFRFCFS(queue, extra_col_delay, mem_intr);  // 交给器件
    }
}
```

**真正的 FR-FCFS（First-Ready, First-Come-First-Served）在 `DRAMInterface`** 里。它遍历队列，按优先级挑选：**能无缝发出的 row hit（最佳）> 需要等一会的 row hit（prepped）> 最早能就绪的其它请求**。核心的 row-hit 判定：

**源码位置**：[`src/mem/dram_interface.cc:108-131`](../gem5-study/src/mem/dram_interface.cc)

```cpp
// 检查是否 row hit：请求的 row 恰好是该 bank 当前打开的 row
if (bank.openRow == pkt->row) {
    if (col_allowed_at <= min_col_at) {
        // 无缝命中：现在就能发列命令 → 立刻选中，跳出循环
        selected_pkt_it = i;
        selected_col_at = col_allowed_at;
        break;
    } else if (!found_hidden_bank && !found_prepped_pkt) {
        // row 已打开但列命令还得等 → 记为候选（prepped）
        selected_pkt_it = i;
        found_prepped_pkt = true;
    }
} else if (!found_earliest_pkt) {
    // 未命中：需要 precharge+activate，退而求其次找"最早能就绪"的 bank
    std::tie(earliest_banks, hidden_bank_prep) = minBankPrep(queue, min_col_at);
    // ...
}
```

这就是 FR-FCFS 的全部精髓：**一个访问已打开行的请求（`bank.openRow == pkt->row`）可以"插队"越过更早到达但需要换行的请求**——因为 row hit 省掉了 precharge（tRP）+ activate（tRCD）两笔开销，只需一个列命令（tCL）。对顺序访问流，这让连续命中同一行的请求几乎背靠背发出（seamless），带宽逼近器件峰值；对随机流，行命中稀少，FR-FCFS 退化为在各 bank 间找"最早可用"的那个（`minBankPrep`，[`dram_interface.cc:1039-1115`](../gem5-study/src/mem/dram_interface.cc)），靠 **bank 级并行**掩盖换行延迟。

### 3.1.4 Row buffer 与页策略：open / close / adaptive

DRAM 的每个 bank 有一个 **row buffer（行缓冲，即 sense amplifier 阵列）**：访问某地址前必须先 `activate` 把整行搬进 row buffer，之后对同一行的访问都是廉价的列访问。问题是——**一次 burst 之后，要不要把这行关掉（precharge）？** 这就是页策略：

**源码位置**：[`src/mem/DRAMInterface.py:47-62`](../gem5-study/src/mem/DRAMInterface.py)

```python
class PageManage(Enum):
    vals = ["open", "open_adaptive", "close", "close_adaptive"]

page_policy = Param.PageManage("open_adaptive", "Page management policy")
max_accesses_per_row = Param.Unsigned(16, "每行最多连续访问次数，超过强制关闭")
```

- **open**：burst 后**保持行打开**，赌下一个请求还命中同一行（顺序流友好）。
- **close**：burst 后**立即关闭**，赌下一个请求是别的行（随机流友好，把 precharge 隐藏在空闲期）。
- **open_adaptive / close_adaptive**：由控制器**看队列现状动态决定**——如果队列里还有同一行的请求就保持打开，如果有 bank 冲突就关闭。

判定逻辑在 burst 访问的收尾处：

**源码位置**：[`src/mem/dram_interface.cc:490-549`](../gem5-study/src/mem/dram_interface.cc)

```cpp
// close 策略，或同一行访问次数已达上限 → 直接决定关闭
bool auto_precharge = pageMgmt == enums::close ||
                      bank_ref.rowAccesses == maxAccessesPerRow;

if (!auto_precharge &&
    (pageMgmt == enums::open_adaptive || pageMgmt == enums::close_adaptive)) {
    // 扫描读写队列：还有没有命中本行的请求？有没有对本 bank 其它行的冲突？
    // got_more_hits  = 队列里还有本行的请求
    // got_bank_conflict = 队列里有本 bank 但不同行的请求
    auto_precharge = !got_more_hits &&
        (got_bank_conflict || pageMgmt == enums::close_adaptive);
}
```

若 `auto_precharge` 成立，本次 burst 之后紧跟一条 precharge 关闭该行。**`open_adaptive` 是 DDR3/DDR4 的默认策略**，HBM2/DDR5/LPDDR5 则默认 `close_adaptive`（后者行局部性天然较低）。3.1.8 的实验会直接测出两种策略在顺序/随机流下的差异。

### 3.1.5 器件时序：从 activate/precharge 到 tCL/tRCD/tRP/tRAS

`DRAMInterface` 把 rank/bank 建模为带时间戳的状态机。每个 `Bank` 记录它当前打开的行，以及四个"最早可执行时刻"：

**源码位置**：[`src/mem/mem_interface.hh:86-102`](../gem5-study/src/mem/mem_interface.hh)

```cpp
class Bank {
    uint32_t openRow;      // 当前打开的行（NO_ROW = 关闭）
    uint8_t bank;
    uint8_t bankgr;        // 所属 bank group
    Tick rdAllowedAt;      // 最早可发读列命令的时刻
    Tick wrAllowedAt;      // 最早可发写列命令的时刻
    Tick preAllowedAt;     // 最早可 precharge 的时刻
    Tick actAllowedAt;     // 最早可 activate 的时刻
};
```

**JEDEC 时序参数**在 `DRAMInterface.py` 中声明、由具体器件类赋值。它们在三个动作里被消费：

**① activate（打开一行）** —— 消费 tRCD、tRAS、tRRD：

**源码位置**：[`src/mem/dram_interface.cc:214-236`](../gem5-study/src/mem/dram_interface.cc)

```cpp
// 打开行 act_at 之后：
bank_ref.preAllowedAt = act_at + tRAS;                       // tRAS：行必须保持打开的最短时间
bank_ref.rdAllowedAt  = std::max(act_at + tRCD_RD, ...);     // tRCD：activate→列命令延迟
bank_ref.wrAllowedAt  = std::max(act_at + tRCD_WR, ...);
for (int i = 0; i < banksPerRank; i++) {                     // tRRD：相邻 activate 的最小间隔
    if (bankGroupArch && (bank_ref.bankgr == rank_ref.banks[i].bankgr))
        rank_ref.banks[i].actAllowedAt = std::max(act_at + tRRD_L, ...);  // 同 bank group
    else
        rank_ref.banks[i].actAllowedAt = std::max(act_at + tRRD, ...);    // 不同 bank group
}
```

**② precharge（关闭一行）** —— 消费 tRP：

**源码位置**：[`src/mem/dram_interface.cc:312-314`](../gem5-study/src/mem/dram_interface.cc)

```cpp
Tick pre_done_at = pre_at + tRP;                    // tRP：precharge 完成延迟
bank.actAllowedAt = std::max(bank.actAllowedAt, pre_done_at);  // 关行后才能重新开行
```

**③ 列访问（读/写 burst）** —— 消费 tCL（读）/tCWL（写）+ tBURST，决定 `readyTime`：

**源码位置**：[`src/mem/dram_interface.cc:427-431`](../gem5-study/src/mem/dram_interface.cc)

```cpp
if (mem_pkt->isRead())
    mem_pkt->readyTime = cmd_at + tRL + tBURST;     // tRL(=tCL)：读列命令→首个数据
else
    mem_pkt->readyTime = cmd_at + tWL + tBURST;     // tWL(=tCWL)：写列命令→首个数据
```

于是一次 **row miss 读** 的延迟被完整拆开：`precharge(tRP) → activate(tRCD) → read(tCL) → burst(tBURST)`；而一次 **row hit 读** 只有 `read(tCL) → burst(tBURST)`——省掉的 tRP+tRCD 正是 3.1.3 里 FR-FCFS 想抓住的收益。

这些不是抽象数字。第二章那次 CHI 实验用的就是 stdlib 的 `SingleChannelDDR4_2400`，其 `config.ini` 里的真实取值（单位 ps）：

**来源**：`ch2/m5out_trace/config.ini` 的 `board.memory.mem_ctrl.dram`

```
tCK=833        (0.833ns → 1200MHz IO 时钟，即 2400 MT/s)
tCL=14160      tRCD=14160   tRP=14160     (17-17-17 @ 2400)
tRAS=32000     tRFC=350000  tREFI=7800000
tBURST=3332    (8 beats / 2 每 tCK = 4 tCK)
banks_per_rank=16  ranks_per_channel=2  bank_groups_per_rank(隐含)=4
device_bus_width=8  devices_per_rank=8   → 64-bit 通道，burst_length=8 → 每 burst 64B
page_policy=open_adaptive  addr_mapping=RoRaBaCoCh
```

对应 `DRAMInterface.py` 里的 `DDR4_2400_8x8`（继承自 `DDR4_2400_16x4`）：

**源码位置**：[`src/mem/DRAMInterface.py:618-638`](../gem5-study/src/mem/DRAMInterface.py) 与 [`:506-590`](../gem5-study/src/mem/DRAMInterface.py)

```python
class DDR4_2400_8x8(DDR4_2400_16x4):
    device_bus_width = 8          # 8 个 x8 器件拼成 x64 通道
    device_rowbuffer_size = "1KiB"
    devices_per_rank = 8
    # 继承：banks_per_rank=16, bank_groups_per_rank=4, ranks_per_channel=2,
    #       tCK=0.833ns, tCL=tRCD=tRP=14.16ns, tRAS=32ns, burst_length=8,
    #       tRFC=350ns, tREFI=7.8us, page_policy=open_adaptive
```

### 3.1.6 地址映射：RoRaBaCoCh 决定 bank 并行度

物理地址如何切成 `{row, rank, bank, col, channel}` 直接决定 **bank 级并行度**——相邻的 cache line 落在不同 bank，才能让多个 bank 同时忙、用并行掩盖换行延迟。gem5 支持三种映射：

**源码位置**：[`src/mem/dram_interface.cc:834-901`](../gem5-study/src/mem/dram_interface.cc)（`decodePacket`）

```cpp
addr = addr / burstSize;                         // 先去掉 burst 内偏移（低 6 位）
if (addrMapping == enums::RoRaBaChCo || addrMapping == enums::RoRaBaCoCh) {
    // 低位是 channel/col，然后 bank、rank、row 依次升高
    bank = addr % banksPerRank;   addr = addr / banksPerRank;
    rank = addr % ranksPerChannel; addr = addr / ranksPerChannel;
    row  = addr % rowsPerBank;
} else if (addrMapping == enums::RoCoRaBaCh) {
    // bank 位放在最低（最大化 bank 并行），col 抬高
    // ...
}
```

命名从**高位到低位**读：`RoRaBaCoCh` = Row : Rank : Bank : Column : Channel。

- **RoRaBaCoCh**（默认）：bank 位较低 → 连续地址快速轮转 bank，**bank 并行度高**，适合大多数负载。
- **RoRaBaChCo**：column 位在最低 → 连续地址集中在**同一行**，**row-buffer 命中率高**但 bank 并行低，适合极强顺序局部性。
- **RoCoRaBaCh**：把 bank/rank 抬到很低位，最大化 rank/bank 交织。

在 stdlib 里，多通道内存还会在这个映射之上再插入 channel 交织位（见 3.2.4 与 `memory.py` 的 `_interleave_addresses`）。3.1.8 的实验可以用 `--addr-mapping` 切换观察。

### 3.1.7 读写掉头与刷新：状态机

**读写掉头（read/write turnaround）**。DRAM 的数据总线是半双工的：读和写不能同时在总线上，切换方向还有 tWTR / tRTW 的空泡开销。所以控制器**不是来一个发一个**，而是"成批读、成批写"，用 `processNextReqEvent` 这个状态机在两种模式间掉头：

**源码位置**：[`src/mem/mem_ctrl.cc:880-1149`](../gem5-study/src/mem/mem_ctrl.cc)

```cpp
// READ 模式下，决定何时掉头去写：写队列涨过高水位，且本轮已读够了
if ((mem_intr->writeQueueSize > writeHighThreshold) &&
    (mem_intr->readsThisTime >= minReadsPerSwitch ||
     mem_intr->readQueueSize == 0)) {
    switch_to_writes = true;
}
// ...
// WRITE 模式下，决定何时掉头回读：写队列见底，或降到低水位以下，
// 或已写够 minWritesPerSwitch 且有读在等
bool below_threshold =
    mem_intr->writeQueueSize + minWritesPerSwitch < writeLowThreshold;
if (mem_intr->writeQueueSize == 0 ||
    (below_threshold && drainState() != DrainState::Draining) ||
    (mem_intr->readQueueSize && mem_intr->writesThisTime >= minWritesPerSwitch)) {
    mem_intr->busStateNext = MemCtrl::READ;
}
```

这套**高/低水位 + 最小批量（`min_writes_per_switch`/`min_reads_per_switch`）** 的滞回逻辑，避免总线在读写间高频抖动。读优先是默认倾向（读在关键路径上，写可以后台慢慢排），只有当写队列逼近满（85% 高水位）才强制排空写。选中的 burst 交给 `doBurstAccess`，其延迟记为 `readyTime - entryTime`（[`mem_ctrl.cc:824-831`](../gem5-study/src/mem/mem_ctrl.cc)）。

**刷新（refresh）**。DRAM 电容会漏电，必须周期性刷新。每个 `Rank` 有一个刷新状态机，每 `tREFI`（约 7.8µs）触发一次，刷新期间该 rank 不能服务请求，一次刷新占用 `tRFC`（DDR4 约 350ns）：

**源码位置**：[`src/mem/dram_interface.hh:151-160`](../gem5-study/src/mem/dram_interface.hh)（状态枚举）与 [`dram_interface.cc:1402-1436`](../gem5-study/src/mem/dram_interface.cc)

```cpp
enum RefreshState {
    REF_IDLE, REF_DRAIN, REF_PD_EXIT, REF_SREF_EXIT, REF_PRE, REF_START, REF_RUN
};
// REF_START：所有 bank 已 precharge，开始真正刷新
if (refreshState == REF_START) {
    Tick ref_done_at = curTick() + dram.tRFC;        // 占用 tRFC
    for (auto &b : banks) b.actAllowedAt = ref_done_at;  // 刷新期间禁止 activate
    refreshDueAt += dram.tREFI;                        // 排下一次刷新
    refreshState = REF_RUN;
    schedule(refreshEvent, ref_done_at);
}
```

刷新流程是：`REF_DRAIN`（排空在途请求）→ `REF_PRE`（precharge 所有 bank）→ `REF_START`（发 REF 命令，占 tRFC）→ `REF_RUN`（完成，排下一次）。所有 burst 都受 `burstReady` 门控，只有 rank 处于空闲刷新态才能放行。tRFC/tREFI 的比值（约 4.5%）就是刷新造成的带宽损失下限。

### 3.1.8 配套用例：DDR4 行为扫描

用 `jl-tutorials/ch3/dram_sweep.py`：一个合成流量发生器直接压测单通道 DDR4-2400，撇开 CPU/缓存，让瓶颈必然落在 DRAM 上。

**关键手法**——用 **顺序 vs 随机** 流量制造截然不同的 row-buffer 局部性：

```bash
scons build/ARM/gem5.opt -j$(nproc)

# 顺序流：极高行命中率
./build/ARM/gem5.opt --outdir=m5out/ddr_lin \
    jl-tutorials/ch3/dram_sweep.py --pattern linear
# 随机流：几乎每次都换行
./build/ARM/gem5.opt --outdir=m5out/ddr_rnd \
    jl-tutorials/ch3/dram_sweep.py --pattern random
# 随机流下改 close 页策略
./build/ARM/gem5.opt --outdir=m5out/ddr_rnd_close \
    jl-tutorials/ch3/dram_sweep.py --pattern random --page-policy close
```

脚本核心（`ChanneledMemory` 直接暴露器件接口，便于覆盖 `page_policy` / `addr_mapping`）：

```python
memory = ChanneledMemory(DDR4_2400_8x8, 1, 64,
                         size="1GiB", addr_mapping=args.addr_mapping)
for dram in memory.get_mem_interfaces():
    dram.page_policy = args.page_policy      # 逐个 DRAMInterface 覆盖页策略

generator = LinearGenerator(duration="0.5ms", rate="100GiB/s",
                            block_size=64, max_addr=memory.get_size(), rd_perc=100)
board = TestBoard(clk_freq="3GHz", generator=generator,
                  memory=memory, cache_hierarchy=None)   # None → 生成器直连内存
```

**读 stats.txt**：

```bash
grep -E 'avgRdBWSys|readRowHitRate|pageHitRate|bytesPerActivate' \
    m5out/ddr_lin/stats.txt
```

| 统计量 | 含义 | 归属 |
|---|---|---|
| `mem_ctrl.avgRdBWSys` | 系统侧读带宽 = `bytesReadSys / simSeconds` | MemCtrl |
| `mem_ctrl.avgWrBWSys` | 系统侧写带宽 | MemCtrl |
| `mem_ctrl.dram.readRowHitRate` | 读的 row-buffer 命中率 = `readRowHits / readBursts` | DRAMInterface |
| `mem_ctrl.dram.pageHitRate` | 总体页命中率 | DRAMInterface |
| `mem_ctrl.dram.bytesPerActivate` | 每次 activate 摊到的字节数（越大越省） | DRAMInterface |
| `mem_ctrl.requestorReadAvgLat` | 每请求方平均读延迟 | MemCtrl |

**预期结论**：`linear` 下 `readRowHitRate` 接近 1、`avgRdBWSys` 逼近 ~19 GB/s 的通道峰值；`random` 下 `readRowHitRate` 骤降、带宽大幅回落（每次访问都摊上 tRP+tRCD），此时 `close` 策略反而优于 `open`（把 precharge 隐藏起来），而 `RoRaBaCoCh` 的高 bank 并行度是随机流下唯一还能救带宽的手段。这条实验把 3.1.3–3.1.6 的机制——FR-FCFS、页策略、时序、地址映射——串成了一个可量化的因果链。

---

## 3.2 HBM 模型

### 3.2.1 HBM 与 DDR 的架构差异

HBM（High Bandwidth Memory）靠 3D 堆叠 + 硅中介层，用**极宽的接口 + 极多的通道**换带宽，而非提高单通道频率。在 gem5 的建模里，与 DDR 的差异集中在三点：

| 维度 | DDR4_2400_8x8 | HBM_2000_4H_1x64（一个伪通道） |
|---|---|---|
| burst length | **BL8** | **BL4**（更短的突发） |
| ranks_per_channel | 2（有片选 CS） | **1**（HBM 无 CS 引脚） |
| device_bus_width | 8（×8 器件拼 x64） | 64（单 die 直接 x64） |
| tCK | 0.833ns（2400 MT/s） | 1ns（2000 MT/s） |
| tBURST | 3.332ns | 2ns |
| banks / bank groups | 16 / 4 | 16 / 4 |
| 通道模型 | 1 通道 = 1 个 `MemCtrl` | **1 物理通道 = 2 个伪通道**，需 `HBMCtrl` |
| page_policy | open_adaptive | close_adaptive |

**源码位置**：[`src/mem/DRAMInterface.py:1182-1256`](../gem5-study/src/mem/DRAMInterface.py)（`HBM_2000_4H_1x64`）

```python
class HBM_2000_4H_1x64(DRAMInterface):
    device_bus_width = 64        # 单 die 就是 x64（不像 DDR 要 8 个 x8 拼）
    burst_length = 4             # HBM 是 BL4
    device_size = "256MiB"
    devices_per_rank = 1
    ranks_per_channel = 1        # HBM 没有 CS 引脚，单 rank
    banks_per_rank = 16
    bank_groups_per_rank = 4
    tCK = "1ns"                  # 2Gbps DDR
    tRCD = "12ns"; tCL = "18ns"; tRP = "14ns"; tRAS = "28ns"
    tBURST = "2ns"
    page_policy = "close_adaptive"
    two_cycle_activate = True
```

单看**一个伪通道**，HBM 的带宽并不比 DDR 惊艳（64-bit × 2000 MT/s ÷ 8 = 16 GB/s）。HBM 的带宽来自**通道数量**：一个 HBM2 stack 有 8 个物理通道 = **16 个伪通道**，`HBM2Stack` 一把拉满就是 16 × 16 GB/s ≈ 256 GB/s 量级。关键的建模挑战因此变成：**如何让一个控制器同时驱动一个物理通道里的两个伪通道？**

### 3.2.2 HBMCtrl：一个控制器管两个伪通道

HBM2 把一个物理通道劈成两个**伪通道（pseudo channel）**：它们有**独立的数据总线**，但**共享命令/地址总线**（行、列命令总线分开）。gem5 用 `HBMCtrl` 建模这一点——它继承 `MemCtrl`（复用其全部排队/调度逻辑作为伪通道 0），再额外挂一套伪通道 1：

**源码位置**：[`src/mem/hbm_ctrl.hh:56-64`](../gem5-study/src/mem/hbm_ctrl.hh)

```cpp
// HBM2 分成两个伪通道：数据总线独立，命令总线共享。
// 该控制器继承默认控制器作为伪通道 0，并额外管理伪通道 1。
class HBMCtrl : public MemCtrl
```

它相对 `MemCtrl` 多出的部件，全都是"伪通道 1 的副本 + 命令总线区分"：

**源码位置**：[`src/mem/hbm_ctrl.hh:134-195`](../gem5-study/src/mem/hbm_ctrl.hh) 与 [`hbm_ctrl.cc:46-73`](../gem5-study/src/mem/hbm_ctrl.cc)

```cpp
DRAMInterface *pc0Int;         // = MemCtrl::dram（伪通道 0）
DRAMInterface *pc1Int;         // = dram_2（伪通道 1）
EventFunctionWrapper nextReqEventPC1;    // PC1 独立的请求/响应事件
EventFunctionWrapper respondEventPC1;
std::deque<MemPacket*> respQueuePC1;      // PC1 独立的响应队列
bool retryRdReqPC1, retryWrReqPC1;        // PC1 独立的反压标志
std::vector<...> rowBurstTicks, colBurstTicks;  // 行/列命令总线分开计带宽

// 构造：两个接口各自知道自己的伪通道编号
pc0Int = dynamic_cast<DRAMInterface*>(dram);
pc0Int->setCtrl(this, commandWindow, 0);   // PC0
pc1Int->setCtrl(this, commandWindow, 1);   // PC1
```

注意两套事件（`nextReqEventPC1` / `respondEventPC1`）复用的是**基类的** `processNextReqEvent` / `processRespondEvent`，只是传入 PC1 自己的队列与状态——**调度算法一份代码，两个伪通道各跑一份状态**。读写缓冲也一分为二：每个伪通道拿到 `readBufferSize/2`、`writeBufferSize/2`（[`hbm_ctrl.cc:158-204`](../gem5-study/src/mem/hbm_ctrl.cc)）。这正是 3.1.1 那个分层设计的红利——加一个伪通道，几乎不用改调度逻辑。

![HBMCtrl 用一个控制器管理两个伪通道：请求按地址 bit6 分流到 PC0（dram）或 PC1（dram_2），各自有独立的数据总线、读写队列、响应队列与请求事件，但共享命令总线（rowBurstTicks/colBurstTicks 分开计带宽）](./figs/hbm-pseudo-channel.svg)

<p align="center"><sub>图 3.2　HBMCtrl 的双伪通道结构。<code>bits(addr, 6)</code> 决定请求进 PC0 还是 PC1；两个伪通道数据总线独立、各跑一份 <code>processNextReqEvent</code> 状态机，命令总线共享（<code>rowBurstTicks</code>/<code>colBurstTicks</code> 分开建模行/列命令带宽）。</sub></p>

### 3.2.3 伪通道的地址分流：bit 6

请求进来时，`HBMCtrl` 用**地址的第 6 位**（即 64B 粒度位）决定它归哪个伪通道：

**源码位置**：[`src/mem/hbm_ctrl.cc:225-233`](../gem5-study/src/mem/hbm_ctrl.cc)

```cpp
bool is_pc0;
// TODO: 把"跨伪通道的交织位"做成参数
if (bits(pkt->getAddr(), 6) == 0) {
    is_pc0 = true;      // 偶数 64B 块 → 伪通道 0
} else {
    is_pc0 = false;     // 奇数 64B 块 → 伪通道 1
}
```

于是相邻的两个 cache line（相差 64B）自动落到两个伪通道，**天然做到跨伪通道交织**，两条独立数据总线可以并行推数据。随后请求被送进对应伪通道的队列并调度对应的事件（PC0 用 `nextReqEvent`，PC1 用 `nextReqEventPC1`）。注意这个交织位目前是**硬编码 bit 6**（源码里有 TODO 想参数化）。功能/atomic 路径则不看 bit 6，而是按地址范围包含关系分流（`pc0Int->getAddrRange().contains(...)`）。

### 3.2.4 HBM 器件预设与 stdlib 装配

stdlib 提供 `HBM2Stack` 工厂，以及底层的 `HighBandwidthMemory` 类（继承 `ChanneledMemory`）：

**源码位置**：[`src/python/gem5/components/memory/hbm.py:100-189`](../gem5-study/src/python/gem5/components/memory/hbm.py)

```python
class HighBandwidthMemory(ChanneledMemory):
    def _create_mem_interfaces_controller(self):
        # 每个物理通道创建两个 DRAMInterface，配一个 HBMCtrl
        self._dram   = [self._dram_class(...) for _ in range(self._num_channels)]
        self._dram_2 = [self._dram_class(...) for _ in range(self._num_channels)]
        self.mem_ctrl = [
            HBMCtrl(dram=self._dram[i], dram_2=self._dram_2[i],
                    disable_sanity_check=True)
            for i in range(self._num_channels)
        ]

    def _interleave_addresses(self):
        # ... 常规 channel 交织位 ...
        mask_list.insert(0, 1 << 6)      # 首位插入 bit6：跨伪通道交织（对齐 C++ 的 bits(addr,6)）
        for i, ctrl in enumerate(self.mem_ctrl):
            ctrl.dram.range   = AddrRange(..., masks=mask_list, intlvMatch=(i << 1) | 0)
            ctrl.dram_2.range = AddrRange(..., masks=mask_list, intlvMatch=(i << 1) | 1)

def HBM2Stack(size="4GiB"):
    return HighBandwidthMemory(HBM_2000_4H_1x64, 8, 128, size=size)  # 8 物理通道 = 16 伪通道
```

Python 端插入的 `1 << 6` 交织掩码，与 C++ 里的 `bits(addr, 6)` 严丝合缝——**配置层和仿真层对"哪一位选伪通道"达成一致**。用户侧只需：

```python
from gem5.components.memory import HBM2Stack           # 完整 stack
from gem5.components.memory.hbm import HighBandwidthMemory
from gem5.components.memory.dram_interfaces.hbm import HBM_2000_4H_1x64
memory = HighBandwidthMemory(HBM_2000_4H_1x64, 1, 128)  # 单物理通道（2 伪通道）
```

> 注意区分：stdlib 里的 `SingleChannelHBM` 用的是老的 `HBM_1000_4H_1x128` + 普通 `MemCtrl`（**不走** `HBMCtrl`，没有伪通道建模）；要真正建模 HBM2 伪通道，必须用 `HBM2Stack` / `HighBandwidthMemory` + `HBM_2000_4H_1x64`。

### 3.2.5 配套用例：HBM2 vs DDR4 带宽对比

用 `jl-tutorials/ch3/mem_compare.py`，同一个生成器分别压测"一个物理通道"口径的 DDR4 与 HBM2：

```bash
scons build/ARM/gem5.opt -j$(nproc)

./build/ARM/gem5.opt --outdir=m5out/ddr4 \
    jl-tutorials/ch3/mem_compare.py --mem ddr4 --pattern linear
./build/ARM/gem5.opt --outdir=m5out/hbm \
    jl-tutorials/ch3/mem_compare.py --mem hbm  --pattern linear

grep -E 'avgRdBWSys' m5out/ddr4/stats.txt m5out/hbm/stats.txt
```

脚本核心：

```python
if args.mem == "ddr4":
    memory = SingleChannelDDR4_2400(size="1GiB")            # 1 端口，1 个 dram
else:
    memory = HighBandwidthMemory(HBM_2000_4H_1x64, 1, 128)  # 1 端口，2 个伪通道（HBMCtrl）
generator = LinearGenerator(duration="0.5ms", rate="100GiB/s",
                            block_size=64, max_addr=memory.get_size(), rd_perc=100)
board = TestBoard(clk_freq="3GHz", generator=generator,
                  memory=memory, cache_hierarchy=None)
```

**读 stats 的要点**：DDR4 只有一个 `mem_ctrl.dram`，直接看 `mem_ctrl.avgRdBWSys` 即可；HBM 的 `HBMCtrl` 管着 `mem_ctrl.dram` 与 `mem_ctrl.dram_2` 两个伪通道，**`avgRdBWSys` 是整个控制器（两个伪通道之和）的口径**，因此单个 HBM 物理通道的读带宽会明显高于单通道 DDR4（~32 GB/s 对 ~19 GB/s）——差距正来自两条独立数据总线的并行。把 `HighBandwidthMemory(..., 1, 128)` 换成 `HBM2Stack()`（8 物理通道）即可看到带宽再上一个数量级。random 模式下还可对比两者在低局部性、`close_adaptive` 策略下的表现。

---

## 3.3 本章小结

| 主题 | 核心要点 | 关键源码 |
|---|---|---|
| 控制器/器件分工 | `MemCtrl` 只做排队/仲裁/读写掉头（协议无关），`DRAMInterface` 管 rank/bank/row-buffer + JEDEC 时序；连缓冲深度都是器件属性；换介质只换 `dram` 指针 | `src/mem/mem_ctrl.{hh,cc}`、`src/mem/MemCtrl.py` |
| 请求入口与队列 | `recvTimingReq` 按 `bytesPerBurst` 拆 burst，`decodePacket` 解码地址，按 QoS 优先级入 `readQueue/writeQueue`；写转发/写合并/写投递 | `src/mem/mem_ctrl.cc:406-485`、`:188-379` |
| FR-FCFS 调度 | row hit（`bank.openRow == pkt->row`）可插队越过更早但需换行的请求；无缝命中直接选中，否则退化到 `minBankPrep` 找最早可用 bank | `src/mem/dram_interface.cc:59-172` |
| Row buffer 与页策略 | open/close/adaptive 决定 burst 后是否关行；adaptive 看队列现状（还有本行请求？有 bank 冲突？）；DDR 默认 open_adaptive，HBM/DDR5 默认 close_adaptive | `src/mem/dram_interface.cc:490-549`、`DRAMInterface.py:47-62` |
| 器件时序 | activate 消费 tRCD/tRAS/tRRD，precharge 消费 tRP，列访问消费 tCL/tBURST 决定 `readyTime`；row miss = tRP+tRCD+tCL，row hit 只 tCL | `src/mem/dram_interface.cc:174-431` |
| 地址映射 | `RoRaBaCoCh`（默认）bank 位低→高 bank 并行；`RoRaBaChCo` col 位低→高行命中；多通道再叠 channel 交织 | `src/mem/dram_interface.cc:834-901` |
| 读写掉头与刷新 | 高/低水位 + 最小批量的滞回逻辑成批读写，避免总线抖动；每 rank 刷新状态机每 tREFI 触发、占 tRFC | `src/mem/mem_ctrl.cc:880-1149`、`dram_interface.cc:1286-1489` |
| **DDR4 行为实测** | 合成流量直连内存：linear 高行命中→带宽逼近峰值，random 低命中→带宽回落且 close 优于 open，RoRaBaCoCh 的 bank 并行是随机流的救命稻草 | 本章 `dram_sweep.py` |
| HBM 伪通道 | `HBMCtrl : MemCtrl` 复用调度逻辑，再挂 `dram_2`；`bits(addr,6)` 分流两伪通道（数据总线独立、命令总线共享）；stdlib `HBM2Stack` = 8 物理通道 = 16 伪通道 | `src/mem/hbm_ctrl.{hh,cc}`、`memory/hbm.py` |
| **HBM vs DDR 实测** | 同负载下单个 HBM2 物理通道（2 伪通道并行）读带宽显著高于单通道 DDR4；带宽的量级来自通道数 | 本章 `mem_compare.py` |

本章把第二章"落到片外的请求"一路追踪到了 DRAM 器件的 sense amplifier：一次 load miss 的片外延迟，最终由**页策略是否命中 row buffer、FR-FCFS 能否抓住行命中、地址映射给了多少 bank 并行、以及是否撞上刷新窗口**共同决定。至此，从 O3 流水线（第一章）→ Ruby 一致性与片上网络（第二章）→ DRAM 控制器（本章），一条访存请求的完整生命周期已经贯通。下一章转向**仿真加速技术**（Checkpoint / KVM / CPU 切换），解决"detailed 模式太慢"这一工程现实。
