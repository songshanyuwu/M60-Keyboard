# 原理图与图纸

## 官方是否公开原理图

Makerdiary 官方**未公开发布 M60 的完整原理图 PDF**。社区中多次有人询问，官方在讨论区中的答复是原理图暂不公开，但可通过驱动源码反推大部分硬件连接关系。

相关讨论：

- [M60 keyboard schematics](https://github.com/orgs/makerdiary/discussions/12)
- [M60 schematic. Interested in hacking in a buzzer. Unused or exposed GPIO?](https://github.com/orgs/makerdiary/discussions/14)
- [More M60 PCBs?](https://github.com/orgs/makerdiary/discussions/29)

## 可从源码确定的硬件信息

虽然没有 PDF，但 [`driver/keyboard/model/m60.py`](../driver/keyboard/model/m60.py:1) 与 CircuitPython 的 `board` 模块暴露了关键连接：

| 功能 | 连接 |
| --- | --- |
| 按键矩阵行 | `R1` ~ `R8` |
| 按键矩阵列 | `C1` ~ `C8` |
| 电池电压采样 | `P0_02`（ADC） |
| RGB LED 驱动 | IS31FL3733，I²C 总线 |
| USB | nRF52840 内置 USB 2.0 全速控制器 |
| 蓝牙天线 | 板载 2.4 GHz PCB 天线 |
| NFC 天线 | 板载 PCB 天线 |

## 核心模块

M60 的主控是一块 **M.2 KEY-E 形态的 nRF52840 模块**，可插拔更换。模块本身即 Makerdiary 的 nRF52840 M.2 模块，其原理图与引脚定义可参考：

- nRF52840 M.2 Module 文档：<https://wiki.makerdiary.com/nrf52840-m2/>
- nRF52840 官方数据手册：Nordic Semiconductor

## PCB 物理参数

| 项目 | 值 |
| --- | --- |
| 尺寸 | 285 mm × 94.6 mm |
| 布局 | 60%（61 键）ANSI |
| 轴位朝向 | 北向（north-facing） |
| 轴体 | Cherry MX 兼容，热插拔座 |
| 外壳兼容 | DZ60 规格 |
| 定位板 | 需 60% ANSI 定位板 |

## 自行获取图纸的途径

1. **社区讨论区**：在 <https://github.com/orgs/makerdiary/discussions> 搜索 `M60 schematic`，或直接发帖询问官方。
2. **实物测绘**：结合 `board` 模块引脚定义与万用表通断测试，可完整还原矩阵走线。
3. **KiCad 社区库**：60% ANSI 键盘的通用 PCB 工程可作为参考，M60 的矩阵拓扑与主流 60% 方案一致。

## 参考

- 官方 Wiki：<https://wiki.makerdiary.com/m60/>
- 驱动源码：<https://github.com/makerdiary/python-keyboard>
- 社区讨论区：<https://github.com/orgs/makerdiary/discussions>