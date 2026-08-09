# Cheap Worker Profiles

Use these profiles only after the coordinator freezes the task contract. They reduce
startup context and enforce least authority; they do not make an ambiguous task cheap.

## Profile matrix

| Profile | Harness and model | Positive authority | Hard exclusions |
|---|---|---|---|
| `cheap-readonly` | external Codex, pinned Requesty DeepSeek V4 Flash 0731, medium | repository read/search and non-mutating commands | writes, web, MCP, plugins, credentials, delegation, publication |
| `cheap-code` | external Codex, same pinned model and effort | read/search, scoped edits, focused non-simulator checks inside a detached linked worktree | primary workspace, credentials, simulator, browser identity, Git integration, publication |
| `cheap-research` | external Codex, same pinned model and effort | live web search plus read-only local source inspection for one bounded evidence question | repository writes, credentials, sprawling surveys, product decisions, publication |
| `cheap-ui-simulator` | official Cursor CLI, exact live-catalog model (default `composer-2.5`), explicit sandbox | scoped UI edits and XcodeBuildMCP-driven simulator evidence in a detached linked worktree | commands outside the frozen ceiling, raw Apple CLI when XcodeBuildMCP suffices, shared-device takeover, credentials, signing, release, self-certification |
| `cheap-routing` | external Codex, same pinned model and effort | prompt-only classification against a supplied routing matrix | all tools, repository access, web, decisions beyond the supplied matrix |

The Codex profiles launch with `--ignore-user-config`, disable project-document
injection, plugins, MCP-dependent installation, hooks, apps, memories, and subagents,
and use `approval_policy = "never"`. Codex documents per-skill disable entries rather
than one global switch, so the launcher discovers every `SKILL.md` under the user,
plugin, and worker-workspace skill roots and disables each one explicitly. Shell
subprocesses inherit only the core environment and apply Codex's default secret-name
exclusions. Permission profiles deny the user's Codex, OpenCodex, Cursor, Claude, SSH,
cloud-provider, and Keychain state while leaving the Codex host free to authenticate
the provider before tool sandboxing begins. If Codex adds a new skill root, add it to
the launcher before treating that root as excluded.

`cheap-ui-simulator` is intentionally not a native Codex custom agent. In the tested
macOS harness, sandboxed Codex workers could not open CoreSimulator's required log
under `~/Library/Logs/CoreSimulator`, while the official Cursor worker route could use
the simulator harness. Treat that as dated observed behavior, not a universal platform
claim. The coordinator still owns device selection, privacy/billing posture, final
render and accessibility inspection, integration, and release judgment.

The Cursor lane is enabled for users whose authenticated Cursor CLI advertises the
exact selected model. The launcher passes `--sandbox enabled` and bounded `--force`,
then audits every residual workspace change. Authentication and catalog presence do
not prove backend identity, privacy/retention behavior, entitlement, or billing;
Cursor and the user's account govern those properties.

## Contract required for every run

Provide a UTF-8 task file containing:

1. objective and observable behavior;
2. exact fixed source base;
3. permitted reads and writes;
4. applicable repository rules copied compactly from current authority;
5. public test boundary and exact acceptance commands;
6. privilege and network limits;
7. stop/escalation conditions; and
8. required report shape.

For `cheap-research`, replace the code/test fields with the exact question, source
quality hierarchy, date boundary, citation format, and maximum source or breadth
ceiling. DeepSeek is not the route for a sprawling multi-file or market-wide sweep.

For `cheap-routing`, supply the complete candidate matrix and deterministic output
schema. The worker must not discover policy or inspect the repository.

## Invocation

```text
<skill>/scripts/worker-profile list
<skill>/scripts/worker-profile describe cheap-code
<skill>/scripts/worker-profile run cheap-readonly \
  --workspace <path> --base <commit> --task <contract.md>
<skill>/scripts/worker-profile run cheap-code \
  --workspace <detached-linked-worktree> --base <commit> --task <contract.md> \
  --allow-write <path>
<skill>/scripts/worker-profile run cheap-ui-simulator \
  --workspace <detached-linked-worktree> --base <commit> --task <contract.md> \
  --allow-write <path> --allow-command '<literal command>' \
  --model composer-2.5
<skill>/scripts/worker-profile run cheap-routing --task <routing-request.md>
```

The default invocation is a no-provider preview that validates the profile, worktree,
base, task, and ceilings. Add `--execute --ack-external-disclosure` only after review.
Add `--json` for a machine-readable launcher report and `--output <new-path>` when the
coordinator needs the accepted last message separately. `--dry-run` remains a
compatibility alias for preview.

The launcher never starts OpenCodex, creates worktrees, commits, integrates, removes
worktrees, boots or shuts down simulators, signs, uploads, or releases. The
coordinator performs those actions deliberately and preserves the worker result for
inspection.

Start or repair OpenCodex before opening the coordinating Codex session. `ocx ensure`
may refresh the model catalog; if it does, restart Codex Desktop once afterward and do
not run `ocx ensure` again inside that session. The launcher health-checks the proxy
and fails closed rather than silently refreshing the catalog underneath a live parent.

## Failure routing

- Requesty provider or transport failure: use the pinned OpenRouter same-model
  fallback only after preserving evidence of the provider failure.
- Semantic or acceptance miss: do not retry DeepSeek blindly; return to the
  coordinator for Composer or Grok routing.
- Native `unreadable_encrypted_agent_task` or a Desktop subagent catalog that omits an
  otherwise configured route: use this external launcher after its own health checks;
  the native collaboration control plane and OpenCodex provider catalog are distinct.
- Simulator failure under a Codex worker: do not retry with a larger Codex model;
  route `cheap-ui-simulator` through Cursor or keep the gate with the coordinator.
- Any credential touch, outside-worktree access, privileged command, or publication:
  stop, preserve evidence, and record a boundary incident.
