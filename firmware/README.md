# 小智机器人固件适配

最后更新：2026-12-19

## 当前结果

已基于上游 `78/xiaozhi-esp32` 稳定标签 `v2.6.0`（提交
`4de00aed740595a8713b01f8332b9b2cf30685bc`）完成第一次本地构建。

- 板型目录：`vendor/xiaozhi-esp32/main/boards/bread-compact-wifi-lcd`
- 固件报告板型：`javis-s3-st7789-pdm`
- 构建分支：`javis/esp32s3-st7789-pdm`
- 语言：`zh-CN`
- 唤醒词：`wn9_nihaoxiaozhi_tts`（“你好小智”）
- 状态：编译、链接、合并镜像和 ZIP 打包成功；已烧录、校验并启动；用户确认屏幕、网络和语音交互可以正常使用。

2026-12-19 通过 `esptool 4.8.1` 只读识别到的实物为：

- ESP32-S3，QFN56，芯片修订版 v0.2
- 16MB Flash，eFuse 设定为 3.3V、quad
- 片上 8MB PSRAM
- 当时端口为 `COM9`（每次重新连接后都应再次确认）

## 本项目引脚表

这张表与下面保存的源码修改一致。接线或改线前必须先断开全部电源。

### ST7789 显示屏

显示屏模块的 `SDA` 是 SPI 的 MOSI，不是 I2C 数据线。显示屏只允许 3.3V 供电。

| 显示屏引脚 | ESP32-S3 |
| --- | --- |
| `GND` | `GND` |
| `3V3` | `3V3` |
| `SCL` / `SCLK` | `GPIO21` |
| `SDA` / `MOSI` | `GPIO47` |
| `RES` / `RESET` | `GPIO45` |
| `DC` | `GPIO40` |
| `CS` | `GPIO41` |
| `BLK` | `GPIO42` |

### LMD2718 + NS4168 音频模块

`SDA` / `SDATA` 是功放的 I2S 数据输入，不是 I2C。

| 音频模块引脚 | ESP32-S3 | 说明 |
| --- | --- | --- |
| `CLK` | `GPIO5` | ESP32-S3 输出 PDM 时钟 |
| `DATA` | `GPIO6` | 麦克风数据输入到 ESP32-S3 |
| `LRCLK` | `GPIO16` | I2S 左右声道帧时钟 |
| `BCLK` | `GPIO15` | I2S 位时钟 |
| `SDA` / `SDATA` | `GPIO7` | ESP32-S3 向 NS4168 输出音频数据 |
| `VCC` | 板载 `3V3` | 已验收的官方配对项目要求接 3.3V；卖家页虽称可接 5V，但依赖板载稳压且未核验。首次测试应使用小音量，不要把排针上的 `GPIO5` 当成电源 |
| `GND` | `GND` | 所有电源和模块必须共地 |

LMD2718 的 PDM 分类已由器件资料、商品接口和独立实机验收的
`lmd2718-ns4168` 板型共同确认；该板型同样使用
`NoAudioCodecSimplexPdm`。当前仍要验证本项目的供电、引脚和焊接。

## 固件修改

保留上游的 ST7789 `240×320`、SPI 引脚、USB 串口、BOOT 按键和 RGB LED 配置，
将音频实现改为：

- 麦克风：`NoAudioCodecSimplexPdm`，`CLK=GPIO5`，`DATA=GPIO6`
- 扬声器：NS4168 I2S，`BCLK=GPIO15`，`LRCK=GPIO16`，`DOUT=GPIO7`

完整补丁保存在
[`patches/0001-javis-s3-st7789-pdm.patch`](patches/0001-javis-s3-st7789-pdm.patch)。

## 构建环境（已清理）

2026-12-19 用户要求清理后，以下曾用于构建的大体积目录及通过 `uv`
安装的 Python 3.12 已删除。本机当前不能直接重新编译，但固件备份和
源码补丁仍在；需要重新构建时必须重新下载相同版本并应用补丁。

- 小智源码：`vendor/xiaozhi-esp32`
- ESP-IDF：`vendor/esp-idf`，`release/v6.1`
- 工具链与 Python 环境：`.tools/espressif`
- esptool 虚拟环境：`.venv-esptool`

重新搭建上述环境后，原来的 PowerShell 构建命令为：

```powershell
$env:IDF_TOOLS_PATH = 'E:\javei\.tools\espressif'
$env:PATH = 'E:\javei\.tools\espressif\python_env\idf6.1_py3.12_env\Scripts;' + $env:PATH
. 'E:\javei\vendor\esp-idf\export.ps1'
Set-Location 'E:\javei\vendor\xiaozhi-esp32'
python scripts/build.py bread-compact-wifi-lcd `
  --name javis-s3-st7789-pdm `
  --language zh-CN `
  --wake-word nihaoxiaozhi `
  --zip
```

## 生成产物

- 合并镜像：[`artifacts/javis-s3-st7789-pdm-v2.6.0-merged.bin`](artifacts/javis-s3-st7789-pdm-v2.6.0-merged.bin)
  - 大小：9,603,229 字节
  - SHA-256：`A75447B8867C6742664F7B9376D58E39152119FA8BA14E0F2A04B66AE056AF84`
- ZIP 备份已按用户要求删除；当前只保留可直接烧录的合并镜像，项目文档和补丁仍可用于以后重新打包。

这是 ESP32-S3 的完整合并镜像，按构建工具的 `flash_args` 从 `0x0` 写入。
2026-12-19 已经使用 `esptool 4.8.1` 将其烧录到 `COM9` 的 `0x0`，二次读回校验
一致并成功启动。以后若重新写入，仍须再次确认端口、镜像哈希和用户授权。
Flash Download Tool 可选择
`ESP32-S3`、`Develop`、`UART`，波特率可用 `460800`，加载合并镜像并把地址设为
`0x0`；不要勾选会改变镜像参数的选项。

## 实测结论

- 显示屏由用户确认已正常显示。
- 设备可以连接已保存的 Wi‑Fi、完成激活并进入待机。
- 音频模块初接 `5Vin` 时麦克风没有有效数据，红灯停在监听状态且不响应；改接 `3V3` 后用户确认整机可正常使用。
- 最终有效供电是 `VCC→3V3`。该模块在本项目中不要接回 `5Vin`；输出音量足够时没有必要为追求更大功率冒险。
- 当前固件是面向这套材料定制的包，不会出现在 `xiaozhi.me` 的在线板型目录中。重新烧录连续合并镜像会覆盖 NVS 和已有配网设置。
