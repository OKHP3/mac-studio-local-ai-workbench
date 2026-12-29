# What the July 2026 workbench audit established

The July 24 review compared the project documentation with observations from the Mac Studio. This summary combines the host and documentation audits with the October 26 follow-up. It describes the machine at the time of the audit.

## What was running

- Ollama listed seven models, including `nomic-embed-text`. LM Studio returned 26 model IDs. A model list alone cannot establish that each model could run.
- Open WebUI reported healthy. SearXNG returned search results. OpenClaw used `ollama/gemma3:27b` as its primary model. The [September reference stack](../../docs/19-reference-stack-2026-09.md) later recorded a change to `gpt-oss:20b`.
- Qdrant reported zero collections on the instance queried. The [September container inventory](../../docs/21-docker-container-inventory-2026-09.md) also records a running service. Neither observation verifies ingestion, retrieval, or citation across the full system.

The first checks ran in a sandbox that could not reach local services. The host checks supplied the observations above. Diagnostics used temporary response files and issued search requests that could produce logs or network traffic. The audit reported no changes to service configuration. It did not test model inference, backup restoration, or reboot recovery.

## How the documentation changed

The July audit reported shell syntax failures in the repository-aware restore and verification scripts due to line endings. The dated copies passed. The October review and a December 29 recheck found that all four scripts passed [individual syntax checks](../../AGENTS.md#verified-and-available-operations). Running those checks leaves host behavior untested.

The July documentation review overlooked an existing technology monitoring workflow. The [maintenance guide](../../docs/15-technology-version-management.md) describes what the repository can check without access to the Mac.

The earlier [architecture extract](mac-studio-local-ai-workbench-architecture-operating-context.md) drew on six repository counterparts and a supplied excerpt. The October follow-up could not verify the original conversation or the other 17 named files. A later file with a matching name lacked evidence of its origin. The source collection remains incomplete.
