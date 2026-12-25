# 20 — Open WebUI tuning and cross-device access (2026-09-25)

Scope: Open WebUI (Docker, `127.0.0.1:3000`) on the Mac Studio. Written against v0.11.4 (2026-09-25); upgrades through v0.14.0 are in [Upgrades and changes, November 2026](#upgrades-and-changes-november-2026). Companion to [19](19-reference-stack-2026-09.md). Tailnet names are redacted as `<host>.<tailnet>.ts.net`.

## Decision: one tailnet HTTPS URL for every device

The Edge PWA is synced across Mac, ASUS, iPhone and iPad. A PWA installed from `http://localhost:3000` (or `127.0.0.1`) only works on the Mac. A PWA's identity is its origin (scheme + host + port), so the fix is to install it once from an origin every device can resolve.

**Chosen:** Tailscale Serve, tailnet-only, on HTTPS port 8443:

```
https://<host>.<tailnet>.ts.net:8443   ->  http://127.0.0.1:3000
```

- Port 443 on the same name already belongs to the OpenClaw gateway (`gateway.tailscale.mode=serve`, a foreground claim). The bare `https://<host>.<tailnet>.ts.net` opens OpenClaw Control, not Open WebUI.
- Open WebUI does not support sub-path hosting (`/openwebui`), so a separate port is required, not a path.
- The Mac is on the tailnet too, so the same URL works locally. Every device needs the Tailscale client running.

| Option | Works off-LAN | HTTPS (installable PWA) | Effort | Verdict |
|---|---|---|---|---|
| Tailscale Serve `:8443` | Yes | Yes (ts.net cert) | One command | **Chosen** |
| Tailscale Services (`openwebui.<tailnet>.ts.net`) | Yes | Yes | Host must switch to tag-based identity | Later, if clean hostnames matter |
| LAN IP `http://<MAC_LAN_IP>:3000` | No | No | None | Rejected: DHCP drift already bit this stack, no secure context |
| Caddy front door with local subdomains | LAN only | Needs internal CA on every device | High | Parked (see `local-web-portal-https.md`) |

Script (September, no longer kept on the host): `okh-openwebui-tailscale.sh` (apply) / `--off` (revert). It verified `/health` over the tailnet and confirmed the OpenClaw root still answers.

## Finding: every container recreate logs out all devices

`start.sh` writes the JWT signing key to `/app/backend/.webui_secret_key` when `WEBUI_SECRET_KEY` is unset. That path is outside the `open-webui:/app/backend/data` volume, so each upgrade or recreate mints a new key and invalidates every session, including every PWA. This explains the "may need to re-login" note in doc 18.

Fix: `WEBUI_SECRET_KEY_FILE=/app/backend/data/.webui_secret_key`, seeded from the current key so the fix itself causes no logout. Scripts: `okh-openwebui-recreate.sh`, `okh-openwebui-tune.sh` (DB settings, backup first), `okh-openwebui-audit.sh`. Script (September): `okh-openwebui-recreate.sh` (dry run by default; `--apply`; `OWUI_IMAGE=...` doubles as the upgrade path), since replaced by `okh-openwebui-upgrade.command` (see below). It keeps `open-webui-prev` with `restart=no` (a stopped `always` container restarts on daemon start and fights for `:3000`) and auto-rolls back on a failed health check.

## Configuration model gotcha

In v0.11 most settings are persisted per key in the `config` table (`webui.url`, `task.*`, `rag.*`, `web.search.*`). After first launch the database wins over environment variables (`ENABLE_PERSISTENT_CONFIG=True` default). Change these in **Admin Panel > Settings**, not in `docker run -e`. Env-only knobs (`WEBUI_SECRET_KEY_FILE`, `VECTOR_DB`, `CORS_ALLOW_ORIGIN`, thread pool, timeouts) need a recreate.

## Tuning targets (quality over speed)

| Area | Setting (Admin Panel > Settings) | Code default | Target | Why |
|---|---|---|---|---|
| General | WebUI URL | empty | `https://<host>.<tailnet>.ts.net:8443` | Correct links, notifications, future OAuth |
| Interface | Local task model | current model | `llama3.2:3b` (already) | Titles/queries off the 20B |
| Interface | External task model | current model | `llama3.2:3b` | Otherwise LM Studio chats run background tasks on the big LM Studio model, triggering JIT loads |
| Interface | Autocomplete | off | off | Per-keystroke inference; highest-cost task |
| Interface | Tags / Follow-ups | on / on | off / off | Extra inference after every answer, low value single-user |
| Interface | Search + retrieval query generation | on | on | Drives web-search quality |
| Web Search | Result count | 3 | 8 | Mirrors OpenClaw `maxResults: 8` |
| Web Search | Bypass embedding and retrieval | off | off | With 32k to 64k context, full-page stuffing of 8 results overflows |
| Documents | Embedding engine/model | code default is SentenceTransformers on CPU | Ollama `nomic-embed-text` (Metal) | Already set on this host |
| Documents | Hybrid search + reranker | off | on, `BAAI/bge-reranker-v2-m3` | Better precision; reranker runs on CPU, back off first if latency hurts |
| Documents | Top K / Top K reranker | 3 / 3 | 8 / 5 | More candidates, reranker trims |
| Models | `gpt-oss:20b` `think` | default | high | Matches OpenClaw `thinkingDefault: high` |
| Models | `gpt-oss:20b` `num_ctx` | 32768 | 65536 | Matches OpenClaw; room for search + RAG context |
| Models | Unused models | visible | hidden | Cleaner picker, fewer accidental JIT loads |

Deferred: Qdrant as `VECTOR_DB` (recreate + reingest; do it when knowledge bases grow), Tika/Docling extraction, explicit `CORS_ALLOW_ORIGIN` (current `*` is acceptable on a tailnet/LAN-only single-user box; an explicit list breaks websockets whenever the LAN IP drifts).

## Runbook

1. `./okh-openwebui-audit.sh` (read-only baseline).
2. `./okh-openwebui-recreate.sh`, review, then `--apply`.
3. `./okh-openwebui-tailscale.sh`.
4. Admin UI changes from the table; Documents > Reindex if the embedding model changed.
5. Reinstall the PWA from the tailnet URL on the Mac; remove the localhost PWA (`edge://apps`). Edge sync carries it to the ASUS. iPhone/iPad: open the URL, Share > Add to Home Screen, delete the old icon.
6. Re-run the audit and compare.

## Applied 2026-09-25 (verified by re-audit)

| Item | Result |
|---|---|
| Session key | `WEBUI_SECRET_KEY_FILE` on the volume; old in-image key gone. Recreate kept everyone signed in. `open-webui-prev` retained, restart=no |
| Tailscale Serve | `https://<host>.<tailnet>.ts.net:8443` -> `127.0.0.1:3000`, tailnet only, `/health` 200; OpenClaw root still 200 |
| Config (DB) | `webui.url` set; `task.model.external=llama3.2:3b`; tags + follow-ups off; `web.search.result_count` 5 -> 8; hybrid search on with `BAAI/bge-reranker-v2-m3` (CrossEncoder loaded, ~2 GB cached); `rag.top_k` 8, `rag.top_k_reranker` 5 |
| gpt-oss:20b | `think: high`, `num_ctx: 65536` (Ollama root param; Open WebUI maps `think`, not `reasoning_effort`, for Ollama). System prompt kept. Same 64k as OpenClaw, so switching between the two no longer forces a reload |
| Already correct | Embeddings were already Ollama `nomic-embed-text`: no reindex needed |
| Footprint | open-webui 1.1 GiB RSS in an 8 GiB Docker VM; gpt-oss 76 tok/s generation warm |

Lesson: the `config.value` column has NUMERIC affinity, so numeric settings are stored as integers and everything else as JSON text. Direct edits must handle both (first tune run aborted before commit on this; no partial writes).

## Upgrades and changes, November 2026

### Upgrade path

`~/Downloads/files/okh-openwebui-upgrade.command` (double-click on the Mac; `OWUI_TAG` default line selects the target):

1. Pull the target tag.
2. Copy the live container's settings: environment variables that differ from the image defaults (so `WEBUI_SECRET_KEY_FILE` survives), port bindings exactly as they are, volumes, extra hosts, network.
3. Stop the container and copy `webui.db` to `webui.db.pre-<tag>-<timestamp>` inside the volume, using the old image.
4. Replace `open-webui-prev` (restart=no) with the current container, and delete the retired rollback's image if nothing else uses it.
5. Start the new tag and wait for `/health`. On failure it restores the database copy and the old container automatically.

| Date | From | To | Notes |
|---|---|---|---|
| 2026-11-02 | v0.11.4 | v0.12.4 | Seeded 26 new config defaults; no logouts |
| 2026-11-02 | v0.12.4 | v0.12.5 | Security fixes (not itemized upstream) |
| 2026-11-05 | v0.12.5 | v0.13.0 | Security fixes and database schema migrations |
| 2026-11-16 | v0.13.0 | v0.13.3 | v0.13.1 security fixes and schema migrations; v0.13.2/v0.13.3 bug fixes. Healthy in 16 s, no logouts; the retired v0.12.5 rollback image was deleted automatically |
| 2026-11-17 | v0.13.3 | v0.13.4 | Bug fixes (Ollama OpenAI-compatible tool-call turns, final answers after tool loops, sub-agent hangs, MCP OAuth refresh). Healthy in 10 s |
| 2026-11-25 | v0.13.4 | v0.13.5 | Security fixes. Chat history moves into one `chat_message` row per message (44 chats converted in ~10 s); Terminals are renamed Machines; tags move to a `resource_tag` table. Healthy in 10 s |
| 2026-12-07 | v0.13.5 | v0.14.0 | Seven schema migrations (see below). First run of the published upgrade skill: database copied first, healthy in ~10 s, both tailnet probes 200, retired v0.13.4 image pruned |

Check for new releases with the GitHub API (`/repos/open-webui/open-webui/releases/latest`), not the releases web page: on 2026-11-02 the HTML page was stale and showed an older release as the latest.

### Loopback binding

Since 2026-11-02 the container publishes `127.0.0.1:3000` only (it was on all interfaces). The LAN address is closed; the Mac itself and Tailscale Serve (`:8443` -> `127.0.0.1:3000`) still work. The upgrade script copies bindings as they are, so this survives upgrades.

### Behavior changes worth knowing (v0.12.x to v0.13.0)

- A password change signs out every device.
- `?q=` links only fill the message box; links that start calls, load URLs or create notes ask first.
- orjson is the default JSON library.
- An Ollama `max_tokens` sent through the API overrides the model's saved setting.
- Switching models keeps tools, skills and features you picked by hand; an `@` mention switches the chat's model.
- v0.13.0 adds side chats (`/side`), comments (`ENABLE_COMMENTS`), a notification inbox (`ENABLE_NOTIFICATIONS`), tool on/off switches, and lets models with native function calling create private Python tools (per-model "Tool Creation" builtin toggle).

### Behavior changes in v0.13.1 to v0.13.3

- With native function calling (the default), attached files are no longer added to the conversation automatically. Models read them with their file tools, so a model without tool support or without the Files built-in may act as if it can't see an attachment.
- A tool call that fails twice in a row with the same arguments now ends the tool loop, so the model writes a final answer instead of retrying forever.
- With Tool Search on, the model no longer sees a list of the hidden tools; it finds them only by searching.
- Tool Call Labels (Admin Settings > Interface or `ENABLE_TOOL_CALL_LABELS`, off by default) adds short descriptions of what each tool call is doing.
- Tool chats are cheaper: citation instructions, memory recall, the skills list and attached knowledge are no longer rewritten into the prompt on every tool round.

### Schema changes in v0.14.0

The v0.14.0 container ran seven database migrations on first start. Read them as a map of what moved, and as the reason to keep the pre-upgrade `webui.db` copy until the soak period ends:

- automations gain an expiry (`expires_at`);
- notification event names are renamed;
- new team tables;
- chat tasks are renamed to todos, and a separate tasks table is added;
- calendar events gain an alert time (`alert_at`);
- **API keys are now stored hashed.** Existing keys were converted in place. Treat a key as show-once: save it where the client keeps its secret when you create it, because the database no longer holds a readable copy.

Settings renamed in v0.14.0 (the old names still work, per the release notes): `TASK_MODEL` is now `SYSTEM_MODEL`, and `RAG_*` settings split into `EMBEDDING_*` and `RETRIEVAL_*`. The release notes also list security fixes whose advisories were still pending CVE numbers at upgrade time.

Checked after this upgrade: older chats (history converted in v0.13.5) open without errors (2026-12-08). Still to do by hand: run one chat against an LM Studio model through the `lmstudio.` connection. LM Studio was down from the evening of 2026-12-07 until 00:15 on 2026-12-08, so Open WebUI logged connection errors to `host.docker.internal:1234` during that window.

### Sub-agent limits

The release notes say v0.13.0 removes the sub-agent limits by default. That applies to fresh installs. This instance had the earlier defaults seeded in its `config` table (20 concurrent, 20 background, 30 tool loops, 30000 characters, `subagents.enable` true). They were tightened for a single 36 GB Mac with one Ollama slot:

| Key | Was | Now |
|---|---|---|
| `subagents.max_concurrent` | 20 | 2 |
| `subagents.max_async` | 20 | 2 |
| `subagents.max_iterations` | 30 | 20 |
| `subagents.max_output` | 30000 | 30000 |

The `config` table has columns `key`, `value`, `updated_at`. Edit it only with the container stopped (Python inside the Open WebUI image, against the volume), after copying `webui.db`.

## Model and agent skills (revised 2026-12-22)

STATUS: applied on the host 2026-12-23 (v0.14.0) after a rehearsal on the real v0.14.0 and v0.14.3 images with a stand-in for Ollama. The run set the default model, a 65536 context, thinking `high` and the 11 skills. A skills refresh on 2026-12-24 updated two of them. Not checked yet: which skills the model picks in real chats, and the contribute-back path on the live host.

Open WebUI follows the same two sources as OpenClaw and Hermes: the operator's `current-model` setting for the main model, and the shared read-only copy of OKHP3/skillz for skills. It keeps no separate skills collection.

- **Model:** default becomes `muse-glimmer-1.5-64k` with `num_ctx` 65536. The site-wide default of 32768 would otherwise make Ollama reload the model at a different size each time an agent and a chat alternate. The thinking setting is tested against the model instead of assumed.
- **Skills:** 11 skills that work in a chat without a terminal, listed in `skillz-openwebui.txt` (about 1.4k tokens a message). v0.14 stores a skill as files with version history, so reference files are kept as files and read on demand. The September importer, which wrote one text column, must not be used.
- **Contributing back:** a skill written or edited inside Open WebUI is copied to the drafts folder for a reviewed pull request, then the library version is restored.
- **Retired:** the September `openwebui` family (branch `feat/openwebui-family`) was never published. Its capture skill calls `write_note`, which v0.14 no longer has, and its research and critique skills overlap `okhp3-source-backed-research` and `okhp3-critical-review-mode`.
- **Reasoning and mistakes:** [thread extract](../context/threads/open-webui-tuning-access-and-skills-2026-09-to-12.md).
- **Reranker:** `ibm-granite/granite-embedding-reranker-english-r2` since 2026-12-21 (replaced `BAAI/bge-reranker-v2-m3` under the model origin policy).

## Sources

- Open WebUI performance guide: https://docs.openwebui.com/getting-started/advanced-topics/performance-tuning/
- Open WebUI hardening: https://docs.openwebui.com/getting-started/advanced-topics/hardening/
- Open WebUI env configuration (PersistentConfig): https://docs.openwebui.com/reference/env-configuration/
- Open WebUI connection errors (CORS and websockets): https://docs.openwebui.com/troubleshooting/broken-page-or-replies/
- Open WebUI v0.11.4 source: `backend/start.sh`, `backend/open_webui/config.py`, `backend/open_webui/models/config.py`
- Sub-path limitation: https://github.com/open-webui/open-webui/issues/17257
- Tailscale Serve CLI: https://tailscale.com/docs/reference/tailscale-cli/serve
- Tailscale Services: https://tailscale.com/docs/features/tailscale-services
- OpenClaw Tailscale integration: https://docs.openclaw.ai/gateway/tailscale
