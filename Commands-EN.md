[Home](https://github.com/wadaxiyang/cli-remote/wiki/Home) · [简体中文](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH) / **English** · [Quick start](https://github.com/wadaxiyang/cli-remote/wiki/Getting-Started-EN) · [Troubleshooting](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-EN)

For **cli-remote v0.3.4**. Find a command with `Ctrl+F` or `⌘F`. `[]` marks optional arguments and `<>` marks values to replace. Omit the brackets when typing. `devbox` is the center’s SSH alias.

[Binding and status](#init) · [Launch and permissions](#acp) · [Models and thinking levels](#models) · [Usage and sessions](#usage) · [Diagnostics](#doctor) · [Update Lite](#update) · [Managed CLIs](#cli) · [Service](#daemon) · [Cleanup](#cleanup) · [Environment](#environment)

<details>
<summary>Show exact command syntax from cli-remote --help</summary>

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

**Setup, bindings and the worker registry**

| Run on | Command | Purpose |
| --- | --- | --- |
| Either | `cli-remote --help` | Print help. Short form `-h`. |
| Either | `cli-remote --version` | Print the cli-remote version. Short form `-v`. |
| Either | `cli-remote` | Open the terminal menu (Chinese) for diagnostics, updates, worker Paseo plugins or center CLI management. |
| Either | `cli-remote init` | Guided setup in a terminal (Chinese prompts). Preview the center and CLI versions before confirming the binding. |
| Center | `cli-remote init center` | Configure the center and start its user daemon. |
| Worker | `cli-remote init worker --host devbox [--lazy]` | Bind or switch centers. `--lazy` defers installing the Codex execution package. |
| Either | `cli-remote status [--json]` | Show role and version, plus the binding on a worker or the registry on the center. |
| Worker | `cli-remote status --json --host devbox` | Inspect a specific center without rebinding. |
| Center | `cli-remote workers [--json]` | List worker IDs, last contact and connection counts. |
| Center | `cli-remote workers remove <id>` | Remove a registry entry. SSH access remains and a reconnect can register it again. |
| Center | `cli-remote web passwd` | Set or reset the Web account in an interactive terminal. Passwords must contain at least 5 characters. Password input is hidden. Saving invalidates all existing sign-ins. |
| Worker | `cli-remote unbind` | Clear the binding and attempt to unregister. Keep the local ID, history and cache. |

## ACP

**Launch from the worker’s project directory.** These commands communicate with an ACP client over stdio. Waiting for input in a terminal is expected. Append `doctor` to check the connection instead.

| Run on | Command | Purpose |
| --- | --- | --- |
| Worker | `cli-remote cc` | Claude Code. Alias `claude`. Uses the daemon by default. |
| Worker | `cli-remote codex` | Codex with daemon reconnect support by default. |
| Worker | `cli-remote codex recovery <session-id>` | Development branch. Check from the original project. Only a disconnected, dedicated instance accepts `--release` with confirmation on stdin. |
| Worker | `cli-remote codex --direct` | Diagnose SSH reverse forwarding, which the center must allow. |
| Worker | `cli-remote grok` | Grok Build. Requires the daemon. |
| Worker | `cli-remote dsh` | DeepSeek Harness using the center account and daemon. |
| Worker | `cli-remote cc --host devbox --cli auth status` | Run a Claude maintenance command on the center over SSH. Arguments after `--cli` go to Claude. |

All four backends accept `--host <host>`, `--daemon` and `--mode <mode>`. Reserve `cc --cli` for center maintenance. It runs outside the worker ACP session.

## mode

**Permission flags apply to this invocation.** Claude and Codex follow upstream defaults when the flag is omitted.

| Run on | Command | Purpose |
| --- | --- | --- |
| Worker | `cli-remote cc --mode auto` | Choices are `default`, `acceptEdits`, `plan`, `auto` and `bypassPermissions`, subject to account policy. |
| Worker | `cli-remote codex --daemon --mode agent` | Choices are `read-only`, `workspace-write`, `agent` (auto review) and `full-access`. |
| Worker | `cli-remote grok --mode manual` | New sessions default to `auto`. Other modes are `manual`, `accept-edits` and `full-access`. |
| Worker | `cli-remote dsh --mode auto` | Same modes as Grok. DSH 0.3.0-rc.4 and rc.2 use experimental upstream review. |

> **Trusted projects only.** Codex `--full-access` is shorthand for `--mode full-access` and disables sandboxing and command approvals. Grok and DSH `full-access` also bypass worker tool approval. Resuming Grok or DSH restores the saved mode, falling back to `auto`. Upstream Auto review can consume additional quota.

## models

**Models and thinking levels.** Run these commands from the project directory on the worker. The center queries the official ACP adapter without sending a chat message. A star (`*`) marks the default model. Brackets such as `[high]` mark a model’s default thinking level.

| Command | Purpose |
| --- | --- |
| `cli-remote models cc` | Show Claude models with the current project’s settings applied. |
| `cli-remote models cc --global` | Ignore worker project preferences and show the center’s global defaults. |
| `cli-remote models grok` | List Grok models and their thinking levels. |
| `cli-remote models grok --host devbox --refresh --json` | Request a fresh JSON response from a specific center. Claude also accepts these three flags. |

The worker uses the Claude SDK to merge `.claude/settings.json` and `.claude/settings.local.json`. It sends only filtered preferences and a project identifier. New sessions use project defaults unless you select a value explicitly. Resumed sessions keep their saved choices.

The center combines concurrent requests for the same list and caches results for five minutes. Claude caches are separate for each worker, project and set of effective preferences. Grok shares a list across workers on the same center. After one retry, a temporary failure may return a result up to ten minutes old marked `STALE`. Check `observedAt` and `staleReason` in JSON. Authentication failures return an error.

Paseo plugin v1.2.7 prefers the center’s lists. Codex and DSH keep their existing model selection behavior.

## usage

**Usage and balances.** Omit the backend to query all, or select `cc`, `codex`, `grok` or `dsh`.

| Run on | Command | Purpose |
| --- | --- | --- |
| Either | `cli-remote usage [<backend>] [--refresh] [--json]` | Use the short-lived cache or force a refresh. A successful exit can mean only one backend succeeded. |
| Either | `cli-remote usage dsh --host devbox --refresh` | Refresh the DeepSeek balance on a specific center. |

Use Paseo’s built-in **Usage** view for quotas and balances. Grok usage queries retry once on temporary failures. Readings marked `STALE` are at most ten minutes old, expire at the quota reset and do not trigger low-quota alerts.

## sessions

**Session history and live connections are separate.**

| Run on | Command | Purpose |
| --- | --- | --- |
| Worker | `cli-remote sessions [--backend grok] [--host devbox] [--json]` | List importable history for this project. Substitute any backend. |
| Worker | `cli-remote sessions --all [--json]` | Include other indexed projects on this worker for the same center. |
| Worker | `cli-remote connections [--host devbox] [--json]` | Show live transport state for this project. |
| Worker | `cli-remote connections --json --watch` | Print an initial snapshot, then one JSON line per change. Stop with Ctrl+C. |

Use **Import session** in Paseo to resume a conversation. Session IDs, worker IDs and daemon instance IDs are distinct.

Run `cli-remote connections --json --watch` on the worker to watch retries. The daemon transport reports `nextAttemptAt` for a reconnect. Codex reports `upstreamRetry.retryAt` for an upstream retry. Both are Unix timestamps in milliseconds and may be absent. Paseo plugin v1.2.7 prioritizes SSH disconnection until replay completes.

During Codex auto review, `autoReview.count` shows pending reviews, `autoReview.since` is the oldest start time observed by the worker, and `autoReview.timeoutMs` is the per-review limit. Check `lastAutoReview` for the most recent result.

## doctor

**Read-only diagnostics.** No software is installed or switched. Failed checks produce a nonzero exit code.

| Run on | Command | Purpose |
| --- | --- | --- |
| Either | `cli-remote doctor [--json]` | Check center accounts, versions and caches. Workers also check connectivity, project instructions and execution. |
| Worker | `cli-remote doctor --host devbox --backend cc --json` | Filter by host or backend. `--backend` requires a worker or an explicit `--host`. |
| Worker | `cli-remote grok doctor` | Show detailed backend diagnostics. Substitute `cc`, `codex` or `dsh` as needed. |
| Worker | `cli-remote doctor --backend codex --codex-direct` | Check direct SSH forwarding for Codex. |
| Worker | `cli-remote doctor --backend codex --codex-mode agent` | Test the requested mode. `--full-access` here checks availability without changing session permissions. |
| Either | `cli-remote logs [--lines 100] [--json]` | Read local event logs. Default 50 lines, range 1 to 1000. |

## update

**Three independent updates.** Update cli-remote on the center first, then the workers. Manage vendor CLIs on the center and the Paseo plugin on the worker.

| Run on | Command | Purpose |
| --- | --- | --- |
| Center | `cli-remote update` | Update Lite, the default entry point, the daemon, the installed standard Web service and the active managed Claude isolation launcher. |
| Worker | `cli-remote update` | Sync the center’s signed Lite release and required Codex execution environment. |
| Worker | `cli-remote update --host devbox` | Temporarily sync a bound worker from this host without changing its binding. |
| Center | `cli-remote update --from <source>` | Use a local release directory or an HTTPS release directory. |
| Center | `cli-remote update --rollback` | Select the previous Lite release. Workers follow the center. |
| Center | `cli-remote prefetch release linux-arm64` | Cache Lite for this architecture after activating a signed release. |
| Center | `cli-remote prefetch codex linux-x64` | Reserve an offline Codex execution package. Both prefetch commands accept `linux-x64` and `linux-arm64`. |

Repeating the update repairs a stale or missing managed isolation launcher. Rollback restores the matching launcher. Replacement requires an idle daemon and, for the system path, sudo. Administrators maintain custom paths and AppArmor rules.

Use `paseo plugin update cli-remote` on the machine running Paseo Daemon.

Follow the [v0.3.4 upgrade steps](https://github.com/wadaxiyang/cli-remote/blob/v0.3.4/docs/releases/v0.3.4.md). Check each backend's source with `cli-remote cli list` on the center. Run `cli-remote cli update codex` for managed Codex or install `0.178.0` through the original system installer. On each machine, compare `cli-remote --build-id` with `buildId` in `cli-remote status --json` to verify that the launcher matches the active build. Lite also updates an installed History Web on the center.

Check Claude Code's source with `cli-remote cli list`. Run `cli-remote cli update cc` for managed installations. For a system installation, use the original channel to install 2.1.354. If Linux isolation is enabled for that system binary, run `cli-remote runtime init cc --system-version 2.1.354`, then `cli-remote runtime check cc` after the idle reload.

## runtime

Optional [Claude Linux isolation](https://github.com/wadaxiyang/cli-remote/blob/master/docs/claude-linux.md) runs on the center. It is off by default. Drain sessions before changes. Isolation requires the daemon and a separate login.

| Command | Purpose |
| --- | --- |
| `cli-remote runtime install cc` | Extract the bundled launcher. Only `--system` invokes sudo. Add `--apparmor` to load the fixed-path profile. |
| `cli-remote runtime init cc` | Initialize managed Claude. Pin a system installation with `--system-version X.Y.Z`. Use `--launcher /path` for a preinstalled launcher. Use `--rebind` only after verifying a complete restore of the original environment. |
| `cli-remote runtime status cc` | Inspect configuration and audit findings. Supports `--json`. |
| `cli-remote runtime check cc` | Verify namespaces and the daemon's CLI version. Supports `--json`. Add `--network` and optionally both `--ip-url` and `--expect-ip`. An echo service cannot confirm Claude's route under domain-based routing. |
| `cli-remote runtime disable cc --yes` | Restore the default login and retain private data. |

Use `--privacy` with `init`. New environments default to `selective`, which disables usage statistics and feature-flag fetching but leaves error reporting at its default. Choose `standard` for official telemetry defaults or `strict` to disable nonessential traffic. Existing environments keep their policy by default.

## cli

**Manage vendor CLIs on the center.** Replace `cc` with `codex`, `grok` or `dsh`. Managed copies live under `~/.cli-remote/agents/` and reuse center logins. Your normal shell installation stays in place.

| Run on | Command | Purpose |
| --- | --- | --- |
| Center | `cli-remote cli list [--json]` | Show installed versions, sources and cached recommendations. |
| Center | `cli-remote cli check [<backend>] [--json]` | Refresh signed recommendations for one or all backends. Codex uses the Lite version pin. |
| Center | `cli-remote cli install cc` | Adopt, install a missing backend or explicitly align to the recommended version. |
| Center | `cli-remote cli update cc` | Update one installed backend without automatically downgrading. |
| Center | `cli-remote cli update --all` | Update installed backends individually. Missing backends are skipped. Other updates continue after a failure. |
| Center | `cli-remote cli rollback cc` | Return this backend to its previous managed version or available system installation. |

Install, update and rollback require confirmation. Use `--yes` for explicit approval in scripts. `cli check`, `cli install` and `cli update` accept `--from <directory>` for offline files. Codex must match the current Lite pin, including after a rollback.

## daemon

**Center user service.** Inspect instances first to avoid interrupting active or reconnecting sessions.

| Run on | Command | Purpose |
| --- | --- | --- |
| Center | `cli-remote daemon status` | Show the running version, process, instance IDs and states. |
| Center | `cli-remote daemon install` | Install or reinstall the service. This can restart a running daemon. |
| Center | `cli-remote daemon kill <id>` | Terminate one instance. Use its ID from `daemon status`. |
| Center | `cli-remote daemon stop` | Stop the daemon, affecting all instances. |
| Center | `cli-remote daemon uninstall` | Uninstall the service and clear the center role. |

**Idle connections during updates.** When the center requests a reload for an update or rollback, the worker checks local task state once per second. It closes the connection after two consecutive idle checks. This adds no SSH requests. Reopen saved sessions on the original worker in the same project.

`reload pending` means the daemon is waiting to switch versions. A `running` instance is connected and may already be idle. Allow running tasks, approvals and cancellations to finish. Detached instances keep their usual reconnection window.

## cleanup

**Reclaim local disk space.**

| Run on | Command | Purpose |
| --- | --- | --- |
| Either | `cli-remote cleanup [--json]` | Preview only. `reclaimableBytes` is an estimate in bytes. |
| Either | `cli-remote cleanup --apply [--json]` | Clean eligible caches, obsolete installations, temporary files, rotated logs and confirmed orphan executors. |

Current, previous and running programs are kept. Legacy Codex archives without a keep marker may be removed. Run `prefetch` on the center again to keep the required architectures offline. Cleanup leaves sessions and credentials alone.

## Environment

**Connection and download settings.** Host priority is `--host`, `CLI_REMOTE_HOST`, saved binding, then `~/.config/cli-remote/host`.

| Run on | Variable | Purpose |
| --- | --- | --- |
| Worker | `CLI_REMOTE_HOST=devbox` | Temporarily select a center. |
| Worker | `CLI_REMOTE_SSH="ssh -p 2222"` | Override the SSH command. Use `~/.ssh/config` for persistent settings. |
| Worker | `CLI_REMOTE_DAEMON=on` | Claude and Codex default to the daemon. Use `off` for direct SSH diagnostics. Explicit flags take precedence. Codex accepts either `--daemon` or `--direct`. |
| Worker | `CLI_REMOTE_CODEX_AUTO_REVIEW_TIMEOUT_MS=900000` | Remote Codex auto review deadline in milliseconds. Defaults to 600000 (10 minutes). Zero removes the deadline. Paseo can override it in seconds. |
| Worker | `CLI_REMOTE_DOWNLOAD=ssh` | Skip public downloads on the worker and fetch assets from the center. |
| Either | `CLI_REMOTE_PROGRESS=0` | Hide download progress. Set to `1` for line-by-line progress on stderr when redirected. |
| Center | `CLI_REMOTE_RELEASE_SOURCE=<source>` | Set the default Lite release directory. `--from` takes precedence. |
| Worker | `CLI_REMOTE_PIN=1` | Pin the invoked executable. Its version must still match the center. |
| Center | `CLI_REMOTE_NO_SYSTEMD=1` | Start a background process during setup on systems without user systemd services. |

Example `CLI_REMOTE_DOWNLOAD=ssh cli-remote update`. Claude also recognizes `CC_REMOTE_HOST`, `CC_REMOTE_SSH` and `CC_REMOTE_DAEMON`.

[Home](https://github.com/wadaxiyang/cli-remote/wiki/Home) · [Troubleshooting](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-EN)
