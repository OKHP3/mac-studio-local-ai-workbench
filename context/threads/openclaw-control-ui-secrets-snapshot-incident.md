# OpenClaw Control UI: "Authenticated profile verification is unavailable"

Incident 2026-09-26, recorded 2026-12-24. Seen once, on OpenClaw 2026.9.6.

## Symptom

The Control UI failed locally and over the tailnet. Sessions and models calls returned UNAVAILABLE within a few milliseconds while gateway health and Ollama both answered. The gateway token and Ollama key came from exec SecretRefs backed by Keychain, and the resolver passed when run by hand.

## Likely cause (inferred, not proven)

The gateway was holding a failed or stale secrets snapshot. OpenClaw resolves SecretRefs at startup and reload and keeps the result in memory, so a secrets command that works in your terminal does not prove the running gateway has the value. See https://docs.openclaw.ai/gateway/secrets/runtime-model.md (current docs, which do not mention this error string).

## What to try

1. Save the current log.
2. Run your secret resolver by hand and print only success or failure, never the value.
3. If it succeeds, run `openclaw secrets reload` and reload the Control UI.
4. If the error remains, restart the gateway.

`openclaw secrets reload` was not tried at the time. A restart was attempted and recovery was never confirmed on screen.
