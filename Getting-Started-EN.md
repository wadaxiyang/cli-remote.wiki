[Home](https://github.com/wadaxiyang/cli-remote/wiki/Home) · [简体中文](https://github.com/wadaxiyang/cli-remote/wiki/Getting-Started-ZH) / **English** · [Commands](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN)

The **center** holds your logins and runs vendor CLIs. The **worker** holds the project and runs file operations, shell commands, tests and Git. Replace `devbox` with the center's SSH alias or `user@host`.

## 1. Install Lite on both machines

Use Linux x64 or ARM64 with glibc. Workers need an executable user directory and an SSH client. Lite includes the runtime, so workers can run it without Bun, Node.js or a separate vendor CLI installation.

```sh
curl -fsSL https://github.com/wadaxiyang/cli-remote/releases/latest/download/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
cli-remote --version
```

Persist the PATH setting in your shell configuration. Check that non-interactive SSH and Paseo can also find the executable. [Offline installation (Chinese)](https://github.com/wadaxiyang/cli-remote/blob/master/docs/distribution.md#部署)

For guided setup, run `cli-remote init` in a terminal on each machine (Chinese prompts). Choose 1 on the center, then 2 on the worker. Check the SSH alias, center ID and versions before confirming. The wizard installs Codex on demand. The scripted commands below install the worker package immediately by default.

Run `cli-remote` in a terminal for the management menu (Chinese). Use ↑ ↓ and Enter to select an action, Esc to go back and q to quit. Once bound, choose **Paseo 插件** on the worker to check or install the plugin.

## 2. Set up the center once

Install and sign in to the backends you plan to use. Run only the login commands you need.

[CLI v0.3.4](https://github.com/wadaxiyang/cli-remote/blob/v0.3.4/docs/releases/v0.3.4.md) requires Codex `0.178.0` on both machines. Lite syncs the worker execution package. The other tested versions are Claude Code `2.1.354`, the public managed Grok build `1.0.116` and DSH `0.3.0-rc.4`.

| Backend | Sign in | cli-remote name |
| --- | --- | --- |
| Claude Code | `claude auth login` | `cc` |
| OpenAI Codex | `codex login` | `codex` |
| Grok Build | `grok login` | `grok` |
| DeepSeek Harness | `dsh web` | `dsh` |

```sh
cli-remote init center
cli-remote daemon status
cli-remote cli list
```

Existing installations work directly. See [managed CLIs](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN#cli) to manage one backend independently.

For [Claude Linux isolation](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN#runtime), configure the runtime after center setup. After binding the worker, authorize the separate login with `cli-remote cc --cli auth login`.

Claude Code 2.1.354 supports Opus 5.6 and Sonnet 5.6. Update Claude Code separately on the center after updating Lite. Once signed in, run `cli-remote models cc --refresh` from the worker project. Availability depends on the account, organization policy and project settings.

The optional [Web plugin](https://github.com/wadaxiyang/cli-remote/blob/v0.3.4/history-web/README.md) shows session history and schedules Claude tasks on the center. Run `cli-remote web passwd` on the center to set the username and a password of at least 5 characters. Choose an existing center directory or leave it blank for a private directory. Web research and scheduling are off by default.

## 3. Bind each worker

Set the login, port and jump host in the worker's `~/.ssh/config`. This example uses port 2222.

```sshconfig
Host devbox
    HostName dev.example.com
    User alice
    Port 2222
```

Check that SSH works without prompting, then register the worker.

```sh
ssh -o BatchMode=yes devbox true
cli-remote init worker --host devbox
cli-remote status
```

Add `--lazy` to the `init worker` command to defer the Codex execution package until the first Codex session. For workers without internet access, run `export CLI_REMOTE_DOWNLOAD=ssh` before binding.

## 4. Verify from the project directory on the worker

Choose a backend you signed in to. This example uses Claude Code.

```sh
cli-remote cc doctor
cli-remote usage cc
```

In your ACP client, set the executable to `cli-remote`, pass `cc` as the argument and use the project root as the working directory. Put shared instructions in `AGENTS.md` and Claude-specific additions in `CLAUDE.md`. [Other backends and permissions](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN#acp)

## 5. Optional Paseo setup

Run these commands on the worker hosting Paseo Daemon. Install Paseo's own runtime separately.

[Plugin v1.2.7](https://github.com/wadaxiyang/cli-remote/tree/paseo-plugin-v1.2.7/paseo-plugin) uses Paseo SDK 0.22.0 and supports Paseo 0.21.5 or later. You can browse models without opening a project. Starting a session requires an absolute project path on the worker.

Codex auto reviews wait up to 10 minutes by default. Set a timeout in seconds in the plugin settings and follow pending reviews in the chat footer.

```sh
paseo daemon config set pluginsEnabled true
paseo plugin install github:wadaxiyang/cli-remote:paseo-plugin
paseo plugin ls cli-remote
```

Connect the Paseo client to the worker, open a project and choose a provider labeled **(Remote)**. Set defaults under **Settings → Plugins → cli-remote**. Update the plugin separately with `paseo plugin update cli-remote`.

[Command reference](https://github.com/wadaxiyang/cli-remote/wiki/Commands-EN) · [Troubleshooting](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-EN)
