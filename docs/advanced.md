# 进阶设置

## 无需官服登录补齐资源

准备命令、全量下载和资源清单放置方法见[无陪伴服账号游玩教程](no-companion-account.md)。保持默认 `resource_mode: "proxy"`，缺少的资源会在游玩时自动下载；首次加载可能较慢。

下载中断后重新执行同一命令即可继续。`resource-cache/` 是资源缓存，不是账号进度；停服后可删除，但之后可能重新下载。官方已下架的资源无法补齐。

## 誓约照片（仅同机）

游戏和服务端需在同一台电脑、同一 Windows 用户下运行。停服后，在服务端目录执行：

```powershell
.\scripts\enable-photo-upload.ps1 -Mode Enable
```

脚本会备份配置、添加本机证书信任并开启照片上传。执行后重新启动服务端、登录游戏。默认需要端口 `443` 空闲；照片保存在 `data/photos/`，备份时一并保留。

关闭并恢复原设置：

```powershell
.\scripts\enable-photo-upload.ps1 -Mode Disable
```

证书有效期一年，过期后先恢复再重新启用。若提示配置或证书已被修改，请按提示处理，不要强行覆盖。

## 可选使用统计

首次开服单独询问，仅输入 `y` 才开启，回车默认关闭，可随时更改。数据发送给 Umami Cloud，包括设备标识的哈希、系统与服务端版本、启动结果、运行时长、服务进程资源占用及错误次数。同一设备可跨启动关联，接收服务也能接触连接来源 IP。

不上传原始硬件编号、游戏账号、密码、存档、聊天、照片、完整日志或本机路径。关闭统计或统计发送失败不影响开服和游玩。

- **持续关闭：** 停服后在现有 `config.json` 中将 `telemetry_enabled` 改为 `false`，再启动。不要覆盖整个配置。
- **仅本次关闭：** 运行 `.\hoshimi.exe --no-telemetry`。
- **重新开启：** 将 `telemetry_enabled` 改为 `true`，启动时按提示确认。

## 修改端口或文件位置

停服后编辑 `config.json`，修改后重启。默认配置位于 EXE 旁；使用 `--home` 时位于指定目录。格式可参考 `config.example.json`，不要用示例文件覆盖已有配置。

| 设置 | 用途 |
|---|---|
| `client_dir` | 游戏目录，准备时自动保存 |
| `auto_launch_client` | 是否自动启动游戏，默认 `true`；仅开服或远程部署设为 `false` |
| `http_port` | 登录和 GM 网页端口，默认 `8080` |
| `game_port` | 游戏端口，默认 `5001`，需同时放行 TCP 和 UDP |
| `resource_mode` | 默认 `proxy`，由服务端下载缺失资源；`direct` 由游戏直接下载 |

改 HTTP 端口后，GM 网址使用新端口，切换客户端时加上 `-LocalPort 新端口`。远程玩家还需更新[转发设置](remote.md)。如果设置过环境变量，它会优先于配置文件。

常用启动参数：

| 参数 | 用途 |
|---|---|
| `--no-client` | 只开服，不自动启动游戏 |
| `--no-log` | 关闭服务端文件日志，客户端日志仍保存 |
| `--log-dir 'E:\Hoshimi Logs'` | 更改日志目录，建议使用完整路径 |
| `--home 'E:\HoshimiData'` | 指定配置与存档目录 |
| `--runtime-dir 'E:\HoshimiRuntime'` | 指定运行文件目录 |

例如只开服：`.\hoshimi.exe --no-client`。使用 `serve` 子命令时，参数放在它后面，如 `.\hoshimi.exe serve --no-client`。日志位置和导出方法见[导出诊断包](diagnostics.md)。
