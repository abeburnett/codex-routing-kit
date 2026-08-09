# Current status

Verified base: local v0.1 release candidate, 2026-08-09

## Phase

Implementation, offline certification, three live route canaries, fresh-context skill
tests, independent review, and sanitized public history are complete. GitHub
publication and release remain.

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

- Reauthenticate GitHub CLI for `abeburnett`.
- Create the public repository, push `main`, tag, and release `v0.1.0`.

## Prohibited publication material

Credentials, credential-adjacent state, private absolute paths, personal logs, raw
configuration, private project names, and claims lacking a primary source or dated
local observation.
