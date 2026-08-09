# Provider troubleshooting reference

Separate these failure domains before taking action:

- native Codex Desktop subagent allowlist;
- encrypted/plaintext child transport;
- OpenCodex process health;
- OpenCodex catalog presence and model slug;
- provider authentication;
- provider transport/outage;
- model semantic failure; and
- local worker sandbox or worktree policy.

Do not run repair/sync/start commands automatically. Do not expose raw provider
diagnostics when a boolean or redacted classification is sufficient. A native
`Unknown model` error that lists only OpenAI models is not evidence that Requesty or
OpenRouter lacks the configured model.
