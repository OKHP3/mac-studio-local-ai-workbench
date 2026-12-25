---
title: "Mac Studio Container Cleanup and Shared Agent Skills"
primary_topic: "Mac Studio container cleanup and shared agent skills"
source_platform: "Claude"
capture_mode: "unknown"
completeness: "complete"
extraction_depth: "comprehensive"
requested_extraction_depth: "comprehensive"
source_title: "Mac Studio Docker cleanup and shared skills setup"
source_date: "2026-09-25 to 2026-12-25"
source_time_context: "unknown"
source_locator: "Private Claude thread, withheld"
retention_decision: "redacted"
source_independence: "pass"
generated_at: "2026-12-25T05:39:06Z"
schema_version: "2.0"
artifact_type: thread-context-extract
---

# Mac Studio Container Cleanup and Shared Agent Skills

## Introduction

This extract covers two rounds of maintenance on the Mac Studio local AI workbench. In September 2026, a pile of Docker containers was sorted, half were deleted, and unused images were removed. In December 2026, a script that connects several local agents to one shared skills library, and a tool for swapping the main local model, were tested before use. Reviewing the thread afterward exposed a wrong explanation that had already been published in doc 21, and two real failures that the December tests had missed. Those corrections are the most useful part of the record.

## Extraction profile

- **Requested depth:** Comprehensive.
- **Selected depth:** Comprehensive.
- **Selection basis:** Explicit request.
- **Profile changes:** None.
- **Focus areas:** Decisions, corrections, reusable checks, and what each test did and did not prove.
- **Must preserve:** The container naming correction, the rollback rule, the shared-library rule, and the two missed failures.
- **Safe exclusions:** Screenshots, routine tool output, and private operating details.
- **Coverage rule:** Every decision and correction is kept individually. Routine steps are grouped.
- **Not carried forward:** Private notes and links, account details, device details, operator scripts, and the current private work queue.
- **Source-independence test:** Pass, with one gap: the origin of nine sandbox containers is unknown.

## Coverage accounting

| Material class | Assessed | Retained | Compressed | Omitted with reason | Missing or unavailable | Notes |
|---|---:|---:|---:|---:|---:|---|
| Turns or turn groups | 5 | 5 | 0 | 0 | 0 | One row per user request, with the work that followed |
| Rich elements | 6 | 3 | 1 | 2 | 0 | See the element ledger |
| Decisions and alternatives | 8 | 8 | 0 | 0 | 0 | Accepted and rejected options are listed |
| Reusable assets | 4 | 4 | 0 | 0 | 0 | Two checklists, one settings table, one coordination rule |

## Source synopsis

On September 25, 2026, the owner asked for unneeded Docker containers to be found and purged, and for the remaining names to be clear. Docker Desktop listed 16 containers. Eight stopped OpenClaw sandbox containers were deleted. Two running sandboxes, three services, and three stopped rollback copies were kept. The rollback copies stayed because they used only disk space and upgrade faults often appear during normal use. Nothing was renamed. A naming guide was written instead and became doc 21. A later request removed six unused images, taking Docker's disk use from 35.29 GB to 11.43 GB.

On December 22, 2026, the owner asked for the local setup to support models similar to the new main one, for less overhead, and for every agent to read from and contribute to the public OKHP3/skillz library. Several parallel AI sessions had already written competing scripts that morning. This thread wrote no new one. It tested the script those sessions had settled on, plus a model swap tool and a model cleanup script. The tests passed, but parts of the system were stand-ins. When the script ran on the real Mac it failed twice, safely, and passed on the third attempt.

On December 24 and 25, 2026, the thread was reviewed for anything worth keeping. That review checked the September explanation against OpenClaw's own code and found it wrong. Containers are created per agent and workspace folder, not per chat session.

## Turn ledger

| Turn | Role | Role confidence | Boundary evidence | Content elements | Summary |
|---|---|---|---|---|---|
| T001 | user, then assistant | high | Live thread | E001 | Purge unneeded containers and make the names clear. 16 reduced to 8. |
| T002 | user, then assistant | high | Live thread | E001 | Asked about the `-prev` containers. They were kept as planned rollbacks. |
| T003 | user, then assistant | high | Live thread | E001 | Unused images removed. About 24 GB freed. |
| T004 | user, then assistant | high | Live thread | E002, E003, E004 | Test the shared skills library setup and model swap tool. |
| T005 | user, then assistant | high | Live thread | E001, E005, E006 | Capture the thread, correct doc 21, and export this extract. |

## Content element ledger

| Element | Turn | Type | Owner | Fidelity | Source locator | Destination reference | Catalog action |
|---|---|---|---|---|---|---|---|
| E001 | T001 | file | assistant | verbatim | `docs/21-docker-container-inventory-2026-09.md` | Same file, corrected with this extract | retain |
| E002 | T004 | tool_event | tool | text-extracted | Hermes Agent v1.0.8 source and test runs | Reusable methods | retain |
| E003 | T004 | generated_file | other sessions | metadata-only | Private operator scripts, not in this repository | Decisions and rationale | compress |
| E004 | T004 | generated_file | assistant | unavailable | Throwaway test setup | What it missed is recorded below | omit-with-reason |
| E005 | T005 | citation | tool | text-extracted | OpenClaw 2026.9.6 and 2026.12.18 npm packages | Doc 21 and Decisions | retain |
| E006 | T001 to T005 | ui_chrome | tool | description-only | Screenshots | None | omit-with-reason |

## Normalization exceptions

None. Speaker roles were known because the extract was made from inside the thread.

## Value inventory

| Area | Extracted value | Claim class | Source support |
|---|---|---|---|
| Purpose | Fewer containers with clear names; one skills library for all agents; easy model swaps | stated | T001, T004 |
| Context and constraints | A 64K context cannot hold a full index of 400+ skills and still be useful | inferred | T004, estimate from another session |
| Reasoning and alternatives | Keep rollbacks about a week; test an existing script before writing another | stated | T002, T004 |
| Decisions and outcomes | Shared library applied December 22, 2026, after two safe failures | stated | T004, T005, host log |
| Reusable assets | Container checklist, rehearsal checklist, Hermes settings, one-owner rule | stated | T001, T004, T005 |

## Decisions and rationale

- **Keep `-prev` containers about a week, then delete them with their images.** They are the quick way back after an upgrade.
- **Do not rename OpenClaw sandboxes.** OpenClaw computes the name, so a renamed one would probably be orphaned. This was reasoned, not tested.
- **Correction: one sandbox per agent and workspace folder.** The label holds a hash of the workspace path. Hashing the main agent's path reproduced both the label and the name of a container that had been kept. Doc 21 has the rule and a command to check it.
- **One skills library.** OKHP3/skillz is the shared source. Every agent, local or cloud, should read from it and contribute to it, and none should keep a separate collection.
- **Load a few skills and search the rest.** Linking the whole library into every agent was rejected because the list alone would fill most of the context.
- **Agents draft, the owner publishes.** Letting agents push was rejected. Merged skills reach agents that can run commands, so review before merge is the safety step.
- **Use the existing script.** Writing another was rejected because several already competed.
- **Delay deleting old models after a settings change.** Undoing the change would restore settings that point at the deleted models.

## Actionable handoff

- **Current state:** The September cleanup is finished. The shared library is in use on the Mac Studio. Doc 21 is corrected in the same change that adds this extract.
- **Resume point:** None for this thread. Later maintenance is tracked elsewhere by the owner.
- **Required context:** Doc 21 for containers and OKHP3/skillz for skills.

| Action | Owner | Status | Dependencies | Evidence or acceptance condition |
|---|---|---|---|---|
| Correct the sandbox explanation and image rebuild command in doc 21 | agent | complete when merged | Review and merge | Doc 21 on `main` shows the 2026-12-25 corrections |

## Reusable methods and assets

### Before deleting a stray container

The short checklist is in doc 21 under "Before deleting any container". The step skipped in September was looking for the owning app's own cleanup command. OpenClaw had one.

### What a rehearsal proves

A rehearsal with stand-ins proves the script's logic. It does not prove how the real tools behave.

| Real failure | Why the rehearsal missed it |
|---|---|
| `openclaw config patch` refused to shorten a model list without `--replace-path` | The stand-in accepted every change |
| `hermes gateway restart` refused while a chat was live | The stand-in always succeeded |

1. Test the real released version of any tool that can refuse input.
2. Test the busy case: a live chat, a loaded model, a locked file.
3. List what was real and what was a stand-in beside the result.
4. When a test fails, check the test setup before blaming the script.
5. Record a hash of the version tested, and compare it just before the real run.
6. Build in preview, backup, and undo. They are why neither failure did damage.

### Hermes settings for a shared skills folder

Checked in Hermes Agent v1.0.8, commit `a6a705983d77`, by reading the source and running it.

| Setting under `skills` | Effect |
|---|---|
| `external_dirs` | Loads skills from extra folders and follows linked folders inside them |
| `create_dir` | Sets where new skills are saved |
| `write_approval: true` | Holds skill edits and new skills for approval |

Keep `write_approval` on. The sample config calls external folders read-only, but with approval off Hermes edited a shared skill in place through its link. With approval on it wrote nothing. The setting covers only Hermes' skill tool. An agent that can run terminal commands could still change the files another way, so keep the shared copy easy to restore from GitHub.

### Parallel AI sessions need one owner

1. Read the newest notes and file times before building.
2. Record one decision that names the chosen script and the notes it overrides.
3. Park the alternatives instead of deleting them.
4. Re-read a shared file right before editing it.
5. Give one thread ownership of open work. Others report findings to it.

## Open questions and limits

- Which folders created nine of the ten September sandboxes is unknown. Eight were deleted without reading their labels, and the folder behind the ninth was not identified. Temporary folders made by OpenClaw commands are only a guess.
- The model swap tool had been tested only with stand-ins when this thread last checked it.
- The effect of renaming a sandbox container was not tested.

## Rehydration test

| Test | Result | Evidence or gap |
|---|---|---|
| A reader can explain the objective without the source platform | pass | Introduction and synopsis |
| Decisions and consequential rationale are recoverable | pass | Decisions and rationale |
| Current state and next action are unambiguous | pass | Actionable handoff |
| Retained assets are available or missing assets are explicitly cataloged | pass | Element ledger and open questions |
| No source account, thread, project, canvas, or connector is a runtime dependency | pass | Doc 21 and this file stand alone |

- **Overall source-independence result:** Pass.
- **Blocked capability, if any:** The nine unidentified containers cannot be traced from this record.

## Provenance and retention

- **Capture boundary:** The whole thread, September 25 to December 25, 2026, extracted from inside it. No raw transcript is included.
- **Completeness:** Complete for the thread. Private operating details are left out on purpose.
- **Source time context:** Work on September 25, December 22, December 24, and December 25, 2026.
- **Retention decision:** Redacted.
- **Source caveats:** The same assistant wrote and reviewed this extract. No independent review was done.
