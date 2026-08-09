---
name: configure-codex-providers
description: Safely set up, inspect, or troubleshoot optional external model providers for Codex through OpenCodex while preserving native subscription-backed OpenAI defaults. Use for OpenCodex installation or health questions, Requesty/OpenRouter route setup, model-catalog refresh problems, provider authentication boundaries, restart guidance, and codex-routing-kit diagnostics.
---

# Configure Codex Providers

Keep native Codex behavior intact while adding explicit external worker routes.

## Workflow

1. Run `scripts/doctor --json` and record its redacted result.
2. Read [references/setup.md](references/setup.md) for the requested provider or
   installation step. Use the provider's own login command; never request, echo, copy,
   or store a credential.
3. Explain every prospective global change. Default to preview and require explicit
   user approval before running a command that installs, syncs, restarts, or applies.
4. Keep external models task-selected. Never replace the user's native default model
   or set a global default subagent model.
5. Run the doctor again. If a catalog refresh occurred while Codex Desktop was open,
   follow the restart boundary in
   [references/troubleshooting.md](references/troubleshooting.md).

## Boundaries

- Treat provider authentication, global configuration, service control, and Desktop
  restart as user/coordinator authority.
- Do not print environment-variable values, configuration contents, OAuth state,
  catalogs containing account data, or diagnostic logs that have not been redacted.
- Do not call a provider outage when the failure is local configuration, sandboxing,
  model-catalog staleness, or an incompatible agent transport.
- Do not promise current prices, model availability, or platform support without a
  dated primary source or a fresh, harmless capability probe.

## Report

State the native lane status, optional-provider status, exact model route tested,
commands run, changes applied, restart need, unresolved risks, and deviations. Never
claim a write occurred when only a preview ran.
