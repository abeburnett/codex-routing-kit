# Codex Routing Kit working agreements

This repository is an unofficial public toolkit. Keep it independent of any private
product repository and safe to clone, inspect, and run.

## Public-content boundary

- Never commit credentials, tokens, cookies, account identifiers, machine-specific
  absolute paths, private repository names, or raw personal logs.
- Use placeholders such as `$HOME`, `<workspace>`, and `<provider-key>` in examples.
- Reimplement generic behavior; do not copy third-party code or documentation without
  confirming its license and preserving required notices.
- Cite primary sources for current Codex, OpenCodex, provider, model, and CLI claims.
  Record the verification date and distinguish documented fact, observed behavior,
  and recommendation.

## Product contract

- Preserve native subscription-backed OpenAI models as the default coordinator lane.
- External models are optional, explicitly selected, bounded workers. Never silently
  replace global Codex defaults.
- Install and repair commands default to dry-run. Applying global changes requires an
  explicit `--apply`; credentials are always entered through the owning tool.
- Workers never receive credentials, publication authority, live-workspace authority,
  destructive commands, release authority, or self-certification.
- macOS with Codex Desktop/CLI is the verified v0.1 platform. Mark other platforms
  unverified rather than implying support.

## Engineering and verification

- Prefer POSIX shell compatible with macOS Bash 3.2; add no runtime dependency unless
  the public contract requires it.
- Keep scripts deterministic, idempotent where applicable, and explicit about writes.
- Tests must run without paid provider calls or credentials. Live canaries are opt-in.
- Run `./scripts/test` before committing. A public release also requires a clean-home
  install/doctor canary, secret scan, link/source audit, and independent review.
- Keep `docs/CURRENT.md` synchronized with phase status and unresolved decisions.
