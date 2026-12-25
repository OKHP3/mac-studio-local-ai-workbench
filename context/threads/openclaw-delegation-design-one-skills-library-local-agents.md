---
title: "OpenClaw delegation design and one skills library for local agents"
primary_topic: "OpenClaw delegation design and one skills library for local agents"
source_platform: "Claude"
capture_mode: "turn-by-turn"
completeness: "complete"
extraction_depth: "balanced"
requested_extraction_depth: "comprehensive value extraction"
source_title: "unknown"
source_date: "2026-09-25 to 2026-12-24"
source_time_context: "Three turns: 2026-09-25, 2026-12-22, 2026-12-24"
source_locator: "private Claude thread; link withheld"
retention_decision: "redacted"
source_independence: "pass"
generated_at: "2026-12-25T05:05:32Z"
schema_version: "2.0"
artifact_type: thread-context-extract
---

# OpenClaw delegation design and one skills library for local agents

## Introduction

This extract turns a three-turn Claude thread about a Mac Studio local AI stack into reusable operating guidance. It covers how to delegate social posting, message triage, and email to OpenClaw without giving one agent everything; how OpenClaw, Hermes, and Codex came to read one shared skills repository; and what two failed setup runs taught about testing agent configuration. The delegation design is an unaccepted proposal. The shared skills setup was applied on the host on December 22, 2026.

## Extraction profile

- **Requested depth:** Mine all durable value from the thread.
- **Selected depth:** Balanced.
- **Selection basis:** The full receipt is kept privately; this is the public-safe version.
- **Profile changes:** None.
- **Focus areas:** Agent delegation, one skills source, Hermes and OpenClaw configuration behavior, test method.
- **Must preserve:** The split-agent design, the owner's skills rule, exact error text, Hermes setting names, and corrections to earlier claims.
- **Safe exclusions:** Private workspace links, exact host paths, device details, and personal messaging context.
- **Coverage rule:** Each decision, finding, and correction is kept individually. Status messages that later runs replaced are grouped.
- **Not carried forward:** Raw transcript, private links, local script source, and account settings.
- **Source-independence test:** Pass.

## Coverage accounting

| Material class | Assessed | Retained | Compressed | Omitted with reason | Missing or unavailable | Notes |
|---|---:|---:|---:|---:|---:|---|
| Turns or turn groups | 6 | 4 | 2 | 0 | 0 | Three user requests and three replies; the capture turn is compressed. |
| Rich elements | 3 | 1 | 1 | 0 | 1 | App windows referenced in the first request were never opened. |
| Decisions and alternatives | 4 | 4 | 0 | 0 | 0 | Two owner decisions, two open. |
| Reusable assets | 5 | 5 | 0 | 0 | 0 | See Reusable methods and assets. |

## Source synopsis

The first request asked whether it was too ambitious to have OpenClaw manage Discord, Ko-fi, Facebook, and LinkedIn, and later help with text messages, calls, and a mailbox. The reply recommended two separate agents with owner approval for anything outbound, and keeping calls out of OpenClaw.

The second request asked for the previous day's model change to Muse Glimmer 1.5 to be finished for similar models with less overhead. It also set a rule: one public skills repository serves every agent. Several sessions had received the same request and written competing scripts. This thread compared them, checked the chosen one against copies of the live settings, and changed nothing on the host. Another session fixed and applied it that night.

The third request captured the thread. Checking it against the run logs showed that one December conclusion had been wrong in practice, and that several September platform claims needed correcting.

## Turn ledger

| Turn | Role | Role confidence | Boundary evidence | Content elements | Summary |
|---|---|---|---|---|---|
| T001 | user | high | Native thread | E001 | Asks how far to delegate to OpenClaw, in two waves. |
| T002 | assistant | high | Native thread | none | Proposes a Publisher and a Triage agent. |
| T003 | user | high | Native thread | none | Sets the one-repository skills rule and asks for less overhead. |
| T004 | assistant | high | Native thread | E002 | Verifies the chosen setup script against copied settings. |
| T005 | user | high | Native thread | none | Requests a full capture. |
| T006 | assistant | high | Native thread | E003 | Corrects earlier claims against logs and source pages. |

## Content element ledger

| Element | Turn | Type | Owner | Fidelity | Source locator | Destination reference | Catalog action |
|---|---|---|---|---|---|---|---|
| E001 | T001 | image | user | unavailable | Eight open app windows, never viewed | none | flag-missing |
| E002 | T004 | tool_event | tool | text-extracted | Setup script, settings copies, Hermes source | Hermes 1.0.8 skill settings | compress |
| E003 | T006 | tool_event | tool | text-extracted | Host run logs, December 22, 2026 | Test configuration changes against the real tool | retain |

## Normalization exceptions

Speaker boundaries were native and unambiguous. Work done by other sessions is labeled as such.

## Value inventory

| Area | Extracted value | Claim class | Source support |
|---|---|---|---|
| Purpose | Delegate routine social and inbox work to a local agent | stated | T001 |
| Context and constraints | Main local model runs in a 64K-token context | stated | T004 |
| Reasoning and alternatives | One agent, split agents, or drafts only | proposal | T002 |
| Decisions and outcomes | One skills repository for every agent | stated | T003 |
| Reusable assets | Split-agent design, shared skills design, Hermes settings, test lesson, convergence steps | stated and proposal | T002, T004, T006 |

## Decisions and rationale

- **Accepted, December 22, 2026:** one public skills repository, [OKHP3/skillz](https://github.com/OKHP3/skillz). Every agent, local or cloud, reads from it and contributes to it. None runs from its own separate repository.
- **Accepted, December 22, 2026:** one coordinating thread runs all open work for this project. Recorded outside this thread.
- **Not decided:** the split-agent design. It is parked.
- **Not decided:** retiring this repository's June 2026 skill copies. See Open questions and limits.

Rejected skills designs:

| Design | Why not |
|---|---|
| Link every skill for every agent | The names and descriptions of about 418 skills would use a large share of a 64K context. |
| Link agents to the working clone | Agents would follow whatever branch was checked out. |
| Give each agent its own copies | 6 of 25 Codex copies were already out of date. |

## Actionable handoff

- **Current state:** Shared skills are live on the Mac Studio. The delegation design has not been built.
- **Resume point:** Confirm that a new Hermes skill reaches the drafts folder after approval.
- **Required context:** This file and the skills repository's `AGENTS.md`.

| Action | Owner | Status | Dependencies | Evidence or acceptance condition |
|---|---|---|---|---|
| Confirm Hermes sends new skills to drafts | user and agent | ready | none | A test skill appears in the drafts folder after approval |
| Decide whether to build the split agents | user | proposed | none | Option A, B, or C is chosen |
| Decide what to do with the June skill copies | user | proposed | Replit check | Approved pull request, or a decision to keep them |
| Read LinkedIn's User Agreement before automating | user | proposed | none | Automation terms confirmed by hand |

## Reusable methods and assets

### Split-agent design for OpenClaw (proposal)

An agent that reads strangers' messages, holds private data, and can send things out can be steered by a crafted message. Simon Willison calls that combination the [lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/). Splitting the work breaks it.

| Agent | Can | Cannot |
|---|---|---|
| Publisher | Draft and queue posts through official APIs | Read mail, texts, or direct messages |
| Triage | Read, sort, summarize, and draft replies | Send, post, or browse the web |

| Option | Gain | Cost |
|---|---|---|
| A. One agent does everything | Least setup | One bad message can reach every account |
| B. Split agents, owner approves anything outbound (recommended) | Contains a bad message to one agent | Two agents to run, plus approval clicks |
| C. Drafts only | Lowest risk | Saves the least time |

Suggested limits: approve every public post for the first 30 days, allow unattended posting only in a Discord server you own, never let the mail agent send, and keep texts read-only. Leave out senders of sign-in codes, because an agent that can read texts can read those codes.

### What the platforms allow

Checked December 24, 2026. Verify again before building.

| Platform | Finding | Status |
|---|---|---|
| Discord | Automating a normal user account is forbidden. Use a bot through the official API. [Source](https://support.discord.com/hc/articles/115002192352) | Confirmed |
| LinkedIn posting | `w_member_social` lets an app post for a signed-in member and is open to all developers. [Posts API](https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api), [access](https://learn.microsoft.com/en-us/linkedin/shared/authentication/getting-access) | Confirmed |
| LinkedIn automation and messaging limits | Stated in the thread | Not verified |
| Facebook Pages | Apps can post with `pages_manage_posts`. [Source](https://developers.facebook.com/docs/pages-api/posts) | Confirmed |
| Facebook personal profiles | Meta announced in April 2018 that `publish_actions` would be deprecated. [Source](https://developers.facebook.com/ads/blog/post/2018/04/24/platform-product-changes/) | Partly confirmed |
| Ko-fi | The documented webhook sends payment information. No way to create posts was found. [Source](https://help.ko-fi.com/hc/en-us/articles/360004162298) | Article dates from 2019 |

### One skills library for every local agent

1. Keep a separate, read-only copy of `main` and refresh it on a schedule. Agents never load from the working clone.
2. Link a small shared set into `~/.agents/skills`. This host uses 14. Agents search the rest on demand.
3. Point each agent at that folder through its own supported setting. OpenClaw and Codex read it by default. Hermes needs `skills.external_dirs`.
4. Send new and improved skills to a drafts folder. The owner reviews them and opens the pull request. Agents never push.
5. Replace old private copies with links only when the library already holds the same or a newer version. Keep a backup.

### Hermes 1.0.8 skill settings

Read in the installed source on December 22, 2026.

| Setting under `skills:` | Effect |
|---|---|
| `external_dirs` | Adds folders to read. Linked folders are followed. |
| `create_dir` | Sets where new skills are written. A comment in the sample config says they always go to the Hermes home folder; that is out of date. |
| `write_approval: true` | Holds the skill tool's writes until you run `/skills pending` and `/skills approve <id>`. |
| `guard_agent_created: true` | Scans skills the agent creates. |

Two traps. External folders are described as read-only, but the code does not block content edits to them, so `write_approval` is the control. It covers only the skill tool, so a change made through the terminal bypasses it.

### Test configuration changes against the real tool

A simulation on copied settings said the OpenClaw change was clean, based on documentation that says arrays replace the target. The real command refused:

```text
Refusing to replace models.providers.ollama.models; it would remove existing entries: llama3.1:8b, mistral-small3.1:24b. Use --replace-path models.providers.ollama.models to replace intentionally.
```

- `openclaw config patch` needs `--replace-path <path>` for each list that loses entries. Seen on OpenClaw 2026.12.17.
- Rehearse with the real release. A stand-in does not have its safety checks.
- Run the tool's own `--dry-run` before any write. That made this failure harmless.
- Treat a busy agent as a delay. Hermes refuses to restart while a chat is running, and the script first read that as a failure and rolled back a change that had worked.

### When several sessions get the same request

1. List recent files and documents by time before building anything.
2. Re-read a shared file right before editing it.
3. If a solution already exists, verify it and converge.
4. Name one current document and mark the others superseded.

## Open questions and limits

- This repository's `.agents/skills/` held 50 skill folders when compared on December 22, 2026. Together with the two in `skills/`, 10 matched the skills repository, 35 differed, and 7 had no counterpart. An agent opened here can load old instructions. Replit has no lasting home folder and may need committed copies, so check that before removing any.
- Cloud assistants that use uploaded skill copies do not follow the repository by themselves.
- The context cost of listing every skill was estimated twice, at about 20K and 42K tokens, and never measured.
- The view that a 20B-class local model should draft but not post unattended is a judgment, not a test result.

## Rehydration test

| Test | Result | Evidence or gap |
|---|---|---|
| A reader can explain the objective without the source platform | pass | Introduction and Source synopsis |
| Decisions and consequential rationale are recoverable | pass | Decisions and rationale |
| Current state and next action are unambiguous | pass | Actionable handoff |
| Retained assets are available or missing assets are explicitly cataloged | pass | Reusable methods and assets; E001 is marked missing |
| No source account, thread, project, canvas, or connector is a runtime dependency | pass | Setup scripts stay private; their design is described here |

- **Overall source-independence result:** Pass.
- **Blocked capability, if any:** None for the guidance above. The host's own setup scripts are not published.

## Provenance and retention

- **Capture boundary:** All turns of one native Claude thread, plus host logs and source pages read on December 24, 2026.
- **Completeness:** Complete for the conversation text. App windows were never viewed.
- **Source time context:** September 25 to December 24, 2026.
- **Retention decision:** Redacted.
- **Source caveats:** Setup results come from logs written by another session's script. Statements about current state describe December 24, 2026, not live status.
