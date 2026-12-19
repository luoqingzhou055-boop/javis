# 项目记忆

- 最后更新：2026-12-19
- 项目阶段：小智机器人已烧录并正常使用；按用户要求已清理本地源码与构建工具
- 主要记录：稳定的目标、硬件和环境事实

## 目标

- 项目名：`javis`。
- 仓库简介：AI 助手。
- 当前具体目标：制作一个“小智机器人”。
- 用户背景：初学者，需要清晰的概念解释、小步骤操作和可验证的结果。

## 当前已确认状态

- 2026-12-19 开发板连接到电脑时，系统识别为 `USB-SERIAL CH340 (COM9)`。
- 已用 `esptool 4.8.1` 只读识别实物：ESP32-S3 QFN56 修订版 v0.2、16MB Flash、片上 8MB PSRAM、40MHz 晶振。ESP-IDF 工程按八角 PSRAM 模式构建。
- 曾使用官方稳定版 `v2.6.0`（提交 `4de00aed740595a8713b01f8332b9b2cf30685bc`）建立本项目专用板型 `javis-s3-st7789-pdm`，完成中文固件的本地构建、链接、合并镜像和打包。
- 2026-12-19 用户要求大清理后，`vendor/xiaozhi-esp32`、`vendor/esp-idf`、`.venv-esptool`、`.tools`、用户目录中本次安装的 `uv` Python、`AppData\Local\espressif` 组件管理器缓存、对应 `esptool` wheel 缓存、本项目产生的临时文件、空的 `.local\bin` 及本次新建的 pip `http-v2` 缓存均已删除；当前本机没有可用于重新编译的源码或工具链，但固件备份和适配补丁仍保留。用户/系统环境变量与 PATH 未残留 IDF、Espressif 或 UV 配置。
- 2026-12-19 经用户明确授权，使用 `esptool 4.8.1` 将合并镜像写入 `COM9` 的 `0x0`，写入和二次读回校验成功；芯片原有程序与设置已被覆盖。
- 烧录后板子自动复位并从新固件启动。串口日志确认八角 8MB PSRAM、80MHz、240MHz CPU、板型 SKU、LCD 软件初始化、音频驱动启动及配网 AP 模式。尚未接线，不能据此声称实体显示屏、麦克风或喇叭已经工作。
- 用户接好显示屏后，硬件屏幕已实际点亮。随后只读串口检查确认设备已连接保存的 Wi‑Fi、完成首次激活并进入 `idle`；音频输出/输入、AfeAudioEngine 和“你好小智”唤醒词均已启动，启动阶段没有音频初始化错误。串口日志中的网络名称和地址不得写入仓库。
- 语音模块最初无响应，固件灯状态表明设备已进入监听但 VAD 始终没有检测到人声。将音频模块 `VCC` 从 `5Vin` 改接到 `3V3` 后，用户确认整机可以正常使用；最终有效供电为 `VCC→3V3`，不是卖家页面建议的 `5Vin`。
- 详细引脚、构建方法、产物哈希和待测项以 [firmware/README.md](../../firmware/README.md) 为主记录。

## 硬件事实

| 项目 | 已知信息 | 证据等级 | 备注 |
| --- | --- | --- | --- |
| 开发板商品 | 鹿小班 `ESP32-S3-N16R8` 核心板，`DevKitC-1` 风格，商品编号 `887902416718` | 商品页已核对 | 页面图片有双 Type-C、RST/BOOT 按键、RGB LED |
| 主控与存储 | ESP32-S3 修订版 v0.2，16MB Flash，3.3V quad Flash，片上 8MB PSRAM | 实物已验证 | `esptool` 检测；烧录后的启动日志确认 8MB 八角 PSRAM、80MHz、240MHz CPU |
| USB 转串口与端口 | `USB-SERIAL CH340 (COM9)` | 最近连接时已验证 | 每次重新插拔后都要重新确认端口 |
| 显示屏商品 | 2.4 寸 TFT，ST7789，SPI，`240×320`，可横屏，支持 PWM 背光，已焊排针 | 商品页已核对 | 商品编号 `996045827844` |
| 显示屏电气信息 | 只允许 3.3V 供电；8 针为 `GND`、`SCL`、`RES`、`CS`、`3V3`、`SDA(MOSI)`、`DC`、`BLK` | 商品页已核对 | 无触摸信号；不能接 5V 电源 |
| 音频模块商品 | 鹿小班 `LMD2718 + NS4168` 音频模块，商品编号 `914321461968` | 商品页已核对 | 实际订单 SKU 是否包含图示喇叭仍待用户确认 |
| 音频模块组成 | 板载 LMD2718 两线数字麦克风、NS4168 单声道 I2S 输入 D 类功放、1.25mm 喇叭插座 | 商品页已核对 | 麦克风只有 `CLK`、`DATA`；功放有 `LRCLK`、`BCLK`、`SDA/SDATA` |
| 音频模块供电 | 最终有效且已验证的接法是模块 `VCC` 接开发板 `3V3`、`GND` 共地；卖家页虽称可用 5V，但本项目在 `5Vin` 下麦克风无数据，改 `3V3` 后正常使用 | 本项目实测 + 外部实机资料 | 后续保持 `VCC→3V3`，不要再接回 `5Vin`；输出功率较 5V 低但本项目已够用 |
| 麦克风协议 | LMD2718 为 PDM 数字麦克风，`CLK` 为时钟、`DATA` 为数据；本项目 `CLK=GPIO5`、`DATA=GPIO6` 已正常工作 | 器件资料与实机使用 | 更换 VCC 后整机可正常语音交互，证明当前 PDM 引脚和驱动配置有效 |
| 音频模块装配 | 商品图显示模块焊盘未焊排针 | 商品页已核对 | 接线前要焊排针或导线 |

## 固件事实

- 固件基线：[78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) 稳定标签 `v2.6.0`。
- 上游板型目录：`main/boards/bread-compact-wifi-lcd`。
- 本项目报告板型 ID：`javis-s3-st7789-pdm`，避免冒充上游板型及接收不匹配的官方 OTA。
- 本项目适配曾位于上游源码目录的本地分支 `javis/esp32s3-st7789-pdm`；该克隆已删除，差异保存在补丁中。
- 可重放补丁：[firmware/patches/0001-javis-s3-st7789-pdm.patch](../../firmware/patches/0001-javis-s3-st7789-pdm.patch)。
- 语言为 `zh-CN`；唤醒词为 `wn9_nihaoxiaozhi_tts`（“你好小智”）。
- 显示保留上游 ST7789 SPI `240×320` 配置；音频把普通三线 I2S 麦克风改为 `NoAudioCodecSimplexPdm`，保留 NS4168 的 I2S 播放。

| 功能 | 模块引脚 | ESP32-S3 |
| --- | --- | --- |
| 显示时钟 | `SCL/SCLK` | `GPIO21` |
| 显示数据 | `SDA/MOSI` | `GPIO47` |
| 显示复位 | `RES/RESET` | `GPIO45` |
| 显示数据/命令 | `DC` | `GPIO40` |
| 显示片选 | `CS` | `GPIO41` |
| 显示背光 | `BLK` | `GPIO42` |
| PDM 麦克风时钟 | `CLK` | `GPIO5` |
| PDM 麦克风数据 | `DATA` | `GPIO6` |
| I2S 功放数据 | `SDA/SDATA` | `GPIO7` |
| I2S 位时钟 | `BCLK` | `GPIO15` |
| I2S 帧时钟 | `LRCLK` | `GPIO16` |

- 构建环境曾使用 ESP-IDF `release/v6.1` 实际版本 6.1.1、Python 3.12 和 `.tools/espressif`；这些目录和本次安装的 Python 3.12 已按用户要求删除。
- 当前保留的构建产物：`firmware/artifacts/javis-s3-st7789-pdm-v2.6.0-merged.bin`（9,603,229 字节）。同名 ZIP 备份已按用户 2026-12-19 的明确要求删除。
- 合并镜像哈希：`A75447B8867C6742664F7B9376D58E39152119FA8BA14E0F2A04B66AE056AF84`。
- 这是 ESP32-S3 完整合并镜像，构建工具的地址为 `0x0`。2026-12-19 已在 `COM9` 以 `460800` 波特率写入；工具报告写出 9,603,232 字节并填充到 4 字节边界，耗时 70.3 秒，写入摘要校验和完整二次校验均通过。
- 新固件启动日志显示 `Board: ... SKU=javis-s3-st7789-pdm`、8MB PSRAM、`NoAudioCodec: Simplex channels created`、`AudioCodec: Audio codec started`、LVGL/显示软件初始化成功，最后进入 `wifi_configuring` 并启动配置热点。
- 2026-12-19 后续日志显示设备已连接保存的 Wi‑Fi并完成激活：`Network connected`、`Activation done`、状态 `activating -> idle`；AfeAudioEngine 加载 `wn9_nihaoxiaozhi_tts`，输入为单麦克风 16kHz，随后将输出和输入均启用。最终改接 `VCC→3V3` 后用户确认整机可正常使用。
- 官方在线构建器 `https://xiaozhi.me/console/firmware-builder` 只能直接构建当前目录中已收录的板型。本项目的本地修改不会自动出现在该网站，因此当前定制包应使用 Flash Download Tool 或 `esptool` 离线烧录。
- 用户安装的 Flash Download Tool 为 `3.9.11`，路径 `C:\Users\pomegg\Downloads\flash_download_tool\flash_download_tool\flash_download_tool_3.9.11.exe`；本次实际烧录使用 `esptool`，没有再操作该图形工具。
- 项目独立环境曾安装 `esptool 4.8.1`，现已随 `.venv-esptool` 删除；以后重新烧录可使用仍保留的 Flash Download Tool，或再次准备 `esptool`。

## 仓库与环境

- 远端 `origin`：`https://github.com/luoqingzhou055-boop/javis.git`
- 本地 `main` 跟踪 `origin/main`。
- `.gitignore` 仍排除上游小智源码、ESP-IDF、构建工具和二进制产物的路径，防止以后重新搭建时误提交；这些被排除目录目前均已删除，只有 `firmware/artifacts/` 下的固件备份仍在本地保留。
- 可复现说明见 [firmware/README.md](../../firmware/README.md)。
- 分层记忆规则见 [README.md](README.md)。

## 仍待确认

- 用户实际订单的音频 SKU 是否包含喇叭，以及屏幕、音频模块是否已经到货。
- 是否已按引脚表完成接线；目前没有接线记录或外设带电测试。
- 已由用户确认可以正常使用，包括屏幕、网络和语音交互；仍需确认实际音频 SKU 是否含喇叭，以便后续装壳或备份。
- 若 PDM 录音异常，需要核对 LMD2718 原始数据手册及启用时钟极性、相位或增益调整。
