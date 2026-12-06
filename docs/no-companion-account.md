# 无陪伴服账号游玩教程

没有陪伴服账号、无法下载游戏内资源时，可以放入项目提供的资源清单，再准备并切换本地服，无需登录官服。

以下以同一台电脑运行服务端和游戏为例，所有命令在 **PowerShell 7** 中执行。将 `<Hoshimi目录>` 替换为包含 `hoshimi.exe` 的目录，将 `<客户端目录>` 替换为包含 `AetherGazer.exe` 的游戏目录；保留引号，路径不要包含中文。

## 1. 准备客户端和服务端

- 用官方启动器完成 Windows 64 位 PC 客户端的基础安装。
- 从 [GitHub Releases](https://github.com/Enigfrank/Hoshimi/releases) 下载支持当前客户端的 `Hoshimi-windows-amd64-v[版本号].zip` 并解压。
- 安装 [PowerShell 7](https://github.com/PowerShell/PowerShell/releases)，保持联网并预留资源下载空间。

按需下载需要 Hoshimi **0.0.9 或更新版本**，全量预下载需要 **0.0.10 或更新版本**。已有完整资源时可直接按[首次使用](quickstart.md)操作。

## 2. 下载并放入资源清单

先退出游戏和官方启动器，并停止 Hoshimi。

1. 打开项目的 [AssetHash_Info.bytes](https://github.com/Enigfrank/Hoshimi/blob/main/AssetHash_Info.bytes)，点击 **Download raw file（下载原始文件）**。
2. 保持文件名为 `AssetHash_Info.bytes`，不要保存为网页或增加 `.txt` 后缀。
3. 备份客户端目录中的同名文件，再将下载文件放到：

   ```text
   <客户端目录>\AetherGazer_Data\StreamingAssets\Windows\AssetHash_Info.bytes
   ```

当前清单对应应用版本 **307**、资源版 **332（v5.3.6）**。请使用匹配的基础客户端，不要修改清单版本号。仅放入清单不能代替客户端安装。

## 3. 无需官服登录补齐资源

保持游戏关闭，执行：

```powershell
Set-Location '<Hoshimi目录>'
.\hoshimi.exe prepare --download-missing --client-dir '<客户端目录>'
```

默认只下载必要资源，其余在游玩时自动下载。想提前下载当前清单内的全部资源，可改为：

```powershell
.\hoshimi.exe prepare --download-missing --all --client-dir '<客户端目录>'
```

全量下载包含所有语言语音，通常需要数十 GB 空间。中断后重跑同一命令即可继续；官方已下架的资源无法补齐，下载资源也不会开放尚未支持的玩法。

**出现“准备完成”后再继续。** 服务端目录应生成 `runtime` 和 `config.json`；保留默认的 `resource_mode: "proxy"`，以便游玩时下载缺失资源。

## 4. 切换私服并启动 Hoshimi

先切换，再开服：

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir '<客户端目录>'
.\hoshimi.exe
```

确认第一条命令显示“已切换：本地服”后才执行第二条。提示需要管理员权限时，用管理员身份打开 PowerShell 7 重试。保留切换时生成的 `data/client-switch/` 备份。

## 5. 登录私服，等待资源自动下载

按首次启动提示操作，看到“`Hoshimi 服务已启动`”后等待游戏打开；旧版未自动打开时，手动运行 `AetherGazer.exe`。

选择 **密码登录**，“手机号”填写私服账号名，输入单独设置的密码。账号不存在时自动注册，已有账号需要密码正确。

首次进入场景或加载模型、语音时可能需要等待下载，请保持服务端窗口开启。客户端更新后需退出游戏、停服并重新准备。下载报错或无法登录时，查看[常见问题](troubleshooting.md)；仍无法解决再按[问题上报指南](reporting.md)反馈。
