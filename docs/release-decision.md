# v0.1.0 release decision

Verified: 2026-08-09

## SHIP WITH ACCEPTED RISKS

The code and public content are ready for publication after the remaining mechanical
fresh-history and GitHub gates. A fresh Claude-family reviewer inspected the frozen
contract and corrected implementation in sandboxed, read-only mode and found no
release blocker. One privacy hardening it classified as low risk was nevertheless
fixed before release: the launcher now refuses to run when `rg` is unavailable, so
private-key content scanning cannot silently disappear.

| Finding | Material harm | Production reachability | Evidence | Recovery | Fix risk | Disposition |
|---|---|---|---|---|---|---|
| Full real-`codex exec` worker path was not live-certified on OpenCodex 2.11.1 | A strict-config incompatibility could prevent a worker from running | A user executes Requesty/OpenRouter through a changed Codex/OpenCodex combination | Proxy-to-provider canaries passed; offline fake-child vector passed; native-login path intentionally not copied | Launcher exits 5, audits the workspace, and withholds output; preview remains safe | Copying a subscription login into a test home or mutating live state was riskier than this fail-closed behavior | Accepted known risk |
| Missing `rg` could bypass private-key-header scanning | A non-sentinel private-key file could be disclosed to a provider | `rg` absent, sensitive file present under an ordinary name, and user explicitly executes | Deterministic red test reproduced silent continuation | Install `rg`; launcher now fails before contact | Minimal dependency preflight | Fixed before release |
| `doctor` checks exact local catalog rows, not live provider reachability | A stale row could appear available | Catalog is stale while provider is unavailable | Source inspection plus explicit output labels | Run an opt-in live canary; no automatic spending or repair | Live probing would change the command's read-only local-diagnostic scope | Accepted known risk |
| Research design contract includes options stricter or broader than v0.1 | A reader could mistake research for shipped behavior | Reader ignores the document's design-contract status and current implementation docs | Cross-review comparison | Follow README, security model, and compatibility matrix | Rewriting historical evidence would reduce provenance | Backlog clarification |

### Blocking repairs

No blocking repair remains. The missing-`rg` mechanism was removed with direct
regression coverage, and the complete offline gate passes afterward.

### Accepted risks

The maintainer owns the unexecuted full Codex launcher canary. The monitoring signal
is a failed `scripts/canary requesty --execute` or `openrouter --execute` run after a
Codex/OpenCodex upgrade. Reconsider support claims on any strict-config rejection,
catalog schema change, or provider-route failure. Recovery is fail-closed: no output
is published, the worktree is audited, and users can restore or stop OpenCodex through
its owning commands.

Provider availability, backend identity, privacy, retention, entitlement, and billing
remain vendor/account properties. One successful synthetic request is not a future
availability guarantee.

### Backlog and rejected findings

- A live provider probe does not belong in `doctor`; the opt-in canary owns that
  spending and disclosure boundary.
- IPv6 or remote OpenCodex support remains outside v0.1, whose implementation accepts
  only literal IPv4 loopback.
- Additional assertions for child environment byte identity are useful hardening but
  do not expose a demonstrated harmful behavior in the current implementation.

### Stop condition

Run the full offline suite and both skill validators after the final correction,
create sanitized signed-off public history, pass content/history scans, publish, and
tag `v0.1.0`. No third review is warranted: the last correction exactly implements an
already-reviewed authority-reducing repair, has direct regression coverage, and does
not change integration behavior.

### Deviations

- The Claude-family reviewer used Cursor's read-only ask mode. That mode blocked shell
  and Git commands, so it inspected checked-out files directly rather than executing
  the cited tests. The coordinator supplied and separately retained the raw executed
  acceptance evidence.
