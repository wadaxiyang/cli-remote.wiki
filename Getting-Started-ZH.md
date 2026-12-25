[首页](https://github.com/wadaxiyang/cli-remote/wiki/Home) · **简体中文** / [English](https://github.com/wadaxiyang/cli-remote/wiki/Getting-Started-EN) · [命令速查](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH)

**中心机**保存登录状态并运行厂商 CLI。**工作机**保存项目，执行文件读写、Shell、测试和 Git 命令。下面的 `devbox` 是中心机的 SSH 别名，请换成自己的别名或 `user@host`。

## 1. 两端安装 Lite

支持 Linux x64 和 ARM64（glibc）。工作机需要可执行的用户目录和 SSH 客户端。无需安装 Bun、Node.js 或厂商 CLI。

```sh
curl -fsSL https://github.com/wadaxiyang/cli-remote/releases/latest/download/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
cli-remote --version
```

将 PATH 设置写入自己的 Shell 启动文件，确保非交互 SSH 和 Paseo 也能找到程序。[离线部署](https://github.com/wadaxiyang/cli-remote/blob/master/docs/distribution.md#部署)

也可在两端运行 `cli-remote init` 使用向导。先选 1 配置中心机，再在工作机选 2，输入 SSH 别名，核对中心机 ID 和版本。确认后绑定，默认按需安装 Codex。下面是等价的脚本入口，脚本默认立即安装执行包。

在终端运行 `cli-remote` 打开管理首页。按 ↑ ↓ 选择，回车打开，Esc 返回，q 退出。绑定后可在工作机进入 **Paseo 插件** 检查或安装插件。

## 2. 中心机只需配置一次

先安装并登录需要的后端。只使用其中一家时，仅运行对应的登录命令。

[CLI v0.3.5](https://github.com/wadaxiyang/cli-remote/blob/v0.3.5/docs/releases/v0.3.5.md) 要求中心机和工作机使用 Codex `0.178.0`。工作机执行包由 Lite 同步。其他后端的验证版本为 Claude Code `2.1.354`、Grok 公开托管版 `1.0.116` 和 DSH `0.3.0-rc.4`。

| 后端 | 登录命令 | cli-remote 名称 |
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

现有 CLI 可直接使用。希望单独管理某家的版本时，参见[托管安装](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH#cli)。

如需 [Claude Linux 隔离](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH#runtime)，在中心机初始化后配置。隔离登录独立，绑定工作机后用 `cli-remote cc --cli auth login` 授权。

Claude Code 2.1.354 支持 Opus 5.6 和 Sonnet 5.6。升级 Lite 后仍需在中心机单独更新 Claude Code。登录后，在工作机项目目录运行 `cli-remote models cc --refresh`。具体可用模型取决于账号、组织策略与项目设置。

可选的 [Web 插件](https://github.com/wadaxiyang/cli-remote/blob/v0.3.5/history-web/README.md)支持查看会话历史和配置 Claude 夜间任务。在中心机运行 `cli-remote web passwd` 设置账号和密码。密码至少 5 个字符。创建任务时可填写中心机已有目录或留空使用独立目录。联网检索和自动调度默认关闭。

## 3. 在每台工作机上绑定

推荐把账号、端口和跳板机写入工作机的 `~/.ssh/config`。下面的示例使用端口 2222。

```sshconfig
Host devbox
    HostName dev.example.com
    User alice
    Port 2222
```

验证无需输入密码即可连接，再注册工作机。

```sh
ssh -o BatchMode=yes devbox true
cli-remote init worker --host devbox
cli-remote status
```

暂时不用 Codex 时，在 `init worker` 命令末尾加 `--lazy`，首次启动 Codex 时再安装执行包。工作机无法访问公网时，可在绑定前执行 `export CLI_REMOTE_DOWNLOAD=ssh`。

## 4. 在工作机项目目录验证

选择已经登录的一家检查。下面以 Claude Code 为例。

```sh
cli-remote cc doctor
cli-remote usage cc
```

在 ACP 客户端中将命令设为 `cli-remote`，参数填 `cc`，工作目录指向项目根目录。通用项目规则写入 `AGENTS.md`，Claude 特有规则写入 `CLAUDE.md`。[其他后端与权限](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH#acp)

## 5. 使用 Paseo，可选

在运行 Paseo Daemon 的工作机上执行。Paseo 自身需要的运行环境单独安装。

[插件 v1.2.8](https://github.com/wadaxiyang/cli-remote/tree/paseo-plugin-v1.2.8/paseo-plugin) 使用 Paseo SDK 0.22.0，最低支持 Paseo 0.21.5。没有打开项目时可浏览模型，启动会话需要工作机上的绝对项目路径。

Codex 自动审批默认等待 10 分钟。可在插件设置里按秒调整超时，在聊天底部查看等待进度。

```sh
paseo daemon config set pluginsEnabled true
paseo plugin install github:wadaxiyang/cli-remote:paseo-plugin
paseo plugin ls cli-remote
```

在 Paseo 客户端连接工作机，打开项目，选择带 **(Remote)** 标识的后端。默认权限在 **Settings → Plugins → cli-remote** 修改。以后单独运行 `paseo plugin update cli-remote` 更新插件。

[命令速查](https://github.com/wadaxiyang/cli-remote/wiki/Commands-ZH) · [连接、模型列表与沙箱排查](https://github.com/wadaxiyang/cli-remote/wiki/Troubleshooting-ZH)
