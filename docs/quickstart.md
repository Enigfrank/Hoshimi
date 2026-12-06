# 首次使用

>  **预计耗时**：5 ~ 10 分钟  
>  **前置要求**：请使用 **PowerShell 7 (`pwsh`)**。所有命令中的路径请替换为你电脑上的真实路径，**路径中绝对不能包含中文字符**！

---

## 极速通关步骤卡片

```text
[1. 下载解压]  [2. 环境就绪]  [3. 准备运行文件]  [4. 切换客户端]  [5. 开服畅玩]
```

---

## 1. 下载服务端

前往 [GitHub Releases](https://github.com/Enigfrank/Hoshimi/releases)，找到对应版本的发布包：
- 下载文件名类似于：`Hoshimi-windows-amd64-v[版本号].zip`
- 解压到不含中文的目录（例如 `E:\Hoshimi`）。解压后目录下应能看到 `hoshimi.exe` 和 `scripts/` 文件夹。

---

## 2. 准备客户端与环境

1. **官方客户端**：使用官方启动器完成 PC 客户端（Windows 64位）的基础安装，**不需要提前登录官服**。
2. **PowerShell 7**：从微软官方安装 [PowerShell 7](https://github.com/PowerShell/PowerShell/releases)。在终端运行 `$PSVersionTable.PSVersion`，确认版本号为 7.x。
3. **没有陪伴服账号？**：如果你没有陪伴服账号无法更新游戏资源，先参考 [无陪伴服账号游玩教程](no-companion-account.md#_2-下载并放入资源清单) 把清单放入客户端。

---

## 3. 准备服务端运行文件（核心一步）

退出游戏和官方启动器，保持网络连接。在 PowerShell 7 中执行：

```powershell
Set-Location 'E:\Hoshimi'
.\hoshimi.exe prepare --download-missing --client-dir 'D:\Games\AetherGazer'
```

> [!NOTE]
> - **命令作用**：从客户端提取 Lua 并自动补齐必要配置。
> - **完成标志**：终端显示 **“准备完成”**，并且服务端目录下成功生成了 `runtime` 和 `config.json` 文件夹/文件。
> - **进阶参数**：
>   - 想要一次性下载所有语言语音和剧情视频？追加 `--all` 参数（需要数十 GB 磁盘空间）。
>   - 如果中途网络中断报错？重新跑一遍该命令即可断点续传。
>   - 已经下好了完整资源、仅离线重做？去掉 `--download-missing`。

---

## 4. 切换客户端到本地服

保持游戏客户端关闭，在 PowerShell 7 中执行切服脚本：

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'
```

- 看到终端输出 **“已切换：本地服”** 后再进行下一步。
- 首次切换会自动在 `data/client-switch/` 保存官服还原备份，请妥善保管该文件夹！
-  若提示权限不足，请右键选择「以管理员身份运行」打开 PowerShell 7 重新执行。

---

## 5. 启动 Hoshimi 并开玩！

在服务端目录下直接启动：

```powershell
.\hoshimi.exe
```

1. **首次启动交互**：按回车继续；使用统计默认直接回车即可关闭（输入 `y` 才会开启）。
2. **自动拉起游戏**：当看到终端输出 `Hoshimi 服务已启动` 后，程序会自动启动深空之眼并注入日志扩展！*(旧版本若未自动打开，可手动双击 `AetherGazer.exe`)*。
3. **游戏内登录**：
   - 登录方式选择 **「密码登录」**；
   - “手机号”一栏填写你自定义的**私服账号名**（随意输入英文/数字）；
   - 输入你设定的密码（新账号直接输入即自动注册并记住该密码）。

> [!TIP]
> - **全角色与全养成**：新注册账号初始货币为 0。如果想直接满配体验，可以直接登录账号名 `Developer`（首次输入密码即完成绑定），或者在世界聊天发送 [GM 指令](gm.md)！
> - **怎么退出**：在服务端黑窗口按 `Ctrl+C` 即可安全停服（游戏进程不会被强杀）。