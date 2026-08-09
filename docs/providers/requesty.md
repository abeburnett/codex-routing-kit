# Requesty route

Verified: 2026-08-09

## Recommended bounded route

The tested worker slug is:

```text
requesty/deepinfra-deepseek-v4-flash-0731
```

OpenCodex flattens the provider name and Requesty upstream model ID. Requesty's public
catalog exposed upstream `deepinfra/deepseek-v4-flash-0731` on the verification date.
Availability can change; run a harmless canary rather than assuming the row remains.

Dated live evidence: an isolated OpenCodex 2.11.1 `/v1/responses` request to this
exact route returned HTTP 200 and `ROUTING_CANARY_OK` on 2026-08-09. This certifies
one proxy-to-provider request, not future availability or a full Codex-login sync.

## Setup boundary

Use OpenCodex's owning setup and login commands. Enter the API key only into that
flow—never a contract, issue, shell transcript, or model prompt.

```bash
ocx setup
ocx login requesty
ocx provider list --json
ocx provider test requesty
```

Command surfaces are version-sensitive. Inspect `ocx --help` on your installed
version before applying global changes. This kit's installer and doctor never run
setup, login, start, sync, or repair commands.

## Why this route

Sanitized local experiments found the model useful for narrow mechanical code,
read-only inspection, bounded research, and deterministic routing after the
coordinator froze semantics. It is not recommended for ambiguous architecture,
release judgment, credentials, or final QA.

## What the slug does not prove

The same canonical model name across Requesty and OpenRouter does not prove identical
hosting, quantization, latency, context treatment, or retention. Provider and upstream
terms govern those properties.

Primary sources: [Requesty API overview](https://docs.requesty.ai/api-reference/overview),
[OpenAI integration](https://docs.requesty.ai/frameworks/openai), and
[model listing](https://docs.requesty.ai/api-reference/endpoint/models-list).
