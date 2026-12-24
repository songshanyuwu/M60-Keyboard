# 固件升级与恢复出厂

## 进入 Bootloader

两种方式：

1. **键位方式**：按住 `Fn` + `B`（图层 1 中 `B` 绑定 `BOOTLOADER`）。
2. **物理方式**：按住键盘背面的 BOOT 按钮的同时插入 USB 线。

进入后会出现一个名为 `M60BOOT` 的大容量存储盘，将 `.uf2` 固件文件拖入即可完成升级，完成后设备自动重启。

## 升级 CircuitPython 固件

1. 从 [CircuitPython 下载页](https://circuitpython.org/board/makerdiary_m60_keyboard/) 获取 M60 对应的 `.uf2`。
2. 进入 bootloader（见上）。
3. 将 `.uf2` 拖入 `M60BOOT` 盘。
4. 等待自动重启，重新出现 `CIRCUITPY` 盘即完成。

> 升级 CircuitPython 大版本后，`lib/` 下的依赖库（`adafruit_ble` 等）可能需要同步更新，否则 `code.py` 会因导入失败而无法运行。

## 恢复出厂配置

出厂配置备份在 [`firmware-config/code.factory.py`](../firmware-config/code.factory.py:1)。恢复步骤：

```bash
# macOS / Linux
cp firmware-config/code.factory.py /Volumes/CIRCUITPY/code.py

# Windows（假设盘符为 E:）
copy firmware-config\code.factory.py E:\code.py
```

保存后键盘自动重载，即回到出厂键位。

## 备份当前配置

升级固件前建议先备份：

```bash
cp /Volumes/CIRCUITPY/code.py ./code.backup.py
```

## 本机固件信息

| 项目 | 值 |
| --- | --- |
| CircuitPython 版本 | `6.0.0-alpha.1-110-ga7a4315e5` |
| 构建日期 | 2021-01-17 |
| 板级标识 | `Makerdiary M60 Keyboard with nRF52840` |
| 存储容量 | 8.4 MB（FAT12） |

完整启动日志见 [`firmware-config/boot_out.txt`](../firmware-config/boot_out.txt:1)。

## 参考

- 官方固件升级文档（中文）：<https://gitee.com/makerdiary/python-keyboard/wikis/pages>
- CircuitPython 下载：<https://circuitpython.org/downloads>
- 驱动源码：<https://github.com/makerdiary/python-keyboard>