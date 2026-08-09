# Provider setup reference

Use OpenCodex's current help and primary documentation. Global setup, login, provider
configuration, service control, and catalog refresh require explicit user approval.

1. Run `scripts/doctor --json` and retain only its redacted booleans.
2. Inspect `ocx --help`, `ocx provider --help`, and the relevant provider guide.
3. Enter credentials only through `ocx login <provider>` or the provider-owned flow.
4. Test the provider through OpenCodex without printing keys or raw configuration.
5. If the catalog changes, restart Codex Desktop once at a deliberate boundary.

See the repository provider guides for Requesty, OpenRouter, and Cursor. When this
skill is installed alone, use the public upstream sources linked from its description
and report any repository-only guide as unavailable rather than guessing.
