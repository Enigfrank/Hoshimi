# 以后怎么启动

> **非首次游玩，开服只需一行命令！**

---

## 日常极速启动

如果之前已经完成过切换客户端配置，以后每次启动游戏只需打开 **PowerShell 7**：

```powershell
Set-Location 'E:\Hoshimi'
.\hoshimi.exe
```

1. 将路径替换为你自己的服务端目录；
2. 看到终端输出 `Hoshimi 服务已启动` 后，游戏客户端会自动启动并接入；
3. *(旧版本若未自动拉起，手动双击运行游戏根目录下的 `AetherGazer.exe` 即可)*；
4. 游玩过程中请保持服务端黑窗口开启。

---

## 常用操作卡片

- **停止服务**：直接在服务端黑窗口按 `Ctrl+C` 即可退出（不会强杀游戏）。
-  **只开服，不拉起游戏**：
  ```powershell
  .\hoshimi.exe --no-client
  ```
  *(长期关闭自动拉起可参考 [进阶设置](advanced.md#修改端口或文件位置) 修改 `config.json`)*。
- **查看当前版本**：
  ```powershell
  .\hoshimi.exe version
  ```