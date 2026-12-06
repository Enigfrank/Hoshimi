# 连接朋友的服务器

玩家只需同版本客户端、PowerShell 7、Hoshimi 的 `scripts/` 文件夹和 [GOST v3 Windows 版](https://github.com/go-gost/gost/releases)，无需自己开服。

## 1. 切换客户端

退出游戏、停止自己电脑上的服务端，然后执行，将游戏路径改为自己的目录：

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'
```

## 2. 开启连接

将第一行改为朋友给的服务器地址，第二行改为自己的 GOST 路径：

```powershell
$serverAddress = '203.0.113.10'
& 'D:\Tools\gost.exe' -L "tcp://127.0.0.1:8080/${serverAddress}:8080" `
    -L "tcp://127.0.0.1:5001/${serverAddress}:5001" `
    -L "udp://127.0.0.1:5001/${serverAddress}:5001"
```

保持窗口开启，手动打开 `AetherGazer.exe`，用私服账号登录。不同玩家使用不同账号名，进度保存在朋友的服务器上。

结束时退出游戏，在 GOST 窗口按 `Ctrl+C`。回官服时按[切回官服](switch-official.md)操作。

## 服主：部署到公网

1. 在 Windows 64 位服务器准备同版本客户端，完成[首次使用](quickstart.md)的准备步骤。
2. 在防火墙和云安全组放行 **TCP 8080、TCP 5001、UDP 5001**；家用网络还需端口转发。
3. 用 `.\hoshimi.exe --no-client` 只开服，将服务器地址发给玩家。

使用自定义端口时，服主告知玩家实际 HTTP、游戏端口和外部映射端口。GOST 命令中的本机端口分别使用服主的 HTTP 和游戏端口，远端端口使用外部映射端口；切换脚本加 `-LocalPort` 填写 HTTP 端口。

登录连接不加密，建议双方使用同一 VPN，并仅向 VPN 网段开放端口。能进大厅但战斗卡住时，重点检查 **UDP 游戏端口**的转发与放行。
