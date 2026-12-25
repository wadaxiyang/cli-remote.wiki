[首页](https://github.com/wadaxiyang/cli-remote/wiki/Home) · **简体中文** / [English](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN) · [快速开始](https://github.com/wadaxiyang/cli-remote/wiki/Getting-Started-ZH) · [故障排查](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-ZH)

适用于 **cli-remote v0.3.4**。用 `Ctrl+F` 或 `⌘F` 搜索命令名。`[]` 表示可选参数，`<>` 表示替换值，输入时去掉括号。`devbox` 是中心机的 SSH 别名。

[绑定与状态](#init) · [启动与权限](#acp) · [模型与思考强度](#models) · [额度与会话](#usage) · [诊断](#doctor) · [更新本体](#update) · [托管 CLI](#cli) · [服务](#daemon) · [清理](#cleanup) · [环境变量](#environment)

<details>
<summary>查看完整命令语法（来自 cli-remote --help）</summary>

```text
cli-remote  (interactive home)
cli-remote init  (interactive terminal)
cli-remote init center
cli-remote init worker --host <host> [--lazy]
cli-remote status [--json [--host <host>]]
cli-remote doctor [--host <host>] [--backend cc|codex|grok|dsh] [--codex-direct] [--codex-mode <mode> | --full-access] [--json]
cli-remote sessions [--host <host>] [--backend cc|codex|grok|dsh] [--all] [--json]
cli-remote connections [--host <host>] [--json [--watch]]
cli-remote logs [--lines <1..1000>] [--json]
cli-remote runtime install cc [--system [--apparmor]]
cli-remote runtime init cc [--system-version X.Y.Z] [--launcher /path] [--privacy selective|standard|strict] [--rebind]
cli-remote runtime status cc [--json]
cli-remote runtime check cc [--json] [--network [--ip-url https://host/path --expect-ip IP]]
cli-remote runtime disable cc --yes
cli-remote cli list [--json]
cli-remote cli check [cc|codex|grok|dsh] [--json] [--from <directory>]
cli-remote cli install <backend> [--yes] [--from <directory>]
cli-remote cli update <backend|--all> [--yes] [--from <directory>]
cli-remote cli rollback <backend> [--yes]
cli-remote cleanup [--apply] [--json]
cli-remote web passwd  (interactive center terminal)
cli-remote workers [--json | remove <id>]
cli-remote unbind
cli-remote models cc [--host <host>] [--global] [--json] [--refresh]
cli-remote models grok [--host <host>] [--json] [--refresh]
cli-remote usage [cc|codex|grok|dsh] [--host <host>] [--json] [--refresh]
cli-remote dsh [--host <host>] [--daemon] [--mode <mode>] [doctor]
cli-remote grok [--host <host>] [--daemon] [--mode <mode>] [doctor]
cli-remote codex recovery <session-id> [--host <host>] [--release] [--json]
cli-remote codex [--host <host>] [--daemon | --direct] [--mode <mode> | --full-access] [doctor]
cli-remote cc [--host <host>] [--daemon] [--mode <mode>] [doctor]
cli-remote cc [--host <host>] --cli <claude arguments...>
cli-remote update [--from <directory|https-url> | --rollback]
cli-remote update --host <host>  (worker only, does not change the binding)
cli-remote prefetch <release|codex> <linux-x64|linux-arm64>
cli-remote daemon <install|uninstall|status|kill <id>|stop>
```

</details>

## init

**部署、绑定与名册**

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 两端 | `cli-remote --help` | 显示帮助，简写 `-h`。 |
| 两端 | `cli-remote --version` | 查看本体版本，简写 `-v`。 |
| 两端 | `cli-remote` | 终端管理首页。按角色提供连接、诊断、更新、工作机 Paseo 插件或中心机厂商 CLI 管理。 |
| 两端 | `cli-remote init` | 终端向导，预览中心机和 CLI 版本，确认后绑定。 |
| 中心机 | `cli-remote init center` | 设置中心机并启动用户级守护进程。 |
| 工作机 | `cli-remote init worker --host devbox [--lazy]` | 绑定或更换中心机。`--lazy` 延迟安装 Codex 执行包。 |
| 两端 | `cli-remote status [--json]` | 查看角色和版本。工作机显示绑定，中心机显示工作机名册。 |
| 工作机 | `cli-remote status --json --host devbox` | 临时查询指定中心机，保留现有绑定。 |
| 中心机 | `cli-remote workers [--json]` | 列出完整机器 ID、最近联系时间和连接数。 |
| 中心机 | `cli-remote workers remove <id>` | 移除名册记录。SSH 权限保持不变，再次连接可重新登记。 |
| 中心机 | `cli-remote web passwd` | 在交互终端设置或重置 Web 账号。密码至少 5 个字符，输入时不回显，保存后所有旧登录失效。 |
| 工作机 | `cli-remote unbind` | 解除绑定并尝试注销。保留本机 ID、项目历史和缓存。 |

## ACP

**在工作机的项目目录启动。** 这些入口通过标准输入输出与 ACP 客户端通信。手动运行后等待输入是正常的。只想检查连接时，在命令末尾加 `doctor`。

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 工作机 | `cli-remote cc` | Claude Code，别名 `claude`，默认使用守护进程。 |
| 工作机 | `cli-remote codex` | Codex 默认守护模式，支持断线重连。 |
| 工作机 | `cli-remote codex recovery <session-id>` | 开发分支。在原项目检查归属和连接状态。仅已断开的独占实例可用 `--release` 并从标准输入确认。 |
| 工作机 | `cli-remote codex --direct` | 排障用 SSH 反向转发，需要中心机允许转发。 |
| 工作机 | `cli-remote grok` | Grok Build，要求守护进程。 |
| 工作机 | `cli-remote dsh` | DeepSeek Harness，使用中心机账号和守护进程。 |
| 工作机 | `cli-remote cc --host devbox --cli auth status` | 通过 SSH 直接运行中心机 Claude 的维护命令。`--cli` 后的参数交给 Claude。 |

四个后端均可使用 `--host <host>`、`--daemon`、`--mode <mode>`。`cc --cli` 单独用于中心机维护，不要把它当作工作机项目的 ACP 入口。

## mode

**权限只对本次启动生效。** Claude 和 Codex 未指定时沿用上游默认值。

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 工作机 | `cli-remote cc --mode auto` | 可选 `default`、`acceptEdits`、`plan`、`auto`、`bypassPermissions`，受账号策略限制。 |
| 工作机 | `cli-remote codex --daemon --mode agent` | 可选 `read-only`、`workspace-write`、`agent`（自动审查）、`full-access`。 |
| 工作机 | `cli-remote grok --mode manual` | 新会话默认 `auto`，另有 `manual`、`accept-edits`、`full-access`。 |
| 工作机 | `cli-remote dsh --mode auto` | 同 Grok。DSH 0.3.0-rc.4 和 rc.2 使用实验性官方审查。 |

> **仅限可信项目。** Codex 的 `--full-access` 等同于 `--mode full-access`，会关闭沙箱和命令审批。Grok 和 DSH 的 `full-access` 也会免除工作机工具审批。恢复这两家的历史会话时优先沿用保存的权限，无记录时用 `auto`。官方 Auto 审查可能消耗额外额度。

## models

**模型与思考强度。** 在工作机的项目目录运行查询。中心机通过官方 ACP 获取列表，不发送对话消息。`*` 标出默认模型，方括号标出对应模型的默认思考强度，例如 `[high]`。

| 命令 | 用途 |
| --- | --- |
| `cli-remote models cc` | 查看应用当前项目设置后的 Claude 列表。 |
| `cli-remote models cc --global` | 忽略工作机项目偏好，查看中心机的全局默认值。 |
| `cli-remote models grok` | 查看 Grok 模型和各模型的思考强度。 |
| `cli-remote models grok --host devbox --refresh --json` | 向指定中心机请求刷新，输出 JSON。Claude 也支持这三个参数。 |

工作机通过 Claude SDK 合并 `.claude/settings.json` 和 `.claude/settings.local.json`，只转发筛选后的偏好和项目标识。新会话采用项目默认值，手动选择优先。恢复会话时保留历史选择。

中心机合并同一范围内的并发请求，列表缓存 5 分钟。Claude 按工作机、项目和有效设置隔离，Grok 在同一中心机共享。临时故障会自动重试一次。如果仍失败，可能返回 10 分钟内的旧结果并标注 `STALE`。JSON 中查看 `observedAt` 和 `staleReason`。登录失效会直接报错。

Paseo 插件 v1.2.7 优先使用中心机列表。Codex 和 DSH 沿用各自的模型选择方式。

## usage

**额度和余额。** 省略后端可查看全部，单独查询可填 `cc`、`codex`、`grok` 或 `dsh`。

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 两端 | `cli-remote usage [<backend>] [--refresh] [--json]` | 默认使用短时缓存。`--refresh` 重新查询。有一家查询成功时整体退出码即可为 0。 |
| 两端 | `cli-remote usage dsh --host devbox --refresh` | 查询指定中心机的 DeepSeek 账户余额。 |

在 Paseo 的原生 **Usage** 中查看额度与余额。Grok 额度查询遇到临时故障会重试一次。标有 `STALE` 的读数最多保留 10 分钟，不跨额度重置时间，也不会触发低额度提醒。

## sessions

**历史记录和实时连接分开查看。**

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 工作机 | `cli-remote sessions [--backend grok] [--host devbox] [--json]` | 查看当前项目可导入的历史。后端名可替换。 |
| 工作机 | `cli-remote sessions --all [--json]` | 列出本工作机在同一中心机下已建立索引的项目历史。 |
| 工作机 | `cli-remote connections [--host devbox] [--json]` | 查看当前项目的实时传输状态。 |
| 工作机 | `cli-remote connections --json --watch` | 输出初始快照，之后每次变化输出一行 JSON。按 Ctrl+C 停止。 |

在 Paseo 中选择 **导入会话** 恢复历史。`sessions` 的会话 ID、`workers` 的机器 ID 和 `daemon status` 的实例 ID 用途不同。

在工作机运行 `cli-remote connections --json --watch` 查看重试。守护模式的 `nextAttemptAt` 表示下次连接尝试时间，Codex 的 `upstreamRetry.retryAt` 表示上游下次重试时间，均为 Unix 毫秒时间戳。无法确定时可省略。Paseo 插件 v1.2.7 优先显示 SSH 断线，恢复后再显示上游状态。

自动审批期间，`autoReview.count` 为等待数量，`autoReview.since` 为工作机最早观察到的开始时间，`autoReview.timeoutMs` 为每项审批的时限。最近一次结果见 `lastAutoReview`。

## doctor

**只检查，不安装程序或切换版本。** 诊断中有失败项时退出码非零。

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 两端 | `cli-remote doctor [--json]` | 中心机检查账号、版本和缓存。工作机还会检查连接、项目指令和执行环境。 |
| 工作机 | `cli-remote doctor --host devbox --backend cc --json` | 指定目标或后端，可分别省略。`--backend` 在工作机或指定 `--host` 时可用。 |
| 工作机 | `cli-remote grok doctor` | 查看单个后端的详细检查。可换为 `cc`、`codex`、`dsh`。 |
| 工作机 | `cli-remote doctor --backend codex --codex-direct` | 检查 Codex 的直接 SSH 转发。 |
| 工作机 | `cli-remote doctor --backend codex --codex-mode agent` | 按指定权限检查。`--full-access` 仅做对应预检，不修改会话权限。 |
| 两端 | `cli-remote logs [--lines 100] [--json]` | 查看本机运行事件。默认 50 行，允许 1 至 1000 行。 |

## update

**三种更新分别执行。** 本体先中心机后工作机，厂商 CLI 在中心机单独处理，Paseo 插件在工作机更新。

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 中心机 | `cli-remote update` | 更新 Lite、默认入口、守护进程、已安装的标准 Web 服务和已启用的托管 Claude 隔离启动器。 |
| 工作机 | `cli-remote update` | 同步中心机选定的签名版本和所需的 Codex 执行环境。 |
| 工作机 | `cli-remote update --host devbox` | 已绑定工作机临时从指定中心机同步，不改默认绑定。 |
| 中心机 | `cli-remote update --from <source>` | 从本地目录或 HTTPS 发行目录读取签名版本。 |
| 中心机 | `cli-remote update --rollback` | 切回上一版本。工作机跟随中心机同步。 |
| 中心机 | `cli-remote prefetch release linux-arm64` | 预取指定架构的 Lite。需先激活签名版本。 |
| 中心机 | `cli-remote prefetch codex linux-x64` | 预留离线 Codex 执行包。这两条预取命令均接受 `linux-x64`、`linux-arm64`。 |

同版本更新也能修复过期或缺失的托管隔离启动器，回滚会切回对应版本。更换启动器需要守护进程空闲，系统路径需要 sudo。自定义路径和 AppArmor 规则由管理员维护。

在运行 Paseo Daemon 的机器上使用 `paseo plugin update cli-remote`。

[v0.3.4 升级步骤](https://github.com/wadaxiyang/cli-remote/blob/v0.3.4/docs/releases/v0.3.4.md)。中心机运行 `cli-remote cli list` 检查来源。托管 Codex 运行 `cli-remote cli update codex`，系统安装请通过原安装渠道对齐到 `0.178.0`。两端可分别对比 `cli-remote --build-id` 与本机 `cli-remote status --json` 的 `buildId`，确认启动文件和生效程序一致。已安装的中心机 History Web 随 Lite 更新。

对齐 Claude Code 时先用 `cli-remote cli list` 确认来源。托管版用 `cli-remote cli update cc`。系统版通过原渠道安装 2.1.354。若系统版已启用 Linux 隔离，再执行 `cli-remote runtime init cc --system-version 2.1.354`，空闲重载后执行 `cli-remote runtime check cc`。

## runtime

中心机可选的 [Claude Linux 隔离](https://github.com/wadaxiyang/cli-remote/blob/master/docs/claude-linux.md)，默认关闭。操作前先排空会话，启用后需要守护进程和单独登录。

| 命令 | 用途 |
| --- | --- |
| `cli-remote runtime install cc` | 从 Lite 提取启动器。仅在明确使用 `--system` 时通过 sudo 安装到系统，可附加 `--apparmor` 加载固定路径授权。 |
| `cli-remote runtime init cc` | 初始化托管版。系统安装需加 `--system-version X.Y.Z`。可用 `--launcher /path` 指定已安装程序。确认原环境已完整恢复后才用 `--rebind` 更新目录绑定。 |
| `cli-remote runtime status cc` | 查看隔离、隐私策略和设置审计。支持 `--json`。 |
| `cli-remote runtime check cc` | 验证命名空间和服务版本。支持 `--json`。可加 `--network` 和可选的一对 `--ip-url`、`--expect-ip`。回显站不能证明按域名分流的 Claude 出口。 |
| `cli-remote runtime disable cc --yes` | 恢复默认登录，保留独立数据。 |

`init` 可加 `--privacy`。新环境默认 `selective` 关闭使用统计和功能开关拉取，错误报告保留默认设置。`standard` 沿用官方遥测默认值。`strict` 关闭非必要流量。已有环境默认保留原策略。

## cli

**中心机托管厂商 CLI。** 以下示例的 `cc` 可以换为 `codex`、`grok` 或 `dsh`。独立安装在 `~/.cli-remote/agents/`，复用中心机登录，日常终端的原程序保持原样。

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 中心机 | `cli-remote cli list [--json]` | 查看实际版本、来源及已缓存的推荐。 |
| 中心机 | `cli-remote cli check [<backend>] [--json]` | 刷新一个或全部后端的签名推荐。Codex 读取本体锁定版本。 |
| 中心机 | `cli-remote cli install cc` | 首次托管、安装缺失后端或显式对齐到推荐版本。 |
| 中心机 | `cli-remote cli update cc` | 只更新指定的已安装后端，不自动降级。 |
| 中心机 | `cli-remote cli update --all` | 逐个更新已安装后端。跳过未安装项，单项失败不会中断其他项。 |
| 中心机 | `cli-remote cli rollback cc` | 切回该后端上一托管版本或可用的系统安装。 |

安装、更新、回滚需要确认。脚本中可用 `--yes` 明确确认。`cli check`、`cli install`、`cli update` 可加 `--from <directory>` 指定本地离线目录。Codex 必须匹配当前 Lite 锁定的版本，回滚也受此限制。

## daemon

**中心机用户服务。** 操作前先看实例列表，保留仍在工作或等待重连的会话。

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 中心机 | `cli-remote daemon status` | 查看当前版本、进程、实例 ID 及状态。 |
| 中心机 | `cli-remote daemon install` | 安装或重新安装服务。可能重启正在运行的服务。 |
| 中心机 | `cli-remote daemon kill <id>` | 强制终止指定实例。使用 `daemon status` 输出的实例 ID。 |
| 中心机 | `cli-remote daemon stop` | 停止守护进程，影响全部实例。 |
| 中心机 | `cli-remote daemon uninstall` | 卸载服务并清除中心机角色。 |

**更新时自动释放空闲连接。** 中心机升级或回滚时，工作机收到重载通知后才开始每秒在本地检查任务状态。连续两次确认空闲后，工作机会关闭连接。这个检查不增加 SSH 请求。可在原工作机和项目重新打开历史会话。

`reload pending` 表示守护进程还在等待切换版本。`running` 表示实例已连接，任务可能已经结束。请等正在执行、等待审批或取消中的任务结束。断线实例按原有期限等待重连。

## cleanup

**清理本机磁盘。**

| 位置 | 命令 | 说明 |
| --- | --- | --- |
| 两端 | `cli-remote cleanup [--json]` | 仅预览。JSON 的 `reclaimableBytes` 是估算字节数。 |
| 两端 | `cli-remote cleanup --apply [--json]` | 删除符合条件的缓存、旧安装、临时文件和日志，处理已确认的残留执行进程。 |

保留当前版、上一版及运行中的程序。旧版未标记的 Codex 压缩包可被清理。离线使用前先在中心机重新 `prefetch` 对应架构。会话和凭据不在清理范围内。

## Environment

**连接和下载设置。** 默认目标按 `--host`、`CLI_REMOTE_HOST`、已保存绑定、`~/.config/cli-remote/host` 的顺序选取。

| 位置 | 变量 | 说明 |
| --- | --- | --- |
| 工作机 | `CLI_REMOTE_HOST=devbox` | 临时指定中心机。 |
| 工作机 | `CLI_REMOTE_SSH="ssh -p 2222"` | 指定 SSH 命令。固定设置建议使用 `~/.ssh/config`。 |
| 工作机 | `CLI_REMOTE_DAEMON=on` | Claude 和 Codex 默认使用守护模式，`off` 用于直连排障。显式参数优先，Codex 的 `--daemon` 和 `--direct` 互斥。 |
| 工作机 | `CLI_REMOTE_CODEX_AUTO_REVIEW_TIMEOUT_MS=900000` | 远程 Codex 自动审批时限，单位毫秒。默认 600000（10 分钟），0 表示不限时。Paseo 可单独设置秒数。 |
| 工作机 | `CLI_REMOTE_DOWNLOAD=ssh` | 工作机跳过公网下载，从中心机取文件。 |
| 两端 | `CLI_REMOTE_PROGRESS=0` | 关闭下载进度。设为 `1` 可在重定向时逐行输出到标准错误。 |
| 中心机 | `CLI_REMOTE_RELEASE_SOURCE=<source>` | 为本体更新指定默认发行目录，`--from` 优先。 |
| 工作机 | `CLI_REMOTE_PIN=1` | 固定使用当前启动文件。仍须与中心机版本一致。 |
| 中心机 | `CLI_REMOTE_NO_SYSTEMD=1` | 初始化时改用后台进程，适用于没有 systemd 用户服务的环境。 |

示例 `CLI_REMOTE_DOWNLOAD=ssh cli-remote update`。Claude 还兼容 `CC_REMOTE_HOST`、`CC_REMOTE_SSH` 和 `CC_REMOTE_DAEMON`。

[回到首页](https://github.com/wadaxiyang/cli-remote/wiki/Home) · [故障排查](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-ZH)
