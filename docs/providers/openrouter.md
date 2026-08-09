# OpenRouter fallback

Verified: 2026-08-09

The explicit same-model fallback slug is:

```text
openrouter/deepseek-deepseek-v4-flash-0731
```

Use it only after a concrete Requesty provider or transport failure. Do not use
automatic failover: silently changing providers weakens reproducibility and can
change privacy, routing, latency, and billing behavior.

Dated live evidence: an isolated OpenCodex 2.11.1 `/v1/responses` request to this
exact route returned HTTP 200 and `ROUTING_CANARY_OK` on 2026-08-09. This certifies
one explicit proxy-to-provider request, not future availability or identical serving.

Authenticate through OpenCodex's owning flow:

```bash
ocx login openrouter
ocx provider list --json
ocx provider test openrouter
```

OpenRouter's public catalog identified the canonical model as
`deepseek-v4-flash-20260731` on the verification date. Canonical equivalence does not
prove identical serving infrastructure or quantization.

Primary sources: [OpenRouter models](https://openrouter.ai/docs/guides/overview/models),
[provider routing](https://openrouter.ai/docs/guides/routing/provider-selection), and
[live model query](https://openrouter.ai/api/v1/models?q=deepseek-v4-flash-0731).
