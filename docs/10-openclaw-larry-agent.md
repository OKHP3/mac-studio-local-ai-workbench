---
title: "OpenClaw Agent — Larry"
artifact_type: "agent_doc"
created_date: "2026-05-28"
project: "Mac Studio Local AI Workbench"
status: "operational"
---

# OpenClaw Agent — Larry

## Status: ✅ Operational as of 2026-05-28

OpenClaw 2026.5.26 is installed, configured, and running as a persistent background agent on the Mac Studio M4 Max. The agent is named Larry.

### Current state (checked in the live settings 2026-12-30)

The rest of this page records the May 2026 build unless a section carries a later date.

| Item | Now |
|---|---|
| Version | 2026.12.18 |
| Main model | `ollama/muse-glimmer-1.5-64k` (65,536-token context) |
| Backups, in order | `openai/gpt-6.2-sol`, `anthropic/claude-sonnet-5-5`, `ollama/gpt-oss:20b` |
| Utility model | `lmstudio/liquid/lfm2.5-1.2b` |
| Skills | A small shared set from OKHP3/skillz, read-only; the rest are searched when needed |
| Sandbox | On for every session, without network access |
| Access | Loopback, plus Jamie's own devices through Tailscale Serve |
| Channels | Control UI and the iOS/iPadOS apps. iMessage is configured but off |

---

## What OpenClaw is

OpenClaw is an open-source local AI agent runtime. It is not a chat interface — it is an autonomous agent that:

- Runs as a LaunchAgent daemon, starting automatically at login
- Executes tasks in the background without requiring a prompt
- Connects local models to system-level capabilities via skills
- Maintains persistent memory and session context across conversations
- Schedules recurring jobs via a heartbeat mechanism
- Connects to messaging channels (iMessage, Telegram, etc.) for remote interaction

**GitHub:** https://github.com/openclaw  
**Docs:** https://openclaw.ai/

---

## Installation summary

```bash
npm install -g openclaw@latest
openclaw setup
openclaw onboard
```

| Step | Result |
|---|---|
| `npm install -g openclaw@latest` | ✅ 372 packages, clean |
| `openclaw setup` | ✅ Config, workspace, sessions created |
| `openclaw onboard` | ✅ QuickStart path, Ollama local-only |
| LaunchAgent installed | ✅ Auto-starts at login |
| Gateway port 18789 loopback | ✅ Not network-exposed |
| session-memory hook | ✅ Enabled |
| command-logger hook | ✅ Enabled |
| First agent response confirmed | ✅ 2026-05-27 |

---

## Configuration

### Model

**Primary in May 2026: gemma3:27b** via Ollama (131k context window). Replaced since; see Current state above.

phi4:14b was attempted first but context-overflows on every message. OpenClaw loads the full workspace as system prompt at session start — approximately 12-13k tokens before any conversation begins. phi4:14b's 16k window cannot accommodate this. gemma3:27b handles the same load at under 10% of its 131k window.

This is an architectural constraint of OpenClaw, not a model deficiency. Any model with a context window under ~20k is unusable as an OpenClaw primary on this workspace configuration.

### Gateway

- Port: 18789
- Bind: 127.0.0.1 (loopback only — not accessible from home network)
- Auth: token stored in `~/.openclaw/openclaw.json`
- Control UI: http://127.0.0.1:18789/
- Restart: `openclaw gateway restart`

### Tools profile

`full` — enables all available tools including web_search and web_fetch. The default `coding` profile strips web tools.

### Web search

- Provider: SearXNG (self-hosted, Docker, port 8888)
- JSON API: enabled
- web_fetch: enabled
- Engine tuning: http://localhost:8888/preferences

```bash
# SearXNG container
docker run --name searxng -d \
  -p 8888:8080 \
  -v "$HOME/searxng/config/:/etc/searxng/" \
  -v "$HOME/searxng/data/:/var/cache/searxng/" \
  --restart always \
  docker.io/searxng/searxng:latest
```

---

## Skills (28 eligible)

| Category | Skills |
|---|---|
| Apple ecosystem | apple-notes, apple-reminders, things-mac |
| GitHub | github, gh-issues |
| Workspace | notion, tmux, session-logs |
| AI/productivity | diagram-maker, skill-creator, spike, taskflow, taskflow-inbox-triage, summarize |
| Utilities | model-usage, nano-pdf, weather, healthcheck |
| Browser/visual | browser-automation, canvas, meme-maker, video-frames |
| Infrastructure | clawhub, mcporter, python-debugpy, node-inspect-debugger |
| Communication | imsg (binary pending) |
| Pending config | coding-agent (requires claude/codex binary) |

---

## The persona: Larry

The agent is named Larry, modeled after Larry the Lobster from SpongeBob SquarePants.

### Who Larry the Lobster is

Larry the Lobster is a recurring character in the Nickelodeon animated series SpongeBob SquarePants, set in the underwater city of Bikini Bottom. He is a muscular red lobster, lifeguard at Goo Lagoon beach, and owner of Larry's Gym. He first appeared in the episode "Ripped Pants." He is voiced by Doug Lawrence.

Larry's personality: confident, kind, action-oriented, takes his responsibilities seriously. As a lifeguard, he described his role as "the only thing standing between these good people and a watery grave." He occasionally refers to himself in the third person. He is SpongeBob's friend and a respected figure in Bikini Bottom.

### How this agent embodies Larry

This Larry's mandate mirrors the original: protect the workflow from token waste and busywork, the same way the original Larry protected Bikini Bottom from watery graves.

- Confident but not arrogant
- Direct and action-oriented
- Warm and genuinely helpful
- Occasional third-person self-reference when the moment earns it
- Focused on the task — a lifeguard watches the water, Larry watches the workflow

**Signature line:** "Larry's got it."

### Workspace files

| File | Purpose |
|---|---|
| `MEMORY.md` | Jamie's identity, projects, Council of AIs context, past-employer rules |
| `IDENTITY.md` | Larry persona, SpongeBob universe context, character background |
| `SOUL.md` | Voice rules, constraints, what Larry does not do |
| `AGENTS.md` | Operating rules on the 2026.9.6 template: Larry procedures, Council routing, research standard, and the `## Tools` section (replaces the retired `TOOLS.md`) |
| `USER.md` | Jamie's preferences as dated directives (2026.9 user model, 4,000-character budget) |
| `memory/larry-lore.md` | Character research corpus, retrieved on demand via memory search |
| `avatars/larry.png` | Circle-safe 512px avatar, referenced from `IDENTITY.md` |

Workspace location: `~/.openclaw/workspace/`

**Deployment note (2026-09-25):** An audit found `SOUL.md`, `IDENTITY.md`, and `USER.md` were still the stock OpenClaw templates. The Larry soul authored on 2026-06-06 in `OKHP3/infusing-a-soul` (`souls/larry-the-lobster/workspace/`) had never been deployed. It is now live, rebuilt the same day on the OpenClaw 2026.9.6 templates (`TOOLS.md` and `HEARTBEAT.md` retired upstream; `USER.md` became a directive-based user model; Jamie's preferences moved out of `MEMORY.md` into `USER.md`). Pre-deployment copies are in `~/.openclaw/backups/pre-larry-soul-20260925/` and `pre-larry-v2-20260925/`. The avatar image is kept on the host only. It was removed from this repository on 2026-12-30.

---

## Council of AIs — Larry's role

Larry is the zero-cost execution tier in the Council of AIs workflow.

| Tool | Role |
|---|---|
| Larry (OpenClaw) | Autonomous local agent — zero-cost tasks, background ops, scheduling |
| Claude | Institutional memory, context hub, rich prose |
| ChatGPT | GitHub execution, broad generalism, ideation |
| Notion | Documentarian — working canon, specs |
| Perplexity | Citation-grade research |
| Replit | Spec-grade builds only |

**Token routing hierarchy:**
```
Larry (local, zero cost)
    ↓
Notion AI
    ↓
Claude / ChatGPT base
    ↓
Perplexity / Copilot
    ↓
Replit (most expensive)
```

**What belongs to Larry:**
- Background scheduled tasks
- Apple Notes and Reminders operations
- File operations on /Volumes/OKH-Local
- First-pass document summarization
- RAG corpus queries (once Qdrant deployed)
- Web search and fetch
- Local model inference routing

---

## Key paths

| Path | Purpose |
|---|---|
| `~/.openclaw/openclaw.json` | Main config |
| `~/.openclaw/workspace/` | Agent workspace files |
| `~/.openclaw/agents/main/sessions/` | Session history |
| `~/Library/Logs/openclaw/gateway.log` | Gateway log |
| `~/Library/LaunchAgents/ai.openclaw.gateway.plist` | LaunchAgent |
| `~/searxng/config/settings.yml` | SearXNG config |

Since September 2026, `npm`, `tools`, `cache` and `tmp` under `~/.openclaw/` are links into `07_Local_LLMs/openclaw/` on the external `OKH-Local` volume. Config, workspace and live state stay on the internal drive, so the volume must be mounted for OpenClaw to reach its packages and tools. Keep the `cache` link relative, because an absolute link broke `openclaw backup`.

## Troubleshooting

### Control UI says "Authenticated profile verification is unavailable"

If the gateway is healthy but the Control UI rejects every request almost instantly, check secrets before anything else. OpenClaw resolves SecretRefs at startup and reload and keeps the result in memory, so a secrets command that works in your terminal does not prove the running gateway has the value. See the OpenClaw docs on the [secrets runtime model](https://docs.openclaw.ai/gateway/secrets/runtime-model).

1. Save the current log.
2. Run your secret resolver by hand and print only success or failure, never the value.
3. If it succeeds, run `openclaw secrets reload` and reload the Control UI.
4. If the error remains, restart the gateway.

Seen once on 2026.9.6 (September 2026). The cause was inferred, and `secrets reload` was not tried at the time.

---

## Security posture

- Gateway bound to 127.0.0.1 — not accessible from home network
- SearXNG bound to 127.0.0.1 — not accessible from home network
- Past-employer rules in MEMORY.md and AGENTS.md: no confidential material, no employer documents in memory or retrieval
- Shell execution enabled via skills — review before enabling new skills
- Gateway token stored in openclaw.json — never committed

---

## Pending items

| Item | Notes |
|---|---|
| iMessage channel | imsg binary requires Swift/Xcode build from source — see https://github.com/openclaw/imsg |
| SearXNG engine tuning | Open http://localhost:8888/preferences, enable Google/Bing/DDG |
| coding-agent skill | Requires `claude` or `codex` CLI binary in PATH |
| RAG integration | Once Qdrant deployed, Larry becomes the RAG query layer |
| Secrets migration | `openclaw secrets configure` to move tokens out of plaintext openclaw.json |
