# Frozen task contracts

A cheap worker is useful only after the expensive decisions are settled. Put the
complete contract in one regular UTF-8 file; the launcher sends all of it or fails.

## Required fields

1. Objective and user-visible or externally observable result.
2. Full immutable source commit.
3. Allowed repository reads and exact writes.
4. Applicable local rules, copied compactly rather than discovered by the worker.
5. Exact acceptance commands and who will run them.
6. Network, tool, credential, and privilege limits.
7. Stop conditions and unresolved decisions that return to the coordinator.
8. Literal report schema.

## Example

```markdown
# Objective
Fix the named parser defect without changing public output elsewhere.

# Source
Base: 0123456789abcdef0123456789abcdef01234567

# Authority
Read the repository. Edit only `Sources/Parser.swift` and
`Tests/ParserTests.swift`. Do not commit, publish, access credentials, or use web.

# Acceptance
Run `swift test --filter ParserTests`. The coordinator reruns the full suite.

# Stop
Stop on an API-design decision, a required third file, or two unsuccessful repairs.

# Report
Return exactly: changed files, test command/result, remaining risk, deviations.
```

The CLI write ceiling must match the contract:

```bash
./scripts/worker-profile run cheap-code \
  --workspace /absolute/detached-worktree \
  --base 0123456789abcdef0123456789abcdef01234567 \
  --task /absolute/contract.md \
  --allow-write Sources/Parser.swift \
  --allow-write Tests/ParserTests.swift
```

## Research contracts

Replace code fields with one exact question, primary-source hierarchy, date boundary,
maximum source count, citation format, and claims that must remain unresolved when
evidence is absent.

## Cursor contracts

Add rendered-state expectations, reserved simulator/device identity, accessibility
and visual evidence, exact allowed commands, and explicit prohibitions on signing,
physical devices, golden approval, upload, and release. Each `--allow-command` is one
literal command without shell expansion or control operators.
