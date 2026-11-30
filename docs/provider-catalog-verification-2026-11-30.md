# Provider and model catalog verification

Last verified: 2026-11-30

This note records official-source checks for the Mine provider catalog. Model IDs are fetched from provider APIs at runtime; do not pin an example model as a permanent catalog entry unless the provider API confirms it.

## Catalog classifications

- **Free model** means the specific model variant has $0 model inference pricing (for example, an OpenRouter ID ending in `:free`, or a provider's documented free-model list). This does not imply unlimited availability.
- **Free quota** means requests are free only within a provider/account/model-specific allowance.
- **Trial / promotional credit** means temporary or account-specific credit, not a permanently free model.
- **Paid** means no general API free allowance was confirmed in the current official source review.
- **Local** means the user runs the model locally; the catalog does not imply free hosted inference.

## Verified provider notes

| Provider | Classification and verified terms | Catalog treatment |
|---|---|---|
| Google Gemini API | Free tier offers $0 input/output for selected models only; quotas are model/project dependent and shown in AI Studio. Paid-only models exist. Free tier data may be used to improve Google products. Exact per-model limits vary and should not be hard-coded from a static snapshot. | Keep provider-level Free Tier label qualified; highlight only model IDs whose live metadata or current official pricing explicitly identifies free access. |
| GroqCloud | Developer free-plan limits vary by model and can change. Official model/rate-limit pages list current IDs and per-model RPD/RPM/TPM. Use live `/openai/v1/models` discovery. | Do not pin retired model IDs. Current docs list GPT-OSS models and Qwen 3.8 27B; deprecated Qwen 3.6 27B was replaced by Qwen 3.8 27B. |
| OpenRouter | `:free` model variants are $0 and do not require credit purchase. Current free-variant cap: 20 RPM and 50 requests/day; after purchasing at least $10 in credits, the daily cap increases to 1,000. Failed attempts count. Other $0 model entries may still require a funded account and provider-specific limits. | Continue marking only exact free variants as Free. Keep limits as a dated note, not a universal free-provider guarantee. |
| Coarena AI | Official docs say free models are free daily, provider-paid; no card required to create a key. 30 requests/minute, 2 concurrent; additional account daily limits may apply. Credits unlock paid models without daily free-model limits. Model list is public and dynamic. | Existing provider entry and live `/models` endpoint retained. Do not mark all Coarena models free; free eligibility is model-specific. |
| Cloudflare Workers AI | OpenAI-compatible base URL requires account ID: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1`. The API uses a shared Workers AI allowance; model-level pricing varies and several models are paid. Account API model search endpoint requires account ID and Workers AI token permission. | Existing provider entry retained. Model discovery resolves the account ID from configured provider metadata; if account ID is missing, manual setup is required. Do not label every Workers AI model as unconditionally free. |
| Hugging Face Inference Providers | Official current pricing page states Free accounts have no included monthly inference credits (credits must be purchased); PRO has $2/month, Team/Enterprise $2/seat/month in general-purpose compute credits. | Treat as subscription-included credits, not free models. Previous $0.10 Free-account credit information is no longer reflected in the current main pricing page. |

## Credits and promotional offers

No new-user promo-credit offer with a verifiable amount, expiration, and eligibility was confirmed from the reviewed official sources on 2026-11-30. Do not display third-party coupon claims or old promotional credits as active.

- **Hugging Face PRO / Team / Enterprise included credits:** $2/month for PRO; $2/seat/month for Team or Enterprise. These are subscription benefits, apply across eligible compute services, and are not a free-trial credit. Free account currently has no included monthly credits on the current pricing page.
- **OpenRouter credit threshold:** buying $10 in credits raises the free-variant daily request cap from 50 to 1,000. This is a limit increase, not a credit grant.
- **Coarena credits:** user-purchased/held credits unlock paid model access; no fixed bonus amount or expiry was documented in the public API guide.

Payment method requirements were not stated clearly enough in the official sources reviewed for most provider free tiers, so Mine should display “payment method: not verified” rather than infer a requirement. Coarena explicitly says API key creation is free and no card is required.

## Model ID and endpoint review

- Groq: official model API is `https://api.groq.com/openai/v1/models`; official docs identify `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, and `qwen/qwen3.8-27b`. The catalog's live discovery endpoint is current. Avoid stale legacy IDs including `qwen/qwen3.6-27b` (deprecated) and older decommissioned Compound IDs.
- Gemini: provider's OpenAI-compatible model-list endpoint remains `https://generativelanguage.googleapis.com/v1beta/openai/models`; official pricing page shows current model identifiers, but free availability varies by model and billing tier. Use live discovery and per-model pricing, not a blanket “Gemini is free” claim.
- Coarena: `https://coarena.ai/api/v1/models` is the documented public model-list endpoint; base URL `https://coarena.ai/api/v1`.
- Cloudflare Workers AI: chat base URL is `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1`; model search is `/accounts/{account_id}/ai/models/search?format=openrouter&hide_experimental=true`. Account ID must be supplied; it is not a secret.
- OpenRouter: `https://openrouter.ai/api/v1/models` is the live catalog endpoint; free variants use model IDs ending in `:free`.

No new provider was added in this review because additional candidate APIs/pricing or eligibility details were not sufficiently verified. Existing provider IDs and stored user configuration were left unchanged.

## Official sources (checked 2026-11-30)

- Google Gemini pricing: https://ai.google.dev/gemini-api/docs/pricing
- Google Gemini rate limits: https://ai.google.dev/gemini-api/docs/rate-limits
- Groq supported models: https://console.groq.com/docs/models
- Groq rate limits: https://console.groq.com/docs/rate-limits
- Groq model deprecations/changelog: https://console.groq.com/docs/deprecations
- OpenRouter free models: https://openrouter.ai/collections/free-models/
- OpenRouter pricing/limits: https://openrouter.ai/pricing
- Coarena API docs: https://coarena.ai/docs
- Cloudflare OpenAI-compatible API: https://developers.cloudflare.com/workers-ai/configuration/open-ai-compatibility/
- Cloudflare pricing: https://developers.cloudflare.com/workers-ai/platform/pricing/
- Cloudflare model search API: https://developers.cloudflare.com/api/resources/ai/subresources/models/methods/search/
- Hugging Face Inference Providers pricing: https://huggingface.co/docs/inference-providers/pricing

## Validation notes

This is a documentation-only catalog audit. Runtime model discovery remains the source of truth for model IDs. No user settings, API keys, provider credentials, or persistent model selections were changed.
