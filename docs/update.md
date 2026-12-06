# 更新指南

## 1. 下载新版

从 [GitHub Releases](https://github.com/Enigfrank/Hoshimi/releases) 下载 `Hoshimi-windows-amd64-v[版本号].zip`，先阅读更新说明和客户端要求。

## 2. 停服并备份

退出游戏，在服务端窗口按 `Ctrl+C` 停服，将**整个服务端文件夹**复制到另一处备份。

使用自定义存档、运行文件或切服备份目录时，也要备份这些实际目录，更新后沿用原参数。至少保留 `data/`、`config.json` 和 `runtime/`，详见[备份与恢复](backup.md)。

## 3. 替换程序

把新版解压到另一个文件夹，再将程序、随包 DLL、`scripts/` 和说明文件复制到原目录，覆盖同名文件。

**保留原有 `data/`、`runtime/` 和 `config.json`，不要用 `config.example.json` 覆盖配置。** 仅更新服务端时通常无需重新准备；客户端也更新或发布说明有要求时，按[游戏更新后](troubleshooting.md#游戏更新后)操作。

## 4. 检查并启动

在服务端目录打开 PowerShell 7，执行：

```powershell
.\hoshimi.exe version
.\hoshimi.exe
```

确认版本正确、服务已启动，再用原账号检查角色、货币和进度。

需要回退时先退出游戏并停服，另行保留更新后的文件夹，再恢复升级前的完整备份。**恢复后的进度以备份时为准。**
