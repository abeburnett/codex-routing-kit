# Configuration examples

This directory intentionally contains no ready-to-paste credential or global Codex
configuration file. OpenCodex and Codex formats are version-sensitive, and copying a
stale example can silently replace native defaults.

Use the owning tools instead:

```bash
ocx --help
ocx setup
ocx login requesty
ocx login openrouter
ocx provider list --json
```

Before applying, verify these invariants:

- the subscription-backed OpenAI coordinator remains available;
- Requesty upstream model is exactly `deepinfra/deepseek-v4-flash-0731`;
- OpenRouter fallback is explicitly `deepseek/deepseek-v4-flash-0731` upstream;
- no provider key appears in a file committed to source control; and
- provider changes are followed by one deliberate Desktop restart boundary when the
  catalog changes.
