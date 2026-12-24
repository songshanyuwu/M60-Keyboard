# 键码参考

`code.py` 中可直接使用的全部键码。完整定义见 [`driver/keyboard/action_code.py`](../driver/keyboard/action_code.py:1)。

## 特殊值

| 名称 | 说明 |
| --- | --- |
| `NO` | 什么都不做 |
| `TRANSPARENT` | 使用下一激活图层的同名键（通常写作 `___`） |

## 蓝牙

| 名称 | 说明 |
| --- | --- |
| `BT0` ~ `BT9` | 切换到蓝牙通道 n（0–9） |
| `BT_TOGGLE` | 开关蓝牙 |

## USB

| 名称 | 说明 |
| --- | --- |
| `USB_TOGGLE` | 开关 USB |

> 通过 USB 连接电脑时 USB 会自动启用。当 USB 与蓝牙同时启用时，**优先使用 USB**。

## 系统

| 名称 | 说明 |
| --- | --- |
| `BOOTLOADER` | 进入键盘 bootloader |
| `HEATMAP` | 生成热力图（TODO，未实现） |
| `SUSPEND` | 挂起，按任意键唤醒 |
| `SHUTDOWN` | 关机，需按 ON/OFF 键重新上电 |

## 图层与修饰键

### 组合修饰键

```python
MODS_KEY(MODS(LCTRL), C)                    # Ctrl + C
MODS_KEY(MODS(LCTRL, LSHIFT), C)            # Ctrl + Shift + C
MODS_KEY(MODS(LCTRL, LSHIFT, LALT), C)      # Ctrl + Shift + Alt + C
```

### 图层切换

| 名称 | 说明 |
| --- | --- |
| `LAYER_TOGGLE(n)` | 切换图层 n（锁定/解锁） |
| `MACRO(n)` | 定义宏 n |

### Tap-key（轻按 / 长按双功能）

| 名称 | 轻按（tap） | 长按（hold） |
| --- | --- | --- |
| `LAYER_TAP(n, key)` | 输出 `key` | 临时激活图层 n |
| `LAYER_TAP_TOGGLE(n)` | 切换图层 n | 临时激活图层 n |
| `LAYER_MODS(n, mods)` | 输出指定修饰键 | 临时激活图层 n |
| `MODS_TAP(mods, key)` | 输出 `key` | 输出指定修饰键 |

示例：

```python
LAYER_TAP(2, D)                        # 轻按 d，长按进图层 2
LAYER_TAP_TOGGLE(1)                    # 轻按锁定图层 1
LAYER_MODS(1, MODS(LCTRL))             # 轻按左 Ctrl，长按进图层 1
MODS_TAP(MODS(RCTRL), ';')             # 轻按 ;，长按右 Ctrl
```

## 应用与媒体键

```python
AUDIO_MUTE
AUDIO_VOL_UP
AUDIO_VOL_DOWN
TRANSPORT_NEXT_TRACK
TRANSPORT_PREV_TRACK
TRANSPORT_STOP
TRANSPORT_STOP_EJECT
TRANSPORT_PLAY_PAUSE

# 启动应用
APPLAUNCH_CC_CONFIG
APPLAUNCH_EMAIL
APPLAUNCH_CALCULATOR
APPLAUNCH_LOCAL_BROWSER

# 应用控制
APPCONTROL_SEARCH
APPCONTROL_HOME
APPCONTROL_BACK
APPCONTROL_FORWARD
APPCONTROL_STOP
APPCONTROL_REFRESH
APPCONTROL_BOOKMARKS

# Bluegiga iWRAP HID 补充（Windows 可能不支持）
APPLAUNCH_LOCK
TRANSPORT_RECORD
TRANSPORT_FAST_FORWARD
TRANSPORT_REWIND
TRANSPORT_EJECT
APPCONTROL_MINIMIZE

# 屏幕亮度（Windows）
DISPLAY_BRIGHTNESS_UP
DISPLAY_BRIGHTNESS_DOWN
```

## 普通按键

```python
# 字母
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z

# 数字
1 2 3 4 5 6 7 8 9 0

# 符号与编辑
ENTER ESCAPE ESC BACKSPACE TAB SPACE
MINUS EQUAL LEFTBRACE RIGHTBRACE BACKSLASH HASHTILDE
SEMICOLON APOSTROPHE QUOTE GRAVE COMMA DOT SLASH
CAPSLOCK CAPS

# 功能键
F1 F2 F3 F4 F5 F6 F7 F8 F9 F10 F11 F12
F13 F14 F15 F16 F17 F18 F19 F20 F21 F22 F23 F24

# 导航
PRINTSCREEN PRTSCN SCROLLLOCK PAUSE INSERT HOME
PAGEUP PGUP DELETE DEL END PAGEDOWN PGDN
RIGHT LEFT DOWN UP

# 小键盘
NUMLOCK KPSLASH KPASTERISK KPMINUS KPPLUS KPENTER
KP1 KP2 KP3 KP4 KP5 KP6 KP7 KP8 KP9 KP0 KPDOT
KPEQUAL KPCOMMA KPLEFTPAREN KPRIGHTPAREN

# 其他
APPLICATION MENU POWER OPEN HELP PROPS SELECT STOP
AGAIN UNDO CUT COPY PASTE FIND MUTE
INT1 INT2 INT3 INT4 INT5 INT6 INT7 INT8 INT9

# 日文/韩文
RO KATAKANAHIRAGANA YEN HENKAN MUHENKAN KPJPCOMMA
LANG1 LANG2 LANG3 LANG4 LANG5 LANG6 LANG7 LANG8 LANG9
HANGEUL HANJA KATAKANA HIRAGANA ZENKAKUHANKAKU

# 修饰键
LEFT_CTRL LEFT_SHIFT LEFT_ALT LEFT_GUI
RIGHT_CTRL RIGHT_SHIFT RIGHT_ALT RIGHT_GUI
LCTRL LSHIFT LALT LGUI RCTRL RSHIFT RALT RGUI
CTRL SHIFT ALT GUI
```

## 参考

- 官方键码文档：<https://wiki.makerdiary.com/m60/keycodes/>