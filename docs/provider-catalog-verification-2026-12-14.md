# Provider and model catalog review

Last verified: 2026-12-14

This review uses official provider documentation available on 2026-12-14. Provider free flags describe whether the provider offers any genuinely free API use; they do not mean every model is free. Model-level eligibility must be derived from current provider metadata or pricing, never inferred from the provider flag.

## Safe catalog corrections made

| Provider | Previous catalog state | Verified current terms | Change |
|---|---|---|---|
| Mistral AI | Marked Free / Monthly | Mistral Free mode includes Vibe and Studio allowance, but **no API usage**. API calls require prepaid pay-as-you-go credits or a plan that includes API usage. | Changed provider classification to Paid and clarified API billing. |
| SambaNova Cloud | Marked Free / Daily UTC | Its Free plan requires adding a payment method and purchasing credits before making requests. This is prepaid usage, not a no-cost API allowance. Community participation may offer opportunities to earn credits, but is not a guaranteed grant. | Changed provider classification to Paid and stated payment/credit requirement. |
| Cohere | Marked Free / Monthly, generic label | Trial API keys are free but limited. Current v2 rate-limit documentation states trial keys are capped at 1,000 API calls/month; Chat endpoints are 20 requests/minute. Evaluation keys are also free but are granted by Cohere on request. Production keys are paid. | Kept Free classification but renamed the provider label to Trial API and replaced the vague reset note with the verified trial cap. |

Existing provider IDs, base URLs, key environment names, user credentials, and model selections were not changed.

## Free models and limited free quotas

### Genuinely free model variants

- **OpenRouter:** its current free-model collection lists model variants with $0 input and output pricing. The collection changes over time, so Mine should use live model discovery and model metadata rather than hard-code this week's names. IDs ending in `:free` have a documented limit of 20 requests/minute and 50 requests/day; buying at least $10 in credits raises the daily cap to 1,000. Other $0 models can have different availability and limits. A funded balance may be required for some $0 listings that do not use the `:free` suffix.
- **Coarena:** only the model IDs identified as free by its live model catalog/free-plan rules are free each UTC day. The API docs state 30 requests/minute and two concurrent calls; an account-level daily request limit may also apply. API-key creation is free and no card is required. The first credit purchase ends the account's daily free allowance. Credits never expire, but are prepaid, non-refundable except where law requires otherwise.

### Free quotas, not universally free models

- **Cloudflare Workers AI:** 10,000 Neurons/day shared free allocation, reset at 00:00 UTC. Usage above this allocation requires Workers Paid at $0.011 per 1,000 Neurons. Some named models require paid billing or prepaid AI Gateway credits even when the shared free allocation remains. Do not mark every discovered model Free.
- **Groq:** developer-plan access is free within model-specific RPM, RPD, TPM and TPD limits. The current official table lists, among others, `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, and `qwen/qwen3.8-27b` at 30 RPM, 1,000 RPD, 8K TPM and 200K TPD. Organization limits shown in the account dashboard are authoritative.
- **Google Gemini API:** the provider pricing page distinguishes free-tier and paid-tier pricing by model and usage tier. Do not label all Gemini models free; use the live model/pricing metadata and the account's actual quota.
- **Cohere:** free trial keys are quota-limited (1,000 API calls/month; Chat 20 RPM). This is not an unlimited free production key.
- **Hugging Face Inference Providers:** Free accounts currently receive no included monthly credits. PRO receives $2/month; Team/Enterprise receive $2/seat/month. These are subscription benefits, not free-tier API usage.
- **Mistral API:** the Free plan's monthly Vibe/Studio allowance does not cover API requests. API inference needs pay-as-you-go credits or an API-inclusive paid plan.
- **SambaNova Cloud:** its Free plan requires a payment method and purchased credits before API inference. Community-earned credits are conditional opportunities, not guaranteed promotional credits.

## Credit and promotion review

No unconditional new-user credit offer was verified with all of the requested fields (amount, expiry, eligibility and payment requirement) from the official sources reviewed today.

- Hugging Face: $2/month PRO or $2/seat/month Team/Enterprise subscription credits. Not a promotion; tied to a paid subscription.
- OpenRouter: the $10 purchase threshold increases the daily request cap for `:free` variants. It is not a credit grant.
- Coarena: prepaid credits do not expire; the first purchase ends the account's daily free-model allowance.
- SambaNova: the official plan page invites developers to participate in its community for an opportunity to earn credits. No guaranteed amount or expiry is published on that page; do not display this as a fixed offer.
- No payment-method requirement was inferred where the official source did not state one.

## Endpoint and model-ID review

- OpenRouter base URL remains `https://openrouter.ai/api/v1`; model list `/models`. Use the current `:free` variant metadata for exact free status.
- Coarena base URL remains `https://coarena.ai/api/v1`; model list `/models`. The API documentation currently describes 33 model entries, but IDs are dynamic. **Privacy caution:** Coarena states it stores every prompt and reply sent through its Model API, regardless of the client's `store` setting.
- Cloudflare Workers AI remains account-scoped. Its inference base URL is `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1`; model search is the account API `/accounts/{account_id}/ai/models/search`. The current pricing page names models that require paid billing; keep these model-specific exclusions.
- Groq model list remains `https://api.groq.com/openai/v1/models`; use its live model and rate-limit pages rather than static model IDs.
- Cohere compatibility base URL remains `https://api.cohere.ai/compatibility/v1`. The current trial limits are key-type and endpoint-specific.
- Mistral API base URL remains `https://api.mistral.ai/v1`; free mode does not provide API usage.
- SambaNova API base URL remains `https://api.sambanova.ai/v1`; the free account plan is credit-purchase based.

No new provider was added: no additional candidate was verified sufficiently in this run for its API base URL, model-list endpoint, and genuinely free terms.

## Official sources (checked 2026-12-14)

- OpenRouter free models and current $0 variants / limits: https://openrouter.ai/collections/free-models/
- OpenRouter pricing: https://openrouter.ai/pricing/
- OpenRouter support / new-user allowance: https://openrouter.ai/support
- Coarena Model API docs and limits: https://coarena.ai/docs
- Coarena API reference and data-retention terms: https://coarena.ai/developers
- Coarena credit terms: https://coarena.ai/terms
- Cloudflare Workers AI pricing (updated Dec 9, 2026): https://developers.cloudflare.com/workers-ai/platform/pricing/
- Groq rate limits and current model table: https://console.groq.com/docs/rate-limits
- Hugging Face Inference Providers pricing: https://huggingface.co/docs/inference-providers/main/pricing
- Cohere trial / production / evaluation key limits: https://docs.cohere.com/v2/docs/rate-limits
- Cohere API FAQ: https://docs.cohere.com/docs/cohere-faqs
- Mistral usage and API eligibility: https://docs.mistral.ai/admin/billing-usage/usage-limits/
- Mistral Free mode definition: https://docs.mistral.ai/resources/glossary
- SambaNova plans and billing: https://cloud.sambanova.ai/plans

## Validation and deployment

- Changed only the provider metadata records in `lib/provider-directory.js` and `public/src/ui/js/lib/provider-catalog.js`.
- No credentials, secrets, persisted user settings, model selections, or provider IDs were modified.
- Repository CI (`npm test` and `npm run check`) must be checked against this exact commit after push.
- Production deployment must be verified separately; a Git push alone does not prove the Vercel deployment is READY.
