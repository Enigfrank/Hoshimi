# 以后怎么启动

打开 PowerShell 7，执行：

```powershell
Set-Location 'E:\Hoshimi'
.\hoshimi.exe
```

将路径改为自己的服务端目录。客户端仍处于本地服时，无需重复切换。

出现“服务已启动”后等待游戏打开；旧版未自动打开时，手动运行 `AetherGazer.exe`。游玩期间保持服务端窗口开启。

- **停止服务：** 在服务端窗口按 `Ctrl+C`，游戏需自行关闭。
- **只开服：** 运行 `.\hoshimi.exe --no-client`；长期关闭自动启动可参考[进阶设置](advanced.md#修改端口或文件位置)。
- **查看版本：** 运行 `.\hoshimi.exe version`。
