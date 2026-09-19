# Hermes Agent — Android

A privacy-first, on-device-capable AI agent for Android. Cloud-first model
routing with a local GGUF fallback, ~50 function-calling tools, an explicit
approval model for real phone and smart-home actions, and every secret in the
Android Keystore.

**Current release:** v1.0.5 (2026-09-19) · signed APKs on the
[Releases](https://github.com/l3ad3r1/Hermes-Agent-Android/releases) page.

## Wiki pages

| Page | What it covers |
|------|----------------|
| [Architecture](Architecture) | Layers, `agent-core` split, router → orchestrator → tool loop |
| [Model routing](Model-Routing) | `HybridLlmRouter`, primary/specialist, on-device fallback, prompt caching |
| [Local inference](Local-Inference) | The on-device engine: KV prefix reuse, lanes, model slots, and the invariants that keep prefill fast |
| [Tools](Tools) | The tool catalogue and the two gating layers |
| [Bots](Bots) | The Bots hub, the hybrid Chief of Bots, finding a desktop's bots, chat threads |
| [Settings](Settings) | The five setting groups, permissions, Home Assistant dashboard |
| [Security & approvals](Security-and-Approvals) | Keystore, approval model, plugin sandbox |
| [Building](Building) | Toolchain, submodule, debug/release, signing |
| [Known issues](Known-Issues) | Open bugs and current limitations |

## Relationship to Jeeves

Hermes and the **Jeeves** super-app share one engine: the
[`agent-core`](https://github.com/l3ad3r1/agent-core) multi-module library,
pinned per build in `agent-core.ref`. Hermes is `com.hermes.agent`; Jeeves is
`com.jeeves.app` with its own branding, permissions and signing, and adds the
Sassy Butler alarm and the Jotter notebook on top.

## Not present

- **Wake word** — removed entirely in v0.11.x. Hands-free use is the manually
  opened Talk mode.
- **Samsung Knox** — was a stub, deleted.
