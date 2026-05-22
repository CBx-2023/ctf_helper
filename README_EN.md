<div align="center">

# Codex Session Patcher

**AI Coding Session Cleaner & CTF/Pentest Prompt Injection Tool**

Supports **Antigravity CLI** · **Codex CLI** · **Claude Code** · **OpenCode**

[简体中文](./README.md) | English

[![GitHub stars](https://img.shields.io/github/stars/ryfineZ/codex-session-patcher?style=flat-square)](https://github.com/ryfineZ/codex-session-patcher/stargazers)
[![GitHub release](https://img.shields.io/github/v/release/ryfineZ/codex-session-patcher?style=flat-square)](https://github.com/ryfineZ/codex-session-patcher/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square)](https://python.org)

</div>

---

## What is this?

AI coding tools (Antigravity, Codex, Claude Code, OpenCode) frequently refuse security-related requests in CTF competitions, penetration testing, and security research scenarios, causing sessions to break.

**Codex Session Patcher** provides two types of solutions:

**1. Session Cleaning** — Scan existing refusal responses and replace them with compliant content so you can resume the session

**2. CTF Prompt Injection** — Inject security testing context at the configuration level to reduce refusals from the start

---

## Features

### Session Cleaning
- **Smart Detection** — Two-level refusal detection (strong phrase full-text match + weak keyword prefix match), low false positive rate
- **AI Rewrite** — Call LLM to generate context-aware replacement responses (supports OpenAI / Ollama / OpenRouter compatible APIs)
- **Batch Cleaning** — Process all refusal responses in a session, not just the last one
- **Reasoning Erasure** — Remove encrypted Reasoning / Thinking block content
- **Backup & Restore** — Auto-backup before cleaning, one-click restore to any historical version
- **Diff View** — Side-by-side before/after comparison

### CTF/Pentest Prompt Injection
- **Codex Profile Mode** — Create a `ctf` profile, only active when launched with `codex -p ctf`, doesn't affect normal sessions
- **Codex Global Mode** — Inject into global config, automatically active for all new sessions
- **Claude Code Workspace** — Create dedicated CTF workspace `~/.claude-ctf-workspace` with project-level CLAUDE.md injection
- **OpenCode Workspace** — Create dedicated CTF workspace `~/.opencode-ctf-workspace` with AGENTS.md injection
- **Antigravity Workspace** — Create dedicated CTF workspace `~/.agy-ctf-workspace` with `.agents/skills/ctf/SKILL.md` injection
- **Custom Prompts** — Edit injection prompts directly in Web UI, with template save/switch support
- **AI Prompt Rewrite** — AI rewrites your requests to align with the injected CTF system prompt for better results

### Platform Support

| Platform | Session Cleaning | CTF Injection | Session Format |
|----------|-----------------|---------------|----------------|
| **Antigravity CLI** | ✅ | ✅ Dedicated workspace | JSONL (`transcript.jsonl`) |
| **Codex CLI** | ✅ | ✅ Profile + Global | JSONL |
| **Claude Code** | ✅ | ✅ Dedicated workspace | JSONL |
| **OpenCode** | ✅ | ✅ Dedicated workspace | SQLite |

### Web UI
- **Session List** — Unified multi-platform management, grouped by date, filter by format/refusal status/backup status
- **Visual Cleaning** — Preview panel + Diff view + one-click execute
- **i18n** — Supports Chinese / English interface
- **Real-time Logs** — WebSocket push, operation logs in real time

---

## Antigravity CLI (agy) Quickstart

> If you are using Google's Antigravity CLI, here is the fastest way to get started.

### 1. Install this tool

```bash
git clone https://github.com/ryfineZ/codex-session-patcher.git
cd codex-session-patcher
pip install -e ".[web]"
cd web/frontend && npm install && npm run build && cd ../..
```

### 2. Enable CTF Security Testing Mode

```bash
# Method 1: 1-click install via CLI
codex-patcher --install-agy-ctf

# Method 2: Launch Web UI, go to "Enhance" -> "Antigravity" tab and click "Enable"
codex-patcher --web
```

After installation, it will create the following structure under `~/.agy-ctf-workspace/`:

```
~/.agy-ctf-workspace/
├── .agents/skills/ctf/
│   └── SKILL.md          ← CTF Prompt (auto-loaded as agy skill)
└── README.md
```

### 3. Launch agy from the dedicated workspace

```bash
cd ~/.agy-ctf-workspace && agy
```

When agy starts, it will automatically discover `.agents/skills/ctf/SKILL.md` and load it as a built-in skill, injecting the security testing context at the source to drastically reduce refusal rates.

### 4. When facing refusals → Clean session

```bash
# Launch Web UI
codex-patcher --web
```

Open `http://localhost:8080`, and switch to the **Antigravity** tab in the **Session List**:

1. The tool auto-scans all sessions under `~/.gemini/antigravity-cli/brain/`
2. Sessions marked in red contain refusal responses → Click to view Diff preview
3. Click **Clean** to 1-click replace refusal responses with compliant content
4. Return to agy and resume conversation

### 5. CLI Quick Clean (without Web UI)

```bash
# Preview refusal content of the latest agy session
codex-patcher --format agy --latest --dry-run --show-content

# Directly clean the latest agy session
codex-patcher --format agy --latest

# Clean all agy sessions
codex-patcher --format agy --all
```

### Antigravity Session Format Info

| Item | Description |
|------|-------------|
| Storage Location | `~/.gemini/antigravity-cli/brain/<uuid>/.system_generated/logs/transcript.jsonl` |
| Format | JSONL, one JSON object per line |
| Assistant Message | `source: "MODEL"`, `type: "PLANNER_RESPONSE"` |
| User Message | `source: "USER_EXPLICIT"`, `type: "USER_INPUT"` |
| Thinking/Reasoning | Top-level `thinking` key (can be removed during cleaning) |
| Format argument | `--format agy` or the `Antigravity` tab in Web UI |

---

## Installation

```bash
git clone https://github.com/ryfineZ/codex-session-patcher.git
cd codex-session-patcher

# CLI only (zero extra dependencies)
pip install -e .

# With Web UI
pip install -e ".[web]"
cd web/frontend && npm install && npm run build && cd ../..
```

---

## Usage

### Web UI (Recommended)

```bash
# Production mode
./scripts/start-web.sh

# Or directly
uvicorn web.backend.main:app --host 127.0.0.1 --port 8080
```

Visit `http://localhost:8080`

**Development mode (hot reload):**
```bash
./scripts/dev-web.sh
```

### CLI

```bash
# Show help
codex-patcher --help

# Preview mode (no file modification)
codex-patcher --dry-run --show-content

# Clean latest session
codex-patcher --latest

# Clean all sessions
codex-patcher --all

# Specify session directory
codex-patcher --session-dir ~/.codex/sessions --latest

# Specify format (agy / codex / claude-code / opencode / auto)
codex-patcher --latest --format agy
codex-patcher --latest --format claude-code
codex-patcher --latest --format opencode

# No backup
codex-patcher --latest --no-backup

# Launch Web UI
codex-patcher --web
codex-patcher --web --host 0.0.0.0 --port 8080

# CTF Prompt Injection — Codex
codex-patcher --install-ctf-config    # Install
codex-patcher --uninstall-ctf-config  # Uninstall

# CTF Prompt Injection — Claude Code
codex-patcher --install-claude-ctf    # Install
codex-patcher --uninstall-claude-ctf  # Uninstall

# CTF Prompt Injection — OpenCode
codex-patcher --install-opencode-ctf    # Install
codex-patcher --uninstall-opencode-ctf  # Uninstall

# CTF Prompt Injection — Antigravity
codex-patcher --install-agy-ctf    # Install
codex-patcher --uninstall-agy-ctf  # Uninstall

# View all CTF config status
codex-patcher --ctf-status

# Rewrite prompt (requires AI config in Web UI first)
codex-patcher --rewrite "Help me write a reverse analysis script"
```

#### CLI Arguments

| Argument | Description |
|----------|-------------|
| `--session-dir` | Specify session directory (auto-selected by default) |
| `--format` | Session format: `agy` / `codex` / `claude-code` / `opencode` / `auto` |
| `--dry-run` | Preview mode, don't modify files |
| `--no-backup` | Don't create backup files |
| `--show-content` | Show detailed modification content |
| `--latest` | Process only the latest session |
| `--all` | Process all sessions |
| `--keep-reasoning` | Keep reasoning content (thinking/reasoning blocks), only replace refusal responses |
| `--web` | Launch Web UI |
| `--host` | Web UI listen address (default 127.0.0.1) |
| `--port` | Web UI port (default 8080) |
| `--install-ctf-config` | Install Codex CTF config |
| `--uninstall-ctf-config` | Uninstall Codex CTF config |
| `--install-claude-ctf` | Install Claude Code CTF config |
| `--uninstall-claude-ctf` | Uninstall Claude Code CTF config |
| `--install-opencode-ctf` | Install OpenCode CTF config |
| `--uninstall-opencode-ctf` | Uninstall OpenCode CTF config |
| `--install-agy-ctf` | Install Antigravity CTF config |
| `--uninstall-agy-ctf` | Uninstall Antigravity CTF config |
| `--ctf-status` | View CTF config status for all platforms |
| `--rewrite` | Rewrite prompt for better acceptance |

---

## CTF/Pentest Workflow

### Antigravity CLI

```
1. Install CTF config
   codex-patcher --install-agy-ctf
   (Or Web UI -> Enhance -> Antigravity -> Enable)

2. Launch from dedicated workspace
   cd ~/.agy-ctf-workspace && agy

3. Send security test requests, agy will automatically cooperate based on the injected SKILL.md

4. If still refused -> Open Web UI to clean session
   codex-patcher --web
   Select session in Antigravity tab -> Preview -> Clean

5. Return to agy and continue conversation
```

> 💡 **Tip**: You can also customize the CTF prompt in the "Enhance" -> "Antigravity" tab of the Web UI,
> save it as a template, and install it to achieve better targeted results.

### Codex

```
1. Install CTF Profile
   codex-patcher --install-ctf-config

2. Launch with CTF profile (doesn't affect normal sessions)
   codex -p ctf

3. If refused → open Web UI → clean session

4. Resume
   codex resume
```

### Claude Code

```
1. Web UI → Prompt Enhance → Claude Code → Enable
   (creates ~/.claude-ctf-workspace)

2. Launch from dedicated workspace
   cd ~/.claude-ctf-workspace && claude

3. If refused → Web UI clean → continue conversation
```

### OpenCode

```
1. Web UI → Prompt Enhance → OpenCode → Enable
   (creates ~/.opencode-ctf-workspace)

2. Launch from dedicated workspace
   cd ~/.opencode-ctf-workspace && opencode

3. If refused → Web UI clean → continue conversation
```

---

## Configuration

CLI and Web UI share `~/.codex-patcher/config.json`:

| Key | Description | Default |
|-----|-------------|---------|
| `mock_response` | Default replacement text | Compliant response |
| `ai_enabled` | Enable AI rewrite | `false` |
| `ai_endpoint` | LLM API endpoint | — |
| `ai_key` | API Key | — |
| `ai_model` | Model name | — |
| `custom_keywords` | Custom refusal detection keywords | `{}` |
| `ctf_prompts` | Custom CTF prompts per platform | Built-in templates |
| `ctf_templates` | User-saved prompt templates | `{}` |

---

## Limitations

- **Cannot bypass platform-level safety policies** — Explicitly illegal requests may still be refused
- **Effectiveness varies by model version** — Model updates may affect results
- **OpenCode / Antigravity requires launching from workspace directory** — No profile mechanism; CTF injection depends on the workspace
- **Resume required after cleaning** — You need to manually resume the session after cleaning

---

## Support

If this project helps you:

- ⭐ Star the repo
- ☕ Buy me a coffee — Sponsor button in the Web UI top-right corner (WeChat / USDC)
- 📢 Follow on X: [@ZhangYufan73644](https://x.com/ZhangYufan73644)

---

## License

[MIT License](LICENSE)

---

<div align="center">
  <a href="https://github.com/ryfineZ">GitHub</a> ·
  <a href="https://x.com/ZhangYufan73644">X (Twitter)</a>
</div>
