---
type: resource
tags: [Linux, 嵌入式, 驱动, UIO, devmem, mmap, MMIO, 设备树, AXI, 并发访问]
created: 2026-11-18
updated: 2026-11-18
status: active
source: Linux drivers/uio、radiosw DFE 驱动实现
repo: /home/congqiang/work/repo/nr20/radiosw；/home/congqiang/work/repo/plutosdr-fw/linux
---

# 概念：UIO、/dev/mem 与用户态 MMIO

## 一句话总结

UIO 和 `/dev/mem` 最终都能把一段 FPGA/外设物理寄存器映射到用户态虚拟地址，使 CPU 通过普通 load/store 直接产生 AXI/MMIO 访问；**UIO 的重点是设备归属、设备树地址资源、可选中断和结构化暴露，`/dev/mem` 的重点则是按用户提供的物理地址直接映射，二者都不是把寄存器操作变成某种“魔法接口”。**

## 1. 先分清三个地址空间

以 radiosw 中的 OFDM 为例：

| 地址类型 | 示例 | 谁能直接使用 |
| --- | --- | --- |
| FPGA/PS 物理地址、总线地址 | `0xA4100000` | CPU 经 MMU 映射后访问；内核驱动使用资源地址 |
| 用户态虚拟地址 | `0xffff...` | 用户态 C/C++ 指针 |
| 设备寄存器偏移 | `0x20`、`0x3000` | 对照 IP 寄存器手册或 `*_hw.h` |

用户态不能直接写：

```c
uint32_t *p = (uint32_t *)0xA4100000; /* 错误：这不是用户态虚拟地址 */
```

正确方式是先建立映射：

```text
用户态虚拟地址
    ↓ MMU 页表
CPU 物理地址
    ↓ AXI 互联
FPGA IP 的 AXI-Lite 寄存器
```

因此，“直接访问寄存器”真正指的是：用户态访问映射后的虚拟地址，CPU 生成对应的总线读/写事务。

## 2. 设备树如何参与

设备树描述硬件的静态拓扑和资源：

```dts
xdfe_ofdm@a4100000 {
    compatible = "generic-uio";
    reg = <0x0 0xa4100000 0x0 0x10000>;
};
```

关键属性：

- `compatible` 决定哪个 Linux 驱动可以匹配该设备；
- `reg` 给出 AXI-Lite 控制寄存器物理地址和长度；
- `interrupts` 可选，用于把 FPGA 中断传给 CPU；
- 节点名中的 `a4100000` 是 unit address，Linux platform device 名称通常表现为 `a4100000.xdfe_ofdm`。

设备树完成后，内核设备模型大致经历：

```text
DT node
  → of_platform_populate()
  → platform_device
  → driver.of_match_table 匹配
  → driver.probe()
```

`generic-uio` 只是 `compatible` 字符串，不是 OFDM 或 Mixer 的硬件专用驱动。

## 3. UIO 架构

### 3.1 全景

```text
Device Tree: compatible + reg (+ interrupts)
                    │
                    ▼
             Linux platform bus
                    │
                    ▼
              uio_pdrv_genirq
                    │ 填充 uio_info
                    ▼
                  UIO core
        ┌───────────┴────────────┐
        ▼                        ▼
   /dev/uioN             /sys/class/uio/uioN
        │                        │
        │                        └─ maps/map0/{addr,size,offset,name}
        │
        ├─ mmap(): 映射寄存器或设备内存
        ├─ read(): 等待中断并返回事件计数
        ├─ write(1): 重新使能中断
        └─ poll/select: 等待中断事件
```

### 3.2 UIO core

UIO core 位于 `drivers/uio/uio_core.c`，负责创建字符设备和公共文件操作：

```text
/dev/uio0
/dev/uio1
...
```

UIO 编号通常动态分配，不能假设某个 OFDM 一定是 `/dev/uio3`。应先通过 sysfs 查设备名：

```bash
for n in /sys/class/uio/uio*; do
    printf '%s: ' "$n"
    cat "$n/name"
done
```

标准 sysfs 信息：

| 路径 | 含义 |
| --- | --- |
| `/sys/class/uio/uioN/name` | UIO 设备名称 |
| `/sys/class/uio/uioN/version` | UIO 驱动/绑定版本信息 |
| `/sys/class/uio/uioN/event` | 已处理的中断计数 |
| `/sys/class/uio/uioN/maps/mapM/addr` | 映射区域物理起始地址 |
| `/sys/class/uio/uioN/maps/mapM/size` | 映射区域大小 |
| `/sys/class/uio/uioN/maps/mapM/offset` | 物理起始地址相对于页边界的偏移 |

### 3.3 `uio_pdrv_genirq`

`uio_pdrv_genirq` 是面向 platform device 的通用 UIO 适配驱动：

1. 从 platform device 获取 `reg` 转换出的内存资源；
2. 填充 `struct uio_info.mem[]`；
3. 查找可选的 platform IRQ；
4. 登记通用中断处理回调；
5. 调用 UIO core 注册 `/dev/uioN`。

设备树系统通常需要：

```text
uio_pdrv_genirq.of_id=generic-uio
```

或者把模块匹配字符串配置为项目中使用的 `compatible`。radiosw 所基于的 PetaLinux 配置使用前者。

### 3.4 UIO 中断模型

`uio_pdrv_genirq` 的通用中断处理并不理解设备内部寄存器，流程通常是：

```text
FPGA 中断
  → CPU/GIC
  → uio_pdrv_genirq handler
  → disable_irq_nosync()
  → 唤醒正在 read(/dev/uioN) 的用户态线程
  → 用户态读取映射寄存器，判断原因
  → 用户态清除设备侧中断源
  → write(/dev/uioN, 1)，重新使能中断
```

因此：

- `mmap()` 用于寄存器数据面；
- `read(/dev/uioN)` 用于等待中断事件；
- `write(/dev/uioN, 1)` 用于重新开中断。

若没有 IRQ，UIO 仍可正常 mmap 寄存器，只是 `read()` 不能等待设备事件，用户态需要轮询状态或另设定时器。

## 4. mmap 到底做了什么

### 4.1 建立映射，而不是复制数据

典型 UIO 用户态代码：

```c
int fd = open("/dev/uio0", O_RDWR | O_SYNC);

volatile uint32_t *regs = mmap(
    NULL,
    map_size,
    PROT_READ | PROT_WRITE,
    MAP_SHARED,
    fd,
    0
);

if (regs == MAP_FAILED) {
    /* 处理映射失败 */
}

regs[0x20 / 4] = 1;                  /* 实际发起寄存器写 */
uint32_t status = regs[0x20 / 4];    /* 实际发起寄存器读 */
```

`mmap()` 只完成：

```text
检查映射编号与长度
  → 取得 UIO mapM 的物理地址
  → 建立用户态 VMA
  → remap_pfn_range() 映射物理页
  → 返回用户态虚拟地址
```

真正的 AXI 读写发生在访问 `regs[...]` 时。

### 4.2 UIO mmap 的 offset 不是物理地址

UIO 规定：

```text
mmap offset = map_index * getpagesize()
```

例如：

| mmap offset | 选择区域 |
| --- | --- |
| `0` | `map0` |
| `4096` | `map1` |
| `8192` | `map2` |

不要把 `0xA4100000` 作为 `/dev/uioN` 的 mmap offset。物理地址已经由设备树 `reg` 和 UIO 资源保存，用户态只负责选择 `mapM`。

### 4.3 物理地址和返回虚拟地址的关系

概念上：

```text
用户态地址 = mmap 返回值 + mapM/offset + 寄存器偏移
物理地址   = mapM/addr + 寄存器偏移
```

当前 FPGA 寄存器基地址通常按页对齐，`mapM/offset` 往往为 0，但代码仍应按 sysfs 元数据处理非页对齐情况。

### 4.4 非缓存映射

对于 `UIO_MEM_PHYS`，UIO 建立的是面向设备 I/O 的映射，通常设置 noncached/device 属性。否则 CPU cache 可能缓存寄存器值，导致：

```text
硬件已更新状态
  → CPU 仍读到旧 cache 内容
```

或写入只在 cache 中，没有及时到 AXI 总线上。

但 noncached 不等于完整的内存顺序保证。寄存器序列、doorbell、DMA 描述符之间仍可能需要显式 barrier。

## 5. `/dev/mem` 是什么

`/dev/mem` 是全局物理内存访问接口，不对应某个具体 FPGA 设备节点，也不经过 `compatible → driver.probe` 的绑定。

典型访问：

```c
int fd = open("/dev/mem", O_RDWR | O_SYNC);

void *base = mmap(
    NULL,
    map_size,
    PROT_READ | PROT_WRITE,
    MAP_SHARED,
    fd,
    physical_address
);
```

与 UIO 的关键区别：

| 方面 | `/dev/uioN` | `/dev/mem` |
| --- | --- | --- |
| 物理地址来源 | 设备树 `reg` 转换成的设备资源 | 用户态直接给 `physical_address` |
| 设备发现 | platform device | 用户态自行知道地址 |
| 驱动绑定 | UIO 驱动 | 不绑定具体外设 |
| 中断 | 可通过 UIO read/poll 等待 | 没有具体设备中断绑定 |
| mmap offset | 选择 map 编号 | 直接表示物理地址 |
| 资源归属 | 与设备模型关联 | 无具体设备所有权保障 |
| 访问权限 | UIO 设备资源范围 | 取决于内核 `/dev/mem` 限制 |

Linux 是否允许 `/dev/mem`、允许访问哪些区域，还取决于：

```text
CONFIG_DEVMEM
CONFIG_STRICT_DEVMEM
CONFIG_IO_STRICT_DEVMEM
平台实现和权限配置
```

即使设备树描述了 FPGA IP，`/dev/mem` 也不会自动把它与某个驱动绑定。设备树可能通过资源或 `reserved-memory` 限制内核使用，但不会改变 `/dev/mem` 的“按物理地址直接映射”本质。

## 6. 两者在寄存器访问上是否相同

从 CPU 最终动作看，基本相同：

```text
mmap 成功
  → CPU load/store 到用户态虚拟地址
  → MMU 转换
  → 发出 AXI-Lite 读/写事务
```

无论 fd 是 `/dev/uioN` 还是 `/dev/mem`，一次寄存器写都会落到对应 FPGA 物理地址。

UIO 没有把寄存器读改写为 ioctl、read() 或内核代理；UIO 的核心价值是：

- 由设备树提供地址，减少用户态硬编码；
- 将地址范围与具体 platform device 关联；
- 将 IRQ 与设备关联；
- 提供标准的 `/dev/uioN` 和 sysfs 接口；
- 让用户态驱动可以独立更新，不必每次修改内核源码。

`/dev/mem` 的优势是简单、直接、适合早期调试：

```bash
devmem 0xA7C40000 32
devmem 0xA7C40000 32 0x1
```

但生产路径中，用户态若频繁直接映射任意物理地址，资源冲突和误写风险明显更高。

## 7. 多线程同时访问一台设备

### 7.1 总线事务原子，不等于设备事务原子

AXI 可以保证一次 32 位读或写事务完整完成，但不能保证以下序列不被其他线程插入：

```text
读当前配置
  → 修改载波 0
  → 写 next 配置
  → 写 trigger
```

另一线程可能同时读旧配置，随后覆盖前一线程的修改。这就是软件层事务竞争。

### 7.2 常见需要多线程访问的场景

| 场景 | 是否需要并发访问硬件 |
| --- | --- |
| 多个载波同时激活、修改增益或 NCO | 参数计算可并行，建议统一提交配置 |
| 配置线程与状态/overflow 监控线程并行 | 读状态可并行；reset、switch bank 时不能 |
| 正常运行与故障恢复并行 | 必须让恢复流程独占设备 |
| 校准与生产业务并行 | 通常必须互斥，切换后恢复配置 |
| CCI/TCCI/校准/CLI 多入口访问同一设备 | 需要统一设备所有者或工作线程 |
| DMA 控制面与队列回收并行 | 队列指针和共享状态需同步 |
| 中断事件线程与业务线程并行 | 事件置位与业务读改状态需要同步 |

### 7.3 必须作为完整事务加锁的操作

- reset、activate、deactivate；
- current/next 配置双缓冲切换；
- 读取当前配置后修改再提交；
- NCO/增益表切换；
- 清除中断或 overflow 状态；
- DMA 启动、停止、描述符队列更新；
- 有明确硬件时序要求的寄存器序列。

### 7.4 推荐模式

#### 简单方案：按设备实例加锁

```cpp
std::lock_guard<std::mutex> lock(dlMixerMutex);

XDfeMix_GetCurrentCCCfg(instance, &cfg);
XDfeMix_AddCCtoCCCfg(instance, &cfg, ...);
XDfeMix_SetNextCCCfgAndTrigger(instance, &cfg);
XDfeMix_PollComplete(instance);
```

锁的粒度应是一次完整硬件事务，而不是单个 `WriteReg()`。

#### 更稳定的方案：单设备工作线程

```text
多个业务线程
    ↓ 提交命令
线程安全命令队列
    ↓
唯一设备工作线程
    ↓
串行执行完整寄存器事务
    ↓
回复完成 / 失败
```

这种方式除了避免竞争，还便于：

- 保证提交顺序一致；
- 给 reset/故障恢复更高优先级；
- 在状态轮询时不占住业务线程；
- 记录完整的硬件操作日志；
- 统一处理超时、重试和恢复。

DL OFDM、UL OFDM、DL Mixer、UL Mixer 属于不同 UIO 实例，通常可以使用各自独立的锁或工作线程，不必使用一把全局 DFE 锁。

## 8. radiosw 中的对应实例

当前代码中：

| 模块 | 设备名示例 | 访问方式 |
| --- | --- | --- |
| DL OFDM | `a4100000.xdfe_ofdm` | libmetal → UIO mmap |
| UL OFDM | `a4110000.xdfe_ofdm` | libmetal → UIO mmap |
| DL Mixer | `a7c40000.xdfe_cc_mixer` | libmetal → UIO mmap |
| UL Mixer | `a7cc0000.xdfe_cc_mixer` | libmetal → UIO mmap |

对应代码入口：

- `radiosw/dfe/dlConfig/dlConfig.cpp`
- `radiosw/dfe/ulConfig/ulConfig.cpp`
- `radiosw/dfe/dfeofdm/xdfeofdm.cpp`
- `radiosw/dfe/dfemix/xdfemix.cpp`

`XDfeMix_AddCc()` 和 `XDfeOfdm_AddCcNew()` 都包含“读取当前配置 → 修改 → 提交 → 触发 → 查询完成”的多步流程。如果上层存在多个线程直接调用这些接口，就必须在完整流程外保证串行化。

板级 `aximmap/memCtl.cpp` 则使用 `/dev/mem`：

```text
open("/dev/mem")
  → mmap(..., physical_base)
  → readreg/writereg
```

它不经过设备树 platform device 绑定。生产代码应优先把确实需要使用的 `/dev/mem` 区域迁移到 UIO 或专用驱动。

## 9. 是否需要把 UIO 全部改成专用驱动

没有必要默认全改。

| 条件 | 建议 |
| --- | --- |
| 单个可信进程独占 FPGA IP | UIO 足够 |
| 用户态算法快速迭代 | 优先 UIO |
| 多个进程随机直接访问寄存器 | 集中到单一设备服务或专用驱动 |
| 需要 DMA 一致性、IOMMU、SG 描述符 | 更适合内核驱动 |
| 需要时钟、复位、电源、suspend/resume | 更适合内核驱动 |
| 需要非 root 用户受限访问 | 需要专用驱动设计 |
| 需要自动故障恢复和严格资源隔离 | 内核监督层或专用驱动更合适 |
| 只是连续读写寄存器 | UIO mmap 通常比大量 ioctl 更直接 |

更合理的通常是混合架构：

```text
内核：设备所有权、时钟/复位/电源、DMA、底层 IRQ、异常恢复
用户态：OFDM/Mixer 参数计算、载波策略、配置编排、诊断
```

“改成驱动”不是性能自动提升的同义词。一次 load/store 到 MMIO 的硬件访问成本不会因为代码位于内核而消失；若专用驱动为每写一个寄存器引入一次 ioctl 系统调用，反而可能更慢。

## 10. 实践检查表

### 确认设备树和 UIO 绑定

```bash
ls /sys/bus/platform/devices/ | grep xdfe
ls /sys/class/uio/
for n in /sys/class/uio/uio*; do cat "$n/name"; done
```

### 确认物理地址和范围

```bash
cat /sys/class/uio/uioN/maps/map0/addr
cat /sys/class/uio/uioN/maps/map0/size
cat /sys/class/uio/uioN/maps/map0/offset
```

### 访问寄存器前确认

- [ ] mmap 长度覆盖所有目标偏移；
- [ ] 访问宽度和字节对齐符合 AXI IP 要求；
- [ ] 使用非缓存/device 映射；
- [ ] 多寄存器序列在设备锁或工作线程内执行；
- [ ] 不把 `volatile` 当作内存屏障；
- [ ] reset 和设备重新初始化不与业务并发；
- [ ] 中断清除与重新使能的顺序符合 IP 手册；
- [ ] `/dev/mem` 地址不是仅凭旧 bitstream 硬编码；
- [ ] 更新 XSA/bitstream 后同步检查设备树地址。

## 11. 常见误区

| 误区 | 正确理解 |
| --- | --- |
| `generic-uio` 是 OFDM 驱动 | 它只是设备树匹配字符串，通用逻辑在 UIO core 和 `uio_pdrv_genirq` |
| `read(/dev/uioN)` 能读寄存器 | 它读取中断事件计数；寄存器通过 mmap 访问 |
| `/dev/uioN` 的 mmap offset 是物理地址 | offset 选择 `mapM`，物理地址来自设备资源 |
| `/dev/mem` 也通过设备树绑定设备 | 它按用户给物理地址全局映射，不绑定具体外设 |
| UIO 比 `/dev/mem` 安全很多 | UIO 有资源归属和接口结构，但用户态仍可直接写寄存器 |
| `volatile` 保证寄存器顺序 | 它只约束编译器优化，不保证 CPU/总线内存顺序 |
| 改内核驱动寄存器就更快 | 总线访问成本相同，ioctl 等模型还可能增加上下文切换 |

## 12. 待深入

- 在 ARM64 上核对 UIO `UIO_MEM_PHYS` 最终映射的 memory attributes 和 barrier 语义。
- 实际确认 Cactus/CarrierCtrl 的各 RPC 回调是否运行在同一事件循环线程。
- 为 OFDM/Mixer 设计统一的设备工作线程或事务锁，避免多个管理入口竞争。
- 将仍使用 `/dev/mem` 的板级访问按风险排序，逐步迁移到 UIO 或专用驱动。
- 若引入 DMA，单独学习 dmaengine、IOMMU、cache coherency 和用户态零拷贝边界。

## 关联

- [[MOC-Linux]]
- [[学习-Linux-学习路线]]
- [[Linux驱动加载与匹配-面试问答]]
- [[概念-物理层射频驱动全景]]
- [[MOC-FPGA]]
- [[MOC-RTOS]]
