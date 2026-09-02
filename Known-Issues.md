# Known issues

The authoritative list is [`docs/BUGS.md`](https://github.com/l3ad3r1/Hermes-Agent-Android/blob/main/docs/BUGS.md).
Summary as of **v0.11.3**:

## Open bugs

| ID | Issue | Summary |
|----|-------|---------|
| K21 | [#13](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/13) | A turn cancelled by `ChatViewModel` clearing (navigate away mid-turn) is lost silently — user message persists, no reply, no error. |
| K18 | [#14](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/14) | Shizuku's privileged shell is unusable on Android 16 (upstream `AbstractMethodError` on API 36). |
| K04 | — | `RepeatedExecutionGuard` can't detect repeats by design (fingerprint includes tool output; create-style tools return fresh ids). |

## Enhancement gaps (open issues)

| # | Title |
|---|-------|
| [#3](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/3) | Replace SHA-256 hash embeddings with a real MiniLM model |
| [#4](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/4) | Persistent vector store (sqlite-vec) instead of in-memory |
| [#5](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/5) | Optional certificate pinning for fixed-provider users |
| [#6](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/6) | gRPC process isolation for plugins (JS plugins currently share the process) |
| [#7](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/7) | Compose Multiplatform desktop client on the `agent-core` modules |
| [#10](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/10) | LLM-based fact extraction in `MemoryConsolidator` (currently regex) |

## Current limitations

- The on-device model is a final fallback, not chosen ahead of an available cloud
  provider even for tool tasks.
- Cloud-provider health is evaluated per request; no persistent score yet.
- Retrieval embeddings are hash vectors and the index is in-memory (rebuilt each
  cold start).
- Screen automation / app launching stay interactive even in trusted background
  mode.
- Shell and Termux always require biometric or device-PIN approval.

## Fixed in 0.11.x

Wake word removed entirely (was crash-looping on Android 14+); permission screen
now reads real grant state instead of the unreliable flag bit; Logs / A-B /
Usage controls no longer clip under large system fonts; send button no longer
changes shape mid-stream; Knox stub deleted.

## Reporting

Include app version, Android version/device, interactive vs background, the
provider/model, and a redacted log excerpt. Never attach keys, tokens, or
personal data.
