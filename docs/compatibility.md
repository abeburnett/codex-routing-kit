# Compatibility

Verified: 2026-08-09

| Component | Locally observed | Upstream current | v0.1 status |
|---|---:|---:|---|
| macOS | current test host | n/a | supported target |
| Bash | Apple Bash 3.2 | n/a | required script baseline |
| Codex CLI | 0.146.1 | rolling | strict CLI surface and offline execution certified |
| OpenCodex | configured 2.10.2 catalog; isolated 2.11.1 proxy | 2.11.1 | 2.11.1 health plus exact Requesty/OpenRouter transport canaries passed |
| Cursor Agent | 2026.08.04-aaa8809 | rolling | bounded live canary passed; sandbox flag remains version-gated |

Windows and Linux may work but are not claimed in v0.1. The scripts use macOS
`stat`, `shasum`, and Apple Bash behavior.

OpenCodex and Cursor interfaces can change independently of this repository. Run
`./scripts/doctor`, the offline suite, and an opt-in live canary after upgrades.

The isolated 2.11.1 proxy intentionally used a temporary Codex home without a native
login. Provider traffic passed, while `ocx sync` refused to rewrite that authless
home. This evidence does not claim a full Codex-login migration or global sync.
