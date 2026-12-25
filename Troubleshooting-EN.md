[Home](https://github.com/wadaxiyang/cli-remote/wiki/Home) · [简体中文](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-ZH) / **English** · [Command reference](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN)

Start in the affected project directory on the worker. For vendor checks on the center, use the same account that runs `cli-remoted`.

If `cli-remote` only prints help, use an interactive terminal with no redirection of stdin, stdout or stderr and check that `TERM` is not `dumb`. You can always use the diagnostic commands below directly.

## Claude isolation check failed

Run `cli-remote runtime status cc --json` on the center. If `launcher` shows `outdated` or `missing`, or `startupFailure` shows `launcher-update`, wait for the daemon to become idle and rerun `cli-remote update` in a terminal. The system path may require a sudo password. Use `cli-remote runtime check cc --json` to confirm the managed launcher is `current` and the check passes. For `unsafe`, inspect ownership, permissions and symlinks first.

Run `cli-remote runtime status cc` and `cli-remote runtime check cc` on the center. Check the settings audit, directory identity, namespaces and daemon version. Direct SSH diagnostics are unavailable in isolation. Check the launcher path and AppArmor grant. Keep the marker and the separate login in place. See [isolation and recovery](https://github.com/wadaxiyang/cli-remote/blob/master/docs/claude-linux.md).

## Cannot reach the center

On the worker, replace `devbox` with your center’s SSH alias.

```sh
cli-remote status
ssh -o BatchMode=yes devbox true
cli-remote doctor --host devbox
```

If SSH fails, check the worker's SSH user, port, keys and jump host. If SSH succeeds, run `cli-remote daemon status` on the center. For a new center, run `cli-remote init center` first.

## Paseo cannot load remote models

Run the checks as the **Paseo Daemon** user on the worker, from the affected project. This example uses Grok.

```sh
cli-remote --version
cli-remote grok doctor
cli-remote models grok --refresh
cli-remote usage grok --refresh
paseo plugin ls cli-remote
```

- If an older launcher rejects `--mode`, update both machines as described below and run `paseo plugin update cli-remote` on the worker. Plugin v1.1.9 fixes model discovery with older launchers.
- If versions match and the backend passes diagnostics, check the plugin’s CLI path, center alias and user. Retry in the model picker. A successful quota query only verifies the account endpoint.
- A blank terminal after running `cli-remote grok` may mean it is waiting for ACP requests. Append `doctor` for a connectivity test.
- If models or usage show `STALE`, check the observation time. Verify the center’s network, daemon and Grok sign-in, then retry with `--refresh`.
- For unexpected Claude defaults, compare `cli-remote models cc --refresh` with `cli-remote models cc --global --refresh` in the same worker project directory. If only the project differs, check `.claude/settings.json` and `.claude/settings.local.json`. If both fail, check SSH and run `cli-remote daemon status` on the center.

## Opus 5.6 or Sonnet 5.6 is missing

Run `cli-remote cli list` on the center and verify that Claude Code 2.1.354 is active. Updating the plugin alone leaves the vendor CLI unchanged. Compare `cli-remote models cc --global --refresh` and `cli-remote models cc --refresh` in the worker project. Check pinned model IDs and project allowlists if only the project list differs. Otherwise check the account and [organization policy](https://code.claude.com/docs/en/model-config). Discovery sends no chat prompts.

## A retry notice stays visible

“Codex upstream is busy” means the CLI has scheduled a retry. “SSH disconnected” means the transport was interrupted. The countdown estimates the next attempt. Avoid sending the same prompt again. Check `cli-remote connections` on the worker.

## Versions differ after an update

**Update the center and check its running daemon first.**

```sh
cli-remote update
cli-remote daemon status
```

If `cli-remote --version` is newer than the running daemon, check the instances and reload status in `daemon status`.

- **On the first upgrade from v0.1.13 or earlier**, older processes may keep idle connections open. Once work has finished, close those sessions in the client and check the daemon version again.
- **After both machines run v0.1.14**, future updates and rollbacks ask workers to close idle connections automatically. If you see `reload pending`, allow tasks, approvals, background commands and queries to finish. Detached instances wait up to 30 minutes by default for the worker to reconnect.
- Use `cli-remote daemon kill <id>` only if you can interrupt that instance. Take the ID from `daemon status`.

**Then sync and verify the worker.**

```sh
cli-remote update
cli-remote status
cli-remote doctor
```

For a worker without GitHub or npm access, run `CLI_REMOTE_DOWNLOAD=ssh cli-remote update`. If the center will also be offline, run both [prefetch commands](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN#update) on the center in advance, selecting the worker’s architecture.

## Installed version exceeds tested

Compare the installed version with the signed recommendation on the center. Refreshing recommendations leaves installed CLIs unchanged.

```sh
cli-remote cli list
cli-remote cli check cc
cli-remote doctor --json
```

| Field | Meaning |
| --- | --- |
| `installed` | Version resolved by the daemon |
| `tested` | Test baseline built into this Lite release |
| `recommended` | Last verified recommendation, falling back to the bundled baseline |
| `status` | Claude Code requires the tested version for `verified`. Other backends also accept a signed recommendation. |

v0.3.5 records Claude Code `2.1.354` as its tested version. Each upgrade starts with the previous tested set. There is no minimum supported version. Unified Grok reports both internal and public versions. Updates compare the public version.

Run `cli-remote connections` on the worker to check approvals, last contact, disconnect reasons, pending input and the replay buffer. Remaining retention time is an estimate. Run `cli-remote daemon status` on the center to see instances and queries holding a reload. Codex uses the daemon by default. Test SSH forwarding with `cli-remote codex --direct doctor`.

If Claude Linux isolation uses a system installation, verify that the native Claude binary reports 2.1.354. Register it with `cli-remote runtime init cc --system-version 2.1.354`, then run `cli-remote runtime check cc`. Preserve the isolated directory and login.

## Codex session in use

Check from the original worker project. Both CLIs and the running daemon need v0.3.5. The Paseo panel needs plugin v1.2.8. Older instances lack the ownership record required for early release. In Paseo, open **Session connection → Check Codex session** or run `cli-remote sessions --backend codex` followed by `cli-remote codex recovery <session-id>`.

Only a verified, disconnected, dedicated instance offers **Stop old instance and reopen…**. In a shell, run `cli-remote codex recovery <session-id> --release` to stop it immediately, then reopen the conversation manually. Unfinished work may be lost and pending approvals will expire. Saved history stays available. Check command results before retrying. Leave lock files in place.

## Codex auto review timed out

Check the wait and limit in the Paseo chat footer and the last decision in **Session connection**. When Codex is busy, the review deadline can expire before a retry. Each review defaults to 10 minutes. Set **Codex auto review timeout (seconds)** to `900` in plugin settings for the next session launch or resume. Other ACP clients can set `CLI_REMOTE_CODEX_AUTO_REVIEW_TIMEOUT_MS=900000` on the worker. If execution is uncertain, check the worker before trying again.

## Codex version or sandbox errors

1. Sync cli-remote on both machines first. Run `cli-remote cli check codex` on the center. The center App Server and worker Exec Server must both be `0.178.0` for Lite v0.3.5. For system installations use the original installer. For managed installations use `cli-remote cli update codex` to upgrade. If alignment requires a downgrade, review the target and explicitly select `cli-remote cli install codex`.
2. Run `cli-remote codex doctor` on the worker. If it reports `worker runtime: missing`, start a Codex session to install the execution package, then repeat the check.
3. If the sandbox is blocked, check whether the OS permits bubblewrap and user namespaces for this account. Use `cli-remote doctor --backend codex --full-access` to **check availability only**. It leaves session permissions unchanged.
4. Choose full access in a new session only if you trust the project and commands. It disables sandboxing and command approvals. [Permission modes](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN#mode)

### Ubuntu 24.04 reports `RTM_NEWADDR`

If `cli-remote codex doctor` reports `Operation not permitted` during loopback setup, check AppArmor logs on the **worker** at the time of failure. If user namespace restrictions caused the failure, ask an administrator to follow the [OpenAI instructions](https://learn.chatgpt.com/docs/sandboxing#prerequisites) to install the system `bubblewrap` package and load Ubuntu's `bwrap-userns-restrict` profile. This affects all programs using `/usr/bin/bwrap`. Keep the global restriction and current approval settings. Run these checks as the worker user and look for `worker sandbox: ok`. [Sandbox diagnostics](https://github.com/wadaxiyang/cli-remote/blob/v0.3.5/docs/distribution.md#沙箱诊断)

```sh
/usr/bin/bwrap --unshare-user --unshare-net --ro-bind / / /bin/true
cli-remote codex doctor
```

## Web sign-in issues

Old access links have expired. Run `cli-remote web passwd` on the center as the user running Web, enter a username and the password twice, then refresh the page. Use the same command for recovery. If prompted again within 12 hours, allow cookies and local storage and keep the same hostname and forwarded port. Legacy guest mode only shows history. Sign in after setting the account to manage nightly tasks.

## Missing session history

```sh
cli-remote sessions
cli-remote sessions --all
cli-remote connections
```

Check the center ID, worker ID and real project path. If the SSH alias now points to another center, verify it before rebinding. Legacy history without a verified center ID stays in its original directory and is not merged automatically. `--all` covers other indexed projects on this worker for the same center. Use **Import session** in Paseo to resume history within this scope. Live connections are tracked separately.

## Disk space and logs

Preview with `cli-remote cleanup`, then use `cli-remote cleanup --apply` after reviewing the list. Prefetch any older Codex archives needed offline to mark them for retention. Use `cli-remote logs --lines 100` to inspect recent local events.

When [reporting an issue](https://github.com/wadaxiyang/cli-remote/issues), include versions on both machines, the backend and a redacted diagnostic summary. Remove tokens, SSH addresses, private paths and conversation content before sharing.
