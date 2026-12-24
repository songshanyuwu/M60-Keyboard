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

## 常用组合键

> 下表对应本仓库 [`firmware-config/code.py`](firmware-config/code.py:1) 中的键位配置。**长按**指按住该键不放（约 0.5 s）再按组合键，**轻按**指快速点按。

### 蓝牙

| 组合 | 功能 |
| --- | --- |
| **长按 `B` + `1` ~ `9` / `0`** | 切换到蓝牙通道 1~9 / 0（设备名 `PYKB 1` ~ `PYKB 0`），并开始广播 |
| **长按 `B` + `Esc`** | 开关蓝牙：已连接则断开，广播中则停止，否则重新开始广播 |

配对步骤：长按 `B` 再按 `1` → 对应按键下方蓝色 LED 呼吸闪烁（广播 60 s）→ 在系统蓝牙列表中搜索 `PYKB 1` 并连接。最多可配对 10 台设备，通道之间互不影响。

### 灯效

| 组合 | 功能 |
| --- | --- |
| **长按 `B` + `Q`** | 切换到下一个灯效（共 12 种，见下表） |
| **长按 `B` + `A`** | 开 / 关背光 |

灯效顺序：`off` → `mono`（单色常亮）→ `gradient`（纵向渐变）→ `spectrum`（彩虹循环）→ `spectrum_x`（横向流动）→ `spectrum_y`（纵向流动）→ `elapse`（按键涟漪，默认）→ `broadcast`（中心扩散）→ `blackhole`（中心收缩）→ `pinwheel`（风车）→ `beacon`（单信标）→ `beacon2`（双信标）。详见 [hardware/pinout.md](hardware/pinout.md:82)。

### USB 与电源

| 组合 | 功能 |
| --- | --- |
| **长按 `B` + `I`** | 开关 USB 通道（USB 与蓝牙同时可用时默认走 USB） |
| **长按 `Fn` + `P`** | `SUSPEND`，仅电池供电时挂起以省电 |
| **长按 `Fn` + `B`** | 进入 bootloader（`M60BOOT` 盘），用于刷固件 |

### 功能层（长按 `Fn`）

| 组合 | 功能 |
| --- | --- |
| **长按 `Fn` + 数字行** | `` ` ``、`F1` ~ `F12`、`DEL` |
| **长按 `Fn` + `W` / `A` / `S` / `D`** | 方向键 `↑` / `←` / `↓` / `→` |
| **长按 `Fn` + `M`** | 触发宏 0，输出当前电量（`battery level is xx%`） |

### 导航层（长按 `D`）

| 组合 | 功能 |
| --- | --- |
| **长按 `D` + `H` / `J` / `K` / `L`** | 方向键 `←` / `↓` / `↑` / `→` |
| **长按 `D` + `U` / `N`** | `PageUp` / `PageDown` |
| **长按 `D` + `[` / `]` / `\`** | 音量 - / 音量 + / 静音 |

### 底行 Tap-key（轻按 / 长按）

| 键 | 轻按 | 长按 |
| --- | --- | --- |
| `;` | `;` | 右 Ctrl |
| `RAlt` | `←` | 右 Alt |
| `RGUI` | `↓` | 右 GUI |
| `Fn`（右） | `↑` | 激活 Fn 层 |
| `RCtrl` | `→` | 右 Ctrl |

### 结对键（同时按下，间隔 < 10 ms）

| 组合 | 功能 |
| --- | --- |
| `J` + `K` | 输出文本宏 #0 |
| `U` + `I` | 输出文本宏 #1 |
| `D` + `B` | 输出电量文本（`battery_level_is_xx%`） |

> 结对键的文本内容在 `code.py` 的 `pairs_handler` 中定义，本仓库已替换为示例文字 `example text #0` / `example text #1`，请按需自行修改。

---

## 参考资料

- 官方 Wiki（英文）：<https://wiki.makerdiary.com/m60/>
- 官方 Wiki（中文）：<https://gitee.com/makerdiary/python-keyboard/wikis/pages>
- 驱动源码仓库：<https://github.com/makerdiary/python-keyboard>
- 社区讨论区：<https://github.com/orgs/makerdiary/discussions>
- 背光文档：<https://wiki.makerdiary.com/m60/backlight/>

## 许可

驱动库源码版权归 [makerdiary](https://github.com/makerdiary/python-keyboard) 所有，遵循 MIT 许可证。本仓库中的文档与配置备份为个人整理。