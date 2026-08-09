# Security policy

## Supported release

Security fixes target the latest tagged release and `main`.

## Reporting a vulnerability

Use GitHub's private vulnerability-reporting or security-advisory surface for this
repository. Do not place credentials, tokens, private configuration, or exploit data
in a public issue. If private reporting is unavailable, open a public issue containing
only a request for a private contact channel.

## Trust model

Codex Routing Kit coordinates local developer tools. It does not store credentials or
proxy traffic itself. The owning provider and OpenCodex manage authentication and
network requests.

The toolkit assumes:

- the local `codex`, `ocx`, provider, and optional Cursor installations are trusted;
- a coordinator reviews every global change and worker result;
- write-capable workers operate only in disposable detached worktrees; and
- provider access, billing, privacy, retention, and regional routing remain the user's
  responsibility.

The toolkit does not assume prompt instructions are a security boundary. Its launcher
uses host-enforced sandboxing, sensitive-path denials, fixed-base checks, and post-run
change validation where available. Remaining prompt-enforced limits are documented
explicitly.

## Secret handling

- Enter provider credentials only through the provider or OpenCodex login command.
- Never paste credentials into a worker contract, issue, log, or model prompt.
- `doctor` reports booleans and versions; it does not print configuration or credential
  values.
- The installer never migrates authentication state.

If a worker reads outside its allowed workspace, writes an unapproved file, touches a
credential path, or invokes a privileged/publication action, stop the run and preserve
the redacted evidence as a boundary incident.
