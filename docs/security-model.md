# Security model

Verified: 2026-08-09

## Authorities

The coordinator owns requirements, credentials, global configuration, worktree
creation, integration, publication, and final acceptance. Workers may perform only
the reads, writes, commands, and network access named by their profile and frozen
contract.

Prompt instructions are not treated as a security boundary. Host checks enforce the
fixed base, detached linked worktree, sensitive-path exclusions, exact write ceiling,
Git-state invariants, output destination, and complete post-run audit. A Cursor
command ceiling is delivered in the prompt and is therefore described honestly as a
prompt-enforced ceiling; Cursor's sandbox and the residual-write audit are the host-
visible controls.

## Defended boundaries

- Preview is the default and makes no provider call.
- Live execution requires `--execute --ack-external-disclosure`.
- Task and packaged prompts must be regular, single-link, UTF-8, NUL-free files under
  fixed byte ceilings; invalid input fails rather than truncates.
- Repository profiles require a clean detached linked worktree at the exact full
  commit ID. Primary/attached worktrees and submodules are refused.
- Credential sentinels, private-key headers, symlinks, hard links, special files, and
  known tool/credential state roots are refused.
- Mutating runs declare exact allowed files or directory prefixes. All residual paths
  and Git administration state are compared after the child exits, even on failure.
- The provider invocation has its own process group. Remaining children are stopped,
  process quiescence is verified, and only then are post-run checks performed. An
  unquiesced group fails closed.
- Symlink, hard-link, special-object, credential-sentinel, and private-key-header
  checks run both before dispatch and after child-process quiescence.
- Accepted output is published only to a new non-symlink path outside the worktree.
- Child diagnostics and provider bodies are not forwarded in launcher failure output.
- The child environment omits token/cookie/cloud variables and unrelated state.

## Cursor boundary

The Cursor lane is enabled, not disabled. The wrapper requires authenticated status,
one exact catalog row, `--sandbox enabled`, a frozen command ceiling, bounded
`--force`, a detached fixed-base worktree, and post-run write auditing. Users may also
use Cursor CLI directly outside the wrapper.

The wrapper cannot prove Cursor's backend model identity, data retention, privacy
posture, entitlement, or billing. Those remain external account/vendor properties.

## OpenCodex boundary

The launcher accepts only a literal IPv4 loopback OpenCodex URL in v0.1 and runs only
`ocx health --json`. It never starts, repairs, syncs, authenticates, restores, or
changes OpenCodex. Remote authenticated proxies are intentionally unsupported.

## Residual risks

- Ordinary source may itself be sensitive even when it contains no recognizable
  credential; disclosure acknowledgement remains a human decision.
- A trusted local executable could lie about its status or violate its own sandbox.
- Process-group cleanup is defense in depth for cooperative provider CLIs, not secure
  containment for a malicious local binary that deliberately escapes its process
  group. Do not run untrusted replacement executables.
- Cursor's command ceiling is prompt-enforced; the residual audit observes filesystem
  results but cannot prove every command attempted.
- A child can consume time or provider quota before returning a rejected result.
- Model slugs and canonical names do not prove identical weights, hosting, or
  quantization across providers.

See [SECURITY.md](../SECURITY.md) for reporting.
