---
title: "Repo sync sweep, git lock recovery and model-swap rehearsal"
artifact_type: thread-context-extract
source_platform: "Claude (Cowork)"
source_date: "2026-07-24 to 2026-12-25"
completeness: "partial"
retention_decision: "redacted"
---

# Repo sync sweep, git lock recovery and model-swap rehearsal

A condensed, public-safe record. Written from the thread's summary and visible turns, not a verbatim transcript. Open work is tracked outside this file.

## Repo sync sweep (2026-07-24)

A stale `.git/index.lock` led to a sweep of 96 local clones. For each: clear stale locks, stash uncommitted work (including untracked files), tag unpushed commits, then reset to origin's default branch. All 96 synced.

One repo, glee-fully-chai-chasers, had no common ancestor with origin at the time, so the reset moved its 58-commit game history onto a backup tag. By 2026-09-20 that history was an ancestor of origin/main again and the tag was removed.

## A check that could not fail

The 2026-09-20 fleet-wide tag check piped through `sed` using `/` as the delimiter on folder names ending in `/`. Every run errored and the fallback printed "none remaining". Rechecked 2026-12-25 with a working command: no backup tags in the 27 clones then present.

## Model swaps and shared skills (2026-12-22)

The alignment and model-swap scripts were patched and rehearsed against stand-in programs. The stand-ins accepted a config change the real OpenClaw refuses. A later session fixed it and applied the shared skills wiring.

## Lessons

1. Before a bulk reset, stash untracked files and tag unpushed commits.
2. Check `git merge-base` first. No common ancestor means a person decides.
3. Read a check's errors before trusting its success message.
4. Test config scripts against the real tool, not a stand-in.
5. Give parallel AI sessions one owner before they touch the same machine.
