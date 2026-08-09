# Objective

Implement the specified visual state in a synthetic detached worktree and capture the
named rendered/accessibility evidence.

# Source and device

Base: `0123456789abcdef0123456789abcdef01234567`
Reserved simulator: `<coordinator-supplied device>`

# Authority

Edit only `App/FeatureView.swift`. Execute only
`xcodebuildmcp test --scheme App`. Use XcodeBuildMCP for simulator operations. Do not
touch credentials, signing, a physical device, goldens, upload, or release.

# Stop

Stop on an unresolved design choice, unexplained pixel change, device conflict, or two
failed repairs.

# Report

Return changed files, device, rendered artifacts, checks, risks, and deviations.
