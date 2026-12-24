# 配置指南

M60 既是 USB HID 设备，也是一块 USB 存储盘。键盘上电后会执行 `CIRCUITPY/code.py`，通过它即可改键位、加宏、定义 Tap-key。

保存 `code.py` 后键盘会自动重载。**若文件有语法错误，键盘会停止工作，但不会损坏硬件**——用另一把键盘修正并保存即可恢复。

## 最小可用配置

```python
from PYKB import *

keyboard = Keyboard()

___ = TRANSPARENT
BOOT = BOOTLOADER
L1 = LAYER_TAP(1)
L2D = LAYER_TAP(2, D)
L3B = LAYER_TAP(3, B)
LSFT4 = LAYER_MODS(4, MODS(LSHIFT))
RSFT4 = LAYER_MODS(4, MODS(RSHIFT))
SCC = MODS_TAP(MODS(RCTRL), ';')

keyboard.keymap = (
    # layer 0
    (
        ESC,   1,   2,   3,   4,   5,   6,   7,   8,   9,   0, '-', '=', BACKSPACE,
        TAB,   Q,   W,   E,   R,   T,   Y,   U,   I,   O,   P, '[', ']', '|',
        CAPS,  A,   S, L2D,   F,   G,   H,   J,   K,   L, SCC, '"',    ENTER,
        LSFT4, Z,   X,   C,   V, L3B,   N,   M, ',', '.', '/',     RSHIFT,
        LCTRL, LGUI, LALT,          SPACE,            MODS_TAP(MODS(RALT), LEFT),
        MODS_TAP(MODS(RGUI), DOWN),  LAYER_TAP(1, UP), MODS_TAP(MODS(RCTRL), RIGHT)
    ),
)

keyboard.verbose = False
keyboard.run()
```

## 键位数量约定

每层为 61 个键码，按物理行分组：

| 行 | 键数 |
| --- | --- |
| 数字行 | 14 |
| Tab 行 | 14 |
| Caps 行 | 13 |
| Shift 行 | 12 |
| 底行 | 8 |

## 常见修改示例

### 1. 交换 Caps 与左 Ctrl

只需在图层 0 中把 `CAPS` 与 `LCTRL` 互换：

```python
        LCTRL,  A,   S, L2D,   F,   G,   H,   J,   K,   L, SCC, '"',    ENTER,
        ...
        CAPS, LGUI, LALT,          SPACE,            RALT, MENU,  L1, RCTRL
```

### 2. 把导航层改到 Caps 上

```python
        LAYER_TAP(2, CAPS),  A,   S,  D,   F,   G,   H,   J,   K,   L, SCC, '"',    ENTER,
```

### 3. 新增一个宏（Fn + Enter 触发宏 1）

在图层 1 的 Caps 行末尾加 `MACRO(1)`：

```python
        ___,LEFT,DOWN,RIGHT,___, ___, ___, ___, ___, ___, ___, ___,    MACRO(1),
```

然后实现 `macro_handler`：

```python
def macro_handler(dev, n, is_down):
    if is_down and n == 1:
        dev.send_text('hello from macro 1\n')
```

### 4. 把 RShift / RGUI / Fn / RCtrl 做成方向键 Tap-key

```python
        LCTRL, LGUI, LALT,          SPACE,     RALT,
        MODS_TAP(MODS(RGUI), LEFT), LAYER_TAP(1, DOWN), MODS_TAP(MODS(RCTRL), RIGHT)
```

## 宏（Macro）

宏通过 `MACRO(n)` 绑定到键位，由 `macro_handler(dev, n, is_down)` 处理，`is_down` 区分按下与释放。

### 启动 Windows 计算器

```python
def macro_handler(dev, n, is_down):
    if is_down and n == 0:
        dev.send(GUI, R)
        time.sleep(0.1)
        dev.send_text('calc\n')
```

### 自动打字（读取键盘自身存储中的文件）

```python
def macro_handler(dev, n, is_down):
    if is_down and n == 0:
        with open('code.py', 'r') as f:
            for line in f:
                dev.send_text(line)
```

### 连续重复输入直到按下其他键

```python
def macro_handler(dev, n, is_down):
    if n == 0 and not is_down:
        t = time.time()
        dt = 0.01
        while dev.scan() < 2:
            if time.time() > t:
                dev.send_text('hello, world\n')
                t += dt
```

## 结对键（Pair-keys）

同时按下两个键（间隔 < 10 ms）触发 `pairs_handler(dev, n)`。与宏不同，结对键**没有释放事件**。

```python
# 索引见 docs/led-index.md；J=35, K=36, U=20, I=19
keyboard.pairs = [{35, 36}, {20, 19}]

def pairs_handler(dev, n):
    dev.send_text('You just triggered pair keys #{}\n'.format(n))

keyboard.pairs_handler = pairs_handler
```

## `dev` 对象可用方法

| 方法 | 说明 |
| --- | --- |
| `dev.send(*names)` | 按下并释放指定键 |
| `dev.press(*names)` | 按下指定键 |
| `dev.release(*names)` | 释放指定键 |
| `dev.send_text(text)` | 逐字符输出文本 |
| `dev.send_consumer(...)` | 发送媒体/消费类控制键 |
| `dev.scan()` | 返回当前扫描状态 |
| `dev.wait(...)` | 等待 |
| `dev.suspend()` | 挂起 |
| `dev.backlight` | 背光对象，见 [backlight.md](backlight.md) |

## 参考

- 官方配置指南：<https://wiki.makerdiary.com/m60/configuration/>
- 官方宏文档：<https://wiki.makerdiary.com/m60/macro/>
- 官方结对键文档：<https://wiki.makerdiary.com/m60/pair-keys/>