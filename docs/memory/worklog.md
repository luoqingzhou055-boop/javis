# 工作日志

本文件只追加事实性工作记录。验证命令和结果保持简短；大段输出留在具体任务环境中。

## 2026-12-19

### Git 与远端仓库

- 检查 `E:\javei`：最初只有 `.git`，没有本地文件、提交或远端，因此确认先前的 `git init` 没有造成冲突。
- 将 `origin` 设置为 `https://github.com/luoqingzhou055-boop/javis.git`。
- 诊断 Git 经本机代理访问 GitHub 时出现 TLS 握手失败；在仓库内设置 `http.sslBackend=openssl` 后读取远端成功。
- 拉取远端 `main`，创建跟踪 `origin/main` 的本地 `main`。仓库基线提交为 `8a29c08 Initial commit`，当时只跟踪 `README.md`。
- 验证：`git status --short --branch` 显示 `main...origin/main`，工作区干净。

### ESP32-S3 与小智机器人背景

- 用户目标是制作小智机器人，并说明主控方向为 ESP32-S3。
- 一次设备检查发现 `USB-SERIAL CH340 (COM9)`，驱动状态正常且端口可以打开；这只是连接证据，不是开发板型号或芯片型号的完整证明。
- 用户已接触 Flash Download Tool，但尚未确认本地工具版本、安装路径、兼容固件和小智固件烧录方案。
- 当前没有执行烧录、擦除、接线或固件修改。

### 分层记忆制度

- 新增 `AGENTS.md`，约定安全边界、验证要求、Git 规则和记忆维护流程。
- 新增 `docs/memory/` 下的规则、项目事实、决策、工作日志和当前交接，并在根目录 `README.md` 增加入口。

### 提交并推送

- 将 `AGENTS.md`、分层记忆文档和 `README.md` 入口作为提交 `2a2ff7e`（`docs: add agent rules and layered memory handoff`）提交。
- 成功推送到 `origin/main`，远端分支从 `8a29c08` 更新到 `2a2ff7e`。
- 验证：本地 `HEAD` 与 `origin/main` 指向同一提交，工作区干净。

### Chrome 只读核对小智材料

- 用户先在 Chrome 中打开三个拼多多商品页，再要求通过 Chrome 查看。使用 Chrome 扩展提供的用户标签页只读接口绑定原标签页，未新建、导航、点击、滚动或关闭用户页面。
- 通过可访问性文本、页面文本和商品图片，核对到商品编号：显示屏 `996045827844`、开发板 `887902416718`、音频模块 `914321461968`。
- 显示屏为 2.4 寸 ST7789 SPI、`240×320`、仅 3.3V；开发板页面标识为 `ESP32-S3-N16R8` DevKitC-1 风格核心板；音频模块为 LMD2718 数字麦克风加 NS4168 I2S 功放，另有 1.25mm 喇叭插座，VCC 标称 3.3～5V。
- 发现音频模块麦克风接口只有 `CLK` 和 `DATA`，不能按常见三线 I2S 麦克风直接套用通用固件。
- 以只读 HTTP 将当前 `78/xiaozhi-esp32` `main` 源码压缩包读入内存检查，未落盘。源码提交 `8b51b123bcbc4bd7877f5fcab326fb774bff4f78` 的通用 `bread-compact-wifi-lcd` 使用普通 `NoAudioCodecSimplex`；源码同时存在 `NoAudioCodecSimplexPdm`，但未找到与这套通用开发板、屏幕和音频模块完全对应的现成板型。
- 将详细硬件事实写入 `project.md`，将固件路线约束写入 `decisions.md`，并重写 `handoff.md`。仍待实物识别、确认订单 SKU 和完成引脚/固件验证；没有烧录、擦除、接线或安装软件。

### 烧录准备状态复查

- 2026-12-19 复查串口和即插即用设备：`COM1`～`COM8` 中仅见 ELTIMA 虚拟串口及蓝牙串口，已无历史 `CH340/COM9`，说明检查当时开发板未连接电脑。
- 检查 `python -m esptool version` 返回 `No module named esptool`，当前未安装 `esptool`。
- 本次仍未安装软件、打开串口、连接音频模块或写入芯片；下一步先等待或请用户连接开发板，再识别芯片与存储信息。

### 烧录工具与小智发布核验

- 只读检查用户给出的路径，确认 `flash_download_tool_3.9.11.exe` 存在；未启动工具。
- 核对官方 `v2.6.0` 稳定发布：200 个资产中包含 `v2.6.0_bread-compact-wifi-lcd.zip`、`v2.6.0_taiji-pi-s3-pdm.zip` 等。
- 在内存中读取两个候选压缩包：均只含 `merged-binary.bin`；未解压落盘。源码核对显示 `bread-compact-wifi-lcd` 对应 ST7789 `240×320` 和普通三线 I2S 麦克风；`taiji-pi-s3-pdm` 对应 ST77916 `360×360` QSPI 和不同 GPIO，不能当作本硬件现成固件。
- 阅读官方入门面包板与烧录文档，确认标准面包板示例使用 INMP441 + MAX98357A；完整 S3 合并镜像通常写 `0x0`，但必须先确认具体包与板型。当前只记录为候选基线，尚未写入芯片。

### 在线编译与网页烧录核验

- 阅读小智官方中英文文档，确认 `https://xiaozhi.me/console/firmware-builder` 是官方社区的小智控制台在线编译与网页烧录入口；服务器编译后可直接通过桌面 Chrome/Edge 的 Web Serial 烧录，支持目录内既有板型时无需本地 ESP-IDF 或 Flash Download Tool。
- 文档同时明确：只有当前编译目录列出的板型可直接选择；改变引脚或未收录的自定义硬件必须走独立适配，不能选择近似板型。本项目组合尚无精确现成板型，因此该入口目前不能直接生成兼容 LMD2718 PDM 麦克风的最终包。
- 未登录控制台、未创建编译任务、未打开浏览器串口或执行网页烧录。

### 实物识别、源码适配与首版构建

- 用户重新连接开发板后，系统再次识别 `USB-SERIAL CH340 (COM9)`。
- 在 `.venv-esptool` 安装 `esptool 4.8.1`，只读执行芯片与 Flash 识别：ESP32-S3 QFN56 修订版 v0.2、16MB Flash、8MB 片上 PSRAM、40MHz 晶振；首次 `chip_id` 只读探测使板子复位，未写 Flash。
- 浅克隆官方 `78/xiaozhi-esp32` 稳定标签 `v2.6.0`（提交 `4de00aed740595a8713b01f8332b9b2cf30685bc`）到 `vendor/xiaozhi-esp32`，在本地分支 `javis/esp32s3-st7789-pdm` 修改板级配置。
- 适配内容：报告板型/构建名改为 `javis-s3-st7789-pdm`；LMD2718 使用 `NoAudioCodecSimplexPdm`，`CLK=GPIO5`、`DATA=GPIO6`；NS4168 使用 `BCLK=GPIO15`、`LRCK=GPIO16`、`DOUT=GPIO7`；保留 ST7789 SPI 的 GPIO47/21/40/45/41/42。
- `python scripts/build.py --list-boards --json` 已识别定制板型。上游 `test_build.py` 在系统 Python 3.9/Windows 下运行 84 项时出现 5 项测试临时目录清理错误，未据此声称全套通过；正式构建改用 ESP-IDF Python 3.12 并已成功。
- 克隆 ESP-IDF `release/v6.1` 及其子模块到 `vendor/esp-idf`；用 `uv` 准备 Python 3.12，执行 `install.ps1 esp32s3`，工具链和 Python 环境安装到 `.tools/espressif`。首次激活误用系统 Python 3.9 后在编译前失败，调整进程 PATH 后恢复。
- 使用 `scripts/build.py bread-compact-wifi-lcd --name javis-s3-st7789-pdm --language zh-CN --wake-word nihaoxiaozhi --zip` 成功完成 2251 个目标的编译、链接、合并和打包。固件报告为 `javis-s3-st7789-pdm`，使用 16MB Flash、八角 PSRAM、240MHz CPU、中文和“你好小智”唤醒词。
- `esptool image-info` 验证应用镜像为 ESP32-S3、16MB Flash、80MHz、DIO，校验和及验证哈希有效；应用大小 `0x2838d0`，最小应用分区剩余约 36%。
- 合并镜像 `build/merged-binary.bin` 为 9,603,229 字节，SHA-256 `A75447B8867C6742664F7B9376D58E39152119FA8BA14E0F2A04B66AE056AF84`；ZIP 为 2,414,450 字节，SHA-256 `D5F061199C0245EB544D36A110AEF5C272EF5669303B455BD76E7306870FE87A`，根目录只有 `merged-binary.bin`。
- 将产物复制到 `firmware/artifacts/`（Git 忽略），将可复现说明写入 `firmware/README.md`，将源码差异保存为 `firmware/patches/0001-javis-s3-st7789-pdm.patch`；反向 `git apply --check` 已验证补丁与工作树一致。
- 这一阶段只读探测并完成构建；没有烧录、擦除、打开外设电源或修改芯片内容。

### 用户授权烧录与启动验证

- 用户明确回复“都可以，请你进行烧录”。烧录前再次确认 `COM9` 存在、实物为 ESP32-S3/8MB PSRAM、合并镜像大小 9,603,229 字节且 SHA-256 匹配。
- 第一次 `write_flash` 调用因 `esptool 4.8.1` 要求 `default_reset/hard_reset` 下划线参数，在参数解析阶段退出，没有连接或写入芯片；改为正确参数后重试。
- 使用 `.venv-esptool` 的 `esptool 4.8.1`，以 460800 波特率、DIO/80MHz/16MB 配置向 `COM9` 的 `0x0` 写入合并镜像。工具擦除 `0x00000000`～`0x00928fff`，70.3 秒写出 9,603,232 字节，摘要校验和二次 readback 校验均成功，随后硬复位。
- 通过串口 115200 波特率捕获 10 秒启动日志：新 bootloader 从 Flash 启动；检测八角 PSRAM 8MB、80MHz；CPU 240MHz；报告板型 `javis-s3-st7789-pdm`；LCD/LVGL 和 PDM simplex 音频驱动完成软件初始化；应用进入 `wifi_configuring` 并启动配网 AP。
- 捕获日志中出现上游非致命警告 `Emoji not found: robot_2`，未阻止启动。未接显示屏、扬声器和麦克风，因此这些日志只证明软件初始化与启动，不证明外设接线或实际声光功能成功。
- 更新项目状态：首版固件已写入并验证启动；下一阶段必须在断电状态下按 `firmware/README.md` 接线，再做外设实测。

### 首次外设与串口复检

- 用户反馈显示屏曾点亮后暂时不亮；电脑当时未发现 `COM9`，未能立即读取日志。随后用户将板子重新接到电脑，`COM9` 恢复。
- 用户报告屏幕已正常显示，但语音模块暂无反应。只读串口复检（复位后读取 12 秒）显示设备已连接用户保存的 Wi‑Fi并完成激活，从 `activating` 进入 `idle`；具体网络名和地址不记录。
- 日志确认 `NoAudioCodec: Simplex channels created`、`AudioCodec: Audio codec started`，AfeAudioEngine 加载 `wn9_nihaoxiaozhi_tts`，完成输入/输出启用并打印唤醒提示；未看到音频驱动初始化或编码错误。屏幕已实际点亮，硬件麦克风/扬声器仍未验证。

### 音频供电根因与最终验收

- 用户确认 `CLK/DATA` 接线正确，但语音仍无反应；固件红灯常亮符合 `kDeviceStateListening` 且 `voice_detected_ == false` 的状态逻辑，说明未从麦克风得到有效人声。
- 查询器件资料与独立实机验收项目 `jobkkk-qqq/ESP32_xiaozhi_boards` 的 `lmd2718-ns4168` 板型：LMD2718 为 PDM 麦克风、NS4168 为 I2S 功放，该验收方案使用 `NoAudioCodecSimplexPdm` 并要求模块 `VCC=3V3`，没有采纳卖家页的 5V 建议。
- 将模块 `VCC` 从 `5Vin` 改接开发板 `3V3`、保留当前信号线后，用户确认整机可以正常使用，证明当前专用固件、PDM/I2S GPIO 映射和音频驱动有效。根因范围收敛到音频模块供电电压/供电路径，不支持把问题归因于网络或固件缺失。
- 最终接法固定为 `VCC→3V3`；没有重新编译或烧录，未修改网络凭据。用户确认正常使用属于实测证据，但本轮没有记录具体对话日志。

### 用户要求的工具与源码大清理

- 用户明确要求删除本次会话由代理安装的构建工具和下载的源码。清理前列出精确路径和体积：`.venv-esptool` 约 0.03GB、`.tools` 约 6.31GB、`vendor/xiaozhi-esp32` 约 1.09GB、`vendor/esp-idf` 约 0.66GB；另有 `uv` 管理的 Python 3.12 约 62.6MB。
- 使用 `uv python uninstall cpython-3.12.16-windows-x86_64-none` 卸载本次安装的 Python 3.12 及 `.local/bin` 启动别名，保留用户原有 Python 3.9.7/3.9.13。
- 删除 `.venv-esptool`、`.tools`、`vendor/xiaozhi-esp32`、`vendor/esp-idf` 和空的 `vendor`，并删除 `C:\Users\pomegg\AppData\Roaming\uv`、`C:\Users\pomegg\AppData\Local\uv` 下的本次残留。首轮删除因 `.git` 只读对象被 Windows 拒绝，清除这些克隆文件的只读属性后删除成功。
- 核验所有目标路径均不存在，项目内共释放约 8.1GB。用户原先安装的 Flash Download Tool、项目文档、`firmware/README.md`、适配补丁以及 `firmware/artifacts/` 下的 ZIP/合并镜像均保留。共享 pip 缓存和原有 Python 环境未清理。
- 设备已烧录并运行的固件不依赖这些本地工具，继续正常工作；以后若要重新编译需重新下载源码和 ESP-IDF，若要重新烧录仍可使用保留的 Flash Download Tool。
- 用户追问是否清理干净后进行二次只读审计，发现首轮漏掉 `C:\Users\pomegg\AppData\Local\espressif` 的 ComponentManager Cache：11,115 个文件，约 739.8MB，创建时间与本项目第一次构建一致。另发现共享 pip wheel 缓存中有本次下载的 esptool 4.8.1/5.7.0，以及 `%TEMP%` 下 10 个由本次测试、配置和 pip 生成的文件/空目录。
- 第二轮删除上述 Espressif 组件缓存、执行 `pip cache remove esptool` 删除两个指定 wheel，并精确删除 10 个已确认临时项。复查所有本次安装路径、对应临时项和 esptool wheel 均不存在。
- 共享 `AppData\Local\pip\cache\http` 页面缓存仍保留：清理后 `pip cache info` 显示约 56.2MB、35 个 HTTP 文件；它可能混有其他项目历史数据，故未擅自清空。项目文档、固件备份和用户原有 Flash Download Tool/Python 是明确保留项。
- 用户再次要求检查遗漏后进行第三轮审计，发现 `C:\Users\pomegg\.local\bin` 是本次 `uv` 创建的空目录，以及 `AppData\Local\pip\cache\http-v2` 是本次首次 pip 安装时新创建的缓存（442 个文件，约 20.91MB）。确认创建时间与归属后删除二者；`.local` 父目录创建于 2026-09，pip `http` 旧缓存创建于 2023，均保留。
- 第三轮最终复查：工作区和用户目录无源码/工具目录，`.local` 下无 uv/python3.12/esptool/idf 匹配，临时目录无匹配项，命令路径无 uv/esptool/idf.py/cmake/ninja，用户与系统环境变量及 PATH 无 IDF/Espressif/UV 配置，pip 无 esptool wheel。剩余 pip `http` 53.60MB、自检及旧 wheels 目录均有 2023 年创建时间，属于清理前原有共享缓存。
- 用户随后明确要求删除 ZIP 备份。删除 `firmware/artifacts/javis-s3-st7789-pdm-v2.6.0.zip` 并核验不存在；同目录 `javis-s3-st7789-pdm-v2.6.0-merged.bin` 保留。该动作只涉及项目 ZIP，没有删除原有 Flash Download Tool、原有 Python 或共享 pip 缓存。
