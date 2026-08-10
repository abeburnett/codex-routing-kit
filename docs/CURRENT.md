# Current status

Verified base: published `v0.1.0`, 2026-08-09

## Phase

`v0.1.0` is public at
[`abeburnett/codex-routing-kit`](https://github.com/abeburnett/codex-routing-kit),
with its annotated tag and GitHub release verified against the certified commit.

## Settled decisions

- Owner: `abeburnett`
- Repository: `codex-routing-kit`
- License: Apache-2.0
- Scope: fuller v0.1, released after local certification
- Platform: macOS first
- Contributions: yes, with DCO sign-off
- Cursor CLI: enabled for authenticated users; bounded wrapper is optional
- Worker providers: Requesty default, OpenRouter same-model explicit fallback

## Open work

- Run a full real-`codex exec` Requesty/OpenRouter launcher canary when a safe,
  already-configured test home is available without copying native login state.
- Re-run the doctor, offline suite, and opt-in canaries after Codex, OpenCodex, or
  Cursor upgrades.

## Prohibited publication material

Credentials, credential-adjacent state, private absolute paths, personal logs, raw
configuration, private project names, and claims lacking a primary source or dated
local observation.
