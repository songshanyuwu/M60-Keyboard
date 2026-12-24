# 常见问题（FAQ）

## 键盘突然不工作了

绝大多数情况是 `code.py` 有语法错误或导入失败。键盘本身不会损坏。

**处理**：用另一把键盘打开 `CIRCUITPY/code.py`，修正错误或直接替换为 [`firmware-config/code.factory.py`](../firmware-config/code.factory.py:1) 的内容并保存。

## 找不到 CIRCUITPY 盘

1. 换一根**支持数据传输**的 USB Type-C 线（很多线只供电）。
2. 检查是否处于 bootloader 模式（此时盘名为 `M60BOOT`）。
3. 尝试按住背面 BOOT 键再插线。

## 蓝牙连不上 / 搜不到设备

1. 按 `B` + `1`（长按 `B` 再按 `1`）启动广播，确认 `1` 键下方蓝色 LED 呼吸闪烁。
2. 设备名格式为 `PYKB 1` ~ `PYKB 0`。
3. 若之前配对其他设备，先按 `B` + `Esc` 关闭再重新开启蓝牙。
4. macOS 上若列表里残留旧记录，先在系统设置中"忽略此设备"再重连。

## USB 和蓝牙同时连接时以哪个为准

**USB 优先**。两者同时启用时键盘走 USB 通道。可用 `USB_TOGGLE` 手动关闭 USB。

## 键帽装不上 / 装上有干涉

M60 的 PCB 为**北向轴位（north-facing）**。使用 Cherry MX 原厂高度或矮轴键帽时，需选购南北两侧都带倒角的轴体。参见官方 Issue [#3](https://github.com/makerdiary/python-keyboard/issues/3)。

## 背光不亮 / 无法自定义

官方背光功能仍在完善中，目前只能通过 `dev.backlight` 在宏里手动控制。见 [backlight.md](backlight.md)。

## 电池续航

蓝牙连接状态下整机电流约 160 µA。仅电池供电时可用 `SUSPEND` 键码进入挂起以进一步省电。

## 能改键位吗？需要装驱动吗？

不需要任何驱动或第三方软件。直接编辑 `CIRCUITPY/code.py` 保存即可，键盘会自动重载。见 [configuration.md](configuration.md)。

## 支持多少层？

最多 32 层。默认使用 0–4 层。

## 支持哪些系统？

Windows、macOS、Linux、iOS、Android。

## 外壳能换吗？

可以。M60 PCB 尺寸 285 mm × 94.6 mm，兼容 DZ60 规格外壳。

## 相关链接

- 官方 Wiki：<https://wiki.makerdiary.com/m60/>
- 中文文档：<https://gitee.com/makerdiary/python-keyboard/wikis/pages>
- 社区讨论：<https://github.com/orgs/makerdiary/discussions>
- 问题反馈：<https://github.com/makerdiary/python-keyboard/issues>