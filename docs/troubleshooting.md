# 常见问题

| 提示或现象 | 处理方法 |
|---|---|
| 找不到 `hoshimi.exe` | 按[首次使用第 1 步](quickstart.md#_1-在-github-下载)下载并解压 Windows 发布包，不要下载源码 |
| 缺少运行文件、配置或协议表 | 按[首次使用第 3 步](quickstart.md#_3-准备运行文件)执行 `prepare` |
| 没有陪伴服权限，无法下载资源 | 按[无陪伴服账号教程](no-companion-account.md)放入资源清单并准备 |
| 缺少 `AetherGazer.exe` 或 `tolua.dll` | 核对游戏目录，用官方启动器完成基础安装或修复 |
| 缺少 `AssetHash_Info.bytes` | 按[资源清单下载步骤](no-companion-account.md#_2-下载并放入资源清单)放入匹配的清单 |
| 客户端、清单或运行文件版本不一致 | 停服，安装匹配的客户端后重新准备，不要手动修改版本号 |
| 缺少 `scripts64` 或资源校验失败 | 退出游戏并停服，重新执行 `prepare --download-missing --client-dir '游戏目录'` |
| 下载中断或按了 `Ctrl+C` | 重跑同一命令继续下载 |
| 下载返回 HTTP 403、404 | 核对版本和网络，保留完整错误；官方已下架的资源无法补齐 |
| 首次加载场景等待较久 | 查看服务端下载进度，保持服务端开启，等资源下载完成 |
| 下载反复重来，或提示 `Access is denied` | 退出游戏、停服并更新服务端后重试，先保留已下载的文件 |
| 检测到中文路径 | 按提示迁移到不含中文的目录，并更新配置中的路径 |
| 准备时“拒绝访问” | 停服并关闭占用 `runtime` 的程序，再重试 |
| 端口被占用 | 关闭重复的服务端或 GOST，核对端口设置，默认 HTTP 8080、游戏 5001 |
| 切换时提示游戏未退出、缺少官服或 SDK 备份 | 退出游戏后重试；缺少原文件时先用官方启动器修复 |
| 修改 hosts 需要管理员权限 | 用管理员身份打开 PowerShell 7，重新执行切换命令 |
| 提示系统代理已启用 | 关闭系统代理，再切换 |
| 账号或密码错误 | 核对密码，已有账号不会因为输入新密码而重新注册 |
| 能进大厅，战斗卡住 | 检查 UDP 游戏端口的转发与放行，默认 UDP 5001 |

仍无法解决时，按[问题上报指南](reporting.md)提供完整报错、版本和复现步骤。没有生成日志时，复制控制台提示即可。

## 游戏更新后

退出游戏、停止服务端后，重新执行：

```powershell
.\hoshimi.exe prepare --download-missing --client-dir 'D:\Games\AetherGazer'
```

准备成功后再开服；已有完整资源、仅离线准备时可去掉 `--download-missing`。

切换脚本提示 SDK 备份版本不匹配时，先用官方启动器修复，再指定新的备份目录：

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer' -StateDir 'D:\HoshimiBackups\v2'
```

以后切回官服也要使用同一个 `-StateDir`，不要覆盖旧备份。

## 血条或鼠标视角异常

退出游戏，在服务端目录执行：

```powershell
.\scripts\repair-battle-controls.ps1
```

脚本会备份设置并显示位置。需要恢复时加上 `-Restore '备份文件完整路径'`。
