# 背光（RGB）

M60 板载 **64 颗可编程 RGB LED**，由 IS32FL3733 通过 I²C 驱动。官方仍在完善背光功能，在此之前可通过 `macro_handler` 手动控制。

## API

`dev.backlight` 提供以下方法：

| 方法 | 说明 |
| --- | --- |
| `update()` | 将缓冲区同步到 LED |
| `pixel(i, r, g, b)` | 设置第 `i` 颗 LED 的颜色（0–255） |
| `set_brightness(value)` | 设置全局亮度（0–255） |

## 基础示例

按下宏键时第 9 颗 LED 变红，松开变绿：

```python
def macro_handler(dev, n, is_down):
    if is_down:
        dev.backlight.pixel(9, 0xff, 0, 0)
    else:
        dev.backlight.pixel(9, 0, 0xff, 0)
    dev.backlight.update()
```

## 整键盘填充

```python
def fill(dev, r, g, b):
    for i in range(64):
        dev.backlight.pixel(i, r, g, b)
    dev.backlight.update()
```

## 亮度调节

```python
dev.backlight.set_brightness(64)   # 约 25% 亮度
dev.backlight.update()
```

## LED 索引

索引与物理按键一一对应，详见 [led-index.md](led-index.md)。注意 Tab 行与 Shift 行的索引是**从右向左**递增的。

## 驱动实现

| 文件 | 作用 |
| --- | --- |
| [`model/is32fl3733.py`](../driver/keyboard/model/is32fl3733.py:1) | LED 驱动芯片底层寄存器操作 |
| [`model/backlight.py`](../driver/keyboard/model/backlight.py:1) | 背光抽象层，提供 `pixel` / `update` / `set_brightness` |
| [`model/m60.py`](../driver/keyboard/model/m60.py:1) | M60 板级定义，含 LED 数量与 I²C 引脚 |

## 参考

- 官方背光文档：<https://wiki.makerdiary.com/m60/backlight/>
- IS32FL3733 数据手册：Lumissil Microsystems