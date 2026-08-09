# Architecture

Verified: 2026-08-09

## Design goal

Preserve a capable subscription-backed OpenAI coordinator while making optional
worker routes cheap, explicit, and disposable. A worker is not a peer authority: it
receives a frozen contract, minimum tools, a fixed source base, and no credentials,
integration, publication, or certification power.

## Components

```text
user
  └─ Codex Desktop or CLI coordinator
       ├─ native/subscription-backed OpenAI lane
       ├─ worker-profile → Codex exec → OpenCodex loopback proxy
       │                    ├─ Requesty
       │                    └─ OpenRouter fallback
       └─ worker-profile → authenticated Cursor CLI
                            └─ exact advertised Cursor model
```

`install` copies two self-contained skills. `doctor` performs read-only capability
checks. `worker-profile` validates a frozen contract and, only with `--execute`,
launches one worker. The scripts never create credentials or silently repair provider
state.

## Two catalogs that must not be confused

Codex Desktop's native subagent collaboration surface has its own runtime model
allowlist. OpenCodex has a separate provider/model catalog used by an external
`codex exec` child. A model can be correctly configured in OpenCodex while absent from
the native subagent allowlist. The error `Unknown model ... Available models: ...`
from native dispatch occurs before Requesty or OpenRouter is contacted and is not
evidence of a provider outage.

## Subscription-backed versus native transport

OpenCodex's integration injects a loopback `openai_base_url`. While active, a built-in
OpenAI identity can remain subscription-backed but travels through that local proxy.
This repository calls that the **subscription-backed coordinator lane**. It reserves
**native transport** for the restored state after `ocx stop` or `ocx restore`.

## Run lifecycle

1. Coordinator freezes the task contract and creates a detached linked worktree.
2. Preview validates all inputs without contacting a provider.
3. Explicit execution checks disclosure acknowledgement and provider readiness.
4. The worker receives the complete task and packaged profile, never a truncated
   prefix.
5. The launcher compares a full pre/post filesystem manifest and Git administration
   sentinels.
6. Only an accepted final message is published to a new caller-selected file.
7. The coordinator reviews the source diff and independently runs acceptance checks.

## Non-goals

The kit is not a general agent platform, provider proxy, secrets manager, benchmark
leaderboard, automatic failover system, or release bot. It does not replace direct
Codex or Cursor CLI use.
