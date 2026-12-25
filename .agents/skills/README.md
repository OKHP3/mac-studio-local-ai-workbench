# Agent skills live in OKHP3/skillz

[OKHP3/skillz](https://github.com/OKHP3/skillz) is the one skills source for every agent that works in this repository. This folder no longer holds copies.

On December 25, 2026, 50 skill folders were removed from here. Every file in them already exists in the skillz Git history, so nothing was lost. Most copies were older than the skillz versions.

## Use a skill here

Agents on the Mac Studio already read a shared skillz library. Anywhere else, including Replit, copy in only the skills the task needs:

```bash
git clone --depth 1 https://github.com/OKHP3/skillz.git /tmp/skillz
cp -R /tmp/skillz/universal/okhp3-repository-organizer .agents/skills/
```

Git ignores everything in this folder except this file, so working copies stay local. Delete a copy when the task is done. Send improvements to skillz, not here.

The setup prompts in `.agents/prompts/` look for their skills in this folder. Copy in the ones they name first.

## Renamed skills

| Old name | Current skill in skillz |
|---|---|
| `okhp3-future-state-strategy` | `process-capture/okhp3-future-state-change-strategy` |
| `okhp3-handoff-packaging` | `process-capture/okhp3-publication-handoff-packaging` |
| `okhp3-process-gap-analysis` | `process-capture/okhp3-process-gap-exception-analysis` |
| `okhp3-process-capture` | Split across the `process-capture/` family |
| `okhp3-repl-repo-janitor`, `okhp3-replit-repl-janitor` | `replit/okhp3-replit-repository-janitor` |

The two skills published from this repository are in [`skills/`](../../skills/).
