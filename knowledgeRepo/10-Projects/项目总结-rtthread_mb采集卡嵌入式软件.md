---
type: resource
tags: [项目, 嵌入式, RT-Thread, MicroBlaze, FPGA, 多卡采集, 面试, 项目介绍]
created: 2026-11-30
updated: 2026-11-30
status: active
source: C:\Users\Admin\work\prj_colotrum\vitis_export_archive.ide\rtthread_mb 全量精读
repo: C:\Users\Admin\work\prj_colotrum
---

# 项目总结：rtthread_mb —— 多卡 ADC 采集卡的嵌入式软件

## 一句话总结

这是跑在 **MicroBlaze 软核上的 RT-Thread 嵌入式控制软件**，作为 FPGA 采集卡（Kintex-7 325T）的"控制面 + 数据搬运工"：向上位机提供 UDP 私有协议控制接口，通过 AXI-Lite 寄存器配置 PL 侧的 ADC/触发/DWT 降噪/成包逻辑，管理 1 主 + 最多 5 从卡的 Aurora 组网、参数持久化、自检与远程升级。

> 面试定位：**这是一个"FPGA + 软核 RTOS"的软硬协同项目，我负责的是软核侧 RTOS 应用与驱动层**。不要把 FPGA RTL 说成自己写的（除非确实参与），要讲清楚"我怎么写软件去驾驭硬件流水线"。

---

## 1. 工程结构地图

### 1.1 顶层

```text
rtthread_mb/
├── .cproject / .project / rtthread_mb.prj   Vitis Eclipse 工程配置
├── Debug/                                   编译产物
├── lscript.ld                               链接脚本（DDR 内存布局）
└── src/
    ├── rtconfig.h                           RT-Thread 裁剪配置（1000Hz tick、32 优先级、FinSH）
    ├── lscript.ld
    ├── application/   10 个文件   业务编排层（~3100 行）
    ├── cmd/           11 个文件   协议与命令层（~4200 行）
    ├── drivers/       20 个文件   硬件驱动层（~3900 行）
    └── rtthread/      78 个文件   裁剪后的 RT-Thread 4.0.2 内核
        ├── bsp/microblaze/    board.c / startup.c / serial.c
        ├── libcpu/xilinx/microblaze/  context_gcc.S / cpu.c / trap.c
        ├── src/                scheduler.c / thread.c / ipc.c / mem.c …
        └── components/finsh/   shell / msh / symbol …
```

### 1.2 四层职责

| 层            | 核心文件                                                                                                                                                        | 职责                                                                                     |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **BSP / 内核** | `bsp/microblaze/board.c`                                                                                                                                    | 关 icache/dcache、UartLite 控制台、XIntc 中断控制器、XTmrCtr 系统 tick（1000Hz）、idle hook 接 CPU 利用率统计 |
| **驱动层**      | `user_regs.c/h`(851/434)、`xfifo.c`(188)、`spips.c`(212)、`dqspi_flash.c`(1500)、`flash_record_s.c`(778)、`ads5562.c`/`ads6243.c`/`ad5674.c`/`ad5681.c`、`fifo.c` | AXI-Lite 寄存器封装、AXI-Stream FIFO 中断收发、SPI 配置 ADC/DAC、QSPI Flash + 记录式存储、软件 FIFO          |
| **协议/命令层**   | `cmd_decoding.c`(237)、`cmd_ctl.c`(2564)、`pkg_data.c`(628)、`slave_card_mgr.c`(136)、`comm.c`                                                                  | 私有包解析与 `cmd_handlers[256]` 分发、50+ 命令实现、包封/解包/LRC/历史缓存、多从卡应答汇聚 + 超时                     |
| **业务编排层**    | `app_config.c`(1220)、`database.c`(457)、`device_config.c`(180)、`cell.c`、`cpuusage.c`                                                                         | 系统初始化、ADC/DAC 上电配置、触发参数、基线自动校准、降噪参数、Flash 数据库、CPU 利用率                                  |

### 1.3 线程与 IPC 全景（面试可直接画在白板上）

| 线程               | 栈     | 优先级 | 创建/启动位置                                | 职责                                                                              |
| ---------------- | ----- | --- | ----------------------------------- | ------------------------------------------------------------------------------- |
| `main_thread`    | 2048  | 8   | `slave_card_mgr.c:125-133`（`app_init`） | 从 `eth_mq` 收从卡应答，`recv_mask == card_mask` 时回调，500ms 超时回调                        |
| `db`             | 2048  | 19  | `database.c:449-452`                | 100ms 轮询延迟写 Flash，合并多次配置修改                                                      |
| `config`         | 4096  | 20  | `app_config.c:1206-1209`            | **核心**：版本校验、板卡角色识别、网络参数下发、ADC/DAC 初始化、500ms 周期自检（bitslip / OVR / 触发错误 / GTX 状态） |
| `bias_mean_auto` | 2048  | 21  | `app_config.c:1212-1215`            | 1s 周期读取基线均值，配合 FPGA/ARM 两种自动基线模式                                                |

**未启用**（代码里存在但被条件编译关掉）：`udpcfg`（`app_config.c:1198`，`RT_USING_LWIP` 在 `rtconfig.h:183` 被注释）、`parser`（`pkg_data.c:611`，`SAVE_USE_CACHE=0` 使 `app_parser_init` 走 `#else` 分支，只做 `memset`）。

**系统线程（容易漏算）**：

| 线程       | 优先级 | 栈    | 创建位置                                                          | 说明                                       |
| -------- | --- | ---- | ------------------------------------------------------------- | ---------------------------------------- |
| `tidle0` | 31  | 256  | `rtthread/src/idle.c:272-293`（由 `startup.c:105` 调用）          | 空闲线程；非 SMP（`RT_CPUS_NR` 未开），只有 1 个      |
| `tshell` | 13  | 4096 | `rtthread/components/finsh/shell.c:871-886,889`（`INIT_APP_EXPORT`） | FinSH 控制台；`startup.c:99-101` 的显式调用虽被注释，但段扫描仍会建线程 |

`RT_USING_TIMER_SOFT` 未开（`rtconfig.h:39`）→ **没有 timer 线程**；`RT_USING_USER_MAIN` 未开 → **没有系统 main 线程**。

**结论：系统里一共 6 个线程对象 = 4 个业务线程 + 2 个系统线程**（`tidle0` + `tshell`）。注意 MicroBlaze 是单核，任意时刻只有 1 个线程真正占用 CPU，其余处于就绪/阻塞态——"同时跑"要区分「线程对象存在」和「并行执行」。

IPC 原语：互斥锁 `reg_mutex`（从卡注册状态）、`usb_buffer_lock`（解析缓冲）、消息队列 `eth_mq`（10 条 `eth_msg`）、一次性定时器 `reg_timer`（500ms）。注意 `rt_timer_create` 虽然传了 `RT_TIMER_FLAG_SOFT_TIMER`，但 `RT_USING_TIMER_SOFT` 未开（`rtconfig.h:39`），该 flag 在 `timer.c:329-340` 被 `#ifdef` 整个编译掉 → 定时器实际插入**硬定时器链表** `rt_timer_list`，回调在 **tick 中断上下文**（`clock.c:99` 的 `rt_timer_check()`）执行。详见亮点 1 的"源码真实问题"。

**线程在哪里启动**（没有集中启动点，全部靠自动初始化段扫描）：

```text
main()                              bsp/microblaze/startup.c:114
  → rtthread_startup()              startup.c:52
    → rt_application_init()         application/application.c:21
      → rt_components_board_init()  // INIT_BOARD_EXPORT 段（"1"）
          hw_spips_init / hw_xfifo_init / hw_dqspi_flash_init
      → rt_components_init()        // COMPONENT("4") + APP("6") 段扫描
          app_config_init           → config / bias_mean_auto  ← rt_thread_create + startup
          app_parser_init           → 走 #else，不建线程
          app_init                  → main_thread
          db_sys_save_delay_init    → db
          finsh_system_init         → tshell
    → rt_thread_idle_init()         startup.c:105  → tidle0
    → rt_system_scheduler_start()   startup.c:108  ← 此时线程才真正开始调度
```

`rt_thread_startup()` 只是把线程挂到就绪队列；真正发生上下文切换是在调度器启动之后。这段代码用的是 `bsp/microblaze/startup.c` 里的 `rtthread_startup`，而不是 `rtthread/src/components.c` 里那套（后者被 `RT_USING_USER_MAIN` 条件编译掉了）。

#### 启动方式：两步走 + 段扫描触发

线程启动分两个独立动作，**创建不等于运行**：

1. **创建**（分配 TCB + 栈）：`rt_thread_create()` 从动态堆分配（`thread.c:386`，5 个线程走这条），或 `rt_thread_init()` 用静态数组（`thread.c:232`，只有 `tidle0` 走这条）。此时线程状态为 `RT_THREAD_INIT`。
2. **启动**（进入就绪）：`rt_thread_startup()`（`thread.c:289-321`）把 `current_priority` 设为初始优先级，算好优先级位图 `number_mask`，状态改为 `RT_THREAD_SUSPEND`，再调 `rt_thread_resume()` 挂进就绪队列变成 `RT_THREAD_READY`。最后 `if (rt_thread_self() != RT_NULL) rt_schedule()` —— 如果调度器已经在跑就立刻触发一次调度。
3. **真正执行**：`rt_system_scheduler_start()`（`scheduler.c:246-269`）挑最高优先级线程 → `to_thread->stat = RT_THREAD_RUNNING` → `rt_hw_context_switch_to(&to_thread->sp)` 恢复它的栈指针，**一去不回**。

**触发这些 init 函数的机制**——编译器段 + 链接脚本排序，而不是手写调用：

```c
// rtdef.h:206-207 —— 把函数指针塞进名为 .rti_fn.<level> 的段
#define INIT_EXPORT(fn, level) \
    RT_USED const init_fn_t __rt_init_##fn SECTION(".rti_fn." level) = fn
#define INIT_BOARD_EXPORT(fn)     INIT_EXPORT(fn, "1")
#define INIT_COMPONENT_EXPORT(fn) INIT_EXPORT(fn, "4")
#define INIT_APP_EXPORT(fn)       INIT_EXPORT(fn, "6")
```

```ld
/* lscript.ld:70-75 —— 按段名排序收集，KEEP 防止被链接器优化掉 */
__rt_init_start = .;
KEEP(*(SORT(.rti_fn*)))
__rt_init_end = .;
```

`components.c:62-78` 定义了 4 个空函数作哨兵，分别放在 `"0"` / `"0.end"` / `"1.end"` / `"6.end"`，于是链接后段内顺序为 `0 → 0.end → 1 → 1.end → 4 → 6 → 6.end`。`rt_components_board_init()`（:83-102）遍历 `__rt_init_rti_board_start` 到 `__rt_init_rti_board_end` 执行 BOARD 级；`rt_components_init()`（:107-128）遍历 `board_end` 到 `rti_end` 执行 COMPONENT/APP 级。

三步机制拆解（面试可直接讲）：

1. **编译期注册**：`SECTION(x)` = `__attribute__((section(x)))`（`rtdef.h:110`）。宏里的变量名是拼接出来的——`INIT_COMPONENT_EXPORT(app_config_init)` 生成 `const init_fn_t __rt_init_app_config_init SECTION(".rti_fn.4") = app_config_init;`，即段里一个 4 字节函数指针。`RT_USED` 防止被优化掉。**代码里 `&__rt_init_rti_board_end` 这类符号不是手工 extern，正是哨兵函数经宏拼接出的变量名**（`rti_board_end` → `__rt_init_rti_board_end`）。
2. **链接期排序**：`lscript.ld:70-75` 的 `KEEP(*(SORT(.rti_fn*)))` 按段名字符串排序收集，散落在各 .c 的函数指针在内存里拼成连续数组。
3. **运行期遍历**：`for (fn_ptr = &__rt_init_rti_board_end; fn_ptr < &__rt_init_rti_end; fn_ptr++) (*fn_ptr)();` —— 段当函数指针数组，指针 `++` 逐个调用。

**初始化顺序由链接时的段名字符串决定，与源码书写顺序无关**；同一 level 内的先后由链接器处理输入目标文件的顺序决定，不稳定，所以**同级别 init 函数之间不能假定依赖关系**——这是面试可以展开的点。

#### `rtthread_startup()` 逐行看：哪些行真的碰线程？

贴出的这段启动代码里，**直接创建线程的只有 2 行，其余全是系统初始化**：

| 调用 | 与线程的关系 |
| --- | --- |
| `rt_hw_interrupt_init()` / `rt_hw_board_init()` / `rt_show_version()` | 无 |
| `rt_system_tick_init()` / `rt_system_object_init()` / `rt_system_timer_init()` | 无——**`rt_system_timer_init` 只是初始化定时器链表，不建 timer 线程**（timer 线程由 `rt_system_timer_thread_init()` 建，这里没调用，且 `RT_USING_TIMER_SOFT` 未开） |
| `rt_system_heap_init()` | 无——但**为 `rt_thread_create` 提供堆**，间接必要 |
| `rt_system_scheduler_init()` | 无——只初始化调度器数据结构 |
| `rt_hw_serial_init()` | 无 |
| **`rt_application_init()`** | ✅ **间接建 5 个**：`rt_components_init()` 段扫描 → `app_config_init`(config/bias_mean_auto)、`app_init`(main_thread)、`db_sys_save_delay_init`(db)、`finsh_system_init`(tshell) |
| `finsh_system_init()`（被注释） | ⚠️ 显式调用虽注释，但 `shell.c:889` 的 `INIT_APP_EXPORT` 让它被段扫描调用——**tshell 照样建** |
| **`rt_thread_idle_init()`** | ✅ **直接建 1 个**：`tidle0`（内部 `rt_thread_init` + `rt_thread_startup`） |
| `rt_system_scheduler_start()` | 不建线程，只把最高优先级线程切上去运行 |

合计：5（application 间接）+ 1（idle 直接）= **6 个线程**。这段代码里看不到 `rt_thread_create` 字样，是因为它们都在被调用的 `*_init()` 函数体内，不在 `rtthread_startup()` 这一层。

### 1.4 一条完整的数据/控制流

```text
【控制面】上位机 UDP
  → 以太网 → PL AXI-Stream FIFO → XLlFifo 接收中断
  → xfifo_int_handler → xfifo_recv_handler → recv_cb = cmd_process
  → 逐字节状态机解析 head(0xAA55)/len/msg_id/lrc
  → cmd_handlers[msg_id] → cmd_ctl.c 具体 handler
      ├─ 写 g_sys_param / g_sys_denoise 缓存
      ├─ user_regs.c → AXI-Lite 写 PL 寄存器
      ├─ spips.c → ADS/AD5xxx SPI 写芯片寄存器
      ├─ packet_send_all_slv() → Aurora 扇出到从卡
      └─ register_msg() + 500ms 超时等待从卡应答
  → packet_send() → xfifo_send_handler → 回 UDP ack

【数据面】ADC → PL 流水线(滤波/DWT/触发/成包) → UDP —— 全程在 FPGA，不经过 MicroBlaze
  ads6243/ads5562(LVDS 采集) → sinc3/DWT/降噪 → adc_trig(触发)
  → pkg_data_to_eth.v(多卡等齐 + 5 字协议头 + 双口 RAM 分槽读出)
  → data_eth_* → eth_top.u_switch_udp_send(tdest=0)
  → u_sfifo_mb_send(跨时钟域) → GMII TX → 上位机
  MicroBlaze 只在上电写 card_num/card_mask 配置，不在数据热路径上
```

> **重要更正（用户追问后核实）**：旧版笔记这里写的是
> `→ xlFifo 中断 → dma_packet_cache() → fifo 缓冲 → dma_packet_pack() → 加协议头 + LRC`，
> 这条**软件数据通路在现行工程里是死代码**，三个独立证据：
> 1. `dma_packet_cache` 全工程**零调用点**（只有 `pkg_data.c:526` 定义和 `.h:71` 声明）；
> 2. `SAVE_USE_CACHE=0`（`pkg_data.c:34`），其 `#else` 分支（`:556-567`）虽把数据写入
>    `dma_parser_fifo`，但真正打包的 `dma_packet_pack()` 在 `:561` 被注释掉；
> 3. `app_parser_init` 在 `SAVE_USE_CACHE=0` 下走 `:621-626` 的 `#else`，只 `memset`
>    历史包缓存并注册空实现——**`parser` 线程根本没创建**（`:611` 那段 `#if 1` 未编译）。
>
> 这是早期走 USB 上传（`transmitter_usb_send`）的遗留架构，改成 UDP 后 FPGA 侧
> `pkg_data_to_eth.v` 直接成包送 `data_send`，软件搬运链就废弃了但没删干净。
> **面试讲数据面时务必讲 FPGA 直出那条，不要讲这条死代码。**

### 1.5 关键澄清：cmd 不是线程，多卡等齐不在软件里

这两句是面试里最容易讲错的，先纠正：

**（1）没有 cmd 线程。** `cmd_process()` 不是独立线程，而是在 FIFO 接收中断里同步调用的：
`xfifo_int_handler`(`xfifo.c:160`) → `xfifo_recv_handler`(:81) → `recv_cb = cmd_process`(:99)。
全工程 6 个线程（4 业务 + `tshell` + `tidle0`）里没有 cmd thread。"中断让 cmd 处理"的真相是中断里直接把命令处理完了——
这正是中断里做重活（`rt_mutex_take` / `rt_malloc` / `rt_kprintf` / Flash 写）的技术债来源。

**（2）`register_msg` 收集的是控制命令的 ack，不是 ADC 采样数据。** 它服务于 start/stop 广播后的"从卡确认"：
由 `cmd_start_func`(:171) / `cmd_stop_func`(:219) 调用，`main_thread` 收到 ack 只置 `recv_mask`，
回调里 `packet_send` 给上位机回一个 `0x55`。它既不接收也不搬运 ADC 数据。

**多卡"同时采集"是 FPGA 硬件做的，不在 MicroBlaze 上：**

| 层 | 谁做 | 机制 |
|---|---|---|
| 物理并行 | Aurora GT 链路 | 每从卡 1 路，最多 11 路同时在途 |
| 汇聚仲裁 | `aurora_switch_11s1m` + `data_process_switch_2s1m` | 11 路轮询仲裁，与本地 ADC 合流 |
| 等齐判定 | `pkg_data_to_eth.v` | `r_recv_map \|= 1<<data_tdest`(:146)；`r_recv_map == w_card_flag && data_tlast`(:91) 才进 `PACKAGE_HEAD` |
| 卡数配置 | MicroBlaze | `pkg_card_mask_write(g_sys_run.aurora_state_map)`(`app_config.c:970`)，只下发 `card_num` |
| 软件转发 | `dma_packet_pack()` | 把 FPGA 已组好的包加协议头送上位机，不参与等齐 |

`w_card_flag = (1<<card_num)-1`(:34) 即"期望收到的卡位图"；3 秒内不齐则 `r_timeout_flag`(:132) 发 ERROR 包。
这是纯硬件位图操作，没有软件轮询、没有队列，也不占 MicroBlaze 任何指令周期。

**软件侧这套 ack 汇聚目前还是半成品**（诚实讲，别当成已工作的亮点）：
- `register_msg` 的 `card_mask` 实参是 `(void*)0`（`cmd_ctl.c:171,219`），`0 & (1<<card_id)` 恒为 0 → 真实应答全被 :36 过滤，只能靠 500ms 超时结束；
- 全量搜索 `rt_mq_send(eth_mq)` 业务代码只有 1 处：`cmd_ctl.c:121` 的模拟应答，且只在 `port != PATH_ETH` 分支构造 `card_id=3` 的假消息；
- 结论：UDP 路径下从卡 ack 走 FPGA 硬件通道，这份软件汇聚代码尚未接完（源码留有 `//todo card_mask按实际来`、`//todo mqsend 消息需要改正`）。

**关于"start 命令后重配寄存器、用位与拼接数据"的澄清：**

- **start 写的只是启动开关**：`pkg_start_write(1)`（`user_regs.c:820` → `DP_PKG_CONTROL.PKG_START`）让组包状态机从 `IDLE` 进 `WAIT_FIRST`（`pkg_data_to_eth.v:68-74`）；另配 `set_adc_trig_param()` / `device_run_write()`。
- **卡位图不是 start 时配的**：`pkg_card_mask_write(aurora_state_map)` / `pkg_card_num_write(fb_addr)` 在 `app_config.c:970-971` 的**上电初始化**里写一次，来源是自检识别出的 Aurora 链路状态，之后每次 start 都不重配。
- **位运算不碰数据**：`r_recv_map |= 1<<data_tdest`(:146) 是按位或做等齐判定，`== w_card_flag`(:91) 是比较；`:199` 的 `DeviceStatus <= ~r_recv_map` 只是把位图取反填进包头状态字段，告诉上位机哪些卡缺席。
- **真正的数据拼接靠双口 RAM 分槽**：写入 `w_card_addr_start = data_tdest << 5`(:245，每卡独占 32 字固定槽位)，`w_ram_w_addr = 基址 + addr_cnt`(:246)；读出 `r_ram_r_addr = (r_pack_card_id << 5) + r_send_cnt`(:185/:220)，`pack_card_id` 从 0 递增到 `card_num` 顺序读，拼成连续流送 `data_process_fifo_32b`。
- 准确说法是**"按 card_id 分槽缓存 + 等齐后顺序读出"**，不是"位与拼接"。

面试说法：**"多卡数据的同时采集和等齐是 FPGA 用位图在硬件里做的，MicroBlaze 只做配置；
我写的 `register_msg` 汇聚的是命令 ack，机制上与硬件那套位图等齐同构，但当前代码还没接完。"**

### 1.6 `xfifo_register_recv(cmd_process)`：为什么没有 cmd 线程

**注册点**：`app_config.c:1205`，在 `app_config_init()`（`INIT_COMPONENT_EXPORT`）里把 `cmd_process` 存进全局 `recv_cb`。
**调用链**：`xfifo_int_handler`(`xfifo.c:160`，ISR) → `xfifo_recv_handler`(:81) → `recv_cb(...)`(:99) → `cmd_process` → 逐字节解析(`cmd_decoding.c:100-159`) → `cmd_handlers[msg_id]`(:150) → 具体 handler。**全程在中断上下文，无线程切换**。

**ISR 里实际做的重活**：

| 操作 | 证据 | 风险 |
|---|---|---|
| 栈上 4KB 接收数组 | `xfifo.c:88` `u32 DestinationBuffer[1024*WORD_SIZE]` | 吃中断栈，嵌套时溢出 |
| 16KB 静态解析缓冲 | `cmd_decoding.c:102` `cache_buffer[16*1024]` | 不可重入 |
| 64KB 静态发送缓冲 | `pkg_data.c:327` `send_buffer[64*1024]`，注释"不支持多线程" | 靠 ISR 串行才没暴露并发问题 |
| 19 处配置保存 | `cmd_ctl.c` 多处 `db_sys_*_save()` | ⚠️ 实际只置 dirty 位(`database.c:354-359`)，Flash 写在 `db` 线程——**这点是做对了的** |
| 阻塞式互斥锁 | `register_msg` / `timeout_callback` 的 `rt_mutex_take(FOREVER)` | **最严重**：ISR 里阻塞，锁被线程持有则死锁 |
| 控制台打印 | 各 handler 大量 `rt_kprintf` | 全局静态 buffer + 设备输出，非 ISR-safe |
| 定时器启停 | `register_msg` 里 `rt_timer_start` | 在 ISR 里操作定时器链表 |
| SPI / AXI-Lite / 扇出 | `spips.c`、`user_regs.c`、`packet_send_all_slv` | MMIO 本身可接受，但 11 路扇出耗时 |

**结论：按 RT-Thread 规范需要单独线程，代码里没做。** 判断依据不是"代码乱"，而是工程里**已有正确示范**——从卡应答走 `eth_mq` → `main_thread`（ISR 只入队，重活在线程），Flash 写走 `db` 线程延迟合并。唯独命令解析这条路径没照做。

**为什么还能跑**：命令是低频配置类（非数据流），单核 + ISR 串行执行让静态 buffer 天然无并发；`db_sys_*_save()` 也确实把慢操作推给了线程。代价是中断关调度时间长、实时性差，且 `rt_mutex_take` 存在死锁隐患。

**正确改法（面试可讲）**：

```c
/* ISR：只搬数据 + 入队 */
static void xfifo_recv_handler(...) {
    ...读 FIFO 到局部 buf...
    rt_mq_send(cmd_mq, buf, len);   /* 不解析、不写寄存器 */
}
/* cmd 线程：所有重活回到线程上下文 */
static void cmd_thread_entry(void *p) {
    while (rt_mq_recv(cmd_mq, &msg, ...) == RT_EOK)
        cmd_process(msg.buf, msg.len, msg.port);
}
```

这样 `rt_mutex_take` / `rt_kprintf` / `rt_malloc` / 定时器启停全部回到线程上下文，`register_msg` 的超时回调也能改成线程里处理。

#### 补充：`cmd_start_func` 为什么看起来很奇怪——三层重构残骸

这段是全工程最"考古"的函数（`cmd_ctl.c:106-176`），奇怪感来自三次未清理的重构：

**① `port` 分支是"主从角色模拟"，不是正常业务分支**

- `port != PATH_ETH`（命令从 Aurora 回来，即在**从卡**上执行）→ 只往 `eth_mq` 塞一个伪造 `card_id=3` 的假应答，**不启动采集**。
- `port == PATH_ETH`（上位机命令，在**主卡**上执行）→ 才真正启动本机 + 广播从卡。

也就是说主卡/从卡跑**同一份固件**，靠 `port` 区分角色。这不是走读代码能一眼看出的设计——注释写的"上位机发来的信令"在 `else` 分支，与直觉相反。**但这是半成品**：从卡分支只发假消息，`card_id=3` 硬编码，`//todo mqsend 消息需要改正`。

**② 两层 `#if 0` 把老状态机整个注释掉了**

`do{...}while(0)` 里 `:128-138`（参数同步检查）和 `:141-160`（`app_master_request_event` + `transmit_data_mask`）全是 `#if 0`。`do while(0)` 的唯一作用本来是给 `break` 跳出用，现在里面没有可 break 的逻辑（同步检查被注释），**空壳**。唯一保留的是 `#else` 分支的 `set_adc_trig_param()` + `g_sys_run.adc_dma_run=1` + `device_run_write()`——即"简化为直接写寄存器启动"，旧的异步事件状态机（`app_master_request_event`）废弃了。

**③ `register_msg(..., (void*)0)` 传了空 mask**

`:171` 第 4 参数 `card_mask` 类型是 `rt_uint64_t`，却传 `(void*)0` → 值 0 → `main_thread_entry:36` 的 `current_reg.card_mask & (1<<card_id)` 恒假，真从卡应答全部被丢弃，只能靠 500ms 超时。注释 `//todo card_mask按实际来`。这是 1.5 节"软件汇聚没接完"的根因之一。

**④ 协商顺序本身是对的**：先 `register_msg` 开事务窗口（`:171`），再 `packet_send_all_slv` 广播（`:172`）——如果反了，从卡应答可能在 `is_active=TRUE` 之前到达而被丢弃。这点作者做对了。

**⑤ 回调 `cmd_start_func_cb` 成功/超时发一模一样的包**

`:87-104`：`if(status)` 和 `else` 两个分支都 `packet_send(..., 0x55, PATH_ETH)`，只有注释 `//todo 超时情况的包`。所以上位机**无法区分"从卡全 ack"还是"500ms 超时"**——虽然超时回调在 tick ISR 里拿 mutex 的 bug 更严重（1.5 节）。

**⑥ 类型签名混乱**：`cmd_handler_t` 要求 4 参数（含 `path_id port`），但 `cmd_stop_func`（`:196`）、`cmd_heartbeat_func`（`:40`）只有 3 参数。C 允许函数指针类型不匹配，多余实参被忽略——所以 stop 和 heartbeat 拿不到 port，也就无法像 start 那样区分主从。这解释了为什么只有 start 有 `port != PATH_ETH` 分支：其他命令根本收不到 port 参数。

**面试讲法**："start 命令这套代码有三层重构残骸——主从角色靠 port 隐式区分、状态机改成了直接寄存器写、从卡汇聚还是 todo。我理解的设计意图是主卡收到 UDP start 后开事务窗口、广播从卡、收齐或超时回 ack；但现在从卡分支只发模拟消息、mask 传 0、回调不区分成功失败，属于功能骨架完成但细节未收尾。"

#### 补充：`eth_mq` 是什么——软件队列，不是硬件 FIFO

`cmd_start_func` 里 `rt_mq_send(get_eth_mq(), &ttbuffer, ...)` 的 `eth_mq` **不是 MicroBlaze 的硬件 AXI FIFO**，而是 RT-Thread 内核在内存里创建的**软件消息队列**，本质就是线程/中断间通信的 IPC 对象：

| 属性 | 值 | 源码 |
|---|---|---|
| 类型 | `rt_mq_t`（RT-Thread IPC 对象） | `slave_card_mgr.h:29` |
| 创建 | `rt_mq_create("eth_mq", sizeof(struct eth_msg), 10, RT_IPC_FLAG_FIFO)` | `slave_card_mgr.c:111`，`app_init()` 里 |
| 存储 | `msg_pool = RT_KERNEL_MALLOC(...)`，内核堆里的链表 | `ipc.c:1900` |
| 容量 | 10 条 `struct eth_msg`（69B，对齐后 72B） | `slave_card_mgr.h:9-14` |
| 生产者 | 目前**只有** `cmd_ctl.c:121`（模拟应答） | 全量搜索确认 |
| 消费者 | `main_thread_entry` 的 `rt_mq_recv(..., RT_WAITING_FOREVER)` | `slave_card_mgr.c:29` |
| 接口来源 | RT-Thread 标准 API：`rt_mq_send` → `rt_mq_send_wait` | `ipc.c:2138 / 1975` |

**通信方向是"FIFO 接收中断 → main_thread"**（中断下半部的正确模式）：这段 `cmd_start_func` 在 xfifo 接收 ISR 调用链里，所以 `rt_mq_send` 是**在中断上下文里调用的**。

**这里用 `rt_mq_send` 是 ISR-safe 的**——与 `register_msg` 里的 `rt_mutex_take(FOREVER)` 形成对比：

```c
// ipc.c:2008-2014, 2138-2141
rt_mq_send(mq, buf, size) == rt_mq_send_wait(mq, buf, size, 0);
if (msg == RT_NULL && timeout == 0) { rt_hw_interrupt_enable(temp); return -RT_EFULL; }
```

`timeout=0` 时队列满直接返回 `-RT_EFULL`，不挂起线程、不进 `RT_DEBUG_IN_THREAD_CONTEXT` 分支；内部还有 `rt_hw_interrupt_disable/enable` 保护链表。所以**这个 mq 发送是全工程 ISR 里少有的规范写法**——作者知道中断里不能阻塞，才选了非阻塞的 `rt_mq_send` 而不是互斥锁。

**但这段本身仍是模拟代码**：`port != PATH_ETH` 分支伪造 `card_id=3`、`data[4]={1,1,1,1}` 塞进队列，注释 `//todo mqsend 消息需要改正` 说明没接完；真实 UDP 命令（`port == PATH_ETH`）根本不进这个分支，而真实从卡应答也**没有任何代码往 `eth_mq` 里 send**——所以 `main_thread` 在 UDP 路径下只会等到超时，这与 1.5 节结论一致。

#### 补充：配置保存（db）到底在哪做——两层分离

**结论：置脏标记在 ISR，Flash 写入在 `db` 线程。** 这是全工程唯一一处严格做了中断下半部的地方。

| 步骤 | 代码 | 上下文 | 操作 |
|---|---|---|---|
| ① 业务 handler 调 `db_sys_param_save()` | `cmd_ctl.c` 19 处 + `app_config.c` 5 处 | ⚠️ FIFO 接收 ISR（命令路径） | — |
| ② save 函数置位 | `database.c:354-359` | ISR | `db_sys_save_delay_state \|= (1<<2)`，仅一条位或 |
| ③ 真正写 Flash | `database.c:416-432` `db_sys_save_delay()` | ✅ `db` 线程(prio19, 栈2048) | `flash_record_put()`（擦除+拷贝+LRC，ms 级） |
| ④ 线程节拍 | `database.c:436-443` | `db` 线程 | 100ms 轮询，且距上次保存 < 3000 tick(3s) 直接 return |

三个 save 函数（`cfg`/`param`/`denoise`，`:315/:354/:393`）都是同一模式：`state |= bit` 然后 `return`，被注释掉的才是同步 `flash_record_put`。`DB_SYS_SAVE_DELAY=3000`（`database.c:6`），100ms 轮询 + 3s 节流 → 把工程里所有配置修改合并成最多每 3 秒一次 Flash 写，显著降低擦写次数。

**但有一个丢更新竞态**（无锁保护）：`db_sys_save_delay_state` 是普通 `static uint32_t`（`:125`），ISR 写 `|=`、线程写 `&=~`，没有 `rt_enter_critical()` 或原子指令保护。若线程在 `:424` 正在 `flash_record_put()`（耗时数 ms）期间，ISR 又置了同一 bit，则线程随后 `:425` 的 `&=~` 会把这个新置的位一起清掉——**这次配置变更不会被写入 Flash**。虽然 `|=` 单条指令在 MicroBlaze 上不会被打断（单核），但"检查→耗时写→清位"这个序列不是原子的。修法：进临界区清位快照后再写：

```c
uint32_t pending;
rt_enter_critical();
pending = db_sys_save_delay_state;
db_sys_save_delay_state = 0;   /* 先摘下，写失败再或回去 */
rt_exit_critical();
/* 用 pending 逐个 flash_record_put */
```

这样中断在写 Flash 期间新置的位留在变量里，下一轮 100ms 会被处理，不会丢。**面试可这样收口**："配置保存我做了延迟合并写，把 ISR 里的慢操作推到 db 线程；不过状态位在中断和线程间没有临界区保护，存在丢更新，正确做法是先原子摘取待写集合再写。"

**CPU 侧只有一个发送实例**：`SendFifoIns` ← `XPAR_AXI_FIFO_1_DEVICE_ID`（`xfifo.c:15,22,30`）；接收是 `XPAR_AXI_FIFO_0_DEVICE_ID`。所有 ack / 配置 / 扇出都写同一个 FIFO。

**发往哪里由 `port` 决定**，不是靠多个 FIFO：

1. `port = port & 0xf` → `XLlFifo_WriteTdr(&SendFifoIns, port)`（`xfifo.c:139,142`）把值写进 AXI FIFO 的 **TDR（Transmit Destination Register）**，它变成 AXI-Stream 包的 `tdest` 随数据一起送出。
2. `eth_send_pkg_len_write(total_len)`（`user_regs.c:786` → `ETH_SEND_PKG_LEN` 寄存器）单独告诉 UDP 侧这包多长。
3. 逐 word 写入：`XLlFifo_iTxVacancy` 检查 + `XLlFifo_TxPutWord`，最后 `XLlFifo_iTxSetLen(total_len)` 启动发送。
4. FPGA 侧 `eth_top.v:291` 的 `eth_switch_1s12m` 是 **1 进 12 出 decoder**：`s_axis_tdest = mb_send_tdest`，`m_axis_tdest = {aurora_send_tdest, w_mb_arb_tdest}`，按 tdest 选一路输出。

**port 编码**（`cmd/eth_port.h:5-16`）：

| tdest | 枚举 | 去向 |
|---|---|---|
| 0 | `PATH_ETH` | 仲裁器 → UDP FIFO → 上位机 |
| 1~11 | `PATH_SLV_1` ~ `PATH_SLV_11` | 对应 Aurora GT 链路 → 从卡 MB |

`packet_send_all_slv()`（`pkg_data.c:311`）就是循环 1~11 调用 `packet_send(..., ch)`，靠同一 FIFO + 不同 tdest 实现"广播"，不需要 11 个发送通道。

**"广播"的真实时序（以 1 主 4 从为例）**：`aurora_state_map = channel_up & lane_up & 0xFFF`（`app_config.c:939`），bit0 是本卡、bit1~4 是 4 张从卡，典型值 `0x1F`；`board_master = (map != 1)`（`:940`）。循环从 `PATH_SLV_1`(=1) 到 `PATH_MAX`(=12)，天然跳过本卡的 bit0，只发给 4 张从卡。每次 `packet_send` 都在**同一个** `SendFifoIns` 上写 TDR=ch → 写 `total_len/4` 个 word → 写 TLR，所以 CPU 侧是**逐卡串行写同一个 FIFO**（每帧 21B 补齐为 24B/6 words，4 次循环相差几微秒）；进入 FPGA 后 `eth_switch_1s12m` 按 tdest 把 4 帧分别送到 4 条 Aurora GT，**链路层并行**，从卡基本同时收到。一句话：**软件依次写，硬件并行发**。

重打包细节：`packet_pack`（`pkg_data.c:289-307`）把 `device_status` 固定写成 `API_DEVICE_WAIT=0`（恰好和上位机送来的 0 一致）、`seq_idx`/`msg_id`/`len` 原样回显，`sender_id` 参数在 `:299` 被注释掉并未写入帧；所以 4 张从卡收到的是**内容相同的 4 份命令帧**，只是 tdest 不同。

配合 `register_msg(...,(void*)0)` 的坑：广播是真广播，但 `channel_mgr.sent_bitmap` 虽被设为 `aurora_state_map`，`main_thread` 并没有使用它；`card_mask=0` 使真实 ack 全被过滤，只能等 500ms 超时。

**FIFO 的"发送时刻"**：`XLlFifo_TxPutWord`（`xfifo.c:147`）只是把 6 个 word 推进 TDFD，**此时还没发**；`XLlFifo_WriteTdr`（`:142`）设置该包的 `tdest`；**真正的触发是 `XLlFifo_iTxSetLen`（`:153`）写 TLR**——Xilinx AXI FIFO 在 TLR 被写入时，把 TDFD 里的 `total_len` 字节作为一包推上 M_AXIS，最后一拍打 `tlast`，TDR 的值作为该包 `tdest`。所以每次 `packet_send` 调用即完成一包发送，4 次循环 = 4 次 TLR 写入 = 4 包背靠背上线；函数随后读 ISR（`:154`）但**不等待发送完成**，完成事件由 `XLLF_INT_TC_MASK` 中断（`:177-179`）报告，代码只清标志不做回调。另外 `eth_send_pkg_len_write(total_len)`（`:140`）写的是另一个 AXI-Lite 寄存器（`user_regs.v:138` `slv_reg[59]` → `mb_send_len`），**不是** FIFO 的发送触发。隐患：`XLlFifo_iTxVacancy` 为 0 时（`:145`）直接跳过该 word、不等待，理论上会静默丢字；24B 小包远小于 FIFO 深度，实际不会触发。**另一个 RTL 疑点**：`eth_top.v:384` 用 `w_udp_send_tdest ? mb_send_len : data_send_len` 选 UDP 包长，但 MB→UDP 路径 tdest=0（`PATH_ETH`），数据帧的 tdest 也在 `pkg_data_to_eth.v:288` 固定写 `4'b0`，所以条件恒假、实际取的是 `data_send_len`——CPU 写的 `mb_send_len` 对 UDP 包长似乎没生效，待板级确认。

#### 打包详解：`packet_pack` → FIFO 对齐 → 上线

**① 结构体层**（`pkg_data.h:52-64`）：`api_pkg_head_t` 用 `#pragma pack(1)` 强制 20 字节紧密排列，5 个 `uint32_t` 依次是 `head / seq_idx / msg_id / device_status / len`。MicroBlaze 小端，所以 `head = 0x0000AA55` 在字节流里是 `55 AA 00 00`。

**② 封包层**（`packet_pack`, `pkg_data.c:289-307`）：`api_pkg = (api_pkg_head_t*)send_buff` 直接把静态缓冲当结构体指针写字段——

| 偏移 | 字段 | 来源 | 你那条 start 帧的值 |
|---|---|---|---|
| 0 | `head` | 常量 `API_PARSE_HEAD` | `55 AA 00 00` |
| 4 | `seq_idx` | 上位机帧原样回显 | `00 00 00 00` |
| 8 | `msg_id` | 上位机帧原样回显 | `63 00 00 00`（0x63） |
| 12 | `device_status` | **固定写 `API_DEVICE_WAIT=0`**，不拷贝上位机值 | `00 00 00 00` |
| 16 | `len` | 函数入参 `length` | `00 00 00 00` |
| 20 | payload | `rt_memcpy(send_buff+20, buffer, length)` | 无 |
| 20+len | LRC | **写死 0**，真正的 `lrc_check` 被注释在 `//` 后 | `00` |

返回 `sizeof(head)+len+1` = **21 字节**。三个坑：`sender_id` 形参传了 `g_sys_run.fb_addr` 却在 `:299` 被注释，没写进帧；`packet_pack_head`/`packet_pack_lrc`（`:273-287`）两个辅助函数存在但 `packet_pack` 没调用，其中 `packet_pack_lrc` 反而是真算 LRC 的；解包侧 `packet_parse:224-231` 和 `cmd_decoding.c:130/190` 的 LRC 校验也全部注释——**校验链整条是断开的**。

**③ FIFO 对齐层**（`xfifo.c:129-135`）：`pad_len = (4 - len%4)%4`，21B → 补 3 字节 → `total_len=24`；栈上 VLA `aligned_buffer[24/4+1]` 先 `memset(0)` 再 `memcpy(21B)`，于是最后 3 个 padding 字节天然为 0。随后发 6 个 word（`:144-150`），每个 word 对应 4 字节：

```text
word0 = 0x0000AA55   head（字节 55 AA 00 00）
word1 = 0x00000000   seq_idx
word2 = 0x00000063   msg_id
word3 = 0x00000000   device_status
word4 = 0x00000000   len
word5 = 0x00000000   LRC=0 + 3B padding
```

**④ 对比：FPGA 数据帧不是这套打包**。数据帧由 `pkg_data_to_eth.v:186-205` 的状态机直接输出 5 个 word：`32'h55aa0000` / SeqID=`0` / MSGID=`32'hAD000000`（小端字节流 `00 00 00 AD`，按 `uint32_t` 读回是 `0xAD`）/ DeviceStatus=`~r_recv_map` / len=`0`，之后 15 个 word 是双口 RAM 分槽读出的数据。它不经过 `packet_pack`、没有 LRC 字节，但和软件帧在 `u_switch_udp_send` 合流后共用同一条 UDP 出口。

**注意**：`aligned_buffer[total_len/4+1]`（`xfifo.c:133`）是**栈上 VLA**，而源 `send_buffer` 是 64KB 静态数组（`pkg_data.c:327`）——在 ISR 里做最多 64KB 的栈分配 + `memset` + `memcpy`，比接收侧的 4KB 更危险，进一步说明 1.6 节的线程化改造是必要的。

### 1.8 系统框图 ↔ 代码完整对照（解开"从卡 ack 回程"悬案）

用户提供的手写框图把三张网表串了起来，逐块对应：

| 框图模块 | RTL 实体 | 代码/寄存器 | 作用 |
|---|---|---|---|
| RJ45 ↔ UDP | `eth_top`（RGMII） | — | 125MHz 以太网域 |
| receive_FIFO (32bit) | `u_udp_switch` → `receive_FIFO_mb` | `RecvFifoIns` = AXI FIFO 0 | 上位机命令 + 从卡 code 回码**共用**此口进 MB |
| MB | MicroBlaze | `cmd_process` 等 | 100MHz，系统域 |
| send_FIFO_mb | `XLlFifo` AXI FIFO 1 | `SendFifoIns` / `xfifo_send_handler` | 1.7 节讲的那个唯一发送口 |
| SWITCH（dest 决定通路，last 决定包界） | `eth_top.v:291` `eth_switch_1s12m` | `XLlFifo_WriteTdr(port)` | tdest=0→UDP，1~11→Aurora |
| AURARO ×11 | `aurora_top` / GTX | 70MHz 域 | 板间链路 |
| type check | `aurora_recv_mux.v:33-49` | 首拍 `tdata` 当 type，`tdest={3'h0,type}`，type=0 走 code，type=1 走 data | **接收侧分流关键** |
| auraro_code → big fifo → 回 MB | `aurora_switch_11s1m` → `u_fifo_code` | `Top.v:527-531` 把 code 接回 `eth_top.aurora_recv_*` → `eth_switch_2s1m` → `receive_FIFO_mb` | **从卡 ack 的真实回程路径** |
| auraro_data → data fifo → DATA_PROCESS | `aurora_switch_11s1m` → `data_process_top` | `r_recv_map \|= 1<<data_tdest` | 1.5 节讲的硬件等齐 |
| DATA_PROCESS | `pkg_data_to_eth.v` | `r_recv_map == w_card_flag` / 3s 超时 | 图注："内部有 timestamp 与 ID Gen，从收到第一张卡起 3s 定时，不齐发 ERROR 包" |

**解开悬案**：从卡 ack 并不是走什么专门的"ack 通道"，而是**伪装成普通命令包**——从卡发回 type=0 的 code 帧 → `aurora_recv_mux` 的 type check 分到 code 路径 → 11 合 1 仲裁 → `u_fifo_code` → `Top.v:527` 接回 `eth_top` 的 `aurora_recv_*` 端口 → `eth_switch_2s1m` 与 UDP 接收合流 → 进 `receive_FIFO_mb` → 中断 → **`recv_cb = cmd_process`**。这解释了为什么 `xfifo_register_recv(cmd_process)` 是全工程唯一的接收回调——上位机命令和从卡回码在软件看来是同一个入口。

**但也正因如此**：`cmd_process` 收到从卡 ack 后只会去查 `cmd_handlers[msg_id]` 再执行一次命令处理，**不会**把它投递到 `eth_mq`。这从硬件层面印证了 1.5 节的结论——软件侧 `register_msg` 的应答汇聚确实没接完，图里的回码路径是给"命令解析器"用的，不是给 `main_thread` 的。

### 1.9 心跳（heartbeat）：纯软件命令，FPGA 无任何心跳逻辑

全仓搜索 `heart/heartbeat/alive/ping/beat`：FPGA RTL **零命中**，只有软件三处：

| 位置 | 内容 |
|---|---|
| `cmd/cmd_ctl.h:26` | `cfg_cmd_heartbeat = 0x01` |
| `cmd/cmd_decoding.c:24` | `[cfg_cmd_heartbeat] = cmd_heartbeat_func` |
| `cmd/cmd_ctl.c:40-46` | 处理函数：回 1 字节 `0xFF`，`packet_send(..., PATH_ETH)` |

**关键点：心跳应答硬编码 `PATH_ETH`**。`cmd_heartbeat_func` 签名只有 3 个参数（无 `path_id port`），与 `cmd_handler_t` 的 4 参数原型不匹配（C 允许，多余实参被忽略）。所以**不管命令从哪个口进来**（UDP 或从卡 code 回码），心跳一律从 `PATH_ETH=0` 回——这就是"心跳只回上位机、只在主卡这一个出口"的根因，不是 FPGA 做了什么过滤。

**完整路径**（主卡唯一）：
```
上位机 UDP 心跳包(msg_id=0x01)
 → eth_top UDP recv → receive_FIFO_mb → FIFO 中断
 → cmd_process → cmd_handlers[0x01] = cmd_heartbeat_func
 → packet_send(..., PATH_ETH) → packet_pack 打包
 → xfifo_send_handler(port=0) → SendFifoIns TDR=0
 → eth_switch_1s12m tdest=0 → w_mb_arb（唯一 MB→UDP 出口）
 → u_switch_udp_send 与 DATA_PROCESS 数据合流
 → eth_sfifo_mb_send 跨 100MHz→125MHz → GMII TX → 上位机
```

**帧格式：`api_pkg_head_t` 20 字节 + payload + 1 字节 LRC**（`pkg_data.h:52-64`，`#pragma pack(1)`）：

| 偏移 | 字段 | 心跳取值 | 字节流（小端） |
|---|---|---|---|
| 0 | `head` | `API_PARSE_HEAD = 0x0000AA55` | `55 AA 00 00` |
| 4 | `seq_idx` | 原样回显请求 | — |
| 8 | `msg_id` | `0x01` | `01 00 00 00` |
| 12 | `device_status` | `API_DEVICE_WAIT = 0` | `00 00 00 00` |
| 16 | `len` | 1 | `01 00 00 00` |
| 20 | payload | `0xFF` | `FF` |
| 21 | LRC | 注释掉，`packet_pack:305` 写死 0 | `00` |

总长 22 字节，`xfifo_send_handler` 4 字节对齐补 2 → 实际写 FIFO 24 字节（6 words）。

**两种帧共用 UDP，但形态完全不同**（面试易混点）：

| | 心跳/控制帧 | ADC 数据帧 |
|---|---|---|
| 产生者 | MicroBlaze `packet_pack` | FPGA `pkg_data_to_eth.v:186-205` |
| head | `0x0000AA55`（字节 `55 AA 00 00`） | `32'h55aa0000` |
| msg_id | `0x01`(心跳)/`0x61+`(控制) | `32'hAD000000` |
| DeviceStatus | 恒 0 | `~r_recv_map`（缺席卡位图） |
| len | 实际 payload 长 | 写死 0（`:203`） |
| payload | 1 字节 `0xFF` | 双口 RAM 分槽读出的采样数据 |
| 入 UDP 路径 | `w_mb_arb`（tdest=0 经 switch） | `data_send` 口直接进 `u_switch_udp_send` |

**注意**：`0x0000AA55`（小端写出）与 FPGA 的 `32'h55aa0000`（大端字序）在字节流上同为 `55 AA 00 00`——软硬件对帧头字节序的约定一致，这是个容易看错的细节。

---

### 1.10 参考实现：把"开事务窗口 → 广播 → 汇聚/超时回 ack"写对

前面 1.5/1.6 节指出原代码是"骨架完成、细节未收尾"。这一节给出一份按设计意图补齐、且符合 RT-Thread 规范的可落地写法。总原则只有一条：**中断里只做入队，所有可能阻塞的操作回到线程**。

#### 1.10.1 七个关键决策（原代码 → 正确写法）

| 环节 | 原代码 | 正确写法 | 原因 |
|---|---|---|---|
| 命令解析上下文 | ISR 里直接 `cmd_process` | ISR 只 `rt_mq_send`，新建 `cmd_th` 线程解析 | `cmd_process` 里有 mutex/malloc/printf/Flash |
| 从卡应答识别 | 复用 `cfg_cmd_start`，回码会被当新 start 再执行一遍 | 新增 `cfg_cmd_slave_ack` 专用命令码，payload 带原始 `msg_id` | 避免回码触发现命令 |
| `card_id` 来源 | 硬编码 3 / 未使用 | payload 显式带 `fb_addr`，`port` 做交叉校验 | 不依赖硬件 tdest 映射 |
| 事务 mask | 传 `(void*)0` | 由 `aurora_state_map` 换算成按 `card_id` 排列的位图 | `0 & (1<<id)` 恒假 |
| 超时机制 | tick ISR 回调里 `rt_mutex_take(FOREVER)` | 取消定时器，`main_thread` 的 `rt_mq_recv` 带 deadline 超时 | 超时处理回到线程上下文 |
| 数据落位 | `data_ptr + card_id*60` | `data_ptr + sizeof(api_pkg_head_t) + card_id*60` | 原写法 card0 覆盖包头 |
| 成功/超时应答 | 两个分支都发 `0x55` | 成功 `0x55`，超时回 `ERR_SYSTEM_BUSY` | 上位机需区分结果 |

#### 1.10.2 数据结构改造（`slave_card_mgr.h`）

```c
#define MAX_CARDS       11
#define DATA_SIZE       60
#define ACK_TIMEOUT_MS  500

/* 从卡 ack 的 payload：我是谁、确认哪条命令、结果如何 */
typedef struct {
    rt_uint32_t orig_msg_id;   /* 被确认的原命令，如 cfg_cmd_start */
    rt_uint32_t seq_idx;       /* 回显原命令 seq，过滤上一轮迟到应答 */
    rt_uint8_t  card_id;       /* 从卡自己的 fb_addr */
    rt_uint8_t  status;        /* 0=OK，非0=错误码 */
    rt_uint8_t  rsv[2];
} slave_ack_payload_t;

struct eth_msg {
    rt_uint32_t msg_id;        /* 填 orig_msg_id，与事务匹配 */
    rt_uint32_t seq_idx;
    rt_uint32_t card_id;
    rt_uint8_t  data_len;
    rt_uint8_t  data[DATA_SIZE];
};

struct registration {
    rt_uint32_t msg_id;
    rt_uint32_t seq_idx;       /* 新增：本事务的 seq */
    void      (*callback)(rt_bool_t ok, void *data);
    rt_uint32_t card_mask;     /* 统一为 uint32（原 uint16 字段 vs uint64 形参是笔误） */
    rt_uint32_t recv_mask;
    rt_uint8_t *data_ptr;      /* head + MAX_CARDS*DATA_SIZE */
    rt_tick_t   deadline;      /* 新增：绝对超时时刻，替代定时器 */
    rt_bool_t   is_active;
};
```

两个新增字段解决两个真实 bug：`seq_idx` 过滤上一轮迟到应答（原代码只比 `msg_id`，连续两次 start 时旧 ack 会算进新事务）；`deadline` 让超时在 `main_thread` 里自然发生，彻底绕开 ISR 拿锁。

#### 1.10.3 从卡侧：执行本机动作后原路回 ack

```c
/* 从卡收到 start（port != PATH_ETH）：启动本机，回 ack；不开事务、不广播 */
static void slave_reply_ack(const api_pkg_head_t *req, path_id port)
{
    slave_ack_payload_t p = {
        .orig_msg_id = req->msg_id,
        .seq_idx     = req->seq_idx,
        .card_id     = (rt_uint8_t)g_sys_run.fb_addr,
        .status      = 0,
    };
    api_pkg_head_t ack = {
        .head          = API_PARSE_HEAD,
        .seq_idx       = req->seq_idx,
        .msg_id        = cfg_cmd_slave_ack,   /* 专用 ack 命令码 */
        .device_status = API_DEVICE_WORK,
        .len           = sizeof(p),
    };

    packet_send(&ack, (const uint8_t *)&p, sizeof(p), port);  /* port 原路返回 */
}
```

#### 1.10.4 主卡侧：ack 帧转成 `eth_msg` 投递队列

```c
int cmd_slave_ack_handler(api_pkg_head_t *pkg, const uint8_t *buf,
                          uint16_t length, path_id port)
{
    struct eth_msg m;
    const slave_ack_payload_t *p = (const slave_ack_payload_t *)buf;

    if (length < sizeof(slave_ack_payload_t)) return ERR_DATA_LENGTH;
    if (p->card_id >= MAX_CARDS)             return ERR_DATA_RANGE;
    /* 交叉校验：Aurora 通道号应与卡号一致，不一致说明线路接错或伪造包 */
    if (port != PATH_ETH && (rt_uint32_t)(port - PATH_SLV_1) != p->card_id)
        return ERR_CARD_MASK;

    rt_memset(&m, 0, sizeof(m));
    m.msg_id   = p->orig_msg_id;
    m.seq_idx  = p->seq_idx;
    m.card_id  = p->card_id;
    m.data_len = 1;
    m.data[0]  = p->status;
    return rt_mq_send(get_eth_mq(), &m, sizeof(m)) == RT_EOK ? 0 : ERR_SYSTEM_BUSY;
}
```

这个 handler 注册进分发表：`[cfg_cmd_slave_ack] = cmd_slave_ack_handler`。它是软件侧唯一往 `eth_mq` 投真实消息的地方——原代码只有 `cmd_ctl.c:121` 一处模拟投递。

#### 1.10.5 `register_msg`：修正类型、mask 与超时

```c
/* aurora_state_map 的 bit1..bit11 对应 PATH_SLV_1..11，
   转成按 card_id(0..10) 排列的位图（前提：fb_addr 与通道号一致） */
static inline rt_uint32_t path_map_to_card_mask(rt_uint32_t aurora_map)
{
    return (aurora_map >> PATH_SLV_1) & ((1U << MAX_CARDS) - 1);
}

rt_err_t register_msg(rt_uint32_t msg_id, rt_uint32_t seq_idx,
                      void (*cb)(rt_bool_t, void *),
                      const api_pkg_head_t *req, rt_uint32_t card_mask)
{
    rt_err_t err;
    rt_uint32_t len = sizeof(api_pkg_head_t) + MAX_CARDS * DATA_SIZE;

    err = rt_mutex_take(reg_mutex, RT_WAITING_FOREVER);
    if (err != RT_EOK) return err;

    if (current_reg.is_active) {          /* 上一事务未收齐：先按超时收尾 */
        void (*old_cb)(rt_bool_t, void *) = current_reg.callback;
        void *old_buf = current_reg.data_ptr;
        current_reg.is_active = RT_FALSE;
        rt_mutex_release(reg_mutex);
        if (old_cb) old_cb(RT_FALSE, old_buf);   /* 线程上下文，安全 */
        rt_free(old_buf);
        err = rt_mutex_take(reg_mutex, RT_WAITING_FOREVER);
        if (err != RT_EOK) return err;
    }

    current_reg.data_ptr = rt_malloc(len);
    if (!current_reg.data_ptr) { rt_mutex_release(reg_mutex); return -RT_ENOMEM; }
    rt_memset(current_reg.data_ptr, 0, len);
    rt_memcpy(current_reg.data_ptr, req, sizeof(api_pkg_head_t)); /* 头留在缓冲区开头 */

    current_reg.msg_id    = msg_id;
    current_reg.seq_idx   = seq_idx;
    current_reg.callback  = cb;
    current_reg.card_mask = card_mask & ((1U << MAX_CARDS) - 1);
    current_reg.recv_mask = 0;
    current_reg.deadline  = rt_tick_get() + RT_TICK_PER_SECOND * ACK_TIMEOUT_MS / 1000;
    current_reg.is_active = RT_TRUE;

    rt_mutex_release(reg_mutex);
    return RT_EOK;
}
```

#### 1.10.6 `main_thread`：收齐与超时都在线程里完成

```c
/* 调用方已持 reg_mutex；把"完成"动作拆成摘取，回调放到锁外执行 */
static void finish_locked(void (**cb)(rt_bool_t, void *), void **buf)
{
    *cb  = current_reg.callback;
    *buf = current_reg.data_ptr;
    current_reg.is_active = RT_FALSE;   /* 先置 inactive：收齐/超时谁先到谁负责 */
    current_reg.callback  = RT_NULL;
    current_reg.data_ptr  = RT_NULL;
}

static void main_thread_entry(void *parameter)
{
    struct eth_msg msg;
    void (*cb)(rt_bool_t, void *);
    void *buf;

    while (1) {
        rt_int32_t wait = RT_WAITING_FOREVER;

        if (current_reg.is_active) {
            wait = (rt_int32_t)(current_reg.deadline - rt_tick_get());
            if (wait < 0) wait = 0;          /* tick 回绕用有符号差值 */
        }

        if (rt_mq_recv(eth_mq, &msg, sizeof(msg), wait) == RT_EOK) {
            cb = RT_NULL;
            rt_mutex_take(reg_mutex, RT_WAITING_FOREVER);
            if (current_reg.is_active &&
                current_reg.msg_id  == msg.msg_id  &&
                current_reg.seq_idx == msg.seq_idx &&
                msg.card_id < MAX_CARDS &&
                (current_reg.card_mask & (1U << msg.card_id)) &&
                !(current_reg.recv_mask & (1U << msg.card_id))) {

                rt_uint8_t *slot = current_reg.data_ptr
                                 + sizeof(api_pkg_head_t)      /* 关键：跳过 head */
                                 + msg.card_id * DATA_SIZE;
                rt_memcpy(slot, msg.data, msg.data_len);
                current_reg.recv_mask |= (1U << msg.card_id);

                if (current_reg.recv_mask == current_reg.card_mask)
                    finish_locked(&cb, &buf);
            }
            rt_mutex_release(reg_mutex);
            if (cb) { cb(RT_TRUE, buf); rt_free(buf); }
        } else {
            /* rt_mq_recv 超时：完全在线程上下文，无 ISR 拿锁问题 */
            cb = RT_NULL;
            rt_mutex_take(reg_mutex, RT_WAITING_FOREVER);
            if (current_reg.is_active) finish_locked(&cb, &buf);
            rt_mutex_release(reg_mutex);
            if (cb) { cb(RT_FALSE, buf); rt_free(buf); }
        }
    }
}
```

注意回调在**锁外**执行——原代码在持锁状态下调 `callback`，而回调里 `packet_send` 又可能间接访问共享状态，容易死锁。这里"摘取 + 锁外回调 + 锁外 free"是标准写法。

#### 1.10.7 `cmd_start_func`：先开窗口，再广播

```c
int cmd_start_func(api_pkg_head_t *pkg, const uint8_t *buf,
                   uint32_t length, path_id port)
{
    if (port != PATH_ETH) {
        /* 从卡：本机启动 + 回 ack；不开事务、不广播 */
        set_adc_trig_param();
        g_sys_run.adc_dma_run = 1;
        device_run_write(1);
        pkg_start_write(1);
        slave_reply_ack(pkg, port);
        return 0;
    }

    /* 主卡：先开事务窗口，再广播——顺序反了会丢掉早到的应答 */
    rt_uint32_t mask = path_map_to_card_mask(g_sys_run.aurora_state_map);
    if (mask == 0) {                       /* 无在线从卡：不必等超时 */
        rt_uint8_t ok = 0x55;
        packet_send(pkg, &ok, 1, PATH_ETH);
        return 0;
    }
    register_msg(cfg_cmd_start, pkg->seq_idx, cmd_start_func_cb, pkg, mask);

    set_adc_trig_param();
    g_sys_run.adc_dma_run = 1;
    device_run_write(1);
    pkg_start_write(1);
    packet_send_all_slv(pkg, buf, length);
    return 0;
}

void cmd_start_func_cb(rt_bool_t ok, void *param)
{
    api_pkg_head_t *pkg = (api_pkg_head_t *)param;
    rt_uint8_t ack = ok ? 0x55 : ERR_SYSTEM_BUSY;   /* 区分成功与超时 */
    packet_send(pkg, &ack, 1, PATH_ETH);
}
```

#### 1.10.8 中断线程化：ISR 只入队

```c
/* drivers/xfifo.c：ISR 里绝不解析命令 */
struct cmd_mq_msg { rt_uint32_t word[256]; rt_uint32_t len; path_id port; };
static rt_mq_t cmd_mq;   /* 初始化时 rt_mq_create(..., sizeof(struct cmd_mq_msg), 8, ...) */

void xfifo_recv_handler(XLlFifo *InstancePtr)
{
    struct cmd_mq_msg m;               /* 栈上约 1KB，比原 4KB 小 */
    rt_uint32_t n = XLlFifo_iRxGetLen(InstancePtr) / 4;
    if (n > 256) n = 256;
    for (rt_uint32_t i = 0; i < n; i++)
        m.word[i] = XLlFifo_RxGetWord(InstancePtr);
    m.len  = n;
    m.port = (path_id)XLlFifo_ReadRdr(InstancePtr);
    rt_mq_send(cmd_mq, &m, sizeof(m)); /* ISR-safe：队列满直接返回，不阻塞 */
}

/* cmd_th 线程：所有重活回到线程上下文 */
static void cmd_thread_entry(void *p)
{
    struct cmd_mq_msg m;
    while (rt_mq_recv(cmd_mq, &m, sizeof(m), RT_WAITING_FOREVER) == RT_EOK)
        cmd_process(m.word, m.len, m.port);
}
```

配套：`packet_send` 的 `static uint8_t send_buffer[64*1024]` 原本注释"不支持多线程"；线程化后 `cmd_th` 和 `main_thread` 都会发包，必须加互斥锁保护整个 `packet_pack + xfifo_send_handler` 序列（两个调用点都在线程上下文，用 mutex 安全）。

#### 1.10.9 面试讲法

> "这条链路我会按中断上下半部来设计：中断只把 FIFO 数据入队，命令解析放到独立线程。主卡收到 UDP start 后先用 `seq_idx` 和在线从卡位图开一个事务窗口，再广播给从卡；从卡执行完原路回一个带卡号和状态的 ack 帧，主卡的 ack handler 把它转成消息投给汇聚线程。汇聚线程按卡号把应答写进各自槽位，位掩码相等就成功回调，收不齐就用 `mq_recv` 的 deadline 超时，两条路径共用一个 active 标志和互斥锁仲裁，谁先拿锁谁清理，回调放到锁外执行，避免 double-free 和死锁。上位机收到的 ack 会区分成功和超时。"

这套讲法同时展示：中断下半部、事务 ID 防串包、位掩码 quorum、超时去定时器化、锁粒度与内存所有权——每一条都能接住追问。

---

## 2. 面试：1 分钟项目介绍（可直接背）

> "这是一个多卡高速 ADC 采集系统的嵌入式软件，我负责 MicroBlaze 软核上 RT-Thread 侧的应用和驱动开发。硬件是 Kintex-7 325T，PL 侧做 ADC 采集、数字滤波、小波降噪和触发成包，主卡通过 Aurora 连接最多 5 块从卡，对外用 UDP 和上位机通信。
>
> 软件上我做四件事：第一，基于 AXI-Lite 寄存器窗口封装了一套硬件访问层，把 64 个 32 位寄存器按位域映射成结构体和函数，单比特用 SET/CLR 别名寄存器避免读改写竞争；第二，实现了一套私有 UDP 协议，用 `msg_id` 查 256 项函数指针表分发到 50 多个命令，参数用定宽结构体加上 `#pragma pack(1)`，带 LRC 校验和历史包缓存；第三，解决多卡命令扇出和应答汇聚——主卡一条命令广播到所有在线从卡，用位掩码记录应答，用一次性软定时器做 500ms 超时，收齐或超时才回调上位机；第四，做了参数持久化，三份配置结构存 QSPI Flash，用延迟写线程合并频繁修改，并用 BKDR hash 做配置版本号，方便主从卡配置一致性校验。
>
> 另外还有上电自检：识别主从卡角色、检测 ADC bitslip 失锁和溢出标志并自动复位、读 XADC 温度、定期扫描 Aurora 链路状态。整个系统在 1000Hz tick 下跑 6 个线程：4 个业务线程加 idle 和 shell 两个系统线程，业务栈 2~4KB。"

**30 秒精简版**（面试开场）：

> "多卡 ADC 采集卡的软核侧软件：RT-Thread 跑在 MicroBlaze 上，我做了 AXI-Lite 寄存器驱动、UDP 私有协议命令分发、多从卡扇出+应答汇聚+超时、以及 Flash 参数持久化。亮点是主从卡自动识别和 500ms 应答汇聚状态机，还有把硬件寄存器位域抽象成 SET/CLR 原子操作。"



---

## 3. 亮点清单（按面试可讲性排序）

### ★★★ 1. 多卡应答汇聚 + 超时状态机（`slave_card_mgr.c`）

`register_msg(msg_id, callback, api_pkg, card_mask)` 注册一次事务：按 `card_mask` 分配 `head + 11×DATA_SIZE` 缓冲区，启动 500ms 一次性定时器；`main_thread` 从 `eth_mq` 收从卡消息，按 `card_id` 写对应槽位并置 `recv_mask`；**收齐 → 停定时器 → 回调成功**；**超时 → 回调失败并释放内存**。互斥锁保护整个状态机。  
**可讲点**：这就是一个典型的"异步请求-响应聚合器"，和分布式系统的 quorum 收集同构；面试可以自然引出锁粒度、定时器竞态、内存所有权转移。

#### 执行上下文：横跨 2 个中断 + 1 个线程（重点！）

三条路径**不在同一个上下文**，这是理解这段代码最关键的一点：

| 路径 | 执行上下文 | 完整调用链 |
| --- | --- | --- |
| **注册（开事务）** | ⚠️ **FIFO 接收 ISR** | 上位机包 → `xfifo_int_handler`(`drivers/xfifo.c:160`) → `xfifo_recv_handler`(:81) → `recv_cb(=cmd_process)`(:99) → 逐字节解析 `cmd_proces_char`(`cmd_decoding.c:100-159`) → `cmd_handlers[msg_id]`(:150) → `cmd_start_func` → **`register_msg`**(`cmd_ctl.c:171`) |

**`register_msg` 的全部调用点（全量搜索仅 2 处）**：`cmd_ctl.c:171`（`cmd_start_func`，启动采集）和 `cmd_ctl.c:219`（`cmd_stop_func`，停止采集）。两者由 `cmd_decoding.c:27-28` 的分发表注册（`[cfg_cmd_start]=cmd_start_func`、`[cfg_cmd_stop]=cmd_stop_func`），源头都是 FIFO 接收 ISR。调用顺序是**先 `register_msg` 开事务 → 再 `packet_send_all_slv` 扇出命令**（`:172` / `:220`）——必须先注册再广播，否则从卡应答可能在事务建立前就到达而被丢弃。`cmd_start_func` 在 `port != PATH_ETH` 分支还会伪造一个 `card_id=3` 的 `eth_msg` 入队（`:111-124`，`//todo mqsend 消息需要改正`），用于非以太网路径的模拟应答。
| **收齐（成功）** | ✅ **`main_thread` 线程**（prio 8） | `rt_mq_recv(eth_mq)` → 校验 → 写槽位 → `recv_mask == card_mask` → 停表 + 回调 + free（`slave_card_mgr.c:24-59`） |
| **超时（失败）** | ⚠️ **tick ISR** | `rt_system_tick_increase`(`clock.c:99`) → `rt_timer_check` → `timeout_callback`(`slave_card_mgr.c:7-21`) |

也就是说：**只有"收齐"这条路径在线程里**，`register_msg` 和 `timeout_callback` 两段都在中断上下文，但两者内部都有 `rt_mutex_take(...FOREVER)`、`rt_kprintf`、`rt_malloc/rt_free` 等阻塞式操作——这是这套代码最严重的设计问题（比 LRC 被注释更严重）。从卡应答之所以先入 `eth_mq` 再由 `main_thread` 处理，正是正确的做法；只是注册和超时两条路径没有照做。

#### 状态机本体（源码逐行，`slave_card_mgr.c`）

| 要素 | 实现 | 位置 |
| --- | --- | --- |
| 事务状态 | `current_reg` 全局单例：`msg_id` / `card_mask`(期望) / `recv_mask`(已收) / `callback` / `data_ptr` / `is_active` | `.h:17-27` |
| 注册（开门） | 若上一事务 active 先清理（停表 + free），再 malloc `head(20B) + 11×60B`，memset 后把 `api_pkg` 头拷到 buffer 起始，`recv_mask=0`，`is_active=TRUE`，设 500ms 并启动 | `:62-97` |
| 收齐（成功路径） | `main_thread` 从 `eth_mq` 收 `eth_msg` → 校验 `is_active && msg_id 匹配 && card_id 在 mask 内` → 写 `data_ptr + card_id*DATA_SIZE` → `recv_mask |= 1<<card_id` → 若 `recv_mask == card_mask` 则停表 + `callback(TRUE, data_ptr)` + free + `is_active=FALSE` | `:24-59` |
| 超时（失败路径） | `timeout_callback` 同样拿 `reg_mutex`：若 active 则 `callback(FALSE, data_ptr)` + 停表 + free + `is_active=FALSE` | `:7-21` |

**关键设计点（面试主动讲）**：

1. **单事务全局单例**：`current_reg` 只有一个，并发发起第二通命令会**强制取消**第一通（`:67-71` 先清理旧的）。这是简化，不是 bug —— 协议本身就是"发一批 → 等一批 → 回一个 ack"的串行事务。可讲取舍：内存 O(1)、无事务表、无需 ID 查找；代价是不支持流水线（pipelining）。
2. **两条完成路径共用一套清理**：收齐和超时都走"停表 + 回调 + free + 置 inactive"，且都在 `reg_mutex` 内，保证 `is_active` 这个标志就是**竞态仲裁点**——谁先拿到锁谁完成事务，另一个看到 `is_active=FALSE` 直接跳过。这是防止"超时回调和最后一包应答同时抵达导致 double-free"的核心。
3. **buffer 布局 = 协议头 + 按 card_id 定址的槽位数组**：`data_ptr` 前 20 字节是 `api_pkg_head_t`（回调拿它去 `packet_send` 复用原包头回填 ack），后面 11 个 60B 槽位用 `card_id` 直接算偏移，O(1) 落位、无需查找。
4. **位掩码表达集合**：`card_mask` = 期望集合，`recv_mask` = 已收集合，`recv_mask == card_mask` 即 quorum 满足。和分布式 quorum 同构，但这里是全员集齐（不是多数派），因为你必须收到**每一块**从卡的数据才能拼出完整波形。

**源码里的真实问题（诚实 + 批判性思考，面试加分）**：

- ⚠️ **超时回调实际在中断上下文拿互斥锁**：`timeout_callback:8` 的 `rt_mutex_take(reg_mutex, RT_WAITING_FOREVER)` 是阻塞式 IPC。但由于 `RT_USING_TIMER_SOFT` 未开，定时器走硬定时器链、`rt_timer_check()` 在 tick ISR 里调它（`clock.c:99`）。**在中断里拿 mutex 是 RT-Thread 明令禁止的**（会断言/死锁）。而且回调里还有 `rt_kprintf`、`rt_free`、`packet_send`。正确做法：定时器回调里只 `rt_mq_send`/发信号量，把回调挪到线程上下文——讽刺的是 `main_thread` + `eth_mq` 已经是这个架构了，唯独超时路径没走。
- ⚠️ **`card_mask` 参数传了 `(void*)0`**：`cmd_ctl.c:171,219` 两处 `register_msg(..., (void*)0)`，而函数签名是 `rt_uint64_t card_mask`。`card_mask=0` 意味着 `recv_mask == card_mask` 恒成立（初始 `recv_mask=0`），但消息进来时 `card_mask & (1<<card_id)` 恒为 0 → **任何应答都会被过滤掉**，只能靠 500ms 超时回调。注释 `//todo card_mask按实际来` 说明没接完。面试被问"这套汇聚真的跑通了吗"要诚实：框架在，业务侧 mask 没填实。
- ⚠️ **槽位偏移漏了 head 长度**：buffer 按 `head + 11×DATA_SIZE` 分配、头拷在起始（`:74,82`），但写槽位用 `data_ptr + card_id*DATA_SIZE`（`:39`）**没有加 `sizeof(api_pkg_head_t)`**，card0 的数据会覆盖 api_pkg 头。回调 `cmd_start_func_cb` 又把 `param` 当 `api_pkg_head_t*` 去 `packet_send`（`cmd_ctl.c:92-96`），读到的头已被污染。
- ⚠️ **类型宽度不一致**：`register_msg` 形参 `rt_uint64_t card_mask`，但 `struct registration.card_mask/recv_mask` 是 `rt_uint16_t`（`.h:20-21`）；比较用 `1ULL << card_id`。当前 11 张卡够用，但形参传指针强转是明显的历史遗留。

### ★★★ 2. 软硬协同的寄存器抽象（`user_regs.h:78-93`）

`struct user_reg` 按 64 个寄存器顺序逐字段定义，直接映射到 `XPAR_AXI_REGS_0_BASEADDR`；`REG_BITS_PUT` 对**单比特字段自动改用 `_SET`/`_CLR` 别名寄存器**，避免读-改-写覆盖并发位；多比特才走 RMW。还提供 FinSH `devmem` 命令直接读写任意寄存器位域。  
**可讲点**：原子位操作、MMIO 内存序、调试可观测性（运行时不用重新编译就能改寄存器）。

### ★★★ 3. 私有协议栈的完整实现（`cmd_decoding.c` / `pkg_data.c`）

逐字节状态机解析（head 0xAA55 → len → seq → msg_id → payload → LRC），`cmd_handlers[256]` 用 designated initializer 静态填表，`case 8` 先查表非空再收包（防无效命令）；封包用 `#pragma pack(1)` 定宽结构体；历史包环形缓存支持`cfg_cmd_adc_history_data` 补采；CRC8/LRC 双实现。  
**可讲点**：协议健壮性设计、命令号与 ABI 稳定性、零拷贝解析（指针直接指 buffer）。

### ★★☆ 4. 参数持久化与配置一致性（`database.c` / `flash_record_s.c`）

三份配置（sys_cfg / sys_param / sys_denoise）通过 `flash_record_put/final` 记录式存储到 QSPI Flash，读取失败自动回退默认值并写回；`db_sys_save_delay_state` 位图 + 100ms 线程实现**延迟合并写**，避免频繁擦写 Flash；BKDR hash 对 `g_sys_param + g_sys_denoise` 计算配置指纹，主从卡通过 `config_hash[]` 对齐。  
**可讲点**：Flash 磨损均衡意识、写合并、配置版本管理、失败回退。

### ★★☆ 5. 上电自检与自愈（`rt_config_thread_entry`）

- 通过 `aurora_channel_up_status & lane_up_status` 自动判断主板/从板和 `fb_addr`，不靠拨码硬编码；
- `adc_bitslip_lock_flag` 连续 3 次检测才认定稳定，失锁自动脉冲 `io_reset`；
- `adc_ovr_flag` / `s_b_trig_err_flag` 溢出和触发错误自动清零复位；
- 每 500ms 刷 XADC 温度、`config_hash`、GTX 链路状态；
- 版本号（HW/SW/FPGA/API）升级时自动更新 Flash 记录。  
  **可讲点**：可靠性设计、状态机去抖（连续 3 次）、故障自恢复。

### ★★☆ 6. 混合控制架构（FPGA 硬件 + ARM 软件双模式）

基线校准 `adjust_routine_enable` 支持 `DISABLE / FPGA / ARM` 三种模式；`rt_bias_mean_auto` 线程只在 ARM 模式下周期读均值并计算，FPGA 模式下硬件自动跟踪。降噪参数按 H/A 两路信号 × 10 通道独立下发。  
**可讲点**：软硬件功能划分与权衡（实时性放 PL，灵活性放 PS）。

### ★☆☆ 7. RTOS 工程化细节

32 优先级、1000Hz tick、静态栈 2KB~20KB 分级、小内存堆 `RT_USING_SMALL_MEM`、FinSH shell 导出 20+ 调试命令（`adc_reset`、`ads6243_test`、`cmd_devmem`、`print_trig`、`print_dev_run` 等）。  
**可讲点**：资源受限系统里的调试手段，不用接仿真器就能现场定位。

---

## 4. 面试追问预案（诚实版）

| 追问                           | 建议回答                                                                                                                                                                                                                                    |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "中断里调 `cmd_process` 会不会有问题？" | **要诚实**：`xfifo_recv_handler` 在中断上下文直接调 `recv_cb`，而 `cmd_process` 里会 `rt_kprintf`、`db_sys_param_save` 等可能阻塞的操作，这在标准 RT-Thread 里是不安全的。正确做法是中断里只 `rt_mq_send`/信号量唤醒，把解析放到线程里。代码里 `parser` 线程和 `eth_mq` 已经是这个方向的设计，但收包路径还没完全改过来——这是我知道的技术债。 |
| "为什么不用 RT-Thread 设备框架？"      | 这是偏裸机的工程移植，外设 IP 都是 Xilinx 裸库（XLlFifo/XSpi/XTmrCtr），寄存器地址由 Vivado BD 生成在 `xparameters.h`，追求确定性和最小开销；如果重做，我会把 FIFO/SPI/Flash 抽成 `rt_device` 挂到设备框架，统一 `open/read/write/control` 接口。                                                      |
| "LRC 为什么被注释掉了？"              | `cmd_decoding.c` 里 LRC 校验确实被注释（TODO 状态），`packet_pack` 里也写死 0。这是工程历史遗留；面试时承认"校验链路没有完全启用"，并说明如果上生产要补上完整性校验（参见之前做的 ioctl 对比笔记）。                                                                                                            |
| "500ms 超时为什么这么设？"            | 从卡命令走 Aurora + 以太网两级转发，实测 rounds trip 远小于 500ms；500ms 是留出重传和调度的余量。目前是宏 `TIMER_TIMEOUT 500` 硬编码，更好的做法是配置化。                                                                                                                               |
| "多卡数量为什么代码里 6 和 12 都有？"      | 软件 `TRIGGER_CARD_ID_MAX = 6`（上位机协议限制 1 主 + 5 从），FPGA RTL 里 `SLAVE_CARD_N = 11`（硬件上限 12 卡）。软件按项目实际配置收窄了范围，这是协议版本和硬件能力的差异。                                                                                                                |
| "配置 hash 的作用？"               | 配置指纹，用于检测参数变化（本地记录 + 主从同步判断）。用 BKDR hash 对两块结构体逐字节算，比逐字段比较快；但它只用于变更检测，不用于安全校验。                                                                                                                                                          |
| "Flash 写坏了怎么办？"              | `flash_record_final` 读取失败 → `db_*_load_def()` 回退默认值 → 立即 `save()` 重写；`flash_record_s.c` 里有双记录 + LRC 校验。                                                                                                                                 |
| "为什么用软核而不用 ARM？"             | 这是 Kintex-7，没有硬核 PS；MicroBlaze 足够跑控制面，实时数据面全在 PL，软核只做配置和搬运，因此对 CPU 性能要求低。                                                                                                                                                               |

---

## 5. 代码锚点速查

| 结论                       | 文件:行                                                              |
| ------------------------ | ----------------------------------------------------------------- |
| 系统 tick / 优先级 / FinSH 裁剪 | `src/rtconfig.h:22,24,100`                                        |
| 板级初始化（中断 + 定时器）          | `src/rtthread/bsp/microblaze/board.c:234-251`                     |
| RT-Thread 应用入口           | `src/application/application.c:21-27`                             |
| 线程创建（config/bias）       | `src/application/app_config.c:1206-1216`                          |
| 线程创建（db / main_thread）  | `src/application/database.c:449-452`、`src/cmd/slave_card_mgr.c:125-133` |
| 系统启动入口与调度器启动        | `src/rtthread/bsp/microblaze/startup.c:52-120`                     |
| 自动初始化段扫描              | `src/rtthread/src/components.c:83-128`、`src/rtthread/include/rtdef.h:215-227` |
| 主卡角色自动识别                 | `src/application/app_config.c:939-941`                            |
| bitslip/OVR/GTX 自检循环     | `src/application/app_config.c:1024-1063`                          |
| 版本号更新                    | `src/application/app_config.c:701-729`                            |
| 命令码枚举（0x01/0x61~0xFF）    | `src/cmd/cmd_ctl.h`                                               |
| 命令分发表                    | `src/cmd/cmd_decoding.c:19-86`                                    |
| 协议逐字节解析                  | `src/cmd/cmd_decoding.c:100-159`                                  |
| 从卡应答汇聚 + 超时              | `src/cmd/slave_card_mgr.c:7-96`                                   |
| FIFO 中断收发                | `src/drivers/xfifo.c`（`xfifo_int_handler` / `xfifo_recv_handler`） |
| 寄存器位操作宏                  | `src/drivers/user_regs.h:78-93`                                   |
| Flash 延迟写                | `src/application/database.c:401-457`                              |
| 配置 hash                  | `src/application/database.c:130-154`                              |

## 相关笔记

- [[计划-FPGA学习-GAO多卡采集工程]]
- [[仓库-GAO_325T-工程总览]]
- [[仓库-GAO_325T-系统架构与数据通路]]
- [[对比-GAO工程RTThread驱动与Linux-ioctl]]
- [[项目面试-rtthread_mb多卡采集卡]]
- [[面试题/Linux/I2C驱动-面试问答]]
