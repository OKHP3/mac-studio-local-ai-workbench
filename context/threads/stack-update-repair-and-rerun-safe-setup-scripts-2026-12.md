---
title: "Stack update repair and rerun-safe setup scripts"
source_platform: "Claude (Cowork)"
capture_mode: "session-summary"
completeness: "partial"
source_date: "2026-09-23 to 2026-12-24"
exported: "2026-12-24"
retention_decision: "redacted"
artifact_type: thread-context-extract
---

# Stack update repair and rerun-safe setup scripts

## Coverage

A condensed, public-safe record of one session, not a transcript. The session updated the local stack in September and tested the shared skills setup script in December. It applied nothing in December. Versions and states below are dated records, not live status.

## September 2026: what the update taught

Docker Desktop, LM Studio, Ollama and Open WebUI updated normally. OpenClaw 2026.9.4 would not update. The repair was finished on 2026-09-24 and is recorded in [`LOCAL_WORKBENCH_STATUS.md`](../../mac-studio-setup/LOCAL_WORKBENCH_STATUS.md). Checked against that record, some of this session's advice was wrong:

| What the session said | What the record shows |
|---|---|
| The database schema 18 error was harmless | It is listed as one of three causes of the failed update |
| Recreate containers with `--restart unless-stopped` | Qdrant and SearXNG had stayed down for nine days under it. Use `always` on this host |
| Homebrew caused the "rollback launcher backup changed" error | Never confirmed. Treat it as a guess |

Two findings held up:

- The default agent model was not installed, and it had no tool support in Ollama. Check both before blaming the agent.
- `openclaw backup` failed on an absolute symlink inside its state folder. A relative link fixed it. Until then, `sqlite3 <db> ".backup <copy>"` copies a live database safely.

## December 2026: make apply and undo safe to run twice

The setup script passed one apply and one undo, then broke on the second apply. Testing a rerun found three bugs:

- The second backup overwrote the undo point, so undo returned to the already-changed state.
- A line added to a notes file was added again.
- A failed rerun removed the links but kept settings that pointed to them.

Rules that fixed them:

1. The first backup stays the undo point until undo runs. Later runs keep their own backup, for rollback only.
2. Rollback returns to the state before this run. Undo returns to the state before the first run.
3. Every edit checks whether it is already in place.
4. Files moved aside by a later run are also copied into the first backup.
5. Each run ends with one plain result line and the log path.

| Test | Pass means |
|---|---|
| Apply twice | The second run changes nothing |
| Apply twice, then undo | Checksums match the original |
| Force a failure on the first apply | Checksums match the original |
| Force a failure on a rerun | Checksums match the state after the first apply |

These tests used stand-ins for the live programs, so they proved the script's logic only. On the host, the real OpenClaw and Hermes each refused a step the stand-ins had accepted. One clue was missed: a search of the OpenClaw docs for the needed flag had its output cut off. Check that a search was complete before reading silence as "not there".

## Commands meant for pasting

Interactive zsh on this Mac does not treat `#` as a comment, so pasted notes became arguments. One command failed with "too many arguments" and another looked for objects that did not exist.

1. Keep comments out of pasted blocks.
2. Use full paths, or start with `cd` to one.
3. Separate preview from apply, and say what a good preview looks like.
4. Don't check a service right after restarting it. Wait until it answers.
5. Write results to a log the agent can read, so nothing has to be pasted back.
6. Never put a delete in the same block as anything else.

`setopt interactivecomments` in `~/.zshrc` changes the zsh behavior.

## Approve a publishing tool once, not always

OpenClaw's command allowlist matches the program, not its arguments. Always allowing a helper that can both search and publish also allows it to publish. Approve that kind of tool one run at a time.

## Open work

None owned by this session. The project's control-plane record holds the queue.
