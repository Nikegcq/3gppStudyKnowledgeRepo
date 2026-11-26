---
type: moc
tags: [RF, 射频, 硬件]
created: 2026-09-03
updated: 2026-11-05
status: active
---

# MOC：射频

射频与空口物理链路的主题地图。

## 进行中

- 2026 Q4 双主线项目 · 主线 B（**RFIC 使用：控制面调参 → UG-570 → libiio 收数 → L1/O-RAN 映射**）：[[计划-2026Q4-双主线学习-O-DU-L1与嵌入式系统]]

## RFIC 芯片

- [[MOC-RFIC]]：**芯片家族入口**，一颗芯片一个子目录（当前已收录 AD9361：链路图 / dB 与码值 / 增益控制 / RSSI / 调试边界 / Linux 驱动）

## 收发信机链路

- 发射/接收架构、上下变频
- [[概念-Mixer与IQ-图解步骤]]：**先读这个**——零中频 I/Q 框图、天线→混频→镜像→I/Q→LPF
- [[概念-Mixer变频与镜像频率]]：进阶公式与 AD9361 对照
- 功放、低噪放、滤波器、混频器
- ADC / DAC 与模拟前端接口
- [[概念-射频采样率-RFSoC与AD9361]]：n78 100 MHz 载波 → 122.88 Msps；为什么 RFSoC 用 GSPS 直采、为什么一颗器件里有两类 ADC、为什么 DAC 比 ADC 更快（对照 AD9361 的 61.44 MSPS）

## 时钟与频率合成

- [[概念-锁相环PLL与VCO]]：PLL 五块电路、VCO 压控与失稳原因、整数/小数 N；对照 AD9361 BBPLL 频字与 `REG_BBPLL` 分频
- [[概念-ADC与Delta-Sigma入门]]：ADC 类型、过采样与噪声整形、AD9361 三阶 CT-ΔΣ 与 `0x200` 偏置表、采样率三层概念
- [[概念-ADC采样量化与SAR]]：ADC 参数（LSB/ENOB/DNL/INL/抖动）→ 采样·量化·编码流程 → 三种量化算法（Flash 并行 / SAR 二分 / ΔΣ 过采样）

## 关键指标

- EVM、ACLR、灵敏度、邻道抑制
- 增益/功率控制与校准补偿

## 与 L1 的接口

- 时频同步、IQ 数据接口
- DDC/DUC 与数字预失真（DPD）概念

## 驱动与软件栈

- [[概念-物理层射频驱动全景]]：RFIC 内核驱动 → FPGA/JESD 数据面 → 用户态框架（libiio/UHD/SoapySDR）→ RAN radio 后端
- [[概念-SPI总线与四种模式]]：SPI 信号、CPOL×CPHA 四模式、DT `spi-cpha`、与 AD9361 控制面关系
- 实例：[[学习-Linux-驱动开发-AD9361-从dtsi到驱动调用流程]]（Pluto/AD9361）
- [[资源-AD9361-寄存器文档]]：UG-570 + Datasheet + no-OS/Linux 寄存器头文件索引

## 规范速查

- 3GPP TS 38.104（gNB 射频）
- 3GPP TS 38.101（UE 射频）

## 相关

- [[领域-L1物理层]]
- [[MOC-FPGA]]（数字侧实现）
