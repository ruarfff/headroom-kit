# Validation

These checks describe what this package covers. They do not add providers or claim to fix open provider bugs.

## What CI runs

Linux and macOS CLI lifecycle checks run in GitHub Actions on `ubuntu-latest` and `macos-latest`. Those checks use stand-ins for the agents and, when `HEADROOM_KIT_INSTALL=1`, install the wheel and sdist and start a real Headroom proxy from an unrelated directory.

Live GUI checks are outside that matrix. `codex-app` and `copilot-app` are macOS-only. Tests check that the default Copilot launch sets the proxy endpoint for the child process, leaves both profiles alone and skips provider setup. The opt-in isolated profile has separate tests for provider updates, schema rejection and interrupted setup. VS Code isolation is covered by unit tests with a stand-in editor.

## Copilot app

On macOS, a live check with GitHub Copilot 1.7.0 and Headroom 0.46.0 used the same signed-in profile for both launches. The wrapped app answered a prompt with Grok 4.7 High. The dedicated proxy's request count rose from 0 to 2. After a full quit and normal launch, Copilot restored the same chat, first reply and model. It answered a second prompt while the proxy was still running. The count stayed at 2.

To repeat this check, use a separate proxy port with no other clients. Compare `requests.total` at `http://127.0.0.1:<port>/stats` before and after each reply. The count should increase only on the wrapped launch. The number of requests per prompt can vary.

In a separate macOS check, launching a temporary app normally, through Kit, then normally again gave only the middle process `COPILOT_API_URL`. All three used the default profile selection. In a loopback-only test, Copilot CLI 1.0.91-0 sent model discovery and a GPT-5.4 Responses request to a local server that rejected the request.

### Earlier isolated profile checks

Manual checks with Copilot app 1.1.26 verified GPT Responses and Claude Chat Completions through Headroom, preserved the normal profile's files during isolated launches, and confirmed that a normal app launch still sends requests directly to Copilot.

For Copilot app 1.1.27, read-only inspection of schema 166 confirmed that the managed tables retain the supported columns, types, defaults, foreign keys, and unique constraints. Its app-state triggers affect a different key from Kit's model selection. Fixture tests cover schema 166 configuration without changing the schema version, unknown-version rejection, and changed-column rejection for both supported versions. Live routing with 1.1.27 has not yet been verified.

## Not verified

- Windows. It is not a target of this package.
- Live Linux agent sessions. The CLI lifecycle checks run there; the real Codex, Copilot, Pi, and OpenCode sessions were exercised on macOS.
- Other GUI chat paths, remote editor hosts, and Copilot enterprise domains.
- Every model and interactive model switch.
- Compression quality under load.

Known limits:

- Custom CA negotiation can look like an authentication failure.
- Older Copilot CLIs can ignore `COPILOT_API_URL`.
- Live routing and interactive model switching are not fully checked.

OpenAI Chat Completions and Responses without an advertised retrieval tool stay lossless. Responses with a Headroom retrieval tool use the selected profile when CCR marker injection is enabled. Unit tests cover tool formats, marker requirements, the profile's size floor, and request-local policy under concurrent calls. Live GUI routing remains outside CI.
