---
title: "Mac Studio repo doc audit, model swapper and parallel-session collision"
source_platform: "Claude (Cowork)"
capture_mode: "session-summary"
completeness: "partial"
source_date: "2026-12-22"
exported: "2026-12-25"
retention_decision: "redacted"
artifact_type: thread-context-extract
---

# Repo doc audit, model swapper and parallel-session collision

## Coverage

Written from the visible turns of one session, not a verbatim transcript. Studio state after 2026-12-22 comes from the project's own records and was not rechecked here.

## Doc audit (2026-12-22)

- Purpose: clear. `AGENTS.md` is canonical and `CLAUDE.md` is the one-line import `@AGENTS.md`. No files changed.
- Correction (2026-12-25): the audit also called `AGENTS.md` current. That was wrong. It still names `gemma3:27b` as the agent's primary model, and the Studio moved to Muse Glimmer 1.5 on 2026-12-21. Treat the model lines as May records until the December reference doc lands.

## Model swapper

A host script, `okh-model.py`, was written to make the next Muse-class model a repeatable swap. It lives in the ignored `.okh-local/` folder and is **not in this repository**.

- Commands: `list`, `add`, `check`, `apply`, `undo`.
- Gates: allowed origin (stated by the owner, never guessed), fits in memory, tool calling, at least 64K context, fully on the GPU, and a fixed test against the current main model.
- Switches both local agents and restores both if either fails.
- Status: rehearsed against stand-ins only. Never run on a real model. Later sessions changed it after this one.

## Skills wiring

The goal: `OKHP3/skillz` is the one skills source every agent reads from and contributes to.

- The whole library's names and descriptions cost tens of thousands of tokens, too much for a 64K local model. Load a small set and search the rest.
- This session's own wiring script was parked unused in favor of another session's design, which was applied later the same day.

## Lessons

- Several sessions received the same request and wrote competing scripts into the same folder within minutes. Name one owner session before anyone builds on a shared machine.
- A rehearsal with stand-in programs proves the script's logic, not the real tools' behavior.

## Open work

None owned by this session. The project's control-plane record holds the queue.
