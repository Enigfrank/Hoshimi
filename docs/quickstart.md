# 首次使用

以下命令均在 **PowerShell 7** 中执行。示例中 `E:\Hoshimi` 是服务端目录，`D:\Games\AetherGazer` 是包含 `AetherGazer.exe` 的游戏目录，请改为自己的路径，路径不要包含中文。

## 1. 在 GitHub 下载

从 [GitHub Releases](https://github.com/Enigfrank/Hoshimi/releases) 下载支持当前客户端的 `Hoshimi-windows-amd64-v[版本号].zip` 并解压。目录中应有 `hoshimi.exe` 和 `scripts` 文件夹。

## 2. 准备好客户端和 PowerShell 7

- 用官方启动器完成 Windows 64 位 PC 客户端的基础安装，无需先登录官服。
- 安装 [PowerShell 7](https://github.com/PowerShell/PowerShell/releases)。可用 `$PSVersionTable.PSVersion` 确认主版本号为 `7`。
- 没有陪伴服账号或缺少资源清单时，先按[资源清单下载步骤](no-companion-account.md#_2-下载并放入资源清单)放入清单。

## 3. 准备运行文件

退出游戏和启动器，保持联网，执行：

```powershell
Set-Location 'E:\Hoshimi'
.\hoshimi.exe prepare --download-missing --client-dir 'D:\Games\AetherGazer'
```

出现“准备完成”，服务端目录生成 `runtime` 和 `config.json` 后再继续。正常只需准备一次，客户端更新后需重新执行。

默认只下载必要资源，其余在游玩时下载。Hoshimi **0.0.10 或更新版本**可追加 `--all` 提前下载全部清单资源，通常需要数十 GB 空间，详见[资源下载](no-companion-account.md#_3-无需官服登录补齐资源)。下载中断后重跑同一命令即可继续；已有完整资源、仅离线重新准备时，可去掉 `--download-missing`。

## 4. 切换客户端

保持游戏关闭，执行：

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'
```

出现“已切换：本地服”后再开服。首次切换会保存官服恢复备份，请保留 `data/client-switch/`。提示需要管理员权限时，用管理员身份打开 PowerShell 7 重试。

## 5. 启动 Hoshimi，进入游戏

```powershell
.\hoshimi.exe
```

首次启动按提示回车继续；[可选使用统计](advanced.md#可选使用统计)只有输入 `y` 才开启，回车默认关闭。

出现“`Hoshimi 服务已启动`”后等待游戏打开。支持自动启动的版本会同时保存[客户端日志](diagnostics.md#手动查找日志)；旧版未自动打开时，手动运行 `AetherGazer.exe`。

1. 在游戏中选择 **密码登录**。
2. “手机号”填写你要使用的**私服账号名**，输入单独设置的密码。
3. 登录；账号不存在时自动注册，已有账号需要密码正确。

普通新号为客户端最大等级，初始体力 100，货币和材料为零。想体验满配可使用 `Developer` 账号，首次登录设置该账号密码；也可使用 [GM 指令](gm.md)。

游玩时保持服务端窗口开启，首次加载缺失资源可能需要等待下载。按 `Ctrl+C` 停服，游戏不会随之关闭。
