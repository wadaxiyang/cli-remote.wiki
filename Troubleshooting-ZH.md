[首页](https://github.com/wadaxiyang/cli-remote/wiki/Home) · **简体中文** / [English](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-EN) · [命令速查](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH)

先在出现问题的工作机上进入项目目录。检查厂商 CLI 时，在中心机上使用运行 `cli-remoted` 的同一个用户。

如果 `cli-remote` 只显示帮助，请在交互终端中运行，确认没有重定向标准输入、输出或错误，且 `TERM` 不是 `dumb`。仍可直接运行以下诊断命令。

## Claude 隔离检查失败

在中心机运行 `cli-remote runtime status cc --json`。若 `launcher` 为 `outdated` 或 `missing`，或 `startupFailure` 为 `launcher-update`，请等服务空闲后在终端重新执行 `cli-remote update`。系统路径可能需要 sudo 密码。再运行 `cli-remote runtime check cc --json`，确认托管启动器显示 `current` 且整体检查通过。遇到 `unsafe` 时先核对所有者、权限和符号链接。

在中心机执行 `cli-remote runtime status cc` 和 `cli-remote runtime check cc`，检查设置审计、目录身份、命名空间和守护进程版本。隔离启用后无法直连排障。优先检查固定启动器路径和 AppArmor 授权。不要删除标记或改用默认登录。参见[隔离与恢复](https://github.com/wadaxiyang/cli-remote/blob/master/docs/claude-linux.md)。

## 无法连接中心机

在工作机把 `devbox` 换成实际绑定的 SSH 别名。

```sh
cli-remote status
ssh -o BatchMode=yes devbox true
cli-remote doctor --host devbox
```

SSH 失败时检查工作机的账号、端口、密钥和跳板机配置。SSH 成功后，在中心机检查 `cli-remote daemon status`。如果尚未初始化中心机，运行 `cli-remote init center`。

## Paseo 中加载不到模型

先在运行 **Paseo Daemon** 的工作机上，以相同用户、相同项目目录运行对应后端的检查。以下以 Grok 为例。

```sh
cli-remote --version
cli-remote grok doctor
cli-remote models grok --refresh
cli-remote usage grok --refresh
paseo plugin ls cli-remote
```

- 如果旧启动器拒绝 `--mode`，请按下一节更新两端，再在工作机运行 `paseo plugin update cli-remote`。v1.1.9 修复了旧启动器影响模型发现的问题。
- 如果版本匹配且后端检查正常，核对插件配置的 CLI 路径、中心机别名和运行用户，然后在模型菜单重试。额度查询只验证账号接口，不能证明模型列表正常。
- 如果手动启动 `cli-remote grok` 后终端没有提示符，它可能正在等待 ACP 请求。请使用带 `doctor` 的命令做连通性检查。
- 如果模型或额度标有 `STALE`，请查看查询时间。检查中心机的网络、守护进程和 Grok 登录状态，再用 `--refresh` 重试。
- 如果 Claude 默认值与预期不同，在同一工作机项目目录比较 `cli-remote models cc --refresh` 和 `cli-remote models cc --global --refresh`。只有项目结果不同时，先检查 `.claude/settings.json` 和 `.claude/settings.local.json`。两条都失败时，检查 SSH 连接和中心机上的 `cli-remote daemon status`。

## 看不到 Opus 5.6 或 Sonnet 5.6

在中心机运行 `cli-remote cli list`，确认实际使用 Claude Code 2.1.354。仅更新插件不会更新厂商 CLI。在工作机比较 `cli-remote models cc --global --refresh` 与项目目录的 `cli-remote models cc --refresh`。全局可见而项目不可见时，检查项目固定的旧模型 ID 和允许列表。两边都不可见时，检查账号和[组织策略](https://code.claude.com/docs/en/model-config)。列表探测不会发送对话请求。

## 重试提示一直显示

「Codex 上游繁忙」表示官方 CLI 已安排重试。「SSH 已断开」表示传输中断。倒计时只表示下次尝试的时间，等待期间无需重复发送消息。工作机运行 `cli-remote connections` 可查看状态。

## 更新后两端版本不同

**先在中心机更新本体并核对服务版本。**

```sh
cli-remote update
cli-remote daemon status
```

若 `cli-remote --version` 比守护进程版本新，先查看 `daemon status` 中的实例和重载状态。

- **首次从 v0.1.13 或更早版本升级**时，旧版进程可能一直保留空闲连接。确认任务结束后，请在客户端关闭对应会话，再检查守护进程版本。
- **两端均已升级到 v0.1.14 后**，后续升级或回滚会通知工作机自动关闭空闲连接。显示 `reload pending` 时，先等待运行中的任务、审批、后台命令和查询结束。断线的实例会等待重连，默认最多 30 分钟。
- 只有在确认可以中断指定实例时才使用 `cli-remote daemon kill <id>`。实例 ID 来自 `daemon status`。

**再到工作机同步和检查。**

```sh
cli-remote update
cli-remote status
cli-remote doctor
```

工作机无法访问 GitHub 或 npm 时，执行 `CLI_REMOTE_DOWNLOAD=ssh cli-remote update`。若中心机也会离线，请提前在中心机按工作机架构执行两条 [prefetch 命令](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH#update)。

## 已安装版本高于 tested

在中心机查看实际安装和签名推荐。刷新推荐不会安装厂商 CLI。

```sh
cli-remote cli list
cli-remote cli check cc
cli-remote doctor --json
```

| 字段 | 如何理解 |
| --- | --- |
| `installed` | 守护进程实际找到的版本 |
| `tested` | 当前 Lite 编译时内嵌的测试基线 |
| `recommended` | 最近验签的推荐版本，未刷新时使用本体基线 |
| `status` | Claude Code 仅在匹配本体实测版本时为 `verified`，其他后端也接受已验证推荐 |

v0.3.5 的 Claude Code 验证版本为 `2.1.354`。每次升级从上一组实测版本开始，不维护最低兼容版本。Grok 统一版会同时显示内部版本和公开发行号，升级按公开发行号比较。

在工作机运行 `cli-remote connections` 检查审批、最后通信、断线原因、未确认输入和回放缓存。剩余保留时间为估计值。中心机的 `cli-remote daemon status` 列出阻塞重载的实例和查询。Codex 默认使用守护模式，单独检查 SSH 转发可用 `cli-remote codex --direct doctor`。

如果使用系统安装的 Claude Code 并启用了 Linux 隔离，确认原生程序为 2.1.354 后，运行 `cli-remote runtime init cc --system-version 2.1.354` 重新登记版本，再运行 `cli-remote runtime check cc`。保留原有隔离目录与登录状态。

## Codex 会话被占用

请从原工作机的原项目检查旧实例。两端 CLI 和运行中的守护进程都需升级至 v0.3.5，Paseo 界面需插件 v1.2.8。旧版实例缺少归属登记，无法提前释放。打开 Paseo 的 **会话连接 → 检查 Codex 会话**，或在终端运行 `cli-remote sessions --backend codex` 后执行 `cli-remote codex recovery <session-id>`。

仅当目标独占实例已断开，才可以选择 **结束旧实例并恢复对话…**。也可直接执行 `cli-remote codex recovery <session-id> --release`，再手动重新打开对话。无需先查询或输入确认码。未完成的工作可能丢失，待审批请求会失效。保留已保存的历史。请先检查执行结果，避免重发。在线、共享或归属不明时不能释放。不要删除锁文件。

## Codex 自动审批超时

在 Paseo 聊天底部查看等待时间和上限，在 **cli-remote · 会话连接** 查看最近一次审批结果。上游繁忙时，自动审批可能在重试前超时。默认每次等待 10 分钟。可在插件设置将 **Codex 自动审批超时（秒）** 改为 `900`，下次打开或恢复会话时生效。其他 ACP 客户端可在工作机设置 `CLI_REMOTE_CODEX_AUTO_REVIEW_TIMEOUT_MS=900000`。执行结果不明确时先核对工作机上的实际状态。

## Codex 版本或沙箱报错

1. 两端先同步 cli-remote。在中心机用 `cli-remote cli check codex` 对照版本。Codex 的中心机 App Server 与工作机 Exec Server 必须匹配，Lite v0.3.5 要求两端均为 `0.178.0`。系统安装请通过原渠道对齐。托管升级用 `cli-remote cli update codex`。如果要主动对齐到更低版本，请确认目标后使用 `cli-remote cli install codex`。
2. 在工作机执行 `cli-remote codex doctor`。若显示 `worker runtime: missing`，表示执行包尚未安装。首次启动 Codex 会安装它，之后再检查。
3. 若显示沙箱受限，查看系统是否允许当前用户使用 bubblewrap 和用户命名空间。可用 `cli-remote doctor --backend codex --full-access` **仅检查**完全访问是否可用。此操作不会更改会话权限。
4. 只有确信项目和命令可信时，才在新会话中选择完全访问。该模式会关闭沙箱和命令审批。[权限模式](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH#mode)

### Ubuntu 24.04 报 `RTM_NEWADDR`

若 `cli-remote codex doctor` 在配置回环网络时返回 `Operation not permitted`，请在**工作机**核对失败时刻的 AppArmor 日志。确认是用户命名空间限制时，请管理员按 [OpenAI 指南](https://learn.chatgpt.com/docs/sandboxing#prerequisites) 安装系统版 `bubblewrap` 并加载 Ubuntu 的 `bwrap-userns-restrict`。该规则适用于所有调用 `/usr/bin/bwrap` 的程序。保留全局限制和原有审批设置。随后以工作机用户运行以下检查，确认看到 `worker sandbox: ok`。[沙箱诊断](https://github.com/wadaxiyang/cli-remote/blob/v0.3.5/docs/distribution.md#沙箱诊断)

```sh
/usr/bin/bwrap --unshare-user --unshare-net --ro-bind / / /bin/true
cli-remote codex doctor
```

## Web 无法登录

旧密钥链接已失效。在中心机使用运行 Web 的系统账号执行 `cli-remote web passwd`，输入用户名和两遍密码，刷新登录页。忘记密码时也用这条命令。12 小时内反复提示登录时，检查浏览器是否允许 Cookie 和本地存储，并使用相同的主机名与转发端口。旧版免密模式只读展示历史，设置账号后登录即可管理夜间任务。

## 找不到历史会话

```sh
cli-remote sessions
cli-remote sessions --all
cli-remote connections
```

核对中心机 ID、工作机 ID 和项目真实路径。SSH 别名指向另一台机器时，确认目标后再显式重新绑定。无法核实中心机 ID 的旧历史保留在原目录，不会自动合并。`--all` 只扩大到本工作机在该中心机下的其他已索引项目。Paseo 的 **导入会话** 使用这个范围内的历史。实时连接与历史会话分开记录。

## 磁盘空间与日志

用 `cli-remote cleanup` 预览，确认后再用 `cli-remote cleanup --apply`。需要离线使用的旧 Codex 包请先重新预取以标记保留。用 `cli-remote logs --lines 100` 查看本机近期事件。

[提交问题](https://github.com/wadaxiyang/cli-remote/issues)时可附两端版本、后端名称和脱敏后的诊断摘要。分享前删除令牌、SSH 地址、私有目录和对话内容。
