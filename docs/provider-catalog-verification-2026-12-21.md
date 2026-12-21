# Provider catalog verification — 2026-12-21

Last verified: 2026-12-21. This report records only changes supported by official provider documentation. It does not assert that every provider-level “Free” badge elsewhere in the catalog has been re-audited.

## Corrections

### Cerebras Inference
- Classification: **time-limited trial credits**, not a permanently free tier.
- Offer: new accounts receive **$5 in trial credits** after adding a **verified payment method**.
- Expiry: credits expire **30 days after they are granted**.
- Access after expiry or exhaustion: purchase credits / move to Pay as You Go; no recurring always-free allowance.
- Model rate limits vary by model and account tier. The official page's trial tier limits apply while the $5 trial balance is active.
- API base URL retained: `https://api.cerebras.ai/v1`.
- Catalog action: changed provider category from Free to Trial and removed the inaccurate daily-reset claim. The provider key and ID are unchanged.
- Official sources:
  - https://inference-docs.cerebras.ai/support/rate-limits
  - https://inference-docs.cerebras.ai/console/account-billing

### Mistral Codestral
- Classification: **paid API**, not free.
- Mistral's Free mode provides monthly Vibe/Studio allowances but explicitly excludes API inference. API calls require prepaid credits or an API-inclusive plan.
- The Codestral 25.08 model is deprecated from **2026-11-30** and scheduled for retirement on **2026-12-31**. Check model availability before relying on the existing provider endpoint.
- API base URL retained to avoid breaking existing configurations: `https://codestral.mistral.ai/v1`.
- Catalog action: changed provider category from Free to Paid; replaced the incorrect monthly-free claim with the paid API and model lifecycle note. Provider ID and endpoint remain unchanged.
- Official sources:
  - https://docs.mistral.ai/admin/billing-usage/usage-limits
  - https://docs.mistral.ai/models/codestral-25-08
  - https://docs.mistral.ai/inference/pricing

## Other confirmed reference points (no catalog mutation)
- OpenRouter free variants ending in `:free`: $0 model pricing, 20 requests/minute and 50/day; daily cap rises to 1,000 after at least $10 in credit purchases. This is a rate-limit increase, not a bonus grant. https://openrouter.ai/collections/free-models
- Cohere trial keys: free but limited; Chat 20 calls/minute and general trial allowance 1,000 calls/month (endpoint-specific exceptions apply). https://docs.cohere.com/docs/cohere-faqs
- Cloudflare Workers AI: 10,000 Neurons/day free allocation, reset 00:00 UTC; some model IDs require Workers Paid or prepaid AI Gateway credits. https://developers.cloudflare.com/workers-ai/platform/pricing/
- Cerebras has no perpetual free tier; the $5 credit offer is time-limited and requires a verified payment method (see above).
- Hugging Face Inference Providers: Free accounts currently have no included monthly credits; PRO includes $2/month and Team/Enterprise $2 per seat/month. These are subscription benefits, not promotional grants. https://huggingface.co/docs/inference-providers/main/pricing

## Credit-offer audit
No additional new-user promotion was added because no new offer was verified with all relevant amount, expiry, eligibility, and payment-method conditions. OpenRouter's $10 purchase threshold is not a promotional credit. Hugging Face monthly subscription credits are not a signup bonus.

## Safety and validation
- Preserved provider IDs, API base URLs, environment variable names, credentials, user settings, and model selections.
- No credentials or secrets were read, changed, or written.
- No new providers or model IDs were invented.
- Relevant automated checks should be confirmed from GitHub Actions after the commits. This maintenance run did not have a checked-out repository runtime for local `npm test` / `npm run check`.
- Vercel production deployment status could not be checked because the connected Vercel team scope returned HTTP 403 authorization. Do not infer deployment success from the GitHub push.
