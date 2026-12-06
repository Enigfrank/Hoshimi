# 无陪伴服账号游玩教程

> **TL;DR（一句话概括）**  
> 没有陪伴服账号或进不去官服下资源？  
> **放清单文件  跑 prepare 补全资源  脚本切私服  进游戏！全程无需官服账号。**

---

## 极速流程卡片

```text
[1. 基础客户端]  [2. 下载并放入清单 bytes]  [3. 自动补齐资源]  [4. 脚本切本地]  [5. 开服畅玩]
```

>  **注意**：命令均在 **PowerShell 7 (`pwsh`)** 中运行。路径中有空格记得用单引号包裹，**路径绝对不要包含中文**！

---

## 1. 准备客户端与服务端

- 用官方启动器下载并完成 PC 客户端（Windows 64位）的基础安装包。
- 前往 [GitHub Releases](https://github.com/Enigfrank/Hoshimi/releases) 下载 `Hoshimi-windows-amd64-v[版本号].zip` 并解压到独立目录。
- 确保电脑联网并预留充足的磁盘空间（按需下载需若干 GB，全量预下载需数十 GB）。

---

## 2. 下载并放入资源清单（关键）

先彻底关闭游戏、官方启动器以及 Hoshimi 服务端。

1. 打开项目的 [AssetHash_Info.bytes 清单链接](https://github.com/Enigfrank/Hoshimi/blob/main/AssetHash_Info.bytes)，点击页面上的 **Download raw file（下载原始文件）**。
2.  **检查文件名**：确保保存的文件名为 `AssetHash_Info.bytes`（切勿存成网页 HTML 或多加 `.txt` 后缀）。
3. 先备份游戏目录里的同名文件，然后把下载的清单覆盖到：
   ```text
   <客户端目录>\AetherGazer_Data\StreamingAssets\Windows\AssetHash_Info.bytes
   ```

> [!NOTE]
> 当前清单对齐应用版本 **307**、资源版本 **332（v5.3.6）**。请搭配匹配的客户端使用，不要手动修改清单版本号。

---

## 3. 免登录自动补齐资源

在 PowerShell 7 中进入 Hoshimi 目录执行：

```powershell
Set-Location 'E:\Hoshimi'
# 方式 A：默认按需下载（省空间、速度快，常用资源先下好，冷门资源进游戏动态加载）
.\hoshimi.exe prepare --download-missing --client-dir 'D:\Games\AetherGazer'
```

```powershell
# 方式 B：全量预下载（一次性把全语音、全模型、活动视频全部下完，需数十 GB 空间）
.\hoshimi.exe prepare --download-missing --all --client-dir 'D:\Games\AetherGazer'
```

- **完成标志**：命令行显示 **“准备完成”**，服务端目录下生成了 `runtime` 和 `config.json`。
- **断点续传**：若网络不稳定中断，直接重新执行相同命令即可继续下载。

---

## 4. 切换私服并启动

```powershell
# 步骤 1：切到本地服
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'

# 步骤 2：启动服务端
.\hoshimi.exe
```

1. 确认第一步输出 **“已切换：本地服”** 后再启动服务端（若提示权限不足，请用管理员身份重开终端）。
2. 启动后看到 `Hoshimi 服务已启动`，等待游戏自动启动（若未拉起，手动双击 `AetherGazer.exe`）。

---

## 5. 登录游戏

1. 选择 **「密码登录」**；
2. 手机号输入你的**私服自定义账号名**，输入新密码直接登录（自动创建账号并绑定）；
3. 首次加载未下载的场景、模型或语音时，游戏可能会出现短暂黑屏或进度条等待，**请保持服务端黑窗口开启，等待资源静默下载完成**。