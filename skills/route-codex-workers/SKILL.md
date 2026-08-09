---
name: route-codex-workers
description: Select and launch a least-authority worker profile for a frozen, bounded task while keeping requirements, credentials, integration, and certification with the native Codex coordinator. Use when delegating read-only inspection, scoped code edits, bounded research, prompt-only routing, or experimental simulator work through codex-routing-kit.
---

# Route Codex Workers

Dispatch only work whose semantics and acceptance boundary are already settled.

## Workflow

1. Keep the native Codex model as coordinator. Resolve product, architecture, privacy,
   publication, and release decisions before delegation.
2. Freeze the contract described in
   [references/profiles.md](references/profiles.md): objective, fixed base, allowed
   workspace and writes, checks, privilege limits, stop conditions, and report shape.
3. Select exactly one profile. Use the smallest authority that can finish the task.
4. Run `scripts/worker-profile ...` in its default preview mode first. For a
   write-capable profile, give
   the worker a clean detached linked worktree rather than a live repository.
5. Dispatch once. A semantic or acceptance miss returns to the coordinator; do not buy
   repeated cheap retries against an ambiguous contract.
6. Inspect the worker events, changed-file allowlist, diff, and acceptance output.
   The worker never certifies or integrates itself.

## Profile selection

- `cheap-routing`: deterministic classification with no tools.
- `cheap-readonly`: repository inspection without web or writes.
- `cheap-code`: narrow implementation with explicit allowed writes and focused checks.
- `cheap-research`: one bounded primary-source question with a source ceiling.
- `cheap-ui-simulator`: authenticated Cursor/XcodeBuildMCP lane with an exact model,
  explicit Cursor sandbox, frozen command ceiling, and reserved device.

## Boundaries

Never delegate credentials, the live workspace, publication, signing, destructive
commands, shared browser identity, release authority, or final acceptance. Stop and
preserve evidence on any outside-workspace access, disallowed write, credential touch,
or privileged action.

## Report

Return the profile, exact model and harness, source base, permissions, files changed,
checks, acceptance result, boundary incidents, retained result, and deviations.
