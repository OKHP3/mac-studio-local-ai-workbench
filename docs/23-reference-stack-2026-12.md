---
title: Mac Studio local inference reference stack (December 2026)
updated_date: 2026-12-30
status: current
---

# Mac Studio local inference reference stack (December 2026)

One Mac Studio M4 Max with 36 GB of unified memory. One large local model serves the chat UI and both agents, and one public skills library feeds them. This page replaces the [September reference stack](19-reference-stack-2026-09.md) as the current summary. The September page stays as the record of how the stack got here.

Each row below carries the date it was observed. Nothing here is live telemetry.

## Services

Read on the host on 2026-12-23 unless noted. Endpoints for Open WebUI, Qdrant, SearXNG, Ollama and OpenClaw answered 200. LM Studio answered 401, which is correct because it requires a token.

| Layer | Component | Version | Access |
|---|---|---|---|
| Host | macOS | 27.3.1 | FileVault on; SSH Remote Login off |
| Inference | Ollama | 0.40.25 | Loopback; own devices through Tailscale |
| Inference | LM Studio | 0.4.32 | Loopback, token required |
| Desktop agent | Bionic | 1.2.9 (2026-12-30) | This Mac |
| Chat | Open WebUI (Docker) | 0.14.0 | Loopback; own devices through Tailscale Serve |
| Retrieval | Qdrant (Docker) | 1.20.3 | Loopback |
| Search | SearXNG (Docker) | 2026.12.6 | Loopback |
| Agent | OpenClaw ("Larry") | 2026.12.18 | Loopback; own devices through Tailscale Serve |
| Agent | Hermes Agent | 1.0.8 | Not listening on the network |
| Network | Tailscale | 1.106.7 | Own devices only |
| Runtime | Docker Desktop, Node | 4.103.0, 26.15.1 | |

## Models and routing

| Use | Model | Note |
|---|---|---|
| Main: Open WebUI, OpenClaw, Hermes | `muse-glimmer-1.5-64k` (Ollama, MLX) | 19 GB loaded, 100% GPU, 65,536-token context |
| OpenClaw backups, in order | `openai/gpt-6.2-sol`, `anthropic/claude-sonnet-5-5`, `ollama/gpt-oss:20b` | Checked 2026-12-30 |
| Hermes backups, in order | `gpt-6.2-sol`, `claude-sonnet-5-5`, `gpt-6-sol` through Codex | Checked 2026-12-23 |
| Utility | `lmstudio/liquid/lfm2.5-1.2b` | OpenClaw helper jobs |
| Bionic | Gemma 4 26B | Muse and Gemma together exceed the GPU limit, so use Bionic while the agents are idle |

Cloud backups run only when the model above them fails. A local failure therefore sends that job off the machine without asking. Know that before handing an agent anything private.

All three agents run models from North American, European or Israeli labs.

One scripted test on 2026-12-21, eight jobs on invented data: Muse Glimmer 1.5 passed 36 of 36 checks in 79 seconds, and `gpt-oss:20b` passed 34 of 36 in 67 seconds. The checks cover rules a script can verify, not voice.

## Skills

[OKHP3/skillz](https://github.com/OKHP3/skillz) is the single source. A read-only copy on the host refreshes on a schedule.

| Consumer | What it loads |
|---|---|
| OpenClaw, Hermes | A small shared set by name; the rest of the library by search |
| Codex | Links to the same copy |
| Open WebUI | 11 skills that work without a terminal, about 1,400 tokens a message (refreshed 2026-12-30) |
| Bionic | The shared agents folder, 14 skills listed (turned on 2026-12-30) |

The whole library is far too large to list in a 64K context. Load a few, search the rest.

Anything an agent writes or edits lands in a drafts folder and reaches the library through a reviewed pull request.

## Controls

- Services bind to loopback. Remote access goes through Tailscale, to the owner's own devices.
- The OpenClaw sandbox is on for every session, without network access.
- Hermes asks before acting, and runs its terminal directly on the Mac. It has no chat platform connected.
- Host changes run through preview-then-apply scripts that keep an undo point. Those scripts are private to the host and are not part of this repository.

## Not yet verified or still open

| Item | State on 2026-12-30 |
|---|---|
| End-to-end RAG with citations | Never verified |
| Open WebUI 0.14.3 security update | Not recorded as applied |
| Retiring older local models (about 58 GB) | Not run |
| Bionic using a shared skill in a live task | Not tested |
| Which skills the model picks in real chats | Not checked |
| Cold reboot after the December changes | Services returned after the 2026-12-22 restart; not repeated as a formal test |
