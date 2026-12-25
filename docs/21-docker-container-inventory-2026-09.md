# Docker container inventory and naming legend (2026-09-25, updated 2026-12-25)

Docker Desktop on the Mac Studio shows **3 running services**, up to **3 stopped `-prev` rollback copies** during a retention window after an upgrade, and any OpenClaw sandbox containers.

## Legend (2026-12-08)

| Container | Role | Bind | Expected state | Keep? |
|---|---|---|---|---|
| `open-webui` | Open WebUI v0.14.0, chat front end (Tailscale Serve `:8443` in front) | `127.0.0.1:3000` | Running, restart=always | Yes, core service |
| `qdrant` | Qdrant v1.20.3 vector DB (currently holds almost no data; not yet Open WebUI's `VECTOR_DB`) | `127.0.0.1:6333-6334` | Running, restart=always | Yes, core service |
| `searxng` | SearXNG private web search, pinned dated tag `2026.12.6-410179429` (feeds OpenClaw via `127.0.0.1:8888` and Open WebUI via `host.docker.internal:8888`) | `127.0.0.1:8888` | Running, restart=always | Yes, core service |
| `open-webui-prev` | Rollback copy, Open WebUI v0.13.5 | none | Stopped, restart=no | Until ~2026-12-14, then delete with its image |
| `qdrant-prev` | Rollback copy, Qdrant v1.20.2 | none | Stopped, restart=no | Until ~2026-12-14, then delete with its image |
| `searxng-prev` | Rollback copy, SearXNG `2026.11.15-2d500cb6b` | none | Stopped, restart=no | Until ~2026-12-14, then delete with its image |
| auto-named MCP containers (`github-mcp-server`, `awesome-copilot`) | Started on demand by an MCP client with `docker run` | none | Running while the client uses them | Managed by the client; disposable |
| `openclaw-sbx-workspace-<hash>` | OpenClaw agent sandbox, one per agent and workspace folder (`sandbox.mode: all`, scope `agent`; corrected 2026-12-25) | none | Running while in use; the same name is reused | Managed by OpenClaw; disposable |

All three services bind to loopback only (2026-11-02 for Open WebUI, 2026-11-05 for Qdrant and SearXNG). Nothing on the home LAN can reach them directly; other devices use the Tailscale Serve URLs. Containers reach host-published loopback ports through `host.docker.internal` on Docker Desktop.

A stopped `-prev` container must keep `restart=no`: a stopped `always` container restarts when the Docker daemon starts and fights the live container for its port.

## Reading an `openclaw-sbx-*` name

`openclaw-sbx-workspace-<hash>` = OpenClaw sandbox for one agent working in one folder. The hash is computed from the label below.
The human-readable owner is in the container's labels (Docker Desktop > container > Inspect > Labels):

- `openclaw.sessionKey`: `agent:main:workspace:<id>`. Despite the label's name, `<id>` is not a chat session. It is the first 32 characters of the SHA-256 of the workspace folder path.
- `openclaw.createdAtMs`, `openclaw.configHash`: when it was made and under which config

Workspace files live on the host bind mount `~/.openclaw/sandboxes/workspace-<hash>/`, not inside the container, so removing a stopped sandbox container leaves them in place. OpenClaw recreates the container the next time that agent works in that folder.

To check whether a container belongs to a folder, hash the folder's full path and compare it with the label:

```bash
printf %s "$HOME/.openclaw/workspace" | shasum -a 256 | cut -c1-32
```

**Do not rename these.** OpenClaw computes the name, so a renamed container would probably be orphaned and a new one created. That is reasoned from the code, not tested.

## Why the list grew to 16

**Corrected 2026-12-25.** This section first said that every chat session made its own container. That was wrong. The label and name rules in the OpenClaw 2026.9.6 and 2026.12.18 packages show one container per agent and workspace folder. Hashing the main agent's workspace path reproduces both the label and the name of one container that was kept.

The containers therefore belonged to different workspace folders. One was the main agent's own. The others were not identified, and the deleted ones were removed without their labels being read.

Cleanup 2026-09-25: deleted 8 stopped `openclaw-sbx-workspace-*` containers (b8088e2e, 50c7f79f, d38213c6, 66035dbd, 76df0061, 33b75d37, c699a46f, 4de01b26). Kept the 2 running sandboxes (labels 247d4688..., the main agent's workspace, and 18ff670d..., folder unknown), the 3 services, and the 3 `-prev` rollbacks.

## Keeping it clean

- Use OpenClaw's own commands, not Docker Desktop: `openclaw sandbox list` shows the sandboxes, and `openclaw sandbox recreate --session "<key>"` (or `--all`) removes them so the next use rebuilds them. OpenClaw's docs prefer this because it uses OpenClaw's own registry.
- Idle sandboxes clear themselves. The documented defaults are 24 hours idle or 7 days old: `agents.defaults.sandbox.prune.idleHours` and `maxAgeDays`.
- No scope change is needed. Earlier advice here to switch from session to agent scope was moot: `agent` is the default and already in effect.

### Before deleting any container

1. Check the notes above. Stopped does not mean abandoned: `-prev` containers are planned rollbacks.
2. Find the owner in Inspect > Labels, then look for that app's own cleanup command.
3. Check where the data lives. Host folders and named volumes survive; files only inside the container do not.
4. Leave running containers alone.
5. Refresh the selected names and count before confirming. Docker Desktop's list can redraw late.
6. Record what was deleted.

## Disk image location (2026-12-07)

Docker Desktop's disk image (`Docker.raw`, 18 GB in use) lives on the external volume at `/Volumes/OKH-Local/07_Local_LLMs/docker-desktop/DockerDesktop`, set in Settings > VM resources > Disk image location. Docker Desktop copied it and removed the internal copy; the internal disk now has 188 GB free. Consequence: Docker Desktop, and so all three services, depend on `OKH-Local` being mounted when it starts.

Don't let maintenance scripts quit Docker Desktop. On 2026-12-07 a disk-cleanup script did, and Open WebUI, Qdrant and SearXNG went down with it until Docker was restarted (doc 19, Maintenance 2026-12-07).

## Image cleanup

**Rebuilding the OpenClaw sandbox image (corrected 2026-12-25).** Rows below used to name `scripts/sandbox-setup.sh`, which exists only in an OpenClaw source checkout. For the npm install used here, run `openclaw doctor --fix`, or run the packaged builder:

```bash
bash "$(npm root -g)/openclaw/scripts/sandbox-image-build.sh"
```

As of 2026.12.18 that builds `openclaw-sandbox:trixie-slim`, the current default. The rows below that name `bookworm-slim` are dated records. A 2026-12-23 status check showed the main agent's sandbox on `trixie-slim`.

### 2026-12-07

| Image | Used by | Status |
|---|---|---|
| `ghcr.io/open-webui/open-webui:v0.14.0` | `open-webui` | Keep |
| `ghcr.io/open-webui/open-webui:v0.13.5` | `open-webui-prev` | Delete with the rollback (~2026-12-14) |
| `qdrant/qdrant:v1.20.3` | `qdrant` | Keep (upgraded 2026-12-08) |
| `qdrant/qdrant:v1.20.2` | `qdrant-prev` | Delete with the rollback (~2026-12-14) |
| `searxng/searxng:2026.12.6-410179429` | `searxng` | Keep (upgraded 2026-12-08) |
| `searxng/searxng:2026.11.15-2d500cb6b` | `searxng-prev` | Delete with the rollback (~2026-12-14) |

Removed by the upgrade skill: `open-webui:v0.13.4` (2026-12-07), `qdrant:v1.20.0` and `searxng:2026.11.5-3e95f6cd2` (2026-12-08, along with their overdue rollback containers).

### 2026-11-16

| Image | Used by | Status |
|---|---|---|
| `ghcr.io/open-webui/open-webui:v0.13.5` | `open-webui` | Keep (upgraded 2026-11-25) |
| `ghcr.io/open-webui/open-webui:v0.13.4` | `open-webui-prev` | Delete with the rollback (~2026-11-23) |
| `qdrant/qdrant:v1.20.2` | `qdrant` | Keep |
| `qdrant/qdrant:v1.20.0` | `qdrant-prev` | Delete with the rollback |
| `searxng/searxng:2026.11.15-2d500cb6b` | `searxng` | Keep |
| `searxng/searxng:2026.11.5-3e95f6cd2` | `searxng-prev` | Delete with the rollback |
| `openclaw-sandbox:bookworm-slim` | OpenClaw sandboxes | Keep. Built locally; see the rebuild note below |
| `awesome-copilot` (2 tags), `github-mcp-server:latest` | MCP client containers | Keep while the client uses them; can be pulled again |

Removed by the upgrade scripts: `open-webui:v0.13.3` (2026-11-25), `open-webui:v0.13.0` (2026-11-17), `open-webui:v0.12.5`, `qdrant:v1.19.1` and its `:latest` alias, `searxng:2026.9.25-12f8b6515`.

### 2026-11-05

| Image | Used by | Status |
|---|---|---|
| `ghcr.io/open-webui/open-webui:v0.13.0` | `open-webui` | Keep |
| `ghcr.io/open-webui/open-webui:v0.12.5` | `open-webui-prev` | Delete with the rollback (~2026-11-12) |
| `qdrant/qdrant:v1.20.0` | `qdrant` | Keep |
| `qdrant/qdrant:v1.19.1` (same ID as `:latest`) | `qdrant-prev` | Delete both tags with the rollback |
| `searxng/searxng:2026.11.5-3e95f6cd2` | `searxng` | Keep |
| `searxng/searxng:2026.9.25-12f8b6515` | `searxng-prev` | Delete with the rollback |
| `openclaw-sandbox:bookworm-slim` | OpenClaw sandboxes | Keep. **Built locally and not on any registry**; see the rebuild note below |
| `ghcr.io/microsoft/mcp-dotnet-samples/awesome-copilot` (2 tags) | Probably an MCP client that runs `docker run` on demand | Unused; can be pulled again |
| `ghcr.io/github/github-mcp-server:latest` | Probably an MCP client that runs `docker run` on demand | Unused; can be pulled again |

Removed this month: `open-webui:v0.11.4` (~5.9 GB), `open-webui:v0.12.4`, `searxng:latest`, and the September `qdrant-prev` / `searxng-prev` containers. The Open WebUI upgrade script now deletes the image of the rollback container it retires, as long as nothing else uses it.

### 2026-09-25

Docker disk use went from 35.29 GB to 11.43 GB, about 24 GB freed, by deleting six images no container used: `open-webui:v0.11.0`, `open-webui:v0.10.2`, `open-webui:main`, and three untagged `<none>` leftovers from older pulls.
