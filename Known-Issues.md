# Known issues

The authoritative list is [`docs/BUGS.md`](https://github.com/l3ad3r1/Hermes-Agent-Android/blob/main/docs/BUGS.md).
Summary as of **v1.0.5**:

## Open bugs

| ID | Issue | Summary |
|----|-------|---------|
| K21 | [#13](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/13) | A turn cancelled by `ChatViewModel` clearing (navigate away mid-turn) is lost silently — user message persists, no reply, no error. |
| K18 | [#14](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/14) | Shizuku's privileged shell is unusable on Android 16 (upstream `AbstractMethodError` on API 36). |
| K04 | — | `RepeatedExecutionGuard` can't detect repeats by design (fingerprint includes tool output; create-style tools return fresh ids). |
| K30 | [#18](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/18) | Finding a desktop's bots needs a `GET /api/profiles` patch on the PC gateway (not upstream; install [hermes-gateway-profiles](https://github.com/l3ad3r1/hermes-gateway-profiles)); without it only a few common names are probed. |
| K31 | [#18](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/18) | A bare "delete Scribe" (no "bot") is not a phone bot command, so it goes to the PC's Chief. |
| K32 | [#18](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/18) | The Chief's name is not synced between phone and PC. |
| K33 | [#18](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/18) | The Allow/Deny dialog for direct create/remove is unit-tested only. |
| K34 | [#18](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/18) | The Chief's charter names tools (Drive, calendar, mail, Vercel) a desktop may not have set up. |
| K35 | [#18](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/18) | Bot chat threads can be opened and started but not deleted. |

## Enhancement gaps (open issues)

| # | Title |
|---|-------|
| [#3](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/3) | Ship the MiniLM model — the embedder is implemented and bound, but nothing downloads its ONNX files, so it silently falls back to hash vectors |
| [#4](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/4) | Persistent vector store (sqlite-vec) instead of in-memory |
| [#5](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/5) | Optional certificate pinning for fixed-provider users |
| [#6](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/6) | gRPC process isolation for plugins (JS plugins currently share the process) |
| [#7](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/7) | Compose Multiplatform desktop client on the `agent-core` modules |
| [#10](https://github.com/l3ad3r1/Hermes-Agent-Android/issues/10) | LLM-based fact extraction in `MemoryConsolidator` (currently regex) |

## Current limitations

- The on-device model is a final fallback, not chosen ahead of an available cloud
  provider even for tool tasks.
- Cloud-provider health is evaluated per request; no persistent score yet.
- **Embeddings work, but the model is not shipped.** `MiniLmEmbeddingService`
  (ONNX Runtime, all-MiniLM-L6-v2 int8, 384-dim) is what DI binds. It reads
  `model.onnx` and `vocab.txt` from `AI Models/embeddings/all-MiniLM-L6-v2` on
  shared storage, and falls back to hash vectors **silently** when they are
  absent. Nothing downloads them, so retrieval quality depends on whether those
  files happen to be present, with no indication either way in the UI.
- The vector index is in-memory and is rebuilt by re-embedding each cold start.
- Screen automation / app launching stay interactive even in trusted background
  mode.
- Shell and Termux always require biometric or device-PIN approval.

## Fixed in 1.0.5

The Chief inventing bots and tools (routing, poisoned history, unreliable 1B tool use →
the app now lists, creates and removes phone bots itself); **Bots crashing on open** after
the threads change (init-order); Bots chat vanishing when switching bots; **Test
connection** reporting *Connected* for an unsaved URL; Bots' "Open Connections" going to the
wrong screen; **Test connection** cut off beside Reveal (now an eye icon in the field);
buttons sharing a row breaking their labels a letter at a time (Reddit approvals, Settings);
a 1B model's tool call missing closing braces being dropped; the embedded Tailscale node not
restarting with the app. Details in
[`docs/BUGS.md`](https://github.com/l3ad3r1/Hermes-Agent-Android/blob/main/docs/BUGS.md).

## Fixed in 0.11.x

Wake word removed entirely (was crash-looping on Android 14+); permission screen
now reads real grant state instead of the unreliable flag bit; Logs / A-B /
Usage controls no longer clip under large system fonts; send button no longer
changes shape mid-stream; Knox stub deleted.

## Reporting

Include app version, Android version/device, interactive vs background, the
provider/model, and a redacted log excerpt. Never attach keys, tokens, or
personal data.
