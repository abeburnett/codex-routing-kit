# Hardened `worker-profile` launcher contract for public v0.1

Status: design contract, not implementation

Verified: 2026-08-09

Scope: macOS, Bash 3.2/zsh callers, Codex CLI workers routed through OpenCodex

Authority: [`../PUBLICATION-CONTRACT.md`](../PUBLICATION-CONTRACT.md)

## Decision

Public v0.1 may execute a bounded external Codex worker only after an explicit
`--execute`; otherwise `run` is a no-provider, no-write validation preview. Every
repository-backed profile runs from a clean, detached linked Git worktree at an
exact commit. Mutating profiles declare an exact write allowlist, and the launcher
fails the run if the post-run workspace delta contains any other path.

The Cursor/Composer lane is **enabled by explicit owner authority for v0.1**. It must
preflight Cursor authentication and exact live-catalog availability of the requested
model, invoke `--sandbox enabled`, and apply the same detached-worktree, frozen file
ceiling, post-run manifest audit, safe-output, and coordinator-certification rules as
the Codex mutation lane. `--force` is permitted only in that bounded invocation and
only with a frozen command ceiling in the task contract.

This authority decision does not resolve the evidence gaps. Cursor's account terms,
privacy and retention behavior, actual model identity, and subscription/billing
treatment remain governed by Cursor and the user's account. The wrapper neither
verifies nor promises them; authentication and a live catalog row establish only
that the owning CLI currently accepts the account and advertises the exact requested
model ID.

This is deliberately a containment layer around bounded workers. It does not turn an
external model into a trusted principal, certify its output, or authorize
publication.

## Evidence and claim labels

The repository must label launcher claims as follows:

- **Official** means current vendor documentation.
- **Primary project documentation** means the upstream open-source project's own
  documentation; it is authoritative for that project, but is not an OpenAI or
  Cursor guarantee.
- **Observed** means local `--help` or a dated local probe. It establishes only the
  inspected version and environment.
- **Contract** means this toolkit's stricter policy. It may deliberately allow less
  than a vendor CLI supports.

### Dated evidence used here

| Label | Evidence | Consequence for this contract |
|---|---|---|
| Official | OpenAI's [Codex CLI reference](https://developers.openai.com/codex/cli/reference) documents `codex exec`, `--ephemeral`, `--ignore-user-config`, `--strict-config`, `--sandbox`, `--json`, and `--output-last-message`. It also says authentication still uses `CODEX_HOME` when user config is ignored and recommends `workspace-write` rather than bypassing the sandbox. Checked 2026-08-09. | Use ephemeral, strict, one-invocation overrides; never use the dangerous sandbox-bypass flag. Do not claim that ignoring config isolates authentication state. |
| Observed | `codex-cli 0.146.1` local help on 2026-08-09 exposes those flags, lists sandbox modes `read-only`, `workspace-write`, and `danger-full-access`, and says `approval_policy=never` returns execution failures to the model. | Pin the verified help surface in a canary. Treat finer permission/config keys used by the launcher as version-sensitive until a strict-config live canary passes. |
| Primary project documentation | OpenCodex's [upstream README](https://github.com/lidge-jun/opencodex) and [Codex integration guide](https://opencodex.me/guides/codex-integration/) describe the default proxy on loopback, `ocx health`, and configuration-mutating commands such as `start`, `ensure`, `sync`, `stop`, and `restore`. Checked 2026-08-09. | The launcher may perform a read-only health/readiness probe only. It never starts, repairs, syncs, restores, or reconfigures OpenCodex or Codex. |
| Observed | `opencodex 2.10.2` local help on 2026-08-09 reports `ocx health [--json]` as a liveness check with exit 0/1 and lists `ensure`, `sync`, `stop`, `restore`, login, account, and config operations separately. | Allowlist the health subcommand; fail when health is unavailable. Do not silently call a mutating recovery command. |
| Official and observed | Cursor's [CLI documentation](https://docs.cursor.com/en/cli/headless) shows `--force` in headless examples. Local Cursor Agent `2026.08.04-aaa8809` help on 2026-08-09 says print mode has write and shell tools, `--force` allows commands unless explicitly denied, and `--sandbox enabled` is a separate option. | Owner-authorized v0.1 may combine `--force` only with explicit sandboxing and the frozen file/command ceiling. Help text does not prove path-deny effectiveness, provider privacy, retention, actual model identity, or billing, so the wrapper makes no such claim. |

Version strings are observations, not compatibility promises. Implementation should
refuse an unrecognized required flag or strict-config key rather than weakening the
profile.

### Reference-launcher findings

The installed reference and public scaffold launcher copies were byte-identical when
inspected on 2026-08-09. These are code observations, not vendor guarantees:

| Observed behavior | Public v0.1 disposition |
|---|---|
| `run` contacts a provider unless callers remember `--dry-run`. | Reverse the default; require `--execute`. |
| Task assembly reads only the first 2,000 lines. | Validate a fixed byte ceiling, then deliver all bytes or fail. |
| Only code and UI profiles require a linked worktree, and linked does not also prove detached `HEAD`. | Require a clean detached linked worktree for every repository-backed profile. |
| There is no post-run allowed-path audit. | Require a full residual-state manifest and exact `--allow-write` enforcement. |
| Skill discovery uses a following traversal and turns discovered absolute paths into configuration values. | Never follow skill symlinks; keep local disable paths out of prompt and diagnostics; fail on unsafe discovery. |
| Output-parent canonicalization does not reject an existing or dangling symlink leaf, and Cursor output uses `tee` on the caller path. | Keep output private and atomically create a new non-symlink destination only after acceptance. |
| The OpenCodex URL can be replaced by environment without a loopback policy. | Use literal loopback by default; require explicit CLI opt-in plus HTTPS for remote. |
| Cursor is invoked with both sandbox mode and `--force`, and an executable default contains a developer-specific absolute path. | Keep the owner-authorized lane, require the explicit bounded combination, and remove machine-specific defaults. |
| The launcher health-checks OpenCodex without starting it and uses command-scoped Codex overrides. | Preserve these least-mutation properties and explicitly forbid all recovery/configuration subcommands. |

## Public CLI

```text
worker-profile list [--json]
worker-profile describe <profile> [--json]
worker-profile run <profile> --task <regular-file>
  [--workspace <detached-linked-worktree> --base <full-commit-oid>]
  [--allow-write <repo-relative-file-or-directory/>]...
  [--allow-command <exact-command>]...
  [--model <exact-live-catalog-id>]
  [--output <new-file>] [--json]
  [--opencodex-url <url> [--allow-remote-opencodex]]
  [--ack-external-disclosure] [--execute]
```

`run` is a dry-run validation preview unless `--execute` is present. Retain
`--dry-run` as a documented compatibility alias, mutually exclusive with
`--execute`, but do not require it for safety.

### Argument rules

- `--task` is required. It must be one non-symlink regular file containing valid
  UTF-8, no NUL byte, and at most **131,072 bytes**. The launcher opens and snapshots
  its complete bytes once before dispatch. It never uses `sed`, line counts, or any
  other truncating reader. An oversized or changing contract is a preflight failure,
  not a partial prompt.
- `--workspace` and `--base` are required for `cheap-readonly`, `cheap-code`,
  `cheap-research`, and `cheap-ui-simulator`. `cheap-routing` accepts neither and
  receives no repository.
- `--base` must be the full object ID of a commit and must equal `HEAD`. Branch names,
  abbreviated object IDs, and moving references are rejected.
- `--allow-write` is repeatable and valid only for a mutating profile. A value ending
  in `/` authorizes that directory's descendants; any other value authorizes exactly
  one file. Values must be normalized repository-relative paths: no absolute path,
  empty segment, `.` or `..` segment, NUL/newline, backslash alias, glob, or path
  through a symlink. `cheap-code --execute` and
  `cheap-ui-simulator --execute` require at least one entry.
- `--allow-command` is repeatable and required for
  `cheap-ui-simulator --execute`. Each value is one complete frozen command string,
  including fixed arguments and repository-relative paths; shell metacharacters,
  redirections, command substitution, environment assignments, globs, and unresolved
  variables are rejected. It is delivered as a prompt-enforced command ceiling, not
  advertised as a Cursor runtime interception or command audit. The coordinator must
  choose commands whose effects remain inside the declared file/simulator scope.
- `--model` is required and valid only for `cheap-ui-simulator`. It must be an exact
  model ID, not a display-name substring, alias, pattern, or fallback list. After
  `--execute` and disclosure acknowledgement, the launcher runs the owning CLI's
  authenticated status check with output suppressed, captures its live catalog
  privately, and requires exactly one machine-parsed row with that ID. Missing,
  duplicate, or ambiguous rows fail before worker dispatch. Catalog presence is
  availability evidence only, not proof of backend model identity or billing.
- `--output` names a new result file outside the workspace. The leaf must not exist;
  symlinks, including dangling symlinks, are rejected. There is no overwrite flag in
  v0.1. The launcher canonicalizes the existing parent, retains a private temporary
  output during execution, and atomically publishes it only after the worker and
  boundary checks succeed. The requested output pathname is never passed to the
  worker process.
- `--opencodex-url` defaults to `http://127.0.0.1:10100/v1`. Without
  `--allow-remote-opencodex`, the parsed host must be the literal loopback address
  `127.0.0.1` or `[::1]`; DNS names such as `localhost`, alternate numeric spellings,
  URL userinfo, fragments, and redirects are rejected. A non-loopback URL additionally
  requires `--allow-remote-opencodex`, `https`, and `--ack-external-disclosure`.
  This opt-in relaxes endpoint location only: v0.1 does not accept, retrieve, or
  forward remote proxy tokens. An authenticated remote proxy is therefore unsupported
  by this launcher.
- `--ack-external-disclosure` is required for every `--execute`. It acknowledges that
  the selected external provider may receive the frozen contract and repository text
  the worker chooses to inspect. It is not consent to send credentials, logs, or an
  entire home directory.
- `--json` changes reporting shape only. It never relaxes checks or includes secret
  values, full environment variables, task contents, machine-specific home paths, or
  provider response bodies in launcher diagnostics.

Unknown arguments, duplicate singleton arguments, conflicting flags, and profile-
inapplicable arguments fail before any provider contact.

## Security invariants

### 1. Native OpenAI remains the coordinator default

The launcher is a one-shot child invocation. It uses command-scoped Codex overrides
and must not edit Codex configuration, model catalogs, history, global defaults,
shell startup files, OpenCodex state, or provider selection. It must never run `ocx
setup`, `start`, `ensure`, `sync`, `stop`, `restore`, `login`, `account`, or `config`.
It performs only a liveness/readiness probe against the already-running selected
endpoint. Failure tells the user how to repair OpenCodex with its owning tool; it does
not repair anything.

The launcher never exports provider settings into the parent shell and never changes
the native OpenAI model. A plain later `codex` invocation must observe byte-identical
user configuration and the same native defaults it had before the worker run.

### 2. Execution is opt-in and has no credential or publication authority

Preview is the default and makes no provider call, creates no worktree, creates no
output, and writes no repository or global state. `--execute` is the only live switch.

The launcher has no credential flags. It must not read, print, copy, discover, or
validate credential values. Authentication remains with Codex/OpenCodex as their
owning tools. For the Cursor lane, `cursor-agent status` and live catalog discovery
may let the owning Cursor CLI read its own authenticated state; the wrapper observes
only success/failure and exact catalog IDs, suppresses account/status text, and never
parses or reports a credential or account identifier. The child receives a minimal
allowlisted environment; token variables,
cookie variables, `SSH_AUTH_SOCK`, cloud credentials, Git credential-helper
overrides, and unrelated user environment are removed. Worker filesystem permissions
deny known Codex, OpenCodex, Cursor, Claude, SSH, cloud, Git-credential, and Keychain
state by canonical path. A denial that cannot be installed is fatal.

No profile may commit, create refs, push, open a pull request, publish a package,
upload, sign, release, send a message, or certify its own work. Mutation profiles
have no outbound network except the selected OpenCodex endpoint. Research uses the
model's explicitly enabled search tool, not a credential-bearing local browser or
shell network. The coordinator alone integrates, publishes, and certifies.

### 3. Repository profiles use a clean detached linked worktree

For every repository-backed profile, the canonical workspace must:

1. exist as a non-symlink directory and equal Git's canonical top-level directory;
2. be a **linked** worktree whose absolute Git directory is under the common
   repository's `worktrees/` administration directory, not the primary worktree;
3. have detached `HEAD` (`git symbolic-ref -q HEAD` must fail);
4. have `HEAD` equal the full `--base` commit ID;
5. have no staged, unstaged, untracked, ignored, conflicted, or submodule delta at
   preflight; and
6. contain no Git submodule/gitlink in v0.1, because a superproject diff cannot prove
   an exact nested-worktree write boundary.

Git checks run with hooks, aliases, credential helpers, and repository-configured
filesystem monitors disabled. The launcher does not create, clean, reset, detach, or
remove a worktree.

After canonicalization, refuse `/`, system volume roots, the invoking user's home
directory, any ancestor of the home directory, and any workspace that intersects a
known sensitive state root such as Codex/OpenCodex/Cursor/Claude state, `.ssh`, cloud
configuration, Git credential storage, browser profiles, or `Library/Keychains`.
Also refuse a workspace containing a credential sentinel (`.netrc`,
`.git-credentials`, a non-example `.env`, private-key/container extensions, or a
private-key header). Report only the rule and repository-relative path, never the
matched bytes or the user's absolute prefix.

These checks prevent obvious broad or credential-bearing targets. They cannot infer
whether ordinary source text is commercially or personally sensitive; live execution
therefore still requires the coordinator's `--ack-external-disclosure` judgment.

### 4. Paths are canonical, component-aware, and not followed accidentally

All boundary comparisons use physical/canonical parents plus component-aware equality
or descendant checks; string-prefix tests are forbidden. Existing leaf objects are
checked with `lstat`, not a following `stat`. Special files (FIFO, socket, device),
hard-linked mutable inputs, and paths that change identity between validation and use
are rejected.

The packaged profile prompts and launcher assets must be regular files below the
canonical installed skill root. The launcher never follows symlinks while discovering
`SKILL.md` files. A skill root that is a symlink, contains a symlink, is unreadable,
or changes during discovery causes a closed failure. Discovery uses physical
traversal, does not read skill contents, and emits only local disable entries. Raw
discovered paths are never placed in the model prompt, stdout/stderr, JSON, telemetry,
or public fixtures; diagnostics use labels such as `<user-skill-root>`.

The public script contains no developer-specific absolute executable default.
Executables are resolved before entering the workspace, and public reports name only
the command and version, not its installation path.

### 5. The complete contract is the prompt

The launcher concatenates the complete, validated packaged profile prompt and the
complete frozen task snapshot. Packaged prompts have the same non-symlink, UTF-8,
NUL-free checks and a 65,536-byte ceiling. If the combined input cannot be delivered
unchanged, no child starts. Delimiters are fixed launcher bytes; task text cannot
change the launch configuration.

Project-document injection, user config, hooks, plugins, apps, memories, skill search,
MCP dependency installation, subagents, computer use, browser identity, feedback,
and unnecessary tools are disabled by strict command-scoped configuration. Because
Codex presently discovers per-skill entries, the launcher may pass local disable
paths to the local Codex process, but those paths must not enter provider-visible
prompt material or launcher output. Any unsupported strict-config key is fatal.

### 6. Exact post-run result boundary

Before dispatch, create a private manifest of the worktree's complete residual state,
without following symlinks. The manifest covers every path, including ignored files
and empty directories, and records object type, permission bits, regular-file SHA-256,
and symlink target bytes. It excludes volatile timestamps, ownership, ACLs, and
extended attributes; those exclusions must be stated in user documentation rather
than called an exact filesystem audit. It includes the worktree `.git` sentinel but
never traverses the referenced common Git directory.

After the child exits and before output publication:

1. stop all child processes and fail if process quiescence cannot be established;
2. verify the workspace root and `.git` sentinel identities did not change;
3. verify `HEAD`, index checksum, detached state, and Git common-directory identity
   still match the preflight snapshot;
4. build the same complete residual-state manifest;
5. compute the exact changed path set (create, modify, mode change, type change,
   symlink-target change, rename as delete plus create, and delete); and
6. require every changed path to match exactly one normalized `--allow-write` entry.

For a file-to-file rename, both old and new paths must be allowed. A directory
allowance authorizes descendants, not the directory's siblings or a same-prefix path.
An empty allowlist means the manifests must be identical. Git porcelain/diff is a
secondary report and consistency check, not the sole authority, because it omits
ignored files and empty directories.

This is an exact **post-run residual-state** boundary under the defined manifest. It
cannot prove that a process did not create and remove a file during the run, read an
allowed file, or perform a remote side effect. Runtime sandbox, environment/network
denials, and the prompt remain necessary.

An unauthorized delta is never auto-reverted, stashed, reset, deleted, staged, or
committed. The launcher preserves the linked worktree for coordinator inspection,
withholds atomic publication of `--output`, prints only normalized relative violating
paths, and exits with a boundary-violation status.

### 7. Output is private until accepted

Worker events and the final message are captured in launcher-owned files created mode
`0600` in a private temporary directory. Fixed size ceilings apply: 32 MiB for event
output and 4 MiB for the final message. Crossing a ceiling terminates the child and
fails; output is never silently truncated and never published as if complete.

To publish `--output`, create/link the accepted temporary regular file into the
canonical parent with an atomic create-if-absent operation. Recheck that the final
leaf is the same regular inode and remains outside the workspace. Never open a
caller-provided output leaf with a following truncate operation, and never use `tee`
against that path.

## Profile authority

| Profile | Runtime authority | Hard result boundary |
|---|---|---|
| `cheap-routing` | Complete supplied prompt only; no repository, shell, web, apps, skills, or delegation | No filesystem output except accepted launcher result |
| `cheap-readonly` | Read/search in the detached worktree; non-mutating checks; no web | Empty write allowlist; identical post-run manifest |
| `cheap-research` | Read/search in the detached worktree and explicitly enabled model web search | Empty write allowlist; identical post-run manifest |
| `cheap-code` | Read/search, writes only for the frozen task, and focused non-simulator checks | At least one exact `--allow-write`; every residual delta path must match |
| `cheap-ui-simulator` | Authenticated Cursor CLI; exact requested live-catalog model; scoped edits and frozen simulator commands in the detached worktree | At least one exact `--allow-write`; explicit command ceiling; every residual workspace delta path must match; coordinator certifies simulator and rendered evidence |

For Codex profiles, use `--ephemeral`, `--ignore-user-config`, `--strict-config`,
`approval_policy=never`, and the least-permissive sandbox/profile that satisfies the
row. Never use `danger-full-access`, the approvals/sandbox bypass, `--add-dir`, or
hook-trust bypass.

For `cheap-ui-simulator`, the live sequence is fixed:

1. complete all ordinary task, path, detached-worktree, base, sensitivity,
   allow-write, command-ceiling, output, and disclosure preflights;
2. run authenticated Cursor status with output suppressed and require success;
3. capture the live CLI model catalog privately and require exactly one exact ID
   match for `--model`;
4. snapshot the complete pre-run workspace manifest;
5. invoke the resolved owning CLI in print mode with the exact model,
   `--sandbox enabled`, `--force`, and the already-validated workspace—never
   `--sandbox disabled`, implicit sandbox selection, `--yolo`, `--trust`,
   `--approve-mcps`, `--add-dir`, plugin loading, or Cursor-created worktrees;
6. capture output privately without `tee`, stop children, and run the full post-run
   manifest/Git audit before publishing output; and
7. return the result to the coordinator for diff, simulator, render, accessibility,
   acceptance, integration, and release certification.

The launcher must build this argument vector itself; task text cannot add or replace
Cursor flags. Authentication success and exact catalog presence are preconditions,
not privacy, retention, model-identity, quality, entitlement, price, or billing
certification. `--force` removes an interactive approval boundary; the owner accepts
that residual risk only under explicit Cursor sandboxing, the frozen prompt command
ceiling, the exact file ceiling, and coordinator review.

## Threat model

### In scope

- Accidental or model-initiated writes outside a frozen task's declared files.
- Dispatch from a primary, dirty, attached, wrong-base, broad, or known-sensitive
  workspace.
- Symlink, `..`, prefix-confusion, output-clobber, and time-of-check/time-of-use path
  attacks detectable at launcher boundaries.
- Prompt truncation, output truncation, and false success after a partial result.
- Ambient credentials or local skill/rule/plugin material reaching a worker.
- A locally installed OpenCodex endpoint being silently changed, started, repaired,
  or replaced with a remote endpoint.
- A worker committing or changing `HEAD` to hide its working-tree delta.
- Provider/child failure being mistaken for accepted work.

### Out of scope and never implied

- Protecting source text deliberately sent to an external provider from that
  provider. The acknowledgement and narrow workspace are the control.
- Containing a malicious kernel, compromised Codex/OpenCodex executable, malicious
  repository that exploits a toolchain, or another same-user process racing the run.
- Proving all reads or transient create-then-delete activity from a post-run manifest.
- Verifying external provider retention, training, jurisdiction, uptime, pricing,
  subscription entitlement, model identity, or billing from a CLI model label.
- Guaranteeing simulator, browser, OS service, or network isolation not exposed by a
  verified launcher control.
- Correctness, accessibility, security certification, release judgment, integration,
  or publication of worker output.

If a requested task needs an out-of-scope guarantee, the launcher refuses or routes
the work back to the coordinator; it does not weaken a profile.

## What remains prompt-enforced

The launcher can hard-check paths, worktree state, endpoint selection, environment,
tool configuration, and residual writes. The frozen prompt still must govern:

- which repository files may be **read** and which facts may be disclosed to the
  external provider; v0.1 has no complete read audit;
- semantic task scope inside allowed files (an allowed file can still be changed
  incorrectly or excessively);
- which non-mutating commands are relevant and their time/resource ceilings;
- the prohibition on remote side effects for any provider tool that is intentionally
  network-capable, especially research search;
- stop/escalation conditions, applicable repository rules, acceptance commands, and
  the required report shape;
- no commits, integration, publication, release, signing, device takeover, or
  self-certification; hard controls reduce those capabilities but do not replace the
  instruction; and
- factual accuracy and source-quality rules for research.

Prompt-only authority is not advertised as a sandbox guarantee. If a prompt rule
protects credentials, irreversible side effects, or publication and cannot be backed
by a hard control, the profile is ineligible for unattended public v0.1 execution.

## Failure semantics

The launcher is fail-closed and phase-aware:

| Exit | Class | Required behavior |
|---:|---|---|
| 0 | Preview validated or executed result accepted | State explicitly whether this was `preview` or `executed`; only an executed accepted result may atomically publish `--output`. |
| 2 | Usage/input contract | No provider contact and no caller-visible write. Report the invalid field without echoing task content or private absolute paths. |
| 3 | Policy refusal | No provider contact. Covers workspace/sensitivity refusal, remote endpoint without opt-in, or missing Cursor file/command/disclosure authority. |
| 4 | Dependency/health/config preflight | No worker starts. Covers failed Cursor authentication or exact-model catalog preflight. No automatic install, login, start, ensure, sync, or repair. |
| 5 | Worker/provider failure or output ceiling | Stop children, run the full post-run boundary audit, withhold output publication, preserve allowed residual work for inspection, and report the child class without raw provider bodies. |
| 6 | Boundary unverifiable or violated | Stop children, preserve the worktree exactly, withhold output, and list normalized relative violating paths. Never clean up the evidence. |
| 7 | Accepted work but safe output publication failed | Preserve workspace result, do not overwrite the destination, and report output failure separately from worker acceptance. |

Signals and launcher interruption follow the same post-run audit path once a child has
started. If post-run audit itself fails, status is 6 even when the child returned 0.
Provider success never overrides a launcher boundary failure. A JSON result contains
the phase, class, profile, resolved base ID, relative changed paths, and booleans for
`provider_contacted`, `workspace_accepted`, and `output_published`; it contains no
prompt, response body, credential state, or raw private path.

## Acceptance tests

Offline tests use fake `codex`, `ocx`, and `cursor-agent` executables placed on an
isolated `PATH`. They require no credentials, paid calls, or network.

1. **Safe default:** invoke every profile without `--execute`; assert no fake provider
   invocation, no output creation, no repository/global write, and `preview` status.
2. **Worktree identity:** accept a clean detached linked worktree at the full base ID;
   reject the primary worktree, attached linked worktree, non-repository, repository
   subdirectory, dirty/indexed/untracked/ignored worktree, wrong/abbreviated base,
   submodule, changed `.git` sentinel, `/`, home, and sensitive-state intersections.
3. **Sensitivity refusal:** reject sentinel credential filenames and fixture private-
   key headers; assert diagnostics contain only a rule and relative path, never fixture
   secret bytes or a test-home absolute prefix.
4. **Complete contract:** accept 131,072 valid UTF-8 bytes and prove the fake child
   receives them all; reject 131,073 bytes, NUL, invalid UTF-8, symlink, FIFO, hard
   link, or identity-changing input before provider contact. Include a file longer
   than 2,000 lines to prove there is no line truncation.
5. **Allowed-write exactness:** cover exact file edit/create/delete/mode change,
   allowed directory descendants, same-prefix sibling rejection, rename requiring
   both endpoints, symlink creation/retargeting, empty directory creation, ignored
   file creation, unauthorized deletion, and type change. Violations remain on disk,
   return 6, and never publish output.
6. **Git state bypasses:** have the fake worker stage, commit, move `HEAD`, attach a
   branch, alter the index, and edit the `.git` sentinel. Every case fails even when
   ordinary `git diff` is empty.
7. **Read-only profiles:** fake writes for `cheap-readonly` and `cheap-research` fail;
   a no-write run accepts. `cheap-routing` receives no workspace path or shell.
8. **Output safety:** reject existing files, regular and dangling output symlinks,
   output inside workspace, special files, parent-resolution escape, and a race that
   installs a leaf before publication. Assert no destination is truncated and a
   successful output is a new mode-0600 regular file published only after audit.
9. **Skill safety:** fixture roots include ordinary skills, a symlinked root, nested
   symlinks, unreadable entries, and names containing spaces/quotes. Assert no link is
   followed, unsafe discovery fails closed, the fake provider sees no skill contents
   or local paths, and diagnostics use placeholders.
10. **Endpoint parser:** accept literal IPv4/IPv6 loopback defaults; reject
    `localhost`, decimal/octal/hex aliases, userinfo, redirects, fragments, malformed
    ports, and non-loopback without both `https` and explicit opt-in. Assert remote
    opt-in still sends no credential.
11. **OpenCodex ownership:** fake `ocx health` success/failure; assert the launcher
    calls only the read-only probe and never any mutation/recovery subcommand. Hash
    fixture Codex/OpenCodex config and catalog files before and after every case.
12. **Environment isolation:** seed token, cookie, proxy, SSH agent, cloud, Git helper,
    and browser variables; the fake child must not receive them. A failure to install
    any required filesystem or network denial fails before provider contact.
13. **Bounded Cursor success and failures:** a fake authenticated Cursor with one
    exact requested catalog ID receives one worker invocation containing the generated
    argument-vector entries `--sandbox enabled`, `--force`, the exact model, and the
    prevalidated detached workspace; it receives no extra directory/plugin/MCP/trust
    flags. Assert status/catalog output is suppressed, caller output is not passed to
    `tee`, allowed edits pass the manifest audit, and coordinator certification remains
    required. Reject unauthenticated status, missing/duplicate/substring-only catalog
    matches, missing allow-write, missing/unsafe command ceiling, missing disclosure
    acknowledgement, attached/dirty/wrong-base workspace, sandbox omission/change,
    extra authority flags, unauthorized writes, provider failure, and output races.
14. **Native defaults preserved:** byte-compare fixture user config, model catalog,
    history, state, and shell files across preview, success, provider failure,
    interruption, and boundary violation. A later fake plain `codex` sees its original
    model/provider defaults.
15. **Failure precedence:** worker 0 plus unauthorized write returns 6; worker nonzero
    plus clean audit returns 5; audit uncertainty returns 6; accepted work plus output
    race returns 7. JSON and text agree without private data.
16. **Output ceilings:** exceed event and final-message limits; assert child
    termination, full workspace audit, no truncation-as-success, and no published
    output.
17. **Portability:** run the offline suite under macOS Bash 3.2 and zsh without GNU-
    only flags. Run the repository's `./scripts/test` aggregate.

No-credential compatibility canaries assert that installed Codex and Cursor help
still expose the dated required flags (`--sandbox`, `--force`, `--model`,
`--list-models`, `--workspace`, and print/output controls) and that Codex strict-config
accepts intended keys. Offline fake-CLI tests prove the complete successful Cursor
preflight/invocation/audit path. An opt-in authenticated Cursor canary may run status
and exact live-catalog matching without dispatching a model task or printing account
data; it is an availability canary, not a privacy, model-identity, or billing audit.

## Owner-authorized Cursor risk boundary

The owner explicitly requires the authenticated Cursor CLI lane in public v0.1 and
accepts use of `--force` under the controls above. This settles product authority; it
does not manufacture technical evidence. The following remain external facts governed
by Cursor and the user's account:

- what prompt, source, command, simulator, and tool data Cursor receives or retains;
- the effective implementation of Cursor's sandbox and server-driven deny behavior;
- whether an advertised catalog ID maps to a particular backend model build;
- subscription entitlement, rate limits, pricing, and which billing/usage pool is
  charged; and
- changes to Cursor terms, privacy policy, retention, CLI behavior, or model catalog.

The wrapper verifies only its own deterministic controls: explicit disclosure,
authenticated CLI success, exact advertised catalog ID, explicit sandbox argument,
frozen file and prompt command ceilings, detached fixed worktree, residual-state
audit, safe output, and coordinator certification. Documentation and runtime reports
must preserve that distinction. A future reproducible sandbox/privacy/billing probe
may narrow the unknowns, but is not a prerequisite the owner imposed for v0.1.

## Explicit non-goals for v0.1

- Creating or removing worktrees.
- Installing, starting, repairing, configuring, or authenticating Codex, OpenCodex,
  Cursor, or a provider.
- Automatically retrying or failing over to another provider/model.
- Supporting remote OpenCodex authentication.
- Verifying Cursor account terms, privacy/retention behavior, actual backend model
  identity, subscription entitlement, provider pricing, or billing-pool selection.
- Committing, integrating, publishing, signing, uploading, releasing, or sending.
- Claiming Windows/Linux support, complete read auditing, malicious-repository
  containment, provider privacy, price, or model-identity guarantees.

## Deviations

- Cursor/Composer execution is enabled by explicit owner authority despite unresolved
  sandbox-effectiveness, privacy/retention, model-identity, and billing evidence. The
  contract exposes those as accepted external unknowns and confines wrapper claims to
  observable CLI preconditions and local boundaries; it does not report the unknowns
  as resolved.
- The installed reference launcher's live-by-default `run` behavior becomes preview-
  by-default. This is a deliberate tightening required by the publication contract's
  dry-run/no-credential posture.
- Repository-backed read-only and research profiles also require detached linked
  worktrees. They do not need write isolation for functionality, but the uniform rule
  prevents broad/primary-workspace disclosure mistakes and simplifies audit evidence.
