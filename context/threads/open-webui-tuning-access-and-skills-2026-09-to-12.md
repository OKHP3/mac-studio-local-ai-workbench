---
title: "Open WebUI: one address for every device, tuning, and a small shared skill set"
source_platform: "Claude (Cowork)"
capture_mode: "session-summary"
completeness: "complete"
source_date: "2026-09-25 to 2026-12-24"
exported: "2026-12-25"
retention_decision: "redacted"
artifact_type: thread-context-extract
---

# Open WebUI: one address for every device, tuning, and a small shared skill set

## Coverage

A condensed, public-safe record of one session, not a transcript. Settings and upgrade history live in [doc 20](../../docs/20-open-webui-tuning-and-remote-access-2026-09.md). This file keeps the reasoning and the mistakes. Versions and states are dated records, not live status.

## What was decided

| Decision | Rejected |
|---|---|
| One private Tailscale HTTPS address on its own port, installed as a web app on every device | LAN address (it had already changed once), Caddy (a certificate on every device), Tailscale Services (needs a tagged host), a sub-path (Open WebUI doesn't support one) |
| A small skill set that fits the host | Importing all 326 skills with 30 switched on |
| One skills library, OKHP3/skillz, for every agent | A separate collection per agent |
| No LM Studio skill family yet | Building one before its agent app, Bionic, had been tried with portable skills |

The owner's rule for the second row: "quality and functionality over quantity."

## Choosing skills for a chat host

Open WebUI adds the name and description of every switched-on skill to every message, so each one costs context whether or not it is used.

| Set | Tokens per message |
|---|---|
| All 326 | about 13,000 (estimate) |
| 30 | about 3,300 (estimate) |
| 11, in use since 2026-12-23 | about 1,450 (reported by the setup script) |

Ask of each skill:

1. Does it work with the tools this host has? A chat has no terminal and no repository folder.
2. Does it carry another host's rules? Copilot Cowork skills refuse on mobile, the main place this chat is used.
3. Do its reference files fit in the context window?
4. Does it need something made earlier, such as a finished process document?
5. Does the app already do the job?

Nobody has yet checked which of the 11 the model picks in real chats.

## When a host needs its own skill family

Only when it has tools, permissions or limits a portable skill can't handle. An `openwebui` family of five skills was written in September and never published. By December one was dead, because it called a built-in tool (`write_note`) that Open WebUI 0.14 no longer has, and two duplicated portable skills. Skills tied to a host's tool names break when the host changes.

## Behaviors that break scripts

- After first launch, database settings beat environment variables.
- `config.value` returns numbers as integers and everything else as JSON text. A script that parsed every value as JSON crashed before saving anything.
- For Ollama models the reasoning setting is `think`, not `reasoning_effort`. Test the level; some models reject `high`.
- A user's saved default model beats the site default. Change both.
- Since 0.14 a skill is a set of files with version history, so an importer that writes one text column no longer works. Use the app's own data code inside the container.

## Testing before touching the host

The December setup script ran against the real 0.14.0 and 0.14.3 images, with only Ollama replaced by a stand-in. Forcing a failure, a rerun and an undo exposed three faults that a success test would have missed:

- Undo deleted skill files before saving drafts of them.
- A failed undo reported success.
- A rerun with nothing to change still restarted the app.

The run on the Mac passed on 2026-12-23. A skills refresh passed on 2026-12-24.

## Not verified

- That the old `localhost` web apps were replaced on each device.
- Saving a skill made inside Open WebUI back to the library, on the live host.
- Answers from local documents with citations.

## Open work

None owned by this session. The project's control-plane record holds the queue, including the update to Open WebUI 0.14.3.
