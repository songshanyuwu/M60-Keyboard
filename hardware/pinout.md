# 引脚与矩阵映射

以下信息提取自驱动源码 [`driver/keyboard/model/m60.py`](../driver/keyboard/model/m60.py:1)。

## 按键矩阵

M60 使用 **8 行 × 8 列** 扫描矩阵（实际使用 61 个交叉点）。

| 项目 | 定义 |
| --- | --- |
| 行引脚 | `R1` ~ `R8`（来自 `board` 模块） |
| 列引脚 | `C1` ~ `C8`（来自 `board` 模块） |
| 扫描方向 | `Matrix.ROW2COL = False`（行→列） |
| 内置加速 | 若固件内置 `matrix` C 模块则优先使用，否则回退到 Python 实现 |

```python
from board import R1, R2, R3, R4, R5, R6, R7, R8, C1, C2, C3, C4, C5, C6, C7, C8

Matrix.ROWS = (R1, R2, R3, R4, R5, R6, R7, R8)
Matrix.COLS = (C1, C2, C3, C4, C5, C6, C7, C8)
Matrix.ROW2COL = False
```

## 键位坐标表（`COORDS`）

`COORDS` 把 `keymap` 中的线性索引映射到矩阵编号，同时也是 LED 索引。

```
# ESC   1   2   3   4   5   6   7   8   9   0   -   =  BACKSPACE
# TAB   Q   W   E   R   T   Y   U   I   O   P   [   ]   |
# CAPS  A   S   D   F   G   H   J   K   L   ;   "      ENTER
#LSHIFT Z   X   C   V   B   N   M   ,   .   /         RSHIFT
# LCTRL LGUI LALT          SPACE         RALT MENU  L1 RCTRL
```

```python
COORDS = (
    0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13,
    27, 26, 25, 24, 23, 22, 21, 20, 19, 18, 17, 16, 15, 14,
    28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39,     40,
    52, 51, 50, 49, 48, 47, 46, 45, 44, 43, 42,         41,
    53, 54, 55,             56,           57, 58, 59, 60
)
```

注意 **Tab 行**与 **Shift 行**的编号方向与物理顺序相反。

## 电池检测

| 项目 | 值 |
| --- | --- |
| 采样引脚 | `microcontroller.pin.P0_02` |
| 采样方式 | `analogio.AnalogIn` |
| 分压比 | 1/2（代码中 `3300 * value >> 15`） |
| 截止电压 | 3100 mV |
| 满电电压 | 4190 mV |
| 查表步进 | 10 mV |

```python
battery_in = analogio.AnalogIn(microcontroller.pin.P0_02)

def battery_level():
    voltage = (3300 * battery_in.value) >> 15
    i = (voltage - BATTERY_LIMIT) // BATTERY_DELTA
    ...
```

`BATTERY_VOLTAGE` 是一张 111 项的电量百分比查找表，把电压线性映射为 0–100% 的 SoC。

## 背光

| 项目 | 值 |
| --- | --- |
| 驱动芯片 | IS31FL3733（IS32FL3733） |
| 接口 | I²C |
| LED 数量 | 64（索引 0–63） |
| 坐标表 | `leds_x`、`leds_y`（用于横向/纵向流光效果） |
| 极坐标表 | `angle`、`distance`（用于风车、黑洞、信标等效果） |

`leds_x` / `leds_y` 把每颗 LED 映射到 0–255 的归一化坐标，动画效果基于此计算。

## 内置灯效

`Backlight.modes` 中定义了 12 种模式：

| 索引 | 名称 | 说明 |
| --- | --- | --- |
| 0 | `off` | 关闭 |
| 1 | `mono` | 单色常亮 |
| 2 | `gradient` | 纵向渐变 |
| 3 | `spectrum` | 全键盘彩虹循环 |
| 4 | `spectrum_x` | 横向彩虹流动 |
| 5 | `spectrum_y` | 纵向彩虹流动 |
| 6 | `elapse` | 按键涟漪（默认） |
| 7 | `broadcast` | 中心向外扩散 |
| 8 | `blackhole` | 中心向内收缩 |
| 9 | `pinwheel` | 风车旋转 |
| 10 | `beacon` | 单信标扫描 |
| 11 | `beacon2` | 双信标扫描 |

默认模式为 6（按键涟漪），但初始化时 `enabled = False`，即出厂默认不点亮。

## 参考

- 驱动源码：<https://github.com/makerdiary/python-keyboard/tree/main/keyboard/model>
- 官方背光文档：<https://wiki.makerdiary.com/m60/backlight/>