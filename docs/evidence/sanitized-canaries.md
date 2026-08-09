# Sanitized canary evidence

Verified: 2026-08-09

No raw provider transcript, credential, account identifier, private repository path,
or product fixture is published here.

## Offline certification

The credential-free synthetic suite currently covers:

- 9 doctor assertions, including exact-route capability checks, secret-output
  suppression, and path redaction;
- 6 installer cases, including preview-only default, idempotence, and backup; and
- 68 launcher assertions across preview safety, fixed-base worktrees, symlink/hardlink
  rejection, task byte integrity, output safety, exact Requesty/OpenRouter selection,
  Cursor auth/model/sandbox/force ceilings, process quiescence, repeated structural
  checks, write auditing, evidence labels, and failure redaction.

The suite discovered and drove fixes for three material implementation defects before
live execution: relative workspace paths were inspected against the wrong directory;
invalid task/prompt rejection could exit only a command-substitution subshell; and
Git-state capture used unsafe/broken dynamic shell evaluation.

Review and live canaries then drove bounded corrections for a misclassified Cursor
status crash, surviving child processes, post-run hard links and credential
sentinels, a catalog that could appear healthy without either recommended route, and
undated executable model recommendations.

## Dated local observations

| Surface | Observation | Meaning |
|---|---|---|
| Codex CLI 0.146.1 | required non-interactive, strict-config, sandbox, JSON, and last-message flags present | version-scoped CLI compatibility |
| OpenCodex 2.10.2 | Requesty and OpenRouter configured; provider routes visible | local configuration only, not health or provider uptime |
| OpenCodex 2.11.1 | isolated proxy health passed; exact Requesty and OpenRouter `/v1/responses` canaries returned HTTP 200 and `ROUTING_CANARY_OK` | current proxy/provider transport certified without modifying live state |
| Cursor Agent 2026.08.04-aaa8809 | bounded wrapper canary returned `CURSOR_CANARY_OK`; leftover child processes were stopped before audit | version-scoped live Cursor wrapper compatibility |
| Native Desktop subagent gateway | repeatedly rejected the Requesty route while listing only Terra/Sol, despite a separate advertised external catalog | control-plane/catalog mismatch; no Requesty request was sent |

## Live-canary status

All three `scripts/canary` previews pass without provider contact.

| Route | Live path | Result |
|---|---|---|
| Requesty | isolated OpenCodex 2.11.1 Responses endpoint; `requesty/deepinfra-deepseek-v4-flash-0731` | HTTP 200; exact `ROUTING_CANARY_OK` |
| OpenRouter | same isolated endpoint; explicit `openrouter/deepseek-deepseek-v4-flash-0731` fallback | HTTP 200; exact `ROUTING_CANARY_OK` |
| Cursor | `scripts/canary cursor --execute`; `composer-2.5` | bounded mutation and final message accepted; exact `CURSOR_CANARY_OK` |

The Requesty/OpenRouter checks certify proxy-to-provider transport. A full Codex CLI
launcher canary is not claimed: the temporary Codex home intentionally contained no
native login, and OpenCodex refused to sync that authless home. No live Codex login or
history was copied into the test environment.

## Interpretation limits

A successful canary proves that one synthetic request traversed the inspected route.
It does not prove future availability, pricing, privacy/retention terms, backend model
identity, production semantic quality, or identical serving across providers.
