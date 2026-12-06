# 如何上报问题

先查看[常见问题](troubleshooting.md)、[功能与限制](features.md)，并搜索 [GitHub Issues](https://github.com/Enigfrank/Hoshimi/issues) 是否已有相同问题。不同问题分别提交。

## 收集信息

请提供服务端和客户端版本、出问题的玩法或关卡、发生时间、复现步骤、预期与实际结果，以及相关日志或截图。客户端更新后出现问题时，说明是否重新执行过 `prepare`。

在服务端目录用 PowerShell 7 查看版本：

```powershell
.\hoshimi.exe version
```

服务端仍能运行时，**退出游戏并保持服务端运行**，按[导出诊断包](diagnostics.md)操作。诊断包包含服务端、HOOK 和 CrashSight 日志，下载前先检查预览。

无法开服时，复制控制台中的完整报错；窗口一闪而过时，从 PowerShell 7 启动后再收集。需要保存控制台输出可执行：

```powershell
.\hoshimi.exe 2>&1 | Tee-Object -FilePath '.\hoshimi-report.log'
```

先停止已有服务，复现依赖自定义参数时沿用原参数。输出保存到当前目录的 `hoshimi-report.log`。准备或切换失败时，附上当时执行的命令和完整错误。

**分享前检查个人信息。** 日志不会自动脱敏，请遮盖账号、密码、登录凭据等内容；不要上传整个存档、完整配置、客户端目录或切服备份。进度问题先备份，不要为排查直接删档。

## 可复制的上报模板

到[新建 Issue](https://github.com/Enigfrank/Hoshimi/issues/new)填写，标题写清玩法和现象，例如 `[古远虚影] 战斗胜利后无法结算`。无法确认的项目写“未知”。

```markdown
### 环境

- 服务端版本、编译时间：
- 客户端版本：
- Windows、PowerShell 版本：
- 本机或远程连接：
- 最近是否更新客户端、重新执行 prepare：

### 问题

- 玩法、关卡与难度：
- 发生时间、频率：
- 复现步骤：
  1.
  2.
  3.
- 预期结果：
- 实际结果：
- 已尝试的处理：

### 附件

提供已检查的诊断包、相关日志和截图；没有找到日志时请注明。
```
