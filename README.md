# M60 Keyboard

Makerdiary M60 60% 机械键盘的完整资料库：硬件规格、芯片方案、PCB 图纸、键位布局、CircuitPython 驱动与固件配置。

M60 是一款 **热插拔 60% 键盘**，支持 **USB + BLE 5.0 + RGB 背光**，核心特点是**键盘本身就是一块 USB 存储盘**，直接编辑其中的 `code.py` 即可实时重映射按键、编写宏，无需安装任何驱动或第三方软件。

---

## 目录结构

```
M60-Keyboard/
├── README.md                    本文件
├── docs/                        文档
│   ├── hardware.md              硬件规格与芯片方案
│   ├── layout.md                键位布局与图层说明
│   ├── led-index.md             RGB LED 索引表
│   ├── keycodes.md              全部可用键码参考
│   ├── configuration.md         配置指南（keymap / 宏 / Tap-key / 结对键）
│   ├── backlight.md             背光 API 与示例
│   ├── firmware-upgrade.md      固件升级与恢复出厂
│   └── faq.md                   常见问题
├── hardware/                    硬件资料
│   ├── schematic.md             PCB 原理图说明与获取途径
│   └── pinout.md                引脚与矩阵映射
├── driver/                      键盘驱动库（CircuitPython）
│   └── keyboard/
│       ├── __init__.py          核心：Keyboard 类、图层、Tap-key、宏
│       ├── action_code.py       键码定义表
│       ├── hid.py               USB/BLE HID 报文封装
│       ├── matrix.py            按键矩阵扫描
│       ├── util.py              工具函数
│       └── model/
│           ├── m60.py           M60 板级定义（矩阵引脚、LED 索引）
│           ├── is32fl3733.py    IS32FL3733 LED 驱动芯片
│           ├── backlight.py     背光抽象层
│           └── pitaya_go.py     Pitaya Go 板级定义
└── firmware-config/             本机键盘的实际配置备份
    ├── code.py                  当前生效配置（自定义键位）
    ├── code.factory.py          出厂默认配置
    └── boot_out.txt             启动日志
```

---

## 快速开始

1. 用 USB Type-C 线连接键盘与电脑，系统会挂载一个名为 `CIRCUITPY` 的 U 盘。
2. 用任意编辑器打开 `CIRCUITPY/code.py`，修改 `keymap` 后保存。
3. 键盘检测到文件变化会自动重载，立即生效。

> 若 `code.py` 存在语法错误，键盘会停止工作但**不会损坏硬件**。用另一把键盘修正该文件即可恢复。

---

## 核心特性

| 特性 | 说明 |
| --- | --- |
| 蓝牙 | BLE 5.0，最多配对 10 台设备 |
| 热插拔 | 支持，Cherry MX 兼容轴体 |
| 接口 | USB Type-C |
| 布局 | 标准 60%（61 键） |
| 回报率 | 6KRO |
| 背光 | 64 颗 RGB LED，IS32FL3733 驱动 |
| 系统 | Windows / macOS / Linux / iOS / Android |
| 功耗 | 蓝牙连接时约 160 µA |
| 图层 | 最多 32 层，全键可重映射 |
| 高级功能 | 宏、结对键（Pair-keys）、Tap-key |

---

## 参考资料

- 官方 Wiki（英文）：<https://wiki.makerdiary.com/m60/>
- 官方 Wiki（中文）：<https://gitee.com/makerdiary/python-keyboard/wikis/pages>
- 驱动源码仓库：<https://github.com/makerdiary/python-keyboard>
- 社区讨论区：<https://github.com/orgs/makerdiary/discussions>
- 背光文档：<https://wiki.makerdiary.com/m60/backlight/>

## 许可

驱动库源码版权归 [makerdiary](https://github.com/makerdiary/python-keyboard) 所有，遵循 MIT 许可证。本仓库中的文档与配置备份为个人整理。