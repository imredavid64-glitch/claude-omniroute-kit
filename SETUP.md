# SETUP: get Claude Code + OmniRoute running fast

This sets up **Claude Code behind a local OmniRoute gateway** (automatic provider failover) with **token optimization** (RTK + OmniRoute compression). Nothing secret ships in this repo; you connect your own accounts.

> **Platform status (be aware):**
> | | Status |
> | --- | --- |
> | **Windows 11** | Tested by the author: unit tests, dry-run of the `.exe`, secret scan. |
> | **macOS** | Code paths written (launchd autostart, Homebrew for Node/RTK) but **never run on a real Mac**. The `.pkg` builds in CI but has never been installed. Use the "from source" route below first; if anything fails, follow [GUIDE.md](GUIDE.md). |
> | **Linux** | Same as macOS (systemd user unit), untested. |

## 0. What you need before starting

| Need | Why | How to get it |
| --- | --- | --- |
| **Node.js 22.22.2+ or 24-26** | OmniRoute requires it | Windows: `winget install OpenJS.NodeJS.LTS` (the installer offers this). macOS: `brew install node` or <https://nodejs.org> |
| **Claude Code** | The thing being routed | The installer offers to install it. Manual: <https://docs.claude.com/en/docs/claude-code/setup> |
| **Internet** | npm, RTK, provider logins | n/a |
| **(Optional) free API keys** | Much better models than the keyless floor | [Groq](https://console.groq.com/keys), [NVIDIA NIM](https://build.nvidia.com), [OpenRouter](https://openrouter.ai/keys). No card needed. |
| **(Optional) subscription logins** | Claude / ChatGPT / Copilot / Antigravity as providers | Opt-in per provider in the installer, default No. See the ToS warning in the README. |

You do **not** need to bring: Homebrew (only used if present), any existing OmniRoute, or any secrets. The installer generates fresh ones.

## 1. Pick your route

### macOS (main target): from source, most reliable

```sh
git clone https://github.com/imredavid64-glitch/claude-omniroute-kit.git
cd claude-omniroute-kit
sh install.sh            # add --dry-run first if you want a read-only preview
```

Open a **new terminal** afterwards and run `claude`.

### macOS: double-click installer

1. Download [`ClaudeOmniRouteSetup.pkg`](https://github.com/imredavid64-glitch/claude-omniroute-kit/releases/latest/download/ClaudeOmniRouteSetup.pkg).
2. It is unsigned, so **right-click > Open** (Gatekeeper), not double-click.
3. It installs the kit to `/usr/local/share/claude-omniroute-kit` and `/Applications/Claude OmniRoute Setup.command`, then opens that in Terminal. The setup runs as **you**, not root.
4. Re-run any time by opening `/Applications/Claude OmniRoute Setup.command`.

### Windows: double-click installer

1. Download [`ClaudeOmniRouteSetup.exe`](https://github.com/imredavid64-glitch/claude-omniroute-kit/releases/latest/download/ClaudeOmniRouteSetup.exe).
2. SmartScreen shows "Unknown publisher" (unsigned): **More info > Run anyway**.
3. It unpacks to `%LOCALAPPDATA%\claude-omniroute-kit`, installs Node if missing, adds Start-menu shortcuts (*Setup (re-run)*, *Health check*), and runs the guided setup. Log: `setup.log` in that folder.

### Windows: from source

```powershell
git clone https://github.com/imredavid64-glitch/claude-omniroute-kit.git
cd claude-omniroute-kit
.\install.ps1
```

### Unattended (any OS)

```sh
GROQ_API_KEY=... NVIDIA_API_KEY=... OPENROUTER_API_KEY=... sh install.sh --yes
```

Keyless providers plus any keys found in those env vars; no prompts.

## 2. What the setup answers you'll see

- **Provider API keys:** paste or press Enter to skip each.
- **OAuth subscriptions:** default **No**. Say yes only for accounts you are willing to route through a third-party gateway.
- **RTK install:** asks before installing (winget / brew / official script).
- **Plugins (Vercel, Resend):** off unless you say yes.
- **Autostart at login:** default **Yes**. Claude Code stops working if the gateway is down.

## 3. Check it worked

```sh
node installer/doctor.mjs
```

Read-only. Confirms the gateway enforces auth, combos are alive, and RTK is hooked. Then run `claude` in a new terminal.

## 4. Things that go wrong

| Symptom | Fix |
| --- | --- |
| "Node X is not supported" | Install Node 22.22.2+ or 24-26, open a new terminal. |
| Refuses: existing OmniRoute database | It won't overwrite an instance it didn't create. Use `--adopt --password <pw>`, or `--port N --data-dir DIR` for a separate one. |
| Port in use | `--port N` |
| A step fails | Error names the step. Re-run just it: `node installer/install.mjs --only <step>` |
| Models dead/rate-limited later | Free tiers rot. `node installer/install.mjs --only combos` |
| Claude Code can't connect after reboot | Gateway not running: re-run `--only autostart`, or start it with `omniroute serve --daemon` |
| Key auto-creation fails | The installer asks you to paste a key from the dashboard (<http://127.0.0.1:20128>) |

## 5. Back up / roll back

- **Back up** `~/.omniroute/.env`. Losing `STORAGE_ENCRYPTION_KEY` makes stored provider credentials unreadable.
- `~/.claude/settings.json` now contains the gateway key in plain text. Never commit or share it.
- **Roll back:** restore `~/.claude/settings.json.bak-omniroute-kit-<timestamp>`, remove the autostart entry (macOS: `launchctl unload -w ~/Library/LaunchAgents/dev.omniroute.gateway.plist` and delete the plist; Windows: `OmniRoute Gateway.vbs` in your Startup folder), and `npm rm -g omniroute`.

## 6. Building the installers yourself

```powershell
powershell -ExecutionPolicy Bypass -File packaging\windows\build-exe.ps1   # Windows -> dist\ClaudeOmniRouteSetup.exe
```
```sh
sh packaging/macos/build-pkg.sh 1.0.0                                      # macOS   -> dist/ClaudeOmniRouteSetup.pkg
```

Or push a `v*` tag and `.github/workflows/release.yml` builds both and attaches them to a GitHub release. Both builders run the secret scan first and refuse to build if it fails.

If you report a macOS failure, include the step name and the output of `node installer/doctor.mjs`.
