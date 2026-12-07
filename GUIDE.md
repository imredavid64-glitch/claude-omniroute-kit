# GUIDE: manual setup (macOS / Linux fallback, or if the installer fails)

Use this if the installer breaks on your machine (the macOS and Linux paths have never been run on real hardware), or if you want to understand what it does. It reproduces the installer's end result by hand. Faster path first: [SETUP.md](SETUP.md).

Everything below uses the files in this repo's `config/` folder as the source of truth for combos, providers and compression.

## 1. Prerequisites

```sh
node -v          # must be 22.22.2+ or 24.x-26.x
brew install node        # macOS, if needed (or https://nodejs.org)
npm i -g @anthropic-ai/claude-code   # if Claude Code isn't installed (or use the official installer)
```

## 2. Install OmniRoute (the gateway)

```sh
npm i -g omniroute@3.8.53        # the tested version
```

## 3. Create secrets and start it (loopback only)

```sh
mkdir -p ~/.omniroute && chmod 700 ~/.omniroute
cat > ~/.omniroute/.env <<EOF
JWT_SECRET=$(openssl rand -base64 48)
API_KEY_SECRET=$(openssl rand -hex 32)
STORAGE_ENCRYPTION_KEY=$(openssl rand -hex 32)
STORAGE_ENCRYPTION_KEY_VERSION=v1
INITIAL_PASSWORD=$(openssl rand -hex 12)
PORT=20128
OMNIROUTE_PORT=20128
HOSTNAME=127.0.0.1
HOST=127.0.0.1
OMNIROUTE_SERVER_HOST=127.0.0.1
REQUIRE_API_KEY=true
EOF
chmod 600 ~/.omniroute/.env
# These are exactly the variables installer/lib/steps.mjs writes.
cat > ~/.omniroute/start.sh <<EOF
#!/bin/sh
set -a; . "$HOME/.omniroute/.env"; set +a
exec omniroute serve --daemon --no-open --no-tray --port 20128
EOF
chmod 700 ~/.omniroute/start.sh
~/.omniroute/start.sh
```

Back up `~/.omniroute/.env`. Dashboard: <http://127.0.0.1:20128>, password is `INITIAL_PASSWORD`.

## 4. In the dashboard

1. **API keys:** create one for Claude Code. Copy it.
2. **Providers:** add DuckDuckGo AI Chat and Kilo Gateway (keyless), then Groq / NVIDIA NIM / OpenRouter with your free keys (see `config/providers.json`).
3. **Combos:** create `unlimited` and `unlimited-fast`. Members and order are in `config/combos.json`. Only keep models that actually answer a *tool-call* request; text-only models stall an agent. (Skipping this check is what `--no-probe` does and is not recommended.)
4. **Compression:** enable `lite` and `session-dedup` (values in `config/compression.json`). Leave tool-result truncation, caveman and the rtk engine **off**.

## 5. RTK (the Bash-output token optimizer)

```sh
brew install rtk        # macOS
# or: curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
rtk gain                # verify it works
cp config/RTK.md ~/.claude/RTK.md
grep -q '@RTK.md' ~/.claude/CLAUDE.md 2>/dev/null || echo '@RTK.md' >> ~/.claude/CLAUDE.md
```

Then add this to `~/.claude/settings.json` under `hooks.PreToolUse` (only if `rtk gain` succeeded):

```json
{ "matcher": "Bash", "hooks": [{ "type": "command", "command": "rtk hook claude" }] }
```

## 6. Point Claude Code at the gateway

Back up first: `cp ~/.claude/settings.json ~/.claude/settings.json.bak`. Then **merge** (do not replace) the `env` block from `config/claude-settings.json` into `~/.claude/settings.json`, filling in:

- `ANTHROPIC_BASE_URL` = `http://127.0.0.1:20128`
- `ANTHROPIC_AUTH_TOKEN` = the gateway API key from step 4
- `ANTHROPIC_MODEL` = `unlimited`; `ANTHROPIC_SMALL_FAST_MODEL` and `ANTHROPIC_DEFAULT_HAIKU_MODEL` = `unlimited-fast`
- keep the other `env` entries in the template as-is
- `CLAUDE_CODE_MAX_CONTEXT_TOKENS` = `128000` (use `1000000` only if a Claude subscription is first in the combo)

## 7. Start at login

**macOS (launchd):** save as `~/Library/LaunchAgents/dev.omniroute.gateway.plist`, using absolute paths (find yours with `which node`), with a small script that loads `~/.omniroute/.env` and runs `omniroute serve --daemon --no-open --no-tray`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
<key>Label</key><string>dev.omniroute.gateway</string>
<key>ProgramArguments</key><array><string>/bin/sh</string><string>/Users/YOU/.omniroute/start.sh</string></array>
<key>RunAtLoad</key><true/>
</dict></plist>
```
```sh
launchctl load -w ~/Library/LaunchAgents/dev.omniroute.gateway.plist
```

**Linux (systemd user):** a `oneshot` unit with `RemainAfterExit=yes` and `ExecStart=/bin/sh %h/.omniroute/start.sh`, then `systemctl --user enable --now omniroute-gateway.service`.

## 8. Verify

```sh
curl -s -H "Authorization: Bearer <gateway key>" http://127.0.0.1:20128/v1/models | head
claude          # in a new terminal; run a task that uses a tool (e.g. "list files here")
```

Also confirm the gateway is **not** reachable from your LAN IP (it should be bound to 127.0.0.1 only).

## Uninstall

Restore your `settings.json` backup, unload/delete the autostart entry, `npm rm -g omniroute`, optionally `rm -rf ~/.omniroute` (this deletes your provider credentials).

---

*Caveat: this guide was written from the installer's source, not from a verified manual run on a Mac. Where anything here disagrees with the installer, the installer code (`installer/lib/*.mjs`) is authoritative.*
