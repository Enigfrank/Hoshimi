# Hoshimi

> **非官方游戏模拟服务端**  
> 适合本地单人体验、数据研究及熟人联机测试。

---

## 核心信息导航

- **程序下载**：前往 [GitHub Releases](https://github.com/Enigfrank/Hoshimi/releases)，下载最新版的 `Hoshimi-windows-amd64-v[版本号].zip`。
- **在线文档**：[Hoshimi 文档中心](https://hoshimi.ecso.top)（新手推荐直奔 [首次使用安装教程](https://hoshimi.ecso.top/#/quickstart)）。
- **开源仓库**：[Hoshimi-Public 开源代码库](https://github.com/Enigfrank/Hoshimi-Public)。
- **没有官服账号？**：按 [无陪伴服账号游玩教程](https://hoshimi.ecso.top/#/no-companion-account) 放入资源清单，支持免登录直接补齐资源；支持执行 `prepare --download-missing --all` 一键预下载主清单及全语言语音、剧情与音视频。
- **运行环境**：
  - Windows 64 位操作系统；
  - 已用官方启动器完成基础安装的 PC 客户端；
  - [PowerShell 7](https://github.com/PowerShell/PowerShell/releases)；
  -  **严正提醒**：服务端与游戏路径千万不要包含任何中文字符！
- **更新前必看**：更新版本前务必先退出游戏、停止服务端，并完整备份 `data/`、`config.json` 与 `runtime/`。
- **问题反馈**：遇到异常请先阅读 [问题上报指南](REPORTING.md)，再提交 [GitHub Issue](https://github.com/Enigfrank/Hoshimi/issues)。

>  交流与反馈：[点击加入 QQ 交流群](https://qm.qq.com/q/qXXTrw69Mc) ｜ 完整教程 Markdown 源码位于 [docs/ 目录](docs/README.md)

---

## 可选使用统计

首次开服会单独询问是否允许设备使用统计，**只有输入 `y` 才开启，直接回车默认关闭**。

- **统计目的**：通过 Umami Cloud 收集必要指标，帮助开发者了解系统稳定性与错误分布。
- **收集内容**：项目专属 HWID 哈希、启动会话时间、服务端与 Go 版本、Windows 版本、CPU 架构及逻辑核心数、启动结果和耗时、运行时长、固定错误类别计数及服务进程资源占用。同一设备可跨启动关联。
- **隐私保护**：**绝不上传**原始硬件编号、游戏账号、密码、存档、聊天记录、照片、完整日志或本机路径。请求使用占位 IP（第三方接收服务在网络连接层仍可接触来源 IP）。
- **开关方法**：
  - **永久关闭**：在 `config.json` 中设置 `"telemetry_enabled": false`；
  - **单次关闭**：启动时追加参数 `hoshimi.exe --no-telemetry`。
- **无感运行**：关闭统计或无法连接统计平台均不影响游戏，没有联网启动限制。详细字段及统计口径见 [进阶设置 - 使用统计说明](docs/advanced.md#可选使用统计)。

---

> [!NOTE]
> 本项目与游戏官方无关联。源码与发布许可协议见 [LICENSE](LICENSE)，第三方开源声明见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。