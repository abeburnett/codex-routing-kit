# Cursor CLI lane

Verified locally: 2026-08-09 with Cursor Agent `2026.08.04-aaa8809`

## Direct use

Authenticated Cursor CLI users may use the CLI directly with the models and tools
their account exposes. Codex Routing Kit does not disable or intercept direct Cursor
execution.

Inspect current status and the live catalog with Cursor's own CLI before selecting an
exact slug. The locally observed default for the bounded UI profile was
`composer-2.5`.

## Bounded wrapper

`cheap-ui-simulator` adds coordinator-visible guardrails:

- authenticated `cursor-agent status`;
- exactly one live catalog row matching `--model`;
- `--sandbox enabled` and bounded `--force`;
- one clean detached worktree at a full commit;
- explicit `--allow-write` and `--allow-command` ceilings;
- post-run filesystem and Git-state audit; and
- publication only to a new outside-worktree result file.

The launcher gives the provider invocation its own process group, stops children left
after the main CLI returns, verifies quiescence, and audits only then. Successful
cleanup is reported on the accepted result; inability to establish quiescence fails
closed.

The command ceiling is included in the prompt; it is not claimed as Cursor runtime
interception. The residual audit catches undeclared filesystem effects but cannot
prove every attempted command.

On the dated test host, a parent sandbox that denied macOS Keychain access caused
`cursor-agent status` to exit 139 after `SecItemCopyMatching` failed. The same status
command succeeded in a normal host context, and the bounded live canary then returned
`CURSOR_CANARY_OK`. This is a parent-sandbox limitation, not evidence that the Cursor
account is logged out.

## External account properties

Successful status/catalog checks establish CLI acceptance and advertised
availability only. Cursor controls backend identity, privacy, retention, entitlement,
and billing. Review the terms for your account before disclosure.

Primary sources: [Cursor CLI overview](https://docs.cursor.com/en/cli/overview),
[parameters](https://docs.cursor.com/en/cli/reference/parameters),
[sandbox changelog](https://cursor.com/changelog/2-5), and
[Composer 2.5](https://cursor.com/changelog/composer-2-5).
