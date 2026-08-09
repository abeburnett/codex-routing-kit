# Upstream source evidence: Codex routing kit

Verified: **2026-08-09**
Repository base: `fbd45f7`
Scope: public macOS toolkit for a subscription-backed OpenAI coordinator with
explicit, bounded external workers.

This note uses only first-party documentation, source repositories, release pages,
and unauthenticated public model catalogs. No credentials, account state, private
logs, or private product source were inspected. The Codex manual helper could not
resolve its host inside the local sandbox, so OpenAI pages were fetched through the
official OpenAI documentation service instead.

Labels below are deliberate:

- **Documented**: stated by the upstream owner.
- **Public-catalog observation**: returned by an unauthenticated first-party API on
  the verification date; availability, capabilities, and prices can change.
- **Local observation**: behavior seen in our canaries, not promised upstream.
- **Recommendation**: this project's judgment, which must not be presented as an
  upstream guarantee.

## 1. OpenAI Codex

### Documented facts

- Local Codex supports either **Sign in with ChatGPT** for subscription access or an
  OpenAI API key for usage-based access. `codex login status` reports the active
  method. Cached credentials are sensitive and may live in the OS credential store
  or `~/.codex/auth.json`; the latter must be treated like a password.
  [Authentication](https://learn.chatgpt.com/docs/auth)
- User configuration lives at `~/.codex/config.toml`. Trusted projects may add
  `.codex/config.toml`, but project config is specifically barred from overriding
  provider-selection keys such as `model_provider` and `model_providers`. Provider
  configuration therefore belongs in a user-level layer, profile, or explicit CLI
  invocation—not in a repository that silently changes a user's provider.
  [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- Named profiles are separate files such as
  `~/.codex/<name>.config.toml`, selected with `--profile <name>`. CLI flags and
  `--config` overrides have higher precedence than project, profile, and user
  configuration.
  [Profiles](https://learn.chatgpt.com/docs/config-file/config-advanced#profiles),
  [configuration precedence](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence)
- A custom provider defines its base URL, wire API, and authentication. Provider
  keys can come from a named environment variable; `requires_openai_auth = true`
  instead forwards OpenAI authentication and ignores `env_key`.
  [Custom model providers](https://learn.chatgpt.com/docs/config-file/config-advanced#custom-model-providers),
  [alternative-provider authentication](https://learn.chatgpt.com/docs/auth#alternative-model-providers)
- `codex exec` is the supported non-interactive surface. It defaults to a read-only
  sandbox, supports `--ephemeral`, `--ignore-user-config`, explicit sandbox settings,
  JSONL event output, a final-message file, and JSON Schema-constrained output.
  [Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)
- For unattended work, OpenAI documents `sandbox_mode = "read-only"` plus
  `approval_policy = "never"` as a no-write profile and recommends the least
  privilege required. `danger-full-access` and the sandbox-bypass alias are
  explicitly high risk.
  [Sandbox and approval combinations](https://learn.chatgpt.com/docs/agent-approvals-security#common-sandbox-and-approval-combinations)
- Skills are `SKILL.md`-anchored reusable workflows with optional scripts,
  references, and assets. Personal skills live in `~/.agents/skills`; repository
  skills live in `.agents/skills`. Codex initially loads skill metadata, then the full
  instructions only when selected. Public distribution is now described as a plugin
  use case, although standalone skills remain valid authoring and local-install
  artifacts. [Build skills](https://learn.chatgpt.com/docs/build-skills)
- Personal custom agents live in `~/.codex/agents/`, project agents in
  `.codex/agents/`. Agent files can pin `model`, `model_reasoning_effort`,
  `sandbox_mode`, MCP servers, and skills. Spawned agents inherit the active parent
  sandbox unless an allowed override applies.
  [Custom agents](https://learn.chatgpt.com/docs/agent-configuration/subagents#custom-agents)

### Local observations that need dated evidence

- Tested local versions were Codex CLI `0.146.1`, OpenCodex `2.10.2`, and Cursor CLI
  `2026.08.04-aaa8809`.
- With that Codex/OpenCodex pair, a native custom-provider child failed to receive a
  usable delegated task (`unreadable_encrypted_agent_task`). Running a fresh,
  non-interactive external `codex exec` worker succeeded. This is the empirical reason
  for the toolkit's launcher; it is not a general Codex limitation and must be
  rechecked after upgrades.
- Least-authority canaries confirmed read-only, bounded-write, research, routing, and
  detached-worktree UI lanes. Sanitized fixtures and outputs—not private logs—must be
  the public evidence for those claims.

### Recommended public wording

> Keep ChatGPT-authenticated OpenAI models as the default coordinator. Select an
> external worker explicitly for a frozen task, and give it only the files and tools
> that task needs.

Do **not** say that Codex officially endorses these third-party routes, that a custom
provider consumes ChatGPT subscription credits, or that native custom-agent routing
to every provider is supported. OpenAI documents native ChatGPT subscription access
and custom-provider mechanics separately; our combination is a dated integration.

OpenAI's Codex source repository is Apache-2.0 licensed. That permits compatible
reuse subject to its attribution and NOTICE obligations, but this toolkit should use
its public interfaces and original implementation rather than copy Codex internals.
[OpenAI Codex repository](https://github.com/openai/codex),
[license](https://github.com/openai/codex/blob/main/LICENSE)

## 2. OpenCodex (`ocx`)

### Documented facts

- OpenCodex is an independent, community-maintained local proxy. It translates
  Codex's Responses traffic to provider-specific formats and supports custom
  OpenAI-compatible endpoints. It is not affiliated with OpenAI or the upstream
  providers. [Project repository](https://github.com/lidge-jun/opencodex)
- The current release at verification time is **v2.11.1**, published as
  `@bitkyc08/opencodex@2.11.1`. It requires Node 18+, documents macOS support, and is
  MIT licensed. Our existing canaries used **2.10.2**, so release certification must
  either rerun them on 2.11.1 or state an intentional 2.10.2 pin.
  [v2.11.1 release](https://github.com/lidge-jun/opencodex/releases/tag/v2.11.1),
  [MIT license](https://github.com/lidge-jun/opencodex/blob/main/LICENSE)
- Providers live under `providers` in `~/.opencodex/config.json`; a Chat
  Completions-compatible service uses the `openai-chat` adapter. Models are selected
  as `provider/model`. When an upstream model ID itself contains `/`, OpenCodex
  exposes an inner-slash-to-hyphen alias to Codex and maps it back internally.
  [Providers](https://opencodex.me/guides/providers/),
  [model routing](https://github.com/lidge-jun/opencodex#model-routing)
- On the default loopback integration, OpenCodex keeps Codex's built-in `openai`
  identity but injects an `openai_base_url` pointing at the proxy and publishes a
  combined model catalog. Therefore the OpenAI lane is still subscription-backed,
  but its transport is proxied while OpenCodex is active. `ocx restore` removes the
  integration without stopping the proxy; `ocx stop` stops it and restores native
  Codex.
  [Codex integration](https://opencodex.me/guides/codex-integration/),
  [installation and state locations](https://opencodex.me/getting-started/installation/)
- OpenCodex recommends `${ENV_VAR}` references rather than literal provider keys in
  its JSON configuration. Its own OAuth material is stored separately under
  `$OPENCODEX_HOME`; this toolkit should never read, copy, or print it.
  [Configuration reference](https://opencodex.me/reference/configuration/)

### Recommended public wording

While the proxy is active, say **"subscription-backed OpenAI coordinator lane remains
available"**, not **"native transport is unchanged."** Reserve **"native Codex"** for
the restored state after `ocx restore` or `ocx stop`.

OpenCodex's MIT license is compatible with this project's Apache-2.0 license, but any
copied OpenCodex code would still require its MIT copyright/license notice. Prefer a
small original wrapper around documented `ocx` commands and config contracts.

## 3. Requesty and the pinned DeepSeek route

### Documented facts and public-catalog observation

- Requesty exposes an OpenAI-compatible API at `https://router.requesty.ai/v1`; its
  Chat Completions shape closely follows OpenAI's, and its Responses endpoint converts
  requests for compatible non-OpenAI models.
  [API overview](https://docs.requesty.ai/api-reference/overview),
  [OpenAI integration](https://docs.requesty.ai/frameworks/openai),
  [Responses endpoint](https://docs.requesty.ai/api-reference/endpoint/responses-create)
- Requesty model IDs use the canonical `provider/model` form. Its unauthenticated
  `GET /v1/models` lists public models, while an authenticated call may be narrowed by
  organizational access lists.
  [List Models](https://docs.requesty.ai/api-reference/endpoint/models-list),
  [Access Lists](https://docs.requesty.ai/features/access-lists)
- On 2026-08-09, the unauthenticated
  [`/v1/models`](https://router.requesty.ai/v1/models) catalog contained
  `deepinfra/deepseek-v4-flash-0731`, with canonical model name
  `deepseek-v4-flash-0731`, 1,048,576-token context, and flags for reasoning, tool
  calling, and JSON Schema output. The snapshot prices were $0.09/M input,
  $0.018/M cached input, and $0.18/M output; these are observations, not promises.
- In OpenCodex's flattened picker syntax, that upstream ID becomes
  `requesty/deepinfra-deepseek-v4-flash-0731`: `requesty/` selects the configured
  OpenCodex provider and the hyphenated remainder maps back to Requesty's
  `deepinfra/deepseek-v4-flash-0731`. This mapping is an inference from the two
  documented naming schemes and was locally verified.

### Recommended public wording

> Our dated canaries found Requesty's DeepInfra-hosted DeepSeek V4 Flash 0731 route
> effective for bounded read, code, research, and routing work at medium effort.

Call this an **empirical recommendation**, not "the best" model. Pin the full provider
route, query `/v1/models` during `doctor`, and fail closed when it disappears or loses
required tool capabilities. Do not turn a dated price snapshot into evergreen copy.

## 4. OpenRouter same-model fallback

### Documented facts and public-catalog observation

- OpenRouter publishes canonical model IDs through `GET /api/v1/models` and accepts
  OpenAI-compatible requests. Its provider router normally load-balances a chosen
  model across eligible inference providers and can fall back between them; callers
  may constrain order, allowed providers, parameter support, privacy, region, or
  quantization.
  [Models](https://openrouter.ai/docs/guides/overview/models),
  [provider routing](https://openrouter.ai/docs/guides/routing/provider-selection)
- On 2026-08-09, the unauthenticated catalog entry for
  `deepseek/deepseek-v4-flash-0731` reported canonical slug
  `deepseek/deepseek-v4-flash-20260731`, 1,048,576-token context, no expiration date,
  and support for reasoning, tools, tool choice, response format, and structured
  outputs. The observed catalog prices matched the Requesty DeepInfra route, but that
  does not establish identical hosting or future pricing.
  [Live model query](https://openrouter.ai/api/v1/models?q=deepseek-v4-flash-0731)
- OpenCodex exposes the nested OpenRouter ID as
  `openrouter/deepseek-deepseek-v4-flash-0731` in its flattened picker form.

### Recommended public wording

Say **"same canonical model fallback"**, not **"identical inference."** OpenRouter may
select a different host, quantization, latency profile, or privacy policy unless the
provider is explicitly constrained. A fallback can reduce provider concentration,
but it still needs an independent live canary and explicit user opt-in before spending.

## 5. Cursor CLI and Composer 2.5

### Documented facts

- Cursor CLI supports non-interactive print mode, `--model`, structured output, and
  `--force`; `--force` means commands are allowed unless explicitly denied.
  [CLI overview](https://docs.cursor.com/en/cli/overview),
  [CLI parameters](https://docs.cursor.com/en/cli/reference/parameters),
  [output formats](https://docs.cursor.com/en/cli/reference/output-format)
- Cursor documents sandboxed commands on macOS and later added granular filesystem
  and network controls. Composer 2.5 is a Cursor model intended for long-running
  agentic coding and is available through Cursor surfaces, including the CLI.
  [Sandbox controls](https://cursor.com/changelog/2-5),
  [Composer 2.5](https://cursor.com/changelog/composer-2-5)

### Local observations that need dated evidence

- The tested CLI's own help exposed `--sandbox enabled|disabled`, `--model`,
  `--list-models`, `--force`, and worktree options. Its authenticated catalog accepted
  the exact slug `composer-2.5`.
- A detached-worktree UI/simulator canary succeeded with Composer 2.5 while the Codex
  sandbox could not use the same platform service. This establishes a useful optional
  lane for our macOS test environment; it does not prove universal simulator access
  or safety on every Cursor version.

### Recommended public wording

Treat Cursor/Composer as an **optional, separately entitled UI/tooling lane**. Check
login and model availability before launch, pin the exact model, keep the task in a
detached worktree, retain the sandbox, and independently inspect the diff. Do not
describe `--force` alone as a security boundary.

## 6. Unresolved before v0.1 publication

1. **Version certification:** rerun the OpenCodex integration and restoration canaries
   on current v2.11.1, or publish an explicit tested-version range.
2. **Terms boundary:** no OpenAI source reviewed here endorses forwarding ChatGPT
   authentication through an independent proxy. Link OpenCodex's disclaimer and tell
   users to review every provider's current terms; do not claim compliance.
3. **Fallback identity:** Requesty and OpenRouter agree on the canonical DeepSeek model
   name, but public catalogs do not prove bit-identical weights, quantization, system
   prompts, or serving behavior.
4. **Mutable catalogs and prices:** `doctor` should query live model catalogs and report
   observed capability fields. Documentation should carry a verification date and
   avoid price guarantees.
5. **Cursor surface drift:** the current local CLI supports a `--sandbox` flag that the
   public parameter reference does not yet enumerate. Keep that behavior version-gated
   and verified from `cursor-agent --help`.
6. **Native delegated-provider path:** the encrypted-task failure is local evidence,
   not an upstream contract. Retest it on future Codex/OpenCodex combinations before
   keeping the external-launcher workaround indefinitely.

## 7. Provenance rules for this repository

- License original toolkit code and documentation under Apache-2.0.
- Link and paraphrase upstream documentation; do not reproduce long passages.
- Do not copy OpenCodex code without retaining its MIT notice. If Codex code is ever
  derived rather than merely invoked, preserve applicable Apache-2.0 and NOTICE terms.
- Model-weight licenses do not grant rights to provider services or trademarks.
  Provider terms, privacy settings, retention, regional routing, and billing remain
  separate user decisions.
- Name OpenAI, Codex, OpenCodex, Requesty, OpenRouter, Cursor, Composer, DeepSeek, and
  DeepInfra only to describe interoperability. State prominently that the toolkit is
  unofficial and unaffiliated.

## Deviations

- The current OpenCodex release is 2.11.1, but the available local installation and
  completed canaries are 2.10.2. The difference is recorded as a release blocker
  instead of silently treating the older result as current certification.
- Cursor's current local `--sandbox` flag is supported by CLI help and product
  changelog evidence, but is absent from the public CLI parameter table. It is labeled
  observed/version-gated rather than universally documented.
