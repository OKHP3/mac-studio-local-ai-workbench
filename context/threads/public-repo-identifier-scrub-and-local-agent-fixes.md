---
title: "Public repo identifier scrub and local agent fixes"
primary_topic: "Public repo identifier scrub and local agent fixes"
source_platform: "Claude (Cowork)"
capture_mode: "turn-by-turn"
completeness: "complete"
source_date: "2026-09-24 to 2026-12-24"
source_locator: "private Claude thread; link withheld"
exported: "2026-12-25"
retention_decision: "redacted"
source_independence: "pass"
artifact_type: thread-context-extract
---

# Public repo identifier scrub and local agent fixes

A condensed, public-safe record of the thread that updated this workbench, proved it restarts on its own, cleaned identifiers out of a public repository and tuned the local agent for accuracy. Versions, settings and test results already live in [`docs/19-reference-stack-2026-09.md`](../../docs/19-reference-stack-2026-09.md). This file keeps what that document does not: the methods, the reasoning and the wrong turns.

Statements marked **owner** are the repository owner's decisions. Everything else is an observed result or an assistant suggestion, and is labeled where it matters.

## Remove machine identifiers from a public repository

A repository that documents a real computer can leak identifiers without holding a single secret. The owner chose the full option: redact the files, rewrite the history and add a guard.

**Look for:** hardware serial, Hardware UUID, Provisioning UDID (command output such as `system_profiler` is the usual source), LAN and router addresses, Wi-Fi name, tailnet name and hostname, Tailscale device addresses, and home folder paths.

1. Search the current files and the full history. Check separately for tokens and keys. A real credential must be rotated, not only redacted.
2. Replace values in the current files with placeholders such as `<MAC_LAN_IP>`, `<HOME_SSID>` and `<host>.<tailnet>.ts.net`.
3. List the real values, one per line, in an untracked file such as `.git/info/okh-denylist`. Never commit that list or the replacements file.
4. Stop if the working tree is dirty or the remote has moved since the audit.
5. Make a private mirror backup with `git clone --mirror`. It still contains the old values, so record where it is and delete it once the result is verified.
6. Rewrite with `git filter-repo --force --replace-text <replacements file>`, then add the remote back, because the tool removes it.
7. Verify before pushing. `git log --all -p | grep -c -F -f .git/info/okh-denylist` must print `0`, and the commit count should make sense.
8. Push with a pinned lease and the full 40-character commit ID: `git push --force-with-lease=main:<full old commit id> origin main`. A short ID fails once the old commit is gone locally.
9. Update every other clone. An old clone can push the old history back.
10. Add the guard: generic patterns in `.gitleaks.toml`, a pre-commit hook that also reads the local list, and `git config core.hooksPath .githooks` in each clone. Exclude the rule files themselves, or the hook blocks its own patterns.

A hosting service may keep serving old commits by direct ID after a rewrite. Ask its support team to purge them if the exposure warrants it.

## Screen content before it is published

Suggested by the assistant and accepted by the owner on December 25, 2026.

| Safe to publish | Keep out |
|---|---|
| Model, chip, memory, storage specifications | Serial number, Hardware UUID, Provisioning UDID |
| Software versions, port numbers, volume paths | LAN and router addresses, subnet |
| Architecture, design decisions, benchmark results | Wi-Fi name, tailnet name, real hostname, Tailscale addresses |
| Placeholder forms | Setup codes, pairing QR codes, gateway tokens |

Images are the largest remaining risk, because the commit guard reads text only. Check screenshots of network settings, system information, device pairing and gateway status by hand.

## Make a local model research before it answers

**Owner:** a slower answer is fine if it is thoughtful and accurate, and at least as good as a quick manual web search.

This text was added to the agent's workspace instructions. Rename the two tools to match your agent.

```markdown
## Research & Accuracy Standard

Accuracy beats speed. The bar: at least as good as a careful manual web search.

- **Current facts need live sources.** Scores, schedules, news, prices, versions, releases, who holds a role, anything "latest" or "so far": run `web_search` first. Never answer these from memory.
- **Search wide, then read.** Use at least 2 searches with different phrasing. Open the best 2 to 3 results with `web_fetch` instead of trusting snippets.
- **Prefer primary sources.** Official sites over aggregators, forums and SEO pages.
- **Cross-check.** Confirm key numbers, dates and names in 2 independent sources. If they disagree, say so and show both.
- **Check freshness.** Confirm the page is current for the question. Say "as of <date>" for anything time-sensitive.
- **No gap-filling.** If something can't be verified, say "couldn't verify" and what you tried. Never invent a score, date, quote or figure.
- **Final check before replying.** Re-read the question, confirm every part is answered, and verify each table row against a fetched source.
- **Cite.** End with a short list of the URLs you actually fetched.
```

It was paired with a high default thinking level and 8 search results per query. No measured before-and-after test was run.

## Test a model's tool use, not only its answers

One-step tests were misleading. Three of the models that chose the right tool in all four easy cases failed a two-step task.

- **Easy test:** four single-step cases (search, run a command, look up memory, use no tool) with 6 tools available.
- **Hard test:** 25 tools and a system prompt of about 6,000 tokens. The model must search, open the page, then answer with an exact version and a source link.
- **Failures the hard test exposed:** repeating the same search in a loop, inventing a version without opening the page, and returning nothing because reasoning used up the output limit.
- Keep a fallback model on a different engine, so one engine's parser error does not end the run.

## Wrong turns and what fixed them

| What was assumed | What was true |
|---|---|
| "Allowed models (1)" was a stale cache, then a per-agent override, then a display bug | A separate allowlist, `agents.defaults.modelPolicy.allow`, was pinned to one model. Trace a value to its setting before calling it cosmetic. |
| The agent's tool profile was hiding web search | The sandbox was filtering web tools out of sessions. After that was fixed, the tool lookup step still tripped the model until `tools.toolSearch` was turned off. |
| A failed model check alone explained the failed OpenClaw update | A half-installed plugin and a state database already moved to a newer format were also to blame. |
| A gateway that did not return within 60 seconds was broken | It was waiting on its database for about 12 minutes, probably because a script had cut off an earlier command. Give updates a generous time limit. |
| The agent worked because desktop tests passed | A session started from a phone failed on the same model. Test from every device people will use. |
| Closing the Tailscale app would only tidy the Dock | Quitting it took the Mac offline for every phone and tablet. Close its windows, but never quit it. |

Two more habits came out of the same work:

- Do not ask a chat panel that has no tools for facts. OpenClaw's settings assistant confidently gave a wrong Ollama version.
- Prove a restart with a restart. Two cold reboots, with nothing opened by hand, passed every health check.

## Keep unattended agents away from curated skills

OpenClaw's weekly skill review consolidates, retires and rewrites skills with nobody watching. Here the agent's skills folder was a link into the `OKHP3/skillz` repository, so granting it write access would have let a small local model edit published skills. The job was turned off. If automated review is wanted, point it at a scratch copy and review the result as a pull request.

A short, chosen set of skills also works better than a whole library on a small local model. A long list uses up context and makes tool choice worse. **Owner (December 2026):** `OKHP3/skillz` is the one skills source for every agent. Agents load a small set from it and search for the rest.

## Limits

- Host results come from the thread's own test output. They are dated records, not live status.
- Later sessions changed the main model and the skills wiring in December 2026. Check the current reference documents before copying a setting from here.
- Raw transcripts, device details, private links and the original scripts are withheld.
