# Configuration

A normal install needs no config file. The built-in defaults are below.

## Precedence

1. `HEADROOM_*` environment variables for one launch
2. `--config PATH`
3. Built-in defaults

The file is a JSON object. It holds non-secret integration defaults only: executable names, ports, browser behaviour, and editor paths. Do not put tokens, passwords, or provider keys in it.

```json
{
  "startupTimeout": 180,
  "openDashboard": true,
  "codexExecutable": "codex",
  "codexPort": 8788,
  "copilotPort": 8787,
  "piPort": 8790,
  "opencodePort": 8791,
  "vscodeChannel": "stable",
  "vscodePort": 8787
}
```

```sh
headroom-kit --config ./headroom-kit.json run codex --
HEADROOM_CODEX_PORT=8789 headroom-kit run codex --
```

Unset a variable to use the file or the built-in default. An empty value is an error. Unknown keys are errors. Validation happens in the CLI.

## Runtime versions

Kit requires the Headroom version pinned in `pyproject.toml`, installed with Kit. `headroom-kit --version` prints the Kit version and the installed Headroom version. It does not start a proxy, and `HEADROOM_VERSION` does not change the reported version.

These are rejected, with a message that tells you what to remove:

| Rejected setting | What to use instead |
| --- | --- |
| `HEADROOM_VERSION` | Install Kit with its pinned Headroom dependency. Do not select a version at launch. |
| config `version` | Same. The dependency pin is the version. |
| config `uv` | Not used. Kit does not download Python packages at launch. |
| config `python` | Not used. Detached processes use the interpreter that installed Kit. |

`headroom` remains Headroom's own command. Kit does not wrap or replace it. Copilot login is `headroom-kit copilot-auth login`, which runs in this install and uses Headroom's TLS handling. A separate `headroom` executable is not required and is not on `PATH` after `uv tool install`.

Headroom may download model files, such as Kompress weights, the first time a proxy starts. That is Headroom's download, not a Kit package install. Proxy readiness does not mean the model is ready.

## Options

| Environment variable | Default | Config key |
| --- | --- | --- |
| `HEADROOM_STARTUP_TIMEOUT` | 180 seconds | `startupTimeout` |
| `HEADROOM_OPEN_DASHBOARD` | `true` | `openDashboard` |
| `HEADROOM_CODEX_EXECUTABLE` | `codex` | `codexExecutable` |
| `HEADROOM_CODEX_PORT` | 8788 | `codexPort` |
| `HEADROOM_CODEX_APP_PATH` | macOS bundle `com.openai.codex` | `codexAppPath` |
| `HEADROOM_COPILOT_EXECUTABLE` | `copilot` | `copilotExecutable` |
| `HEADROOM_COPILOT_PORT` | 8787 | `copilotPort` |
| `HEADROOM_COPILOT_APP_PATH` | `/Applications/GitHub Copilot.app` | `copilotAppPath` |
| `HEADROOM_COPILOT_APP_DATA_DIR` | Unset. Copilot uses its normal profile. | `copilotAppDataDir` |
| `HEADROOM_PI_EXECUTABLE` | `pi` | `piExecutable` |
| `HEADROOM_PI_PORT` | 8790 | `piPort` |
| `HEADROOM_OPENCODE_EXECUTABLE` | `opencode` | `opencodeExecutable` |
| `HEADROOM_OPENCODE_PORT` | 8791 | `opencodePort` |
| `HEADROOM_VSCODE_CHANNEL` | `stable` or `insiders` | `vscodeChannel` |
| `HEADROOM_VSCODE_EXECUTABLE` | `code` or `code-insiders` | `vscodeExecutable` |
| `HEADROOM_VSCODE_PORT` | 8787 | `vscodePort` |
| `HEADROOM_VSCODE_USER_DATA_DIR` | dedicated profile | `vscodeUserDataDir` |
| `HEADROOM_VSCODE_EXTENSIONS_DIR` | channel extensions | `vscodeExtensionsDir` |

Ports are 1–65535. Codex, Pi, and OpenCode each need their own port. Copilot CLI, the Copilot app, and the editor can share a port when they use the same Headroom OAuth credential. Executables are names on `PATH` or a single path, not a shell command.

`openDashboard` opens the selected agent's dashboard after its proxy is ready, including when it reuses a running proxy. Use JSON `false` or `HEADROOM_OPEN_DASHBOARD=0` to disable it. The environment setting accepts `true`/`false`, `on`/`off`, and `1`/`0` (case-insensitive).

When Pi or OpenCode explicitly selects `github-copilot`, Kit opens the shared Copilot proxy's dashboard.

Kit uses `open` on macOS and `xdg-open` on Linux when `DISPLAY` or `WAYLAND_DISPLAY` is set. SSH sessions, headless Linux sessions, and systems without an opener skip browser launch. Agent help, status, stop, and authentication commands do not open the dashboard. Browser errors do not stop the agent; the opener has a three-second timeout.

Leave `copilotAppDataDir` unset to share your usual Copilot history, models and settings across launches. Kit passes the local endpoint to the app process and leaves the profile database alone.

Setting this option selects an isolated profile. Use an empty directory or an existing Kit profile. It must be separate from `~/.copilot` and any inherited `COPILOT_HOME`, including their ancestors and children. Kit rejects links that escape the private profile. See [how to reopen an older Kit profile](usage.md#copilot-macos-app).

## Compression and storage

Managed proxies use Headroom's `coding` profile unless you override it. Explicit `HEADROOM_*` compression and metrics variables pass through. Routing, auth, privacy, process settings, semantic caching, and rate limiting stay under Kit's control.

OpenAI Chat Completions stay lossless. Responses use the selected compression profile only when the request advertises a Headroom retrieval tool and CCR marker injection is enabled. Otherwise they stay lossless, including OpenAI-wire Copilot clients without that tool. Kit does not inject a tool into requests that do not advertise one.

The Codex CLI launcher supplies a Headroom MCP retrieval server for that launch. It uses the same interpreter and local proxy, enables only `headroom_retrieve`, and marks the server as required. Requests can then recover content removed by compression. The Responses size gate uses the profile's block-compression floor instead of Headroom's separate 512-byte minimum.

To change a setting that is part of the proxy identity, stop the proxy and launch again:

```sh
headroom-kit stop 8787
HEADROOM_SAVINGS_PROFILE=balanced headroom-kit run copilot --
```

Stopping interrupts attached clients. Clients that share a port must use matching settings.

| Environment variable | Managed proxy default |
| --- | --- |
| `HEADROOM_STATELESS` | Unset, so persistence stays on. Set `1` to opt out. |
| `HEADROOM_TELEMETRY` | `on` for local telemetry. Set `off` to disable it. |
| `HEADROOM_WORKSPACE_DIR` | `~/.headroom` |
| `HEADROOM_SAVINGS_PATH` | `<workspace>/headroom-kit/<port>/proxy_savings.json` |
| `HEADROOM_SAVINGS_EVENTS_PATH` | `<workspace>/savings_events.jsonl` |

Kit also forces `HEADROOM_BEACON=off`, disables message and wire logs, and sets `DO_NOT_TRACK=1`. Credentials stay out of the control socket. Locks and sockets live in `/tmp/headroom-kit-<uid>`.
