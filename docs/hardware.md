# 硬件规格与芯片方案

## 概述

M60 是 Makerdiary 推出的 60% 机械键盘，采用 **M.2 KEY-E 形态的核心模块 + 底板** 的可更换架构。核心模块可单独更换或升级，底板负责按键矩阵与背光。

## 规格参数

| 项目 | 参数 |
| --- | --- |
| 型号 | M60 Keyboard |
| 核心模块 | nRF52840，M.2 KEY-E 封装 |
| 无线 | Bluetooth Low Energy 5.0、NFC |
| USB | Type-C |
| 布局 | 60%（61 键） |
| 热插拔 | 支持 |
| 轴体 | Cherry MX 兼容 |
| 背光 | 64 颗 RGB LED，IS32FL3733 驱动 |
| 电池接口 | JST 1.25 mm 3-Pin |
| 天线 | 2.4 GHz PCB 天线、NFC PCB 天线（均为板载） |
| 尺寸 | 285 mm × 94.6 mm（兼容 DZ60 外壳） |
| 回报率 | 6KRO |
| 功耗 | 蓝牙连接约 160 µA |

## 主控芯片：nRF52840

| 项目 | 参数 |
| --- | --- |
| 内核 | Arm Cortex-M4F |
| 主频 | 64 MHz |
| RAM | 256 KB |
| 内部 Flash | 1 MB |
| 外部 Flash | 8 MB QSPI |
| 无线 | BLE 5.0、NFC、802.15.4 |
| 封装 | M.2 KEY-E 模块 |

nRF52840 的 USB 2.0 全速控制器让键盘可以同时枚举为 **HID 设备 + 大容量存储设备**，这正是"编辑 `code.py` 即改键位"能力的硬件基础。

## 背光驱动芯片：IS32FL3733

| 项目 | 参数 |
| --- | --- |
| 厂商 | ISSI（Lumissil） |
| 类型 | 矩阵式 LED 驱动 |
| 接口 | I²C |
| 驱动能力 | 12 × 16 矩阵，最多 192 颗 LED |
| 本机使用 | 64 颗 RGB LED |

驱动实现见 [`driver/keyboard/model/is32fl3733.py`](../driver/keyboard/model/is32fl3733.py:1)。

## 固件平台

| 项目 | 内容 |
| --- | --- |
| 运行时 | Adafruit CircuitPython |
| 本机版本 | `6.0.0-alpha.1-110-ga7a4315e5`（2021-01-17 构建） |
| 板级标识 | `Makerdiary M60 Keyboard with nRF52840` |
| 挂载盘符 | `CIRCUITPY`（FAT12，8.4 MB） |
| VID / PID | `0x2886` / `0xF002` |
| 序列号 | `1E33FB02B6490337` |

启动日志原文见 [`firmware-config/boot_out.txt`](../firmware-config/boot_out.txt:1)。

## 硬件注意事项

- **轴体朝向为北向（north-facing）**。若使用 Cherry MX 原厂高度或矮轴键帽，需选购南北两侧均带倒角的轴体，否则会与键帽干涉。参见官方 Issue [#3](https://github.com/makerdiary/python-keyboard/issues/3)。
- 电池接口为 JST 1.25 mm 3-Pin，仅电池供电时可使用 `SUSPEND` 键码进入休眠。
- 外壳兼容 DZ60 规格，可直接替换市售 60% 外壳。

## 参考

- 官方规格页：<https://wiki.makerdiary.com/m60/>
- 芯片数据手册：nRF52840 Product Specification（Nordic Semiconductor）