# Provider catalog verification — 2026-12-28

Last verified: 2026-12-28. Official documentation checked for the entries changed below. Provider IDs, API base URLs, environment-variable names, credentials, user settings, and saved model selections were preserved.

## Catalog corrections

### OpenRouter
- Classification: free model variants only; not every model is free.
- Model pricing: the official free collection states $0 model pricing. Variants ending in `:free` do not require a credit purchase.
- Limits: `:free` variants are capped at 20 requests/minute and 50/day. Accounts with at least $10 in lifetime credit purchases receive a 1,000/day cap. Failed attempts count toward the daily cap.
- Credit qualification: the $10 threshold is a purchase threshold that raises a request limit. It is not a promotional credit grant.
- API base URL retained: `https://openrouter.ai/api/v1`.
- Catalog action: added the documented limits and source metadata to both provider catalogs.
- Sources:
  - https://openrouter.ai/collections/free-models/
  - https://openrouter.ai/docs/api_reference/limits

### Cohere
- Classification: free, limited trial API; not a general production free tier.
- Trial limits: 1,000 calls/month overall; Chat 20 calls/minute; Embed 5 calls/minute. Endpoint-specific limits apply.
- Eligibility/payment: trial key is provided on account signup; no paid production key is implied. Official FAQ says trial keys are not permitted for production or commercial use.
- API base URL retained: `https://api.cohere.ai/compatibility/v1`.
- Catalog action: changed category from generic Free to Trial and added qualification/source metadata in both catalogs.
- Sources:
  - https://docs.cohere.com/docs/cohere-faqs
  - https://docs.cohere.com/v1/docs/rate-limits

### Cloudflare Workers AI
- Classification: limited shared free allocation, not all-model free access.
- Free allocation: 10,000 Neurons/day; resets 00:00 UTC. Above the allocation requires Workers Paid; model-specific restrictions can require paid access even before that allowance is exhausted.
- Paid-only models documented by the current pricing page include:
  - `@cf/moonshotai/kimi-k2.6`
  - `@cf/moonshotai/kimi-k2.7-code`
  - `@cf/zai-org/glm-5.2`
  - `@cf/zai-org/glm-5.3`
  - `@cf/zai-org/glm-5.3-flash`
  - `@cf/deepseek-ai/deepseek-v4-flash-0731`
  - `@cf/deepseek-ai/deepseek-v4.1-flash-1017`
  - `@cf/deepseek-ai/deepseek-v4-pro-0813`
  - `@cf/thinkingmachines/inkling-2-small`
- Workers Paid starts at $5/month; prepaid AI Gateway credits are another documented way to access listed frontier models.
- API base URL retained with the existing account-ID placeholder: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1`.
- Catalog action: clarified the shared allowance and model-level paid qualification. Model discovery now marks the documented paid-only IDs as paid even if upstream metadata claims they are free.
- Sources:
  - https://developers.cloudflare.com/workers-ai/platform/pricing/
  - https://developers.cloudflare.com/changelog/post/2026-07-28-models-require-workers-paid/

### Hugging Face Inference Providers
- Classification: metered service; Free accounts have no included monthly inference credits on the current main pricing documentation.
- Subscription credits: PRO includes $2/month; Team or Enterprise includes $2 per seat/month. These are subscription benefits, not free-account grants.
- API base URL retained: `https://router.huggingface.co/v1`.
- Catalog action: changed the provider-level category from Free to Paid and added a qualification note/source metadata in both catalogs.
- Source: https://huggingface.co/docs/inference-providers/main/pricing

### Cerebras
- Existing classification retained: time-limited trial credits, not perpetual free usage.
- Offer: $5 for new accounts after adding a verified payment method; expires 30 days after grant.
- Source metadata refreshed to the account/billing documentation.
- API base URL retained: `https://api.cerebras.ai/v1`.
- Source: https://inference-docs.cerebras.ai/console/account-billing

### Mistral Codestral
- Classification: paid API.
- Model lifecycle: Codestral 25.08 (`codestral-2508`, `codestral-latest`) was deprecated November 30, 2026 and is scheduled for retirement December 31, 2026. It is not yet past its stated retirement date as of this report.
- API base URL retained: `https://codestral.mistral.ai/v1`.
- Catalog action: refreshed the source and last-verified date; no model ID was substituted.
- Sources:
  - https://docs.mistral.ai/models
  - https://docs.mistral.ai/models/codestral-25-08

## Model discovery safety fix
- Removed the broad substring rule that classified any model ID containing the word `free` as free.
- Explicit upstream free metadata, exact `:free` / `-free` suffixes, or zero input/output pricing can still indicate free status.
- Explicit paid metadata, positive prices, and Cloudflare's documented paid-only model IDs take precedence over free indicators.
- This avoids false-free badges when metadata conflicts.

## Other reference points reviewed (no mutation)
- Groq's current rate-limit page is organization- and model-specific; exact limits vary by account and model. No static model IDs or quotas were added: https://console.groq.com/docs/rate-limits
- Cohere trial key limits are documented above; production keys are metered: https://cohere.com/pricing
- OpenRouter free variant limits are documented above.
- Cloudflare free model eligibility is not inferred from the shared Neurons allowance; see the model catalog and pricing docs.
- Gemini free-tier availability can be account/project eligibility-dependent. No provider-wide promise or static model ID was added based on anecdotal reports.

## Credit offer audit
- Cerebras: $5 trial after verified payment method; expires 30 days after grant.
- Hugging Face: $2/month PRO and $2/seat/month Team/Enterprise are subscription credits, not signup bonuses.
- OpenRouter: $10 lifetime purchase threshold raises free-variant request cap; not a bonus grant.
- No other new-user credit offer was added without official documentation verifying amount, expiry, eligibility, and payment requirements.

## Safety and validation
- No credentials, secrets, user settings, saved provider configurations, or model selections were read or modified.
- Existing provider IDs and base URLs were preserved.
- No new provider or speculative model ID was added.
- CI must be checked for the final catalog commit before treating the changes as validated.
- Vercel production status could not be verified because the connected Vercel team scope requires authorization; no deployment was claimed.
