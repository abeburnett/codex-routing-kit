# Objective

Implement the one named behavior using the smallest patch.

# Source

Base: `0123456789abcdef0123456789abcdef01234567`

# Authority

Read the detached worktree. Edit only `Sources/Feature.swift` and
`Tests/FeatureTests.swift`. Do not access credentials, web, simulators, Git history,
publication, or release controls.

# Acceptance

Run `swift test --filter FeatureTests`. The coordinator reruns broader checks.

# Stop

Stop on a product/API decision, a required third file, an unrelated failure, or two
unsuccessful repairs.

# Report

Return changed files, command/result, remaining risk, and deviations.
