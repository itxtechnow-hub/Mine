# Provider and model catalog verification

Last verified: 2026-12-07

This is a dated source review. It does not change provider IDs, endpoints, credentials, user settings, or model selections. Model IDs remain dynamically discovered wherever provider APIs support it.

## Classification rules

- **Free model**: the specific model ID/variant is documented as $0 or explicitly marked free by its authoritative provider metadata. It may still have availability and rate limits.
- **Free quota**: a shared account/provider allowance covers eligible inference; it does not make every model free.
- **Subscription credit**: a recurring credit included with a paid plan, not a free trial or free model.
- **Promotional credit**: a one-time/new-user offer. Record only when amount, expiry, eligibility, and payment requirements are stated by an official source.
- **Payment method**: say required/not required only when the official source explicitly states it; otherwise mark not specified.

## Verified findings

| Provider | Current verified offer | Limits / expiry / payment | Recommended catalog treatment |
|---|---|---|---|
| Google Gemini API | Free input/output for selected models only. Current pricing page lists Gemini 3.8 Flash as free-tier eligible; Gemini 4 Argon is explicitly not free-tier eligible. | Quotas are per project/model and can change; consult AI Studio/rate-limit page. The pricing page does not make a universal payment-method statement. Free-tier content may be used to improve Google products. No fixed expiry for the free tier stated. | Keep provider-level free-tier indicator qualified. Only mark a model free when its current pricing/metadata says so. Never infer all Gemini models are free. |
| GroqCloud | Developer free-plan model allowances remain published by model. Current table includes openai/gpt-oss-120b, openai/gpt-oss-20b and qwen/qwen3.8-27b. | Example base limits: these three list 30 RPM, 1,000 RPD, 8K TPM and 200K TPD; exact org limits can differ and the account Limits page is authoritative. No expiry stated. Payment method not stated on the rate-limit page. | Continue live model discovery; do not hard-code rate limits or label every listed model free solely from existence in the catalog. |
| OpenRouter | IDs ending `:free` are $0 model-price variants and do not require a credit purchase. Other $0 listings may still require a funded account. | `:free` variants: 20 RPM and 50 requests/day; after buying at least $10 in credits, the cap rises to 1,000/day (threshold starts at $9 to absorb top-up fees). Failed attempts count. No expiry stated. Free plan pricing page says no payment options; free-variant API access uses an API key. | Keep the exact `:free` suffix highlighted, not a blanket free label for every model on OpenRouter. |
| Coarena AI | Provider-funded daily free model allowance; credits unlock paid models. API key creation is explicitly free and no card is required. | 30 requests/minute per key/account, 2 concurrent calls; account daily request limits may also be set and can change. Free use resets at 00:00 UTC. A first credit purchase ends the account's free daily allowance; credits never expire, but are prepaid and non-refundable subject to law. | Keep model-specific eligibility. Do not mark every model free. Surface the privacy warning: its Model API stores every request and response regardless of client `store` setting. |
| Cloudflare Workers AI | 10,000 Neurons/day shared free allocation; eligible models only. Some models require Workers Paid or prepaid AI Gateway credits. | Resets daily at 00:00 UTC. Usage above the free allocation requires Workers Paid at $0.011/1,000 Neurons. As of the pricing page updated Nov 18, 2026, paid-billing models include `@cf/moonshotai/kimi-k2.6`, `@cf/moonshotai/kimi-k2.7-code`, `@cf/zai-org/glm-5.2`, `@cf/zai-org/glm-5.3`, `@cf/zai-org/glm-5.3-flash`, `@cf/deepseek-ai/deepseek-v4-flash-0731`, `@cf/deepseek-ai/deepseek-v4.1-flash-1017`, `@cf/deepseek-ai/deepseek-v4-pro-0813`, and `@cf/thinkingmachines/inkling-2-small`. | Keep account-wide allowance distinct from model-level paid requirement. Model discovery must use the account-scoped search endpoint and account ID. Do not mark all returned models free. |
| Hugging Face Inference Providers | Current main pricing docs now state Free users receive no included monthly credits. PRO receives $2/month; Team/Enterprise receive $2/seat/month. | Subscription credits recur monthly and apply to eligible HF compute services. Free users must purchase credits or upgrade for routed inference. No expiry beyond monthly credit cycle is specified. Payment method details are not specified on this pricing page. | Correct the older Nov 30 report: its $0.10 Free-account credit note is superseded by the current main pricing page. Treat PRO/Team/Enterprise credits as subscription benefits, not free inference or trial credit. |

## Model IDs and endpoint checks

- Gemini OpenAI-compatible model list: `https://generativelanguage.googleapis.com/v1beta/openai/models`. Current pricing explicitly differentiates free-tier Gemini 3.8 Flash from paid-only Gemini 4 Argon.
- Groq model list: `https://api.groq.com/openai/v1/models`. Current rate-limit docs list GPT-OSS and Qwen 3.8 27B; use live discovery rather than a static snapshot.
- OpenRouter model list: `https://openrouter.ai/api/v1/models`. Highlight exact IDs ending `:free`.
- Coarena base URL: `https://coarena.ai/api/v1`; model list: `/models`. Current API docs identify 33 model IDs, but this list is dynamic and should not be copied into a static catalog.
- Cloudflare Workers AI base URL requires the account ID: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1`. Account model search endpoint: `/accounts/{account_id}/ai/models/search?format=openrouter&hide_experimental=true`. The existing Mine discovery code resolves the account ID from provider configuration; no endpoint change was made.
- Hugging Face pricing classification changed; the provider endpoint remains `https://router.huggingface.co/v1`.

## Credits and promotional offers

No new-user or promotional credit with a currently verifiable amount, expiry date, eligibility conditions, and payment-method requirement was confirmed from the official sources reviewed on 2026-12-07. Do not surface third-party coupon claims or infer credit offers from a paid subscription.

- Hugging Face: $2/month for PRO; $2/seat/month for Team/Enterprise. Subscription credits, not promotional credits. Free accounts: no included monthly credits on the current main pricing docs.
- OpenRouter: buying $10 in credits changes the free-variant daily request cap; this is not a credit grant.
- Coarena: purchased credits unlock paid models; no fixed promotional bonus amount or expiry is advertised. Credits never expire, but first purchase ends the daily free-model allowance.

## Sources (official; checked 2026-12-07)

- Gemini pricing: https://ai.google.dev/gemini-api/docs/pricing
- Gemini rate limits: https://ai.google.dev/gemini-api/docs/rate-limits
- Groq rate limits/model IDs: https://console.groq.com/docs/rate-limits
- Groq supported models: https://console.groq.com/docs/models
- OpenRouter free models: https://openrouter.ai/collections/free-models/
- OpenRouter pricing: https://openrouter.ai/pricing
- Coarena model API docs: https://coarena.ai/docs
- Coarena API reference: https://coarena.ai/developers
- Coarena terms/credit expiry: https://coarena.ai/terms
- Cloudflare Workers AI pricing (updated Nov 18, 2026): https://developers.cloudflare.com/workers-ai/platform/pricing/
- Cloudflare model search API: https://developers.cloudflare.com/api/resources/ai/subresources/models/methods/search/
- Hugging Face current Inference Providers pricing: https://huggingface.co/docs/inference-providers/main/pricing

## Changes and validation

- No provider added: no new candidate met the bar for independently verified API endpoint, model-list endpoint, and current free/credit terms.
- No static model IDs changed: discovery endpoints are the source of truth and the current provider model IDs are dynamic.
- No credentials, provider records, account settings, or saved model selections changed.
- This commit is documentation-only. The CI workflow runs `npm test` and `npm run check`; its result for this documentation commit should be checked in Actions after push.
- Provider credit notes are documented here, but the current provider directory UI has no dedicated dated-credit-note field or renderer. UI implementation requires a separate, tested schema/UI change; no misleading provider-wide credit badge was introduced.
