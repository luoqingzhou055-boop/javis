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
