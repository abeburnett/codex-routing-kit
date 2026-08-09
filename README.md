# Codex Routing Kit

Codex Routing Kit is an unofficial, macOS-first set of scripts and Codex skills for
keeping a subscription-backed OpenAI coordinator while optionally sending frozen,
bounded worker tasks to Requesty, OpenRouter, or an authenticated Cursor CLI.

The kit is opinionated about authority, not provider loyalty: the capable coordinator
keeps requirements, credentials, integration, and final acceptance. Cheap workers get
the smallest useful context and permissions, run once, and return inspectable work.

## What it provides

- `doctor`: redacted checks for Codex, OpenCodex, the local model catalog, and optional
  Cursor/XcodeBuildMCP tools.
- `worker-profile`: five preview-first worker profiles with fixed-base and residual-
  write checks.
- `install`: dry-run-first installation of two reusable Codex skills, with backup and
  idempotence.
- Synthetic, credential-free tests and opt-in live canaries.
- Dated provider guidance and an explicit security model.

## Ten-minute quickstart

Prerequisites for the verified v0.1 path are macOS, Git, ripgrep, the Codex CLI, and
[OpenCodex](https://github.com/lidge-jun/opencodex). Cursor Agent and
XcodeBuildMCP are optional.

```bash
git clone https://github.com/abeburnett/codex-routing-kit.git
cd codex-routing-kit
./scripts/test
./scripts/install
./scripts/install --apply
./scripts/doctor --json
```

The installer honors `CODEX_HOME` when it is set and otherwise uses
`$HOME/.codex`. Pass `--codex-home /absolute/path` only to override that default.
The installer preview makes no changes. `--apply` installs only:

```text
<codex-home>/skills/configure-codex-providers
<codex-home>/skills/route-codex-workers
```

It does not add credentials, start OpenCodex, rewrite Codex configuration, or change
the native OpenAI default model.

Configure and authenticate Requesty or OpenRouter with OpenCodex's owning commands;
do not paste a provider key into a task contract. Then preview a worker:

```bash
./scripts/worker-profile run cheap-code \
  --workspace /absolute/path/to/detached-worktree \
  --base 0123456789abcdef0123456789abcdef01234567 \
  --task /absolute/path/to/frozen-contract.md \
  --allow-write Sources/BoundedChange.swift
```

Preview is the default and contacts no provider. After inspecting the report:

```bash
./scripts/worker-profile run cheap-code \
  --workspace /absolute/path/to/detached-worktree \
  --base 0123456789abcdef0123456789abcdef01234567 \
  --task /absolute/path/to/frozen-contract.md \
  --allow-write Sources/BoundedChange.swift \
  --output /absolute/path/to/new-result.txt \
  --ack-external-disclosure \
  --execute
```

## Cursor CLI is fully available

If you have Cursor Desktop, an authenticated Cursor CLI, and model entitlement, you
can use Cursor CLI directly under Cursor's normal capabilities and terms. The kit does
not disable, wrap, or replace that direct path.

The optional `cheap-ui-simulator` profile is a bounded convenience for work you want
the coordinator to audit. It verifies authentication and an exact live-catalog model,
passes `--sandbox enabled`, uses bounded `--force`, requires an explicit command and
write ceiling, and rejects undeclared residual writes:

```bash
./scripts/worker-profile run cheap-ui-simulator \
  --workspace /absolute/path/to/detached-worktree \
  --base 0123456789abcdef0123456789abcdef01234567 \
  --task /absolute/path/to/ui-contract.md \
  --allow-write App/FeatureView.swift \
  --allow-command 'xcodebuildmcp test --scheme App' \
  --model composer-2.5
```

Add `--ack-external-disclosure --execute` after preview. Cursor controls account
authentication, backend identity, entitlement, privacy, retention, and billing; the
kit does not infer those from a successful status check.

On macOS, run live Cursor commands from a normal terminal or another host context
that can read your Keychain login. A more restrictive parent sandbox can make
`cursor-agent status` fail even when Cursor is authenticated; the wrapper reports a
CLI crash separately from a normal logged-out result.

## Architecture at a glance

```text
subscription-backed OpenAI coordinator
  ├─ owns contract, secrets, integration, QA, release
  ├─ OpenCodex → Requesty DeepSeek worker
  ├─ OpenCodex → OpenRouter same-model fallback
  └─ Cursor CLI → exact advertised model for bounded UI/simulator work
```

While OpenCodex is active, its documented integration routes the built-in `openai`
identity through its loopback proxy. The lane remains subscription-backed, but
“native transport” is restored only after `ocx stop`/`ocx restore`. See
[architecture](docs/architecture.md) and [compatibility](docs/compatibility.md).

## Worker profiles

| Profile | Use | Authority |
|---|---|---|
| `cheap-routing` | deterministic prompt-only classification | no tools or repository |
| `cheap-readonly` | bounded repository inspection | read/search only |
| `cheap-code` | narrow fixed-contract implementation | declared writes in detached worktree |
| `cheap-research` | one primary-source question | live search, no repository writes |
| `cheap-ui-simulator` | Cursor-backed UI/simulator task | exact model, sandbox, command/write ceilings |

See [task contracts](docs/task-contracts.md) and the packaged
[profile reference](skills/route-codex-workers/references/profiles.md).

## Evidence and limitations

Compatibility claims distinguish official documentation, upstream project
documentation, dated observation, and toolkit recommendation. Local certification on
2026-08-09 used Codex CLI `0.146.1`, a configured OpenCodex `2.10.2` catalog,
isolated OpenCodex `2.11.1` provider canaries, and Cursor Agent
`2026.08.04-aaa8809`. Requesty, the explicit OpenRouter fallback, and the bounded
Cursor lane each returned the exact synthetic canary result. See
[sanitized canaries](docs/evidence/sanitized-canaries.md) and
[upstream sources](docs/research/2026-08-09-upstream-sources.md).

This is not a universal “best model” benchmark. Provider availability, pricing,
quantization, retention, and account terms can change. Exact model names do not prove
identical hosting or weights across providers.

## Contributing and security

Contributions are welcome under [CONTRIBUTING.md](CONTRIBUTING.md). By contributing,
you certify the Developer Certificate of Origin. Report vulnerabilities through the
private process in [SECURITY.md](SECURITY.md); never place credentials in an issue.

Apache-2.0 licensed. OpenAI, Codex, Cursor, Requesty, OpenRouter, DeepSeek, Anthropic,
Apple, and other marks belong to their owners. This project is unofficial and is not
endorsed by them; see [TRADEMARKS.md](TRADEMARKS.md).
