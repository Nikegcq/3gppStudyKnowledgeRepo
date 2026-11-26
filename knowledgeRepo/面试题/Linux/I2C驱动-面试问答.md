---
type: resource
tags: [面试题, Linux, 驱动, I2C, SPI, 总线, 嵌入式, ioctl]
created: 2026-11-26
updated: 2026-11-26
status: active
source: 个人整理 + Linux 内核文档 + 精智达驱动岗面试准备
---

# I2C 驱动 — 面试问答

> 适用：驱动 / 嵌入式 Linux 岗位（测试设备、ATE、软硬协同方向）  
> 重点不是背协议时序，而是讲清 **Linux 如何抽象总线**、**如何把硬件能力封装成用户态 API**  
> 结构：每题含 **口头答案**（20–40 秒可讲完）+ **关键点** + **易被追问处**  
> 编号：1–16

---

## 速记总览

| 题号 | 一句话结论 |
| --- | --- |
| 1 | 我不实现 I2C 时序；构造 `i2c_msg` 交给核心层，波形由适配器层产生 |
| 2 | `i2c_transfer` 返回已完成 msg 数，必须等于提交数；部分完成按 `-EIO` |
| 3 | DT 匹配 → 核心创建 `client` → 调 `probe`；绑定归核心，probe 只做初始化 |
| 4 | `i2c_msg.flags` 的 `I2C_M_RD` 表示"主机从设备读"，方向反了直接 NACK |
| 5 | SPI 全双工高速，用 `spi_transfer` 数组把"发命令+读数据"合成一次传输 |
| 6 | SMBus 是 I2C 子集；符合 byte/word 语义时优先 `i2c_smbus_*` |
| 7 | 标准 ADC 优先 IIO；与测试流程深度耦合时走字符设备 + ioctl |
| 8 | `_IOW/_IOR/_IOWR` 把魔数、序号、方向、长度编码进一个 32 位整数 |
| 9 | `open` 打开的是设备节点；inode→cdev→fops，fd 只是下标 |
| 10 | `probe` 完成绑定与注册；`open` 不参与绑定，只从 `i_cdev` 反推设备对象 |
| 11 | `devm_kzalloc(&client->dev,...)` 把对象登记到设备，remove 后自动释放 |
| 12 | `d->client` 与 `client->driver_data` 是两个方向的查询路径，不是所有权环 |
| 13 | `cdev` 嵌在 `d` 内，`inode->i_cdev` 指向成员，`container_of` 反推出 `d` |
| 14 | 稳定 API 四件事：锁业务序列、错误传播、缓存+强制回读、语义确定 |
| 15 | 先 `i2cget` 用户态直读定位层次，再查设备树/供电/上拉 |
| 16 | DT 里 `reg` 写 7 位地址；速率、上拉、电源时序都是配置问题 |

**硬结论三条：**
1. 我写的驱动**不产生波形**，只用内核总线 API 描述硬件意图。
2. 主要产出是**稳定的 ioctl ABI**，不是 `.ko` 本身。
3. `d` 是一个对象、多个指针；锁锁的是**完整业务序列**，不是单次寄存器写。

---

## 1. "I2C 读写时序怎么实现？"该怎么答

### 口头答案

我不直接实现时序。I2C 子系统分三层：**核心层、适配器层（控制器驱动）、设备驱动层**。我写的 ADC/电源芯片驱动在设备驱动层，只构造 `i2c_msg` 描述要读写的寄存器地址和数据，调用 `i2c_transfer` 交给核心层；核心层调度适配器层完成 START/STOP/ACK 等实际电气时序。如果波形有问题，我先查设备树 `clock-frequency` 或硬件上拉，而不是改我的驱动。

### 关键点

```c
/* 读寄存器：S | addr+W | reg | Sr | addr+R | data | P */
static int adc_read_reg(struct i2c_client *cl, u8 reg, u8 *val)
{
	u8 tx = reg;
	struct i2c_msg msgs[2] = {
		{ .addr = cl->addr, .flags = 0,        .len = 1, .buf = &tx  },
		{ .addr = cl->addr, .flags = I2C_M_RD, .len = 1, .buf = val  },
	};
	int ret = i2c_transfer(cl->adapter, msgs, 2);

	return ret == 2 ? 0 : (ret < 0 ? ret : -EIO);
}
```

- 两条 msg 放**同一次** `i2c_transfer` → 中间发重复起始位 Sr，STOP 只在最后发一次
- 适配器层伪代码（教学骨架，真实代码在 `drivers/i2c/busses/`）：

```c
for (i = 0; i < num; i++) {
	if (i == 0) demo_start(adap); else demo_rep_start(adap);
	demo_send_byte(adap, addr | read_bit);
	/* 收发数据、采样 ACK */
}
demo_stop(adap);
```

### 易被追问

- **为什么要 Sr 而不是 P 后再 S？** 保持总线占用，防多 master 抢占；部分芯片状态机要求连续事务。
- **两条 msg 分两次调用行不行？** 不行，会变成两个独立事务，中间释放总线。
- **核心层做了什么？** `bus_lock` 串行化单次传输、参数校验、调用 `algo->master_xfer()`、错误码规范化。

---

## 2. `i2c_transfer` 返回值怎么看

### 口头答案

返回的是**已完成的 msg 数量**，不是 0/1 成功标志。必须等于提交的 `num` 才算成功；返回负数是 errno；返回 0 到 `num-1` 说明部分完成，按 `-EIO` 处理，绝不能继续用那个缓冲区。

### 关键点

```c
static int bus_xfer_retry(struct i2c_client *cl, struct i2c_msg *m, int n,
			  int retry, int interval_ms)
{
	int ret = 0, i;
	for (i = 0; i < retry; i++) {
		ret = i2c_transfer(cl->adapter, m, n);
		if (ret == n) return 0;
		if (ret >= 0) ret = -EIO;          /* 部分完成 = 失败 */
		if (ret != -EIO && ret != -EREMOTEIO && ret != -ETIMEDOUT)
			return ret;                    /* 确定性错误不重试 */
		if (i + 1 < retry) msleep(interval_ms);
	}
	return ret;
}
```

- 次数和间隔来自设备树或模块参数，不硬编码
- 上层才知道这次测量能不能重来，所以默认返回明确 errno，不由驱动静默吞掉

### 易被追问

- **缓冲区能用栈变量吗？** 同步 `i2c_transfer` 可以；异步接口必须保证缓冲区活到回调。
- **多线程会打架吗？** 单次传输由核心层 `bus_lock` 串行化；"配置→等待→读取"业务序列要自己加锁。

---

## 3. 从设备树到 probe 的完整链路

### 口头答案

设备树节点的 `compatible` 与驱动的 `of_match_table` 匹配后，**I2C 核心**创建 `i2c_client` 并完成 client-driver 绑定，然后回调驱动的 `probe`。我在 probe 里先检查适配器是否支持原始 I2C，用 `devm_kzalloc` 分配私有对象，读 ID 寄存器确认芯片在位，再注册字符设备、生成 `/dev` 节点。绑定不是 probe 做的，probe 是"已经绑上了"的证据。

### 关键点

```c
static const struct of_device_id adc_of_match[] = {
	{ .compatible = "jzd,adc-4ch" },
	{ }
};

static int adc_probe(struct i2c_client *client)
{
	struct adc_dev *d;
	u8 id;

	if (!i2c_check_functionality(client->adapter, I2C_FUNC_I2C))
		return -EOPNOTSUPP;                 /* 有些适配器只支持 SMBus */

	d = devm_kzalloc(&client->dev, sizeof(*d), GFP_KERNEL);
	if (!d) return -ENOMEM;
	d->client = client;
	i2c_set_clientdata(client, d);

	ret = adc_read_reg(client, REG_CHIP_ID, &id);
	if (ret) return ret;
	if (id != CHIP_ID_EXPECTED) return -ENODEV;  /* 地址对但芯片不对 */
	...
}
module_i2c_driver(adc_driver);   /* = i2c_register_driver / i2c_del_driver */
```

链路：

```text
DT 节点 compatible
  → i2c-core 匹配 of_match_table
  → 创建 i2c_client（addr / adapter / dev）
  → client ↔ driver 绑定（核心完成）
  → driver->probe(client)
  → 分配 d / 读 ID / cdev 注册 / device_create
```

### 易被追问

- **新内核 probe 签名？** 现在是单参数 `probe(struct i2c_client *)`；老内核带 `i2c_device_id *`。
- **设备树没写 children？** 可用 `i2c_new_client_device()` 动态创建，但现代设备树优先。
- **读 ID 为什么重要？** 比 compatible 匹配更可靠，能确认芯片真的在总线上且已供电。

---

## 4. `i2c_msg` 字段与方向位

### 口头答案

`i2c_msg` 只有四个关键字段：`addr`（7 位从机地址）、`flags`（方向和特殊控制）、`len`、`buf`。最容易错的是 `I2C_M_RD`，它表示**主机从设备读**，不是"设备往主机写"；方向反了总线上会在该发地址+W 时发成地址+R，直接 NACK。

### 关键点

```c
struct i2c_msg {
	__u16  addr;
	__u16  flags;
	__u16  len;
	__u8  *buf;
};
```

| flag | 含义 | 使用 |
| --- | --- | --- |
| `I2C_M_RD` | 主机接收 | 读寄存器、读 ADC 码值 |
| `I2C_M_TEN` | 10 位地址 | 大容量 EEPROM 等 |
| `I2C_M_STOP` | 本条后强制发 P | 主动拆分事务 |
| `I2C_M_NOSTART` | 不发 S/Sr，接续上一段 | 特殊协议的省略起始位 |
| `I2C_M_IGNORE_NAK` | 忽略地址 NACK | 探测类场景，**正常驱动别碰** |
| `I2C_M_RECV_LEN` | 首字节是后续长度 | SMBus block read |

### 易被追问

- 主动提后两个并说"默认不用，手册明确要求才考虑"，说明读过内核代码但不乱用。

---

## 5. I2C 与 SPI 的差异，测试设备里为什么更关注 SPI

### 口头答案

I2C 两线、地址寻址、半双工、有 ACK，适合寄存器配置和低速控制；SPI 四线、CS 片选、全双工、无硬件 ACK，速率十几到几十 MHz，适合 ADC/DAC 数据流。FT 测试机涉及高速采集，所以 SPI 更相关。我用 `spi_sync_transfer` 把"先发命令、再读数据"组合成一个 message，保证 CS 语义正确；模式通过设备树 `spi-cpol`/`spi-cpha` 配，驱动只消费 `spi->mode`。

### 关键点

```c
static int adc_read_words(struct spi_device *spi, u8 reg, u16 *out, size_t n)
{
	u8 cmd = reg | 0x80;                       /* 读标志，来自芯片手册 */
	struct spi_transfer xf[2] = {
		{ .tx_buf = &cmd, .len = 1 },
		{ .rx_buf = out,  .len = n * 2, .delay_usecs = 2 },
	};
	/* 一次提交，中间 CS 不释放；需要中间拉高设 xf[0].cs_change */
	return spi_sync_transfer(spi, xf, ARRAY_SIZE(xf));
}
```

```dts
&spi0 {
	adc@0 {
		compatible = "vendor,adc-xyz";
		reg = <0>;                     /* CS0 */
		spi-max-frequency = <20000000>;
		spi-cpol; spi-cpha;            /* mode 3，不硬编码 */
	};
};
```

|  | I2C | SPI |
| --- | --- | --- |
| 线数/寻址 | 2 线，7/10 位地址 | 4 线，CS 片选 |
| 双工 | 半双工 | 全双工 |
| 速率 | 100k/400k/1M | 十几~几十 MHz |
| 应答 | 每字节 ACK | 无硬件 ACK |
| 用途 | 配置寄存器 | ADC/DAC 数据流 |

### 易被追问

- **CPOL/CPHA 怎么配？** 设备树 `spi-cpol`/`spi-cpha`，驱动不硬编码。
- **`cs_change` 作用？** 控制该 transfer 后是否拉高 CS，决定复合传输是否被当作两段。
- **`spi_sync` vs `spi_async`？** 前者睡眠等待、进程上下文用；后者回调通知，适合中断/流水线。

---

## 6. I2C 与 SMBus 的关系

### 口头答案

SMBus 是 I2C 的子集，额外规定了命令语义、超时和 PEC 校验。如果芯片寄存器访问符合 SMBus byte/word data 语义，我优先用 `i2c_smbus_*`，代码短、异常语义清楚；如果是 16 位寄存器地址或多段复合读写，退回 `i2c_msg` + `i2c_transfer`。

### 关键点

```c
int  v = i2c_smbus_read_byte_data(client, REG_ID);   /* 返回数据或负 errno */
int  r = i2c_smbus_write_byte_data(client, REG_CFG, 0x3f);
s32  w = i2c_smbus_read_word_data(client, REG_ADC);
```

- `probe` 里可用 `I2C_FUNC_SMBUS_BYTE_DATA` 检查适配器能力
- 裸 `i2c_transfer` 在只支持 SMBus 的适配器上会返回 `-EOPNOTSUPP`

### 易被追问

- 面试官问"通信协议用过哪些"：I2C/SPI 是**板级控制通道**，TCP/UDP 是**系统级数据通道**，服务层次不同。

---

## 7. 用户态怎么封装 I2C 设备：IIO 还是字符设备

### 口头答案

两条路径。标准 ADC 优先用 IIO 框架，用户态通过 `/dev/iio:deviceX` 和 sysfs 读采样值，不重复造轮子；但测试设备需要可控、确定的接口，且要和业务流程深度耦合，所以更常见的是自定义字符设备 + ioctl——岗位要的正是"提供测试业务流程 API"。

### 关键点

|  | IIO | 字符设备 + ioctl |
| --- | --- | --- |
| 场景 | 标准 ADC，语义就是"采样" | 与测试流程耦合，要确定性接口 |
| 入口 | `/dev/iio:deviceX`、sysfs | `/dev/jzd_adc` + 命令码 |
| 成本 | 低，框架管缓冲/触发 | 高，自己定义 ABI 并维护 |
| 测试设备 | 加分项 | 主战场 |

```c
/* IIO：标准器件优先 */
indio_dev = devm_iio_device_alloc(&spi->dev, sizeof(*st));
indio_dev->info = &adc_iio_info;      /* read_raw 回调里做 spi_sync */
ret = devm_iio_device_register(&spi->dev, indio_dev);
/* 用户态：cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw */
```

**为什么用 ioctl 不用 read/write**：read/write 是字节流语义，表达不了"配置通道+触发转换+等待完成+读回"这种带方向、带结构体的复合操作；ioctl 命令码自带方向和大小信息。

### 易被追问

- 生产代码中 IIO 也可配合 buffer/trigger 做连续采样；追问时说明"单点控制走 ioctl，批量采集可考虑 IIO buffer"。

---

## 8. `_IOW / _IOR / _IOWR` 三个参数是什么

### 口头答案

这三个宏把"传什么、多大、往哪传、是不是我的"四件事塞进一个 32 位整数。三个参数分别是：魔数（防串台）、命令序号（分发）、数据类型（编译期算长度）；第四个信息方向藏在宏名里。它们不是运行时实参，而是编译期编码进 `cmd`，驱动再从整数里拆出来校验。

### 关键点

```c
#define JZD_IOC_MAGIC 'J'                                        /* 0x4A */
#define JZD_SET_VOLTAGE     _IOW (JZD_IOC_MAGIC, 1, struct jzd_set_voltage)
#define JZD_READ_CHANNEL    _IOWR(JZD_IOC_MAGIC, 2, struct jzd_read_result)
#define JZD_GET_STATUS      _IOR (JZD_IOC_MAGIC, 3, struct jzd_status)
#define JZD_FORCE_READBACK  _IOWR(JZD_IOC_MAGIC, 4, struct jzd_read_result)
```

| 位 | 含义 | 来自 |
| --- | --- | --- |
| bit 31..30 | 方向（0 none / 1 write / 2 read / 3 read+write） | 宏名 `_IOW` 等 |
| bit 29..16 | 参数长度（14 bit，最大 16383） | 第三个参数类型 |
| bit 15..8 | 魔数 | 第一个参数 |
| bit 7..0 | 命令序号 | 第二个参数 |

- **方向以用户程序视角命名**：`_IOW` 是用户往驱动写 → 驱动里 `copy_from_user`
- 第三个参数传**类型名**，不是 `sizeof(...)`：传类型能过 `_IOC_TYPECHECK` 编译期检查；传 `sizeof` 或指针变量会算出 8，恰好掩盖错误
- 实际值：`JZD_SET_VOLTAGE = 0x40084A01`、`JZD_GET_STATUS = 0x800C4A03`

驱动侧校验：

```c
if (_IOC_TYPE(cmd) != JZD_IOC_MAGIC) return -ENOTTY;   /* 不是发给我的 */
if (_IOC_SIZE(cmd) != sizeof(cfg))    return -EINVAL;  /* 版本不匹配 */
```

### 易被追问

- **方向位内核会自动搬数据吗？** 不会，只是描述信息；忘了 `copy_from_user` 数据照样到不了内核。
- **32/64 位兼容？** 结构体只用 `__u32`/`__u16` 固定宽度类型，绝不放 `long` 或指针。
- **序号能改吗？** 发布后不能改也不复用，用户态是编译死的；新增只能追加。
- **大块采样数据？** 别用 ioctl（上限 14 bit 长度），用 read 或 mmap。

---

## 9. `open` 打开的是 `file_operations` 吗

### 口头答案

不是。`open` 打开的是 `/dev/jzd_adc` 这个设备节点；`file_operations` 是静态函数指针表，不会被"打开"。准确因果是：节点关联 `cdev`，`cdev` 挂着 `file_operations`，所以 `open` 最终调到 `.open` 回调。

### 关键点

```text
open("/dev/jzd_adc")
  → inode->i_fop->open = def_chr_fops.open = chrdev_open
  → chrdev_open 按 inode->i_rdev 找到 cdev，替换 filp->f_op = cdev->ops
  → 调用 jzd_fops.open = jzd_open
  → jzd_open 把设备对象存进 filp->private_data
  → 返回 fd（只是进程 fd 表的下标）
```

```c
static int jzd_open(struct inode *inode, struct file *filp)
{
	struct jzd_adc_dev *d = container_of(inode->i_cdev, struct jzd_adc_dev, cdev);
	filp->private_data = d;     /* ioctl 只有 filp，没有 inode */
	return 0;
}
```

- probe 里 `cdev_init` → `cdev_add` → `device_create` 已经把静态链建好，运行时 open 只是走一遍
- 多个进程 open 同一节点产生多个 `struct file`，共享同一张 fops；`dup(fd)` 是多个 fd 指向同一 file

### 易被追问

- **为什么有 `chrdev_open` 这一跳？** VFS 只认 inode，字符设备函数表挂在 cdev 上；它是两者间的适配器。

---

## 10. probe 完成绑定后，open 是干什么的

### 口头答案

要区分两条绑定：**I2C 层面的 client-driver 绑定由核心完成**，probe 是绑定成功后的初始化回调；probe 里另外注册字符设备，建立 `/dev 节点 ↔ inode ↔ cdev ↔ fops` 的静态关联。`open` 不参与任何绑定，只是顺着第二条链把上下文取出来。

### 关键点

```text
i2c-core: of_match 匹配 → 建立 client↔driver 绑定 → 调用 probe
probe:    初始化硬件 + cdev_add + device_create
open:     inode->i_cdev → container_of → jzd_adc_dev → filp->private_data
```

- `probe` 之后所有硬件操作走 `d->client`，**再也不会碰 `i2c_driver`**
- `open` 拿到的是**设备对象实例**，不是"驱动绑定关系"

### 易被追问

- 面试口径："绑定归核心，注册归 probe，open 只取上下文。"

---

## 11. `devm_kzalloc(&client->dev, sizeof(*d), GFP_KERNEL)` 什么意思

### 口头答案

`d` 指向的是刚分配的 `struct jzd_adc_dev`，不是 `client->dev`。第一个参数只是把这次分配**登记到该设备的 devres 链表**，决定生命周期；`sizeof(*d)` 是大小；`GFP_KERNEL` 表示进程上下文可睡眠的普通分配。probe 里的局部指针 `d` 返回即消失，但堆对象一直活到 remove 返回后由 devres 自动释放，不需要手动 `kfree`。

### 关键点

```c
d = devm_kzalloc(&client->dev, sizeof(*d), GFP_KERNEL);
/*  &client->dev → 登记归属；sizeof(*d) → 大小；GFP_KERNEL → 分配方式  */
```

| 持有者 | 用途 |
| --- | --- |
| `client->dev` 的 devres 链表 | 真正决定生命周期 |
| `i2c_set_clientdata(client, d)` | 从 client 反查设备对象 |
| `filp->private_data` | 从 fd 反查设备对象（每次 open 存一份） |

- `kzalloc` 的 `k` 表示清零，`dac_valid[]`、`retry` 等字段不用手动初始化
- `remove` 函数体内 `d` 仍有效；`remove` 返回后内核才遍历 devres 释放
- 三种释放触发：probe 失败回滚、设备解绑、模块卸载
- `suspend/resume` 不释放对象，只需恢复芯片寄存器状态

### 易被追问

- **测试程序还 open 着就卸载驱动？** `filp->private_data` 悬空，生产代码要加 `kref` 或阻塞 remove 直到 fd 关闭。

---

## 12. `adc_dev` 里有 client，client 里又存了 adc_dev，是不是循环引用

### 口头答案

不是所有权环，是两个方向的**查询路径**，都只存地址、不增加引用计数。`d->client` 用来干活（拿 adapter 和地址发传输）；`client->dev.driver_data` 用来在框架回调（如 remove）里从 client 找回 d。释放由 devres 链表决定，不扫描谁指向它。

### 关键点

```c
struct jzd_adc_dev {
	struct i2c_client *client;   /* 前向：操作哪个硬件 */
	struct cdev  cdev;
	...
};
i2c_set_clientdata(client, d);   /* 反向：本质 dev_set_drvdata(&client->dev, d) */
```

- `d` 由 devres 拥有；`client` 由 I2C 核心拥有；两者生命周期绑定，一起销毁
- 这个模式在 USB、platform 驱动里同样普遍

### 易被追问

- 省掉 `d->client`：ioctl 里只剩 d，每次都要绕回去查，没必要。
- 省掉 `i2c_set_clientdata`：`remove(client)` 拿不到 d，只能上全局变量，更乱。

---

## 13. 为什么能从 inode 反推出 adc_dev

### 口头答案

因为 `cdev` 是**嵌在** `jzd_adc_dev` 里的成员，`inode->i_cdev` 指向这个成员；C 结构体成员偏移编译期确定，`container_of` 用成员地址减去偏移量就得到对象首地址。inode 里的 cdev 来自 `cdev_add` 按设备号登记、`chrdev_open` 按 `inode->i_rdev` 查回的映射，整个过程不经过 `i2c_client`。

### 关键点

```text
probe:  alloc_chrdev_region(devno) → cdev_init(&d->cdev) → cdev_add(devno) → device_create(devno)
open:   inode->i_rdev → chrdev_open 查 cdev 哈希表 → inode->i_cdev = &d->cdev
        → container_of(inode->i_cdev, struct jzd_adc_dev, cdev) → d
```

```c
container_of(ptr, type, member)
/* = (type *)((char *)ptr - offsetof(type, member)) */
```

- `open` 原型是 `(struct inode *, struct file *)`，参数里根本没有 client，所以只能走这条路

### 易被追问

- 如果 cdev 是单独分配而非内嵌，`container_of` 就不成立，需要另设查找机制。

---

## 14. 如何设计稳定的用户态 API（拉开差距的四点）

### 口头答案

从四个角度：并发上锁住"配置→等待→读取"完整序列而不是单次寄存器写；错误明确返回 `-EIO`/`-ETIMEDOUT` 让上层决定重试，关键写操作可内置有限次可配置重试；缓存高频查询值但同时提供强制回读防失步；接口语义确定，一个命令码一个动作，参数结构体单位和范围写在头文件里。

### 关键点

**① 锁粒度**

```c
/* 错：只保护寄存器写，msleep 期间别的线程可以插进来改 DAC */
mutex_lock(&d->bus_lock); dac_write(d, code); mutex_unlock(&d->bus_lock);
msleep(10); adc_read(d, ch, &raw);

/* 对：一次完整操作持锁 */
mutex_lock(&d->seq_lock);
ret = dac_write(d, code);
if (!ret) { msleep(d->settle_ms); ret = adc_read(d, ch, &raw); }  /* 时间来自配置 */
mutex_unlock(&d->seq_lock);
```

- ioctl 在进程上下文，`mutex` 可睡眠；中断上下文才用 `spinlock`
- 多颗芯片共用总线要约定统一加锁顺序，否则死锁

**② 缓存与强制回读**

```c
case JZD_GET_DAC_CACHED:                       /* 高频查询不上总线 */
	if (!d->dac_valid[ch]) return -ENODATA;
	return put_user(d->dac_cache[ch], (u32 __user *)arg);

case JZD_FORCE_READBACK:                       /* 校准/防失步 */
	ret = dac_read_reg(d, ch, &hw);
	if (!ret) { d->dac_cache[ch] = hw; d->dac_valid[ch] = true; }
```

**③ 语义确定**

- 一个命令码一个动作；命名 `JZD_SET_VOLTAGE` 而非 `CMD_DO_SOMETHING`
- 头文件写清单位、有效范围、可能返回的 errno；`_IOW/_IOR` 宏定义方向与大小
- `copy_from_user` 失败返回 `-EFAULT`，不半途操作硬件

### 易被追问

- 话术收口："我写的驱动不产生波形，我用内核总线 API 描述硬件意图，再用锁、重试、缓存和明确的 ioctl ABI，把 DAC/ADC 能力变成上层测试程序可靠调用的 API。"

---

## 15. I2C 故障怎么定位

### 口头答案

先用 `i2cdetect`/`i2cget` 在用户态绕开驱动直接读：能读到说明硬件和适配器没问题，是驱动代码问题；读不到就查设备树、供电和原理图。这个分层隔离的思路比直接改驱动重要。

### 关键点

| 现象 | 最可能原因 | 隔离方法 |
| --- | --- | --- |
| 全部 NACK / `-EREMOTEIO` | 地址错（7/8 位混淆）、没供电、还在复位 | `i2cdetect -y 1` |
| 偶发 NACK | 速率过高、上拉弱、线太长 | 降 `clock-frequency`，示波器看边沿 |
| 全 0 / 全 0xFF | `I2C_M_RD` 方向错、寄存器地址宽度错 | `i2cget -y 1 0x48 0x01 b` |
| SDA 永久拉低 | 从机复位中拉死总线 | 补 9 个 SCL 脉冲或硬件复位 |
| probe `-EOPNOTSUPP` | 适配器只支持 SMBus | 改能力检查或用 SMBus API |
| 多线程数据串了 | 业务序列没加锁 | 驱动自己加 mutex（核心层只保单次传输） |

常用命令：`i2cdetect -y 1`、`i2cget`、`i2cset`、`spidev_test`、`dmesg | grep adc`、`strace -e ioctl ./test_app`。

### 易被追问

- 被问 DDS：诚实说"项目里没直接用过"，再补理解——DDS 是发布订阅模型靠 QoS 保证实时性，测试设备里用于上位机与多测试节点的数据分发，和板级确定性访问是不同层的问题。别硬编经历。

---

## 16. 设备树配置要点

### 口头答案

`reg` 写 **7 位地址**，不是左移后的 8 位形式；`clock-frequency` 过高会导致偶发 NACK，尤其线长、上拉弱时；ADC/电源芯片常要求先 enable regulator、再 delay、再读 ID，否则芯片没醒。速率、上拉、时序都是配置问题，不是驱动代码问题。

### 关键点

```dts
&i2c1 {
	status = "okay";
	clock-frequency = <400000>;          /* 400k，有些芯片只稳到 100k */

	adc@48 {
		compatible = "jzd,adc-4ch";
		reg = <0x48>;                    /* 7 位地址！不要写 0x90 */
		vdd-supply = <&reg_3v3>;         /* probe 里 devm_regulator_get + enable */
		vref-microvolt = <2500000>;
		interrupt-parent = <&gpio1>;
		interrupts = <12 IRQ_TYPE_EDGE_FALLING>;
		status = "okay";
	};
};
```

- `reg = <0x90>` 是最经典的低级错误，总线上永远 NACK
- 原理图要能说清上拉电阻、CS、中断脚；寄存器配置值要能说"来自手册第 X 页 Table Y"

---

## 演示工程

完整可编译骨架在 `C:/Users/gaooocon/WorkBuddy/2026-11-26-10-59-57/i2c-demo/`：

| 文件 | 层次 |
| --- | --- |
| `test_app.cpp` | 用户态 C++，`JzdAdc` 类 RAII 管 fd |
| `jzd_adc.h` | 共享 ABI：命令码 + 参数结构体 |
| `jzd_adc_drv.c` | 设备驱动：probe、字符设备、ioctl、mutex、重试、缓存 |
| `i2c_adapter_demo.c` | 适配器层教学骨架（**不要实际加载**） |
| `jzd-adc-overlay.dts` | 硬件描述 |
| `Makefile` | 构建 `.ko` 与 `test_app` |

跑法：`make` → `sudo insmod jzd_adc_drv.ko` → `dmesg | grep jzd` → `./test_app` → `sudo i2cget -y 1 0x48 0x00 b`。

**准备优先级**：ioctl 字符设备封装 > SPI 复合传输 > I2C 分层模型 > 并发/错误/缓存/语义设计。

## 相关笔记

- [[Linux驱动加载与匹配-面试问答]]（insmod 全流程、module_init 与 probe）
- [[概念-嵌入式总线-CAN-CANFD-RS485-SPI-I2C]]（电气特性、时序、总线选型）
- [[概念-SPI总线与四种模式]]（CPOL/CPHA 与实例）
- [[学习-Linux-驱动开发-AD9361-从零到通]]（SPI 实战）
- [[概念-UIO-dev-mem-用户态MMIO访问]]（另一种用户态访问路径）
- [[面试题-目录]] · [[MOC-Linux]]
