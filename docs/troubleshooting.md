# Troubleshooting

## `spawn_agent` lists only Terra and Sol

That list belongs to the native Codex Desktop collaboration surface, not Requesty.
OpenCodex's provider catalog and native subagent allowlist are separate. If native
dispatch rejects the model before a child is created, do not call it a Requesty
outage and do not loop retries. Use the external `worker-profile` path after its own
doctor/health checks, or keep the work local.

## `unreadable_encrypted_agent_task`

The selected external provider could not read the native encrypted subagent payload.
This is a transport mismatch. Use a documented plaintext external launcher or a
native OpenAI subagent; changing semantic prompts will not repair it.

## `doctor` reports OpenCodex unhealthy

`doctor` intentionally does not start or repair services. Run `ocx health` yourself,
inspect the owning OpenCodex documentation, and deliberately choose whether to start
or repair it. Do not run setup/ensure/sync repeatedly inside an active Codex Desktop
session.

## Catalog changed while Desktop was open

Finish or preserve active work, perform the catalog-changing OpenCodex operation once,
then fully quit and reopen Codex Desktop. A process restart means quitting the app,
not merely closing a window. If the native subagent gateway still reports a different
allowlist, treat that as a separate control-plane issue.

## OpenCodex is active but OpenAI is “native”

While OpenCodex injects its loopback base URL, the OpenAI lane can remain
subscription-backed but is proxied. Use `ocx stop`/`ocx restore` when you specifically
need the native transport restored.

## Cursor model unavailable

Confirm `cursor-agent status`, inspect the current model list, and pass the exact row
to `--model`. Do not substitute a display-name substring or silently fall back. Model
entitlement can vary by account.

## Boundary violation after a worker exits

The worker may have produced useful content, but the run is rejected. Preserve the
redacted report and inspect the disposable worktree. Do not publish the final message,
commit the changes, or expand the allowlist retrospectively merely to turn the run
green.

## Simulator unavailable in a Codex worker

Some macOS sandboxes prevent CoreSimulator from opening required state/log paths.
Use the authenticated Cursor/XcodeBuildMCP lane or keep simulator verification with
the coordinator. A larger Codex model does not repair an OS sandbox boundary.
