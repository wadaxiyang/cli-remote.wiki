**[简体中文 · 命令速查](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH)　|　[English · Command reference](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN)**

在中心机登录厂商 CLI，在工作机打开项目。使用 Paseo 时，工作机就是运行 Paseo Daemon 的机器。

Sign in to the vendor CLIs on the **center**. Open projects on the **worker**. With Paseo, the machine running Paseo Daemon is the worker.

| 简体中文 | English |
| --- | --- |
| [首次部署 · 连接中心机](https://github.com/wadaxiyang/cli-remote/wiki/Getting-Started-ZH) | [Install and connect a worker](https://github.com/wadaxiyang/cli-remote/wiki/Getting-Started-EN) |
| [命令速查 · 参数与运行位置](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH) | [Commands, flags and where to run them](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN) |
| [常见问题 · 诊断和恢复](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-ZH) | [Troubleshooting and recovery](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-EN) |

### 升级 · Upgrading

先更新中心机 Lite 和 Claude Code `2.1.354`，再同步工作机和 Paseo 插件。用 `cli-remote models cc --refresh` 查看 Opus 5.6 与 Sonnet 5.6 是否可选。插件在聊天底部显示 Codex 上游重试和 SSH 重连进度。

Update Lite and Claude Code `2.1.354` on the center, then sync the worker and update the Paseo plugin. Run `cli-remote models cc --refresh` to check for Opus 5.6 and Sonnet 5.6. The chat footer shows Codex retries and SSH reconnects.

### 常用操作 · Frequent tasks

| 操作 / Task | 命令 / Command | 位置 / Run on |
| --- | --- | --- |
| 查看绑定 / Check the binding | `cli-remote status` | 两端 / Either |
| 检查环境 / Diagnose | `cli-remote doctor` | 两端 / Either |
| Claude 项目模型 / Claude project models | `cli-remote models cc` | 工作机项目目录 / Worker project directory |
| Grok 模型 / Grok models | `cli-remote models grok` | 两端 / Either |
| 查看额度 / Check usage | `cli-remote usage` | 两端 / Either |
| 查看活跃连接 / Live connections | `cli-remote connections` | 工作机 / Worker |
| 查找会话 / Find sessions | `cli-remote sessions` | 工作机 / Worker |
| 更新本体 / Update cli-remote | `cli-remote update` | 先中心机，后工作机 / Center first, then worker |
| 检查厂商版本 / Check vendor releases | `cli-remote cli check` | 中心机 / Center |
| 预览磁盘清理 / Preview cleanup | `cli-remote cleanup` | 两端 / Either |

**[CLI v0.2.10](https://github.com/wadaxiyang/cli-remote/blob/v0.2.10/docs/releases/v0.2.10.md) · [Paseo plugin v1.2.5](https://github.com/wadaxiyang/cli-remote/tree/paseo-plugin-v1.2.5/paseo-plugin)**　·　[GitHub](https://github.com/wadaxiyang/cli-remote)　·　[Releases](https://github.com/wadaxiyang/cli-remote/releases/latest)　·　[Issues](https://github.com/wadaxiyang/cli-remote/issues)
