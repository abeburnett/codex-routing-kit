# Publication contract

Verified: 2026-08-09
Target repository: `abeburnett/codex-routing-kit`
Target license: Apache-2.0

## Objective

Publish an unofficial, evidence-backed toolkit that helps macOS Codex Desktop and CLI
users preserve their native OpenAI subscription workflow while optionally routing
bounded tasks to lower-cost external models through OpenCodex or a verified external
CLI.

## v0.1 deliverables

- A ten-minute quickstart and an explicit architecture/security model.
- Current, source-linked configuration guidance for Codex and OpenCodex.
- Dated provider/model recommendations with exact slugs and known limitations.
- Five least-authority worker profiles and reusable frozen-contract examples.
- `install`, `doctor`, and `worker-profile` scripts.
- Two reusable skills: provider setup/troubleshooting and bounded-worker routing.
- Offline automated tests plus opt-in live canaries.
- Contribution, security, provenance, release, and X-launch material.

## Settled defaults

- Verified platform: macOS, zsh or Bash, Codex Desktop/CLI, and Homebrew-style tools.
- Provider coverage: native OpenAI subscription lane, Requesty, OpenRouter, and an
  optional Cursor/Composer UI lane.
- Authenticated Cursor CLI execution is enabled. The toolkit pins the requested model,
  passes `--sandbox enabled`, isolates the worktree, and audits residual writes;
  Cursor's own account, privacy, retention, entitlement, and billing terms govern.
- Installation defaults to dry-run and makes no credential changes.
- Contributions are accepted through issues and pull requests with a Developer
  Certificate of Origin. This default remains owner-correctable until publication.
- The project is unofficial and makes no affiliation or provider-uptime guarantee.

## Exclusions

- No Windows or Linux support claim in v0.1.
- No plugin packaging, GUI, hosted service, telemetry, or automatic provider spending.
- No global default-model replacement.
- No automatic provider failover that can silently change the underlying model.
- No credential storage, OAuth automation, pricing guarantee, or universal “best
  model” claim.
- No private-product source, product details, private paths, or raw personal
  configuration.

## Release gates

1. `./scripts/test` passes from a clean clone without credentials.
2. Both skills pass the official skill validator and a fresh-context forward test.
3. `install` defaults to a no-write preview; `--apply` is fixture-tested for backup,
   idempotence, and exact scope.
4. `doctor --json` reports capabilities without printing credential values.
5. Repository history passes secret, private-path, placeholder, and source-link audits.
6. All executable provider/model claims are dated and labeled documented, observed,
   or recommended.
7. An independent cross-family reviewer receives this contract, the repository, and
   raw acceptance evidence; qualifying findings are reconciled.
8. The coordinator inspects the final staged diff, commits, publishes the GitHub
   repository, and tags `v0.1.0` only after every preceding gate passes.
