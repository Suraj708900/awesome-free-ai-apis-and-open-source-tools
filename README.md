successfully downloaded text file (SHA: ad90d60256b1c1256cc786e0803e249775d3daf5)
# Awesome Free AI APIs and Open-Source AI Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of **56 free AI and developer APIs** (with the free tier read from each provider's official pricing page) and **116 open-source AI tools** (licence, stars and last commit from the GitHub API). Maintained by [AIUseFlow](https://aiuseflow.com/?utm_source=github&utm_medium=awesome-list).

Data snapshot: free APIs checked on **2026-10-17**, open-source data fetched on **2026-10-17**. Free tiers and star counts change often, so always confirm on the official page before you build on one. Nothing here is a paid placement.

## Contents

- [Free AI and developer APIs](#free-ai-and-developer-apis)
  - [Free LLM APIs](#free-llm-apis)
  - [Free embedding & image APIs](#free-embedding--image-apis)
  - [Free speech-to-text & TTS APIs](#free-speech-to-text--tts-apis)
  - [Free web search APIs for AI agents](#free-web-search-apis-for-ai-agents)
  - [Free web scraping & browser APIs](#free-web-scraping--browser-apis)
  - [Free database, vector & storage APIs](#free-database-vector--storage-apis)
  - [Free auth APIs](#free-auth-apis)
  - [Free email APIs](#free-email-apis)
  - [Free LLM gateway & observability tools](#free-llm-gateway--observability-tools)
  - [Checked and left out](#checked-and-left-out)
- [Open-source AI tools](#open-source-ai-tools)
  - [Local LLM runners](#local-llm-runners)
  - [Self-hosted chat UIs](#self-hosted-chat-uis)
  - [Coding agents & app builders](#coding-agents--app-builders)
  - [Agent frameworks & browser agents](#agent-frameworks--browser-agents)
  - [MCP servers & SDKs](#mcp-servers--sdks)
  - [RAG, document parsing & vector search](#rag-document-parsing--vector-search)
  - [AI search engines](#ai-search-engines)
  - [Image & video generation](#image--video-generation)
  - [Speech & audio](#speech--audio)
  - [LLM training, gateways & evals](#llm-training-gateways--evals)
  - [Self-hosted apps & SaaS alternatives](#self-hosted-apps--saas-alternatives)
- [How this list is made](#how-this-list-is-made)
- [Contributing](#contributing)
- [License](#license)

## Free AI and developer APIs

Browse these with filters on [aiuseflow.com/free-apis](https://aiuseflow.com/free-apis/?utm_source=github&utm_medium=awesome-list).

### Free LLM APIs

More detail: [Free LLM APIs on AIUseFlow](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list)

- [Google Gemini API](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#google-gemini-api) - Free tier (no billing) on Flash/Flash-Lite models incl. gemini-3.8-flash, gemini-3.6-flash, gemini-3.5-flash-lite, gemini-2.5-pro/flash/flash-lite, plus Flash TTS: input/output "Free of charge". Not free: Gemini 4… Auth: API key (x-goog-api-key). [Get a key](https://aistudio.google.com/apikey) · [Pricing source](https://ai.google.dev/gemini-api/docs/pricing) · checked 2026-10-17.
- [Groq API](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#groq-api) - Free plan per-model limits, e.g. openai/gpt-oss-120b and gpt-oss-20b: 30 RPM, 1K RPD, 8K TPM, 200K TPD; qwen/qwen3.8-27b: 30 RPM, 1K RPD, 8K TPM, 200K TPD; whisper-large-v3(-turbo): 20 RPM, 2K RPD, 7.2K audio-sec/hour,… Auth: API key (Bearer), OpenAI-compatible. [Get a key](https://console.groq.com/keys) · [Pricing source](https://console.groq.com/docs/rate-limits) · checked 2026-10-17.
- [OpenRouter (free models)](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#openrouter) - Models with IDs ending in ":free": 20 requests/min; 50 requests/day if you have purchased <10 credits all-time, 1000 requests/day if you have purchased ≥10 credits. FAQ: "usually not suitable for production use". Auth: API key (Bearer), OpenAI-compatible. [Get a key](https://openrouter.ai/settings/keys) · [Pricing source](https://openrouter.ai/docs/api-reference/limits) · checked 2026-10-17.
- [Mistral AI API (Free mode)](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#mistral-ai-api) - "Free mode": API access enabled by default, no credit card; "usage and rate limits apply". Exact free limits (requests/sec, tokens/min, tokens/month per model) are not published publicly, only on Admin Panel › API ›… Auth: API key (Bearer). [Get a key](https://console.mistral.ai/) · [Pricing source](https://docs.mistral.ai/getting-started/quickstarts/studio/activate-and-generate-api-key) · checked 2026-10-17.
- [Cloudflare Workers AI](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#cloudflare-workers-ai) - 10,000 Neurons per day free on both Workers Free and Paid plans (resets 00:00 UTC); beyond that requires Workers Paid at $0.011 per 1,000 Neurons. Some models require a paid billing method. Auth: Cloudflare API token (Bearer) or Workers binding. [Get a key](https://dash.cloudflare.com/sign-up) · [Pricing source](https://developers.cloudflare.com/workers-ai/platform/pricing/) · checked 2026-10-17.
- [NVIDIA API Catalog (build.nvidia.com)](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#nvidia-api-catalog) - "All models on build.nvidia.com are free to prototype with"; free tier is rate-limited "up to 40 requests per minute (RPM) for most models, with no per-token billing". Auth: API key (Bearer), OpenAI-compatible. [Get a key](https://build.nvidia.com/) · [Pricing source](https://build.nvidia.com/faq) · checked 2026-10-17.
- [Cohere API (trial key)](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#cohere-api) - Trial (evaluation) keys: 1,000 API calls per month; per-endpoint trial rate limits (e.g. Command A+ chat 20 req/min, audio transcription 5 req/min). Auth: API key (Bearer). [Get a key](https://dashboard.cohere.com/api-keys) · [Pricing source](https://docs.cohere.com/docs/rate-limits) · checked 2026-10-17.
- [Cerebras Inference (Free Trial)](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#cerebras-inference) - Not permanently free: new accounts get $5 in credits after adding a verified payment method, expiring 30 days after grant; per-model Free Trial rate limits apply. Auth: API key (Bearer), OpenAI-compatible. [Get a key](https://cloud.cerebras.ai/) · [Pricing source](https://inference-docs.cerebras.ai/support/rate-limits) · checked 2026-10-17.
- [Vercel AI Gateway](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#vercel-ai-gateway) - Every Vercel team gets $5/month in AI Gateway credits on "Free Tier eligible models" (a subset); free-tier requests are rate-limited per model, lower than paid. Credits start at first request. Auth: API key or Vercel OIDC token, OpenAI-compatible. [Get a key](https://vercel.com/ai-gateway) · [Pricing source](https://vercel.com/docs/ai-gateway/pricing) · checked 2026-10-17.
- [Z.ai (GLM) API](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#z-ai-api) - GLM-4.7-Flash, GLM-4.5-Flash and GLM-4.6V-Flash listed as "Free" (input, cached input, output). Several larger GLM models show "Limited-time Free" only for cached-input storage. Rate limits for free models: unknown. Auth: API key (Bearer), OpenAI-compatible. [Get a key](https://z.ai/manage-apikey/apikey-list) · [Pricing source](https://docs.z.ai/guides/overview/pricing) · checked 2026-10-17.
- [Scaleway Generative APIs](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#scaleway-generative-apis) - Free tier: 1 million tokens and 60 minutes of audio transcription (to try models); some models (e.g. lightonocr) listed as Free. Auth: API key (Bearer), OpenAI-compatible. [Get a key](https://console.scaleway.com/register) · [Pricing source](https://www.scaleway.com/en/pricing/model-as-a-service/) · checked 2026-10-17.
- [Ollama Cloud](https://aiuseflow.com/free-apis/llm/?utm_source=github&utm_medium=awesome-list#ollama-cloud) - Free plan: run models locally plus "starter usage credits" for cloud models and access to starter models. Credit amount and limits: unknown (not stated). Auth: API key (Bearer). [Get a key](https://ollama.com/settings/keys) · [Pricing source](https://ollama.com/pricing) · checked 2026-10-17.

### Free embedding & image APIs

More detail: [Free embedding & image APIs on AIUseFlow](https://aiuseflow.com/free-apis/embeddings-image/?utm_source=github&utm_medium=awesome-list)

- [Voyage AI Embeddings](https://aiuseflow.com/free-apis/embeddings-image/?utm_source=github&utm_medium=awesome-list#voyage-ai-embeddings) - First 200 million tokens free per account for voyage-4-large, voyage-4, voyage-4-lite, voyage-context-4, voyage-code-4; 50M free for voyage-finance-2/law-2/code-2; free tokens/pixels also on multimodal models and free… Auth: API key (Bearer). [Get a key](https://dashboard.voyageai.com/) · [Pricing source](https://docs.voyageai.com/docs/pricing) · checked 2026-10-17.
- [Jina AI Embeddings / Reranker](https://aiuseflow.com/free-apis/embeddings-image/?utm_source=github&utm_medium=awesome-list#jina-ai-embeddings-reranker) - "Start with a free trial"; free API key with lower rate limits than paid. Free token amount not stated in static page text: unknown. jina-embeddings-v4 is free but non-commercial (Qwen Research License). Auth: API key (Bearer). [Get a key](https://jina.ai/api-dashboard/) · [Pricing source](https://jina.ai/embeddings/) · checked 2026-10-17.
- [Stability AI Platform API](https://aiuseflow.com/free-apis/embeddings-image/?utm_source=github&utm_medium=awesome-list#stability-ai-platform-api) - 25 free credits at signup (1 credit = $0.01); e.g. Stable Image Ultra costs 8 credits per image. Auth: API key (Bearer). [Get a key](https://platform.stability.ai/account/keys) · [Pricing source](https://platform.stability.ai/pricing) · checked 2026-10-17.
- [Cloudinary](https://aiuseflow.com/free-apis/embeddings-image/?utm_source=github&utm_medium=awesome-list#cloudinary) - Free plan "free forever", no credit card: 25 monthly credits, 3 users / 1 account; upload, transformations, CDN delivery, free add-ons. Auth: API key + secret (signed requests) / unsigned upload presets. [Get a key](https://cloudinary.com/users/register_free) · [Pricing source](https://cloudinary.com/pricing) · checked 2026-10-17.

### Free speech-to-text & TTS APIs

More detail: [Free speech-to-text & TTS APIs on AIUseFlow](https://aiuseflow.com/free-apis/speech/?utm_source=github&utm_medium=awesome-list)

- [Deepgram](https://aiuseflow.com/free-apis/speech/?utm_source=github&utm_medium=awesome-list#deepgram) - Free $200 credit, no credit card required, no expiration stated ("No minimums. No expiration."), then pay-as-you-go. Auth: API key (Token). [Get a key](https://console.deepgram.com/signup) · [Pricing source](https://deepgram.com/pricing) · checked 2026-10-17.
- [AssemblyAI](https://aiuseflow.com/free-apis/speech/?utm_source=github&utm_medium=awesome-list#assemblyai) - Free tier, no credit card: up to 185 hours of pre-recorded transcription and up to 333 hours of streaming transcription. Auth: API key (Authorization header). [Get a key](https://www.assemblyai.com/dashboard/signup) · [Pricing source](https://www.assemblyai.com/pricing) · checked 2026-10-17.
- [ElevenLabs API](https://aiuseflow.com/free-apis/speech/?utm_source=github&utm_medium=awesome-list#elevenlabs-api) - Free plan: 10,000 characters/month included (~10 minutes of TTS). Auth: API key (xi-api-key). [Get a key](https://elevenlabs.io/app/sign-up) · [Pricing source](https://elevenlabs.io/pricing/api) · checked 2026-10-17.
- [Gladia](https://aiuseflow.com/free-apis/speech/?utm_source=github&utm_medium=awesome-list#gladia) - Start with €50 free credits (self-serve async and real-time STT). Auth: API key (x-gladia-key). [Get a key](https://app.gladia.io/) · [Pricing source](https://www.gladia.io/pricing) · checked 2026-10-17.
- [Speechmatics](https://aiuseflow.com/free-apis/speech/?utm_source=github&utm_medium=awesome-list#speechmatics) - Start free with $100 in credits, no card required; real-time free accounts limited to 2 concurrent sessions; TTS: first 1 million characters free (~20 hours). Auth: API key (Bearer). [Get a key](https://portal.speechmatics.com/) · [Pricing source](https://www.speechmatics.com/pricing) · checked 2026-10-17.
- [Groq Whisper (speech-to-text)](https://aiuseflow.com/free-apis/speech/?utm_source=github&utm_medium=awesome-list#groq-whisper) - Part of Groq free plan: whisper-large-v3 and whisper-large-v3-turbo at 20 RPM, 2K RPD, 7,200 audio-seconds/hour, 28,800 audio-seconds/day. Auth: API key (Bearer), OpenAI-compatible /audio/transcriptions. [Get a key](https://console.groq.com/keys) · [Pricing source](https://console.groq.com/docs/rate-limits) · checked 2026-10-17.

### Free web search APIs for AI agents

More detail: [Free web search APIs for AI agents on AIUseFlow](https://aiuseflow.com/free-apis/search/?utm_source=github&utm_medium=awesome-list)

- [Tavily Search API](https://aiuseflow.com/free-apis/search/?utm_source=github&utm_medium=awesome-list#tavily-search-api) - 1,000 free API credits every month, no credit card. Auth: API key (Bearer). [Get a key](https://app.tavily.com/) · [Pricing source](https://docs.tavily.com/documentation/api-credits) · checked 2026-10-17.
- [Exa Search API](https://aiuseflow.com/free-apis/search/?utm_source=github&utm_medium=awesome-list#exa-search-api) - Starter (Free): $10 credits every month plus a $10 onboarding bonus, no payment method required. Auth: API key (x-api-key). [Get a key](https://dashboard.exa.ai/) · [Pricing source](https://exa.ai/pricing) · checked 2026-10-17.
- [Brave Search API](https://aiuseflow.com/free-apis/search/?utm_source=github&utm_medium=awesome-list#brave-search-api) - "Up to $20 in free calls every month"; prepaid credits, no subscription. Auth: API key (X-Subscription-Token). [Get a key](https://api-dashboard.search.brave.com/) · [Pricing source](https://brave.com/search/api/) · checked 2026-10-17.
- [Serper (Google SERP API)](https://aiuseflow.com/free-apis/search/?utm_source=github&utm_medium=awesome-list#serper) - 2,500 free queries, no credit card required (one-time vs monthly not stated: assume one-time; unknown). Auth: API key (X-API-KEY). [Get a key](https://serper.dev/signup) · [Pricing source](https://serper.dev/) · checked 2026-10-17.
- [SerpApi](https://aiuseflow.com/free-apis/search/?utm_source=github&utm_medium=awesome-list#serpapi) - Free plan $0/month: 250 searches per month, 50 throughput per hour. Auth: API key (query param). [Get a key](https://serpapi.com/users/sign_up) · [Pricing source](https://serpapi.com/pricing) · checked 2026-10-17.
- [Linkup](https://aiuseflow.com/free-apis/search/?utm_source=github&utm_medium=awesome-list#linkup) - "Run 4,000 queries for free" (period not stated: unknown). Auth: API key (Bearer). [Get a key](https://app.linkup.so/) · [Pricing source](https://www.linkup.so/pricing) · checked 2026-10-17.

### Free web scraping & browser APIs

More detail: [Free web scraping & browser APIs on AIUseFlow](https://aiuseflow.com/free-apis/scraping/?utm_source=github&utm_medium=awesome-list)

- [Firecrawl](https://aiuseflow.com/free-apis/scraping/?utm_source=github&utm_medium=awesome-list#firecrawl) - Free plan: 1,000 credits/month, no card. Auth: API key (Bearer). [Get a key](https://www.firecrawl.dev/signin) · [Pricing source](https://www.firecrawl.dev/pricing) · checked 2026-10-17.
- [ScrapingBee](https://aiuseflow.com/free-apis/scraping/?utm_source=github&utm_medium=awesome-list#scrapingbee) - 1,000 free API credits at signup, no credit card. Auth: API key (query param). [Get a key](https://app.scrapingbee.com/account/register) · [Pricing source](https://www.scrapingbee.com/pricing/) · checked 2026-10-17.
- [Browserbase](https://aiuseflow.com/free-apis/scraping/?utm_source=github&utm_medium=awesome-list#browserbase) - Free plan $0/mo: 3 concurrent browsers, 1 browser hour, 3 agent runs, 1,000 search calls, 1,000 fetch calls, 15 min/session, $5 in model tokens. Auth: API key (X-BB-API-Key). [Get a key](https://www.browserbase.com/sign-up) · [Pricing source](https://www.browserbase.com/pricing) · checked 2026-10-17.
- [Apify](https://aiuseflow.com/free-apis/scraping/?utm_source=github&utm_medium=awesome-list#apify) - Free plan $0: $5/month to spend in Apify Store or on your own Actors; $0.2 per compute unit; no credit card. Auth: API token (Bearer). [Get a key](https://console.apify.com/sign-up) · [Pricing source](https://apify.com/pricing) · checked 2026-10-17.
- [ScraperAPI](https://aiuseflow.com/free-apis/scraping/?utm_source=github&utm_medium=awesome-list#scraperapi) - 7-day trial with 5,000 API credits, no credit card (trial, not a permanent free tier). Auth: API key (query param). [Get a key](https://dashboard.scraperapi.com/signup) · [Pricing source](https://www.scraperapi.com/pricing/) · checked 2026-10-17.
- [Steel](https://aiuseflow.com/free-apis/scraping/?utm_source=github&utm_medium=awesome-list#steel) - Launch plan $0/month + usage: $30 of credits one time, 10 concurrent browser sessions, sessions up to 15 minutes. Auth: API key (steel-api-key header). [Get a key](https://app.steel.dev/) · [Pricing source](https://steel.dev/pricing) · checked 2026-10-17.

### Free database, vector & storage APIs

More detail: [Free database, vector & storage APIs on AIUseFlow](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list)

- [Supabase](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#supabase) - Free plan: unlimited API requests, 50,000 MAU (auth), 500 MB database, shared CPU/500 MB RAM, 5 GB egress, 5 GB cached egress, 1 GB file storage; paused after 1 week inactivity; 2 active projects. Auth: anon/publishable key + service key; JWT. [Get a key](https://supabase.com/dashboard/sign-up) · [Pricing source](https://supabase.com/pricing) · checked 2026-10-17.
- [Neon Postgres](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#neon-postgres) - Free plan, no time limit, no card: 100 projects, 100 CU-hours/month per project, 1 GB storage per project, autoscaling up to 2 CU (8 GB RAM); Neon Auth up to 60k MAU. Auth: Postgres connection string / API key. [Get a key](https://console.neon.tech/signup) · [Pricing source](https://neon.com/pricing) · checked 2026-10-17.
- [Turso (libSQL/SQLite)](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#turso) - Free $0/month: 100 databases, 5 GB storage, 500 million monthly rows read, 10 million monthly rows written, 3 GB monthly syncs, 1 day point-in-time restore. Auth: Database auth token. [Get a key](https://app.turso.tech/) · [Pricing source](https://turso.tech/pricing) · checked 2026-10-17.
- [Upstash Redis](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#upstash-redis) - Free: 250 MB data, 10 GB monthly bandwidth, 500K monthly commands. Auth: REST token (Bearer) / Redis password. [Get a key](https://console.upstash.com/) · [Pricing source](https://upstash.com/pricing/redis) · checked 2026-10-17.
- [MongoDB Atlas (M0)](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#mongodb-atlas) - M0 cluster "Free forever": 512 MB storage, shared RAM/vCPU. Auth: Connection string; Atlas Data/Admin API keys. [Get a key](https://www.mongodb.com/cloud/atlas/register) · [Pricing source](https://www.mongodb.com/pricing) · checked 2026-10-17.
- [Pinecone (Starter)](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#pinecone) - Starter plan free: up to 2 GB storage, up to 2M write units/month, up to 1M read units/month (plus inference allowances). Auth: API key (Api-Key header). [Get a key](https://app.pinecone.io/) · [Pricing source](https://www.pinecone.io/pricing/) · checked 2026-10-17.
- [Qdrant Cloud](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#qdrant-cloud) - Free tier "free forever": single-node cluster 0.5 vCPU / 1 GB RAM / 4 GB disk; free cloud inference with selected models. Auth: API key (api-key header). [Get a key](https://cloud.qdrant.io/) · [Pricing source](https://qdrant.tech/pricing/) · checked 2026-10-17.
- [Firebase (Spark plan)](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#firebase) - No-cost Spark plan, no payment method: Firestore 1 GiB stored, 50K document reads/day (more quotas on page); Authentication up to 50K MAU (SAML/OIDC 50 MAU). Auth: Firebase config + service account. [Get a key](https://console.firebase.google.com/) · [Pricing source](https://firebase.google.com/pricing) · checked 2026-10-17.
- [Convex](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#convex) - Free & Starter: $0/month (then pay as you go), 1-6 developers; 1M function calls included, 0.5 GB database storage, 20 GB-hours action compute; file storage, text + vector search, crons, auth. Auth: Deploy key / client URL. [Get a key](https://dashboard.convex.dev/) · [Pricing source](https://www.convex.dev/pricing) · checked 2026-10-17.
- [Cloudflare D1](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#cloudflare-d1) - Workers Free: 5 million rows read/day, 100,000 rows written/day, 5 GB total storage. Auth: Workers binding / API token. [Get a key](https://dash.cloudflare.com/sign-up) · [Pricing source](https://developers.cloudflare.com/d1/platform/pricing/) · checked 2026-10-17.
- [Cloudflare R2](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#cloudflare-r2) - Free each month: 10 GB-month storage, 1 million Class A ops, 10 million Class B ops; egress free. Standard storage only. Auth: S3 access keys / API token. [Get a key](https://dash.cloudflare.com/sign-up) · [Pricing source](https://developers.cloudflare.com/r2/pricing/) · checked 2026-10-17.
- [UploadThing](https://aiuseflow.com/free-apis/database/?utm_source=github&utm_medium=awesome-list#uploadthing) - $0/month app: 2 GB storage (shared across apps), unlimited uploads and downloads, 7 days audit log retention. Auth: API key / token. [Get a key](https://uploadthing.com/dashboard) · [Pricing source](https://uploadthing.com/pricing) · checked 2026-10-17.

### Free auth APIs

More detail: [Free auth APIs on AIUseFlow](https://aiuseflow.com/free-apis/auth/?utm_source=github&utm_medium=awesome-list)

- [Clerk](https://aiuseflow.com/free-apis/auth/?utm_source=github&utm_medium=awesome-list#clerk) - Hobby (Free, no card): 50,000 MRU per app, unlimited applications, up to 3 dashboard seats, prebuilt sign-in/up UIs, custom domain, fixed 7-day sessions. Auth: Publishable + secret key. [Get a key](https://dashboard.clerk.com/sign-up) · [Pricing source](https://clerk.com/pricing) · checked 2026-10-17.
- [Auth0](https://aiuseflow.com/free-apis/auth/?utm_source=github&utm_medium=awesome-list#auth0) - Free $0/month, no card: up to 25,000 monthly active users, 1 custom domain, passwordless, unlimited social connections. Auth: Client ID/secret (OAuth/OIDC). [Get a key](https://auth0.com/signup) · [Pricing source](https://auth0.com/pricing) · checked 2026-10-17.
- [WorkOS AuthKit](https://aiuseflow.com/free-apis/auth/?utm_source=github&utm_medium=awesome-list#workos-authkit) - User management free up to 1 million users (then $2,500/mo per additional 1M); Radar free tier 1K. Auth: API key + client ID. [Get a key](https://dashboard.workos.com/signup) · [Pricing source](https://workos.com/pricing) · checked 2026-10-17.

### Free email APIs

More detail: [Free email APIs on AIUseFlow](https://aiuseflow.com/free-apis/email/?utm_source=github&utm_medium=awesome-list)

- [Resend](https://aiuseflow.com/free-apis/email/?utm_source=github&utm_medium=awesome-list#resend) - Free $0/mo: 3,000 emails/month, 100 emails/day, 3 domains, 3 inboxes. Auth: API key (Bearer). [Get a key](https://resend.com/signup) · [Pricing source](https://resend.com/pricing) · checked 2026-10-17.
- [Brevo (transactional email)](https://aiuseflow.com/free-apis/email/?utm_source=github&utm_medium=awesome-list#brevo) - Free plan forever, no card; once account is approved, send up to 300 emails per day. Auth: API key (api-key header) / SMTP. [Get a key](https://onboarding.brevo.com/account/register) · [Pricing source](https://www.brevo.com/pricing/) · checked 2026-10-17.
- [Mailgun](https://aiuseflow.com/free-apis/email/?utm_source=github&utm_medium=awesome-list#mailgun) - Free $0/mo: 100 emails/day included. Auth: API key (Basic auth). [Get a key](https://signup.mailgun.com/new/signup) · [Pricing source](https://www.mailgun.com/pricing/) · checked 2026-10-17.
- [Postmark](https://aiuseflow.com/free-apis/email/?utm_source=github&utm_medium=awesome-list#postmark) - Free developer tier: 100 emails/month, no overages, no credit card. Auth: Server token (X-Postmark-Server-Token). [Get a key](https://account.postmarkapp.com/sign_up) · [Pricing source](https://postmarkapp.com/pricing) · checked 2026-10-17.

### Free LLM gateway & observability tools

More detail: [Free LLM gateway & observability tools on AIUseFlow](https://aiuseflow.com/free-apis/dev-tools/?utm_source=github&utm_medium=awesome-list)

- [Cloudflare AI Gateway](https://aiuseflow.com/free-apis/dev-tools/?utm_source=github&utm_medium=awesome-list#cloudflare-ai-gateway) - Core features (analytics, caching, rate limiting, DLP) free on all plans; log storage on Workers Free: 100,000 logs total across all gateways. Auth: Cloudflare account; proxies your provider keys. [Get a key](https://dash.cloudflare.com/sign-up) · [Pricing source](https://developers.cloudflare.com/ai-gateway/reference/pricing/) · checked 2026-10-17.
- [Sentry](https://aiuseflow.com/free-apis/dev-tools/?utm_source=github&utm_medium=awesome-list#sentry) - Developer plan free: one user, error monitoring and tracing, email alerts, 10 custom dashboards (event quotas on page). Auth: DSN (public key) + auth token. [Get a key](https://sentry.io/signup/) · [Pricing source](https://sentry.io/pricing/) · checked 2026-10-17.
- [PostHog](https://aiuseflow.com/free-apis/dev-tools/?utm_source=github&utm_medium=awesome-list#posthog) - Free every month (with or without card): 1M analytics events, 5K session recordings, 1M feature-flag requests, 100K exceptions, 1,500 survey responses, 1M rows data sources. Auth: Project API key (public) + personal API key. [Get a key](https://us.posthog.com/signup) · [Pricing source](https://posthog.com/pricing) · checked 2026-10-17.

### Checked and left out

These were checked and not listed because no ongoing free tier could be confirmed on the official pages:

- **GitHub Models**: Retired July 30, 2026 (docs.github.com/en/github-models)
- **Hugging Face Inference Providers**: Free users get no monthly credits now (only PRO $2/mo, Team/Enterprise); free users must buy credits (huggingface.co/docs/inference-providers/pricing)
- **SambaNova Cloud**: Docs and plans page conflict on whether a free tier exists without a payment method; not verified
- **Together AI / Fireworks / Replicate / fal.ai**: No free inference tier stated on their pricing pages today (Fireworks only a time-limited free fine-tune promo)
- **OpenAI / Anthropic / DeepSeek / Perplexity APIs**: No free API tier
- **MailerSend / SendGrid**: Only a 14-day / free trial stated, no ongoing free quota
- **Pollinations**: Official pricing page 404 today; not verified

## Open-source AI tools

Browse these with search and filters on [aiuseflow.com/open-source](https://aiuseflow.com/open-source/?utm_source=github&utm_medium=awesome-list). Only active projects (a commit in the last 12 months, not archived) with open licences are included.

### Local LLM runners

More detail: [Local LLM runners on AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list)

- [vLLM](https://github.com/vllm-project/vllm) - High-throughput LLM inference and serving engine with an OpenAI-compatible server; the default choice for GPU serving. `Apache-2.0` · ★ 94.0k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#vllm)
- [LocalAI](https://github.com/mudler/LocalAI) - Self-hosted, OpenAI-compatible API server for LLMs, vision, voice and image models; runs on CPU, no GPU required. Open-source alternative to OpenAI API (per its README). `MIT` · ★ 49.6k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#localai)
- [exo](https://github.com/exo-explore/exo) - Run large models across a cluster of your own devices (Macs, PCs) by pooling their memory and compute. `Apache-2.0` · ★ 47.9k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#exo)
- [textgen (text-generation-webui)](https://github.com/oobabooga/textgen) - Popular desktop/web app for running local LLMs with many backends, tool calling and an OpenAI/Anthropic-compatible API. `AGPL-3.0` · ★ 47.7k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#textgen)
- [SGLang](https://github.com/sgl-project/sglang) - Fast serving framework for LLMs and multimodal models, used in production for high-throughput GPU inference. `Apache-2.0` · ★ 37.2k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#sglang)
- [llamafile](https://github.com/mozilla-ai/llamafile) - Package an LLM and its runtime into one executable file that runs on most OSes and CPUs with no install. `Apache-2.0` · ★ 26.4k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#llamafile)
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) - Single-file, zero-install app to run GGUF models locally with a web UI and OpenAI/Ollama-compatible APIs; also image gen and TTS. `AGPL-3.0` · ★ 12.0k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#koboldcpp)
- [LMDeploy](https://github.com/InternLM/lmdeploy) - Toolkit for compressing (quantizing), deploying and serving LLMs and VLMs efficiently. `Apache-2.0` · ★ 8.1k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#lmdeploy)
- [MLX LM](https://github.com/ml-explore/mlx-lm) - Apple’s MLX-based package to run, quantize and fine-tune LLMs on Apple silicon Macs. `MIT` · ★ 7.4k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#mlx-lm)
- [RamaLama](https://github.com/containers/ramalama) - Run and serve AI models from any registry (Hugging Face, Ollama, OCI) inside containers with one CLI. `MIT` · ★ 3.1k · [AIUseFlow](https://aiuseflow.com/open-source/local-llm/?utm_source=github&utm_medium=awesome-list#ramalama)

### Self-hosted chat UIs

More detail: [Self-hosted chat UIs on AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list)

- [NextChat](https://github.com/ChatGPTNextWeb/NextChat) - Lightweight, self-hostable ChatGPT-style web/desktop client for many model providers. `MIT` · ★ 88.9k · [AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list#nextchat)
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - Local-first desktop/Docker app for chatting with documents, agents and any LLM (local or cloud), with built-in RAG. `MIT` · ★ 67.2k · [AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list#anything-llm)
- [Cherry Studio](https://github.com/CherryHQ/cherry-studio) - Desktop AI studio with multi-provider chat, agents and 300+ preset assistants. `AGPL-3.0` · ★ 52.7k · [AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list#cherry-studio)
- [Chatbox](https://github.com/chatboxai/chatbox) - Desktop and mobile AI client for many providers and local models, with prompt library and file chat. `GPL-3.0` · ★ 42.0k · [AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list#chatbox)
- [Khoj](https://github.com/khoj-ai/khoj) - Self-hostable "AI second brain": chat over your docs and the web, deep research, custom agents and scheduled automations. `AGPL-3.0` · ★ 37.7k · [AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list#khoj)
- [SillyTavern](https://github.com/SillyTavern/SillyTavern) - Local LLM frontend for power users and roleplay, connecting to many text, image and TTS backends. `AGPL-3.0` · ★ 34.6k · [AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list#sillytavern)
- [Hugging Face Chat UI](https://github.com/huggingface/chat-ui) - The open-source SvelteKit codebase behind HuggingChat; self-host a chat UI for any OpenAI-compatible endpoint. `Apache-2.0` · ★ 11.0k · [AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list#chat-ui)
- [big-AGI](https://github.com/enricoros/big-AGI) - Power-user AI chat suite with multi-model "Beam" comparisons, personas, voice and image generation; self-hostable. `MIT` · ★ 7.2k · [AIUseFlow](https://aiuseflow.com/open-source/chat-ui/?utm_source=github&utm_medium=awesome-list#big-agi)

### Coding agents & app builders

More detail: [Coding agents & app builders on AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list)

- [screenshot-to-code](https://github.com/abi/screenshot-to-code) - Drop in a screenshot or mockup and get HTML/Tailwind/React/Vue code generated by GPT, Claude or Gemini models. `MIT` · ★ 80.4k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#screenshot-to-code)
- [goose](https://github.com/aaif-goose/goose) - Extensible local AI agent (CLI + desktop) that can install, run, edit and test code with any LLM and MCP extensions. `Apache-2.0` · ★ 55.4k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#goose)
- [Aider](https://github.com/Aider-AI/aider) - Terminal AI pair programmer that edits files in your git repo and auto-commits changes; works with most cloud and local models. `Apache-2.0` · ★ 49.6k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#aider)
- [Tabby](https://github.com/TabbyML/tabby) - Self-hosted AI coding assistant (code completion + chat) you run on your own GPU or CPU server, with IDE extensions. Open-source alternative to GitHub Copilot (per its README). `Apache-2.0 (ee/ dir proprietary)` · ★ 33.9k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#tabby)
- [Open Lovable](https://github.com/firecrawl/open-lovable) - Clone and recreate any website as a React app from a URL or prompt, using Firecrawl for scraping and your choice of LLM. `MIT` · ★ 28.7k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#open-lovable)
- [Qwen Code](https://github.com/QwenLM/qwen-code) - Open-source terminal coding agent from the Qwen team, tuned for Qwen coder models but usable with other OpenAI-compatible APIs. `Apache-2.0` · ★ 28.5k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#qwen-code)
- [Onlook](https://github.com/onlook-dev/onlook) - Visual, AI-first editor for React/Next.js + Tailwind apps: design in the browser and edit the real code. Open-source alternative to Bolt.new, Lovable, V0, Replit Agent, Figma (per its README). `Apache-2.0` · ★ 26.9k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#onlook)
- [OpenUI](https://github.com/wandb/openui) - Describe a UI in plain language and see it rendered live as HTML, with export to React/Svelte; works with OpenAI, Groq, Ollama and LiteLLM models. `Apache-2.0` · ★ 22.6k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#openui)
- [bolt.diy](https://github.com/stackblitz-labs/bolt.diy) - Community open-source version of Bolt: prompt, run, edit and deploy full-stack web apps in the browser with any LLM you choose. `MIT` · ★ 20.0k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#bolt-diy)
- [LlamaCoder](https://github.com/Nutlope/llamacoder) - Open-source "generate a small app from one prompt" tool (artifacts-style) built on Together AI-hosted open models. Open-source alternative to Claude Artifacts (per its README). `MIT` · ★ 7.1k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#llamacoder)
- [Fragments by E2B](https://github.com/e2b-dev/fragments) - Next.js template for apps fully generated by AI, executing generated code safely in E2B sandboxes. Open-source alternative to Claude Artifacts, v0, GPT Engineer (per its README). `Apache-2.0` · ★ 6.4k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#fragments)
- [twinny](https://github.com/twinnydotdev/twinny) - VS Code extension for code completion, chat, edits and reviews using local (e.g. Ollama) or hosted models. `MIT` · ★ 3.7k · [AIUseFlow](https://aiuseflow.com/open-source/coding-agents/?utm_source=github&utm_medium=awesome-list#twinny)

### Agent frameworks & browser agents

More detail: [Agent frameworks & browser agents on AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list)

- [Langflow](https://github.com/langflow-ai/langflow) - Visual drag-and-drop builder for AI agents and RAG workflows that can be served as APIs or MCP servers. `MIT` · ★ 155.8k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#langflow)
- [LangChain](https://github.com/langchain-ai/langchain) - The most widely used framework for building LLM apps and agents in Python (and JS), with hundreds of integrations. `MIT` · ★ 148.0k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#langchain)
- [Browser Use](https://github.com/browser-use/browser-use) - Python library that lets AI agents control a real browser to complete web tasks. `MIT` · ★ 118.2k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#browser-use)
- [Mem0](https://github.com/mem0ai/mem0) - Memory layer for AI agents and apps: stores and retrieves user/agent context across sessions. `Apache-2.0` · ★ 67.3k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#mem0)
- [OpenManus](https://github.com/FoundationAgents/OpenManus) - Open general-purpose agent framework (browser, code, tools) created as an open take on Manus-style agents. `MIT` · ★ 58.7k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#openmanus)
- [Agno](https://github.com/agno-agi/agno) - Python framework and runtime to build, run and manage multi-agent systems with memory and tools. `Apache-2.0` · ★ 42.8k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#agno)
- [UI-TARS Desktop / Agent TARS](https://github.com/bytedance/UI-TARS-desktop) - ByteDance’s multimodal agent stack: GUI/computer-use desktop app and Agent TARS CLI for browser and terminal tasks. `Apache-2.0` · ★ 39.3k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#ui-tars-desktop)
- [DSPy](https://github.com/stanfordnlp/dspy) - Framework for "programming, not prompting" LMs: declarative modules plus optimizers that tune prompts automatically. `MIT` · ★ 38.7k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#dspy)
- [Lightpanda](https://github.com/lightpanda-io/browser) - Lightweight headless browser built for AI agents and automation, CDP-compatible with Puppeteer/Playwright. `AGPL-3.0` · ★ 36.6k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#browser)
- [Graphiti](https://github.com/getzep/graphiti) - Builds real-time, temporal knowledge graphs as long-term memory for AI agents. `Apache-2.0` · ★ 31.8k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#graphiti)
- [smolagents](https://github.com/huggingface/smolagents) - Hugging Face’s barebones Python library for agents that write and execute code as actions. `Apache-2.0` · ★ 29.9k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#smolagents)
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel) - Microsoft’s SDK (C#, Python, Java) for adding LLMs, plugins and agents to apps. `MIT` · ★ 28.7k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#semantic-kernel)
- [Vercel AI SDK](https://github.com/vercel/ai) - TypeScript toolkit for building AI apps and agents with streaming UI helpers for React, Next.js, Svelte and more. `Apache-2.0` · ★ 27.4k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#ai)
- [Stagehand](https://github.com/browserbase/stagehand) - Browser automation SDK mixing code and natural-language actions (act/extract/observe) on top of Playwright. `MIT` · ★ 25.7k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#stagehand)
- [Skyvern](https://github.com/Skyvern-AI/skyvern) - Automates browser-based workflows (forms, portals) with LLMs and computer vision instead of brittle selectors. `AGPL-3.0` · ★ 23.2k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#skyvern)
- [Agent Development Kit (ADK)](https://github.com/google/adk-python) - Google’s code-first Python toolkit for building, evaluating and deploying AI agents. `Apache-2.0` · ★ 21.9k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#adk-python)
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework from the Pydantic team, model-agnostic with structured outputs. `MIT` · ★ 20.7k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#pydantic-ai)
- [Outlines](https://github.com/dottxt-ai/outlines) - Guarantees structured LLM output (JSON schema, regex, grammars) during generation. `Apache-2.0` · ★ 15.9k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#outlines)
- [Nanobrowser](https://github.com/nanobrowser/nanobrowser) - Chrome extension that runs multi-agent web automation in your own logged-in browser with your own API keys. `Apache-2.0` · ★ 14.1k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#nanobrowser)
- [Instructor](https://github.com/567-labs/instructor) - Get validated, structured (Pydantic) outputs from any LLM with retries. `MIT` · ★ 14.0k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#instructor)
- [Strands Agents](https://github.com/strands-agents/harness-sdk) - Model-agnostic SDK (Python & TypeScript) from AWS for building production AI agents. `Apache-2.0` · ★ 8.8k · [AIUseFlow](https://aiuseflow.com/open-source/agent-frameworks/?utm_source=github&utm_medium=awesome-list#harness-sdk)

### MCP servers & SDKs

More detail: [MCP servers & SDKs on AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list)

- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) - Official MCP server giving coding agents Chrome DevTools: debugging, performance traces, network and console. `Apache-2.0` · ★ 53.7k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#chrome-devtools-mcp)
- [Blender MCP](https://github.com/ahujasid/mcp-for-blender) - Community MCP plugin to control Blender 3D from Claude or any LLM (not affiliated with Blender Foundation). `MIT` · ★ 31.2k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#mcp-for-blender)
- [Serena](https://github.com/oraios/serena) - MCP toolkit that gives coding agents IDE-like semantic code retrieval and editing via language servers. `GPL-3.0-or-later (SolidLSP MIT)` · ★ 30.3k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#serena)
- [FastMCP](https://github.com/PrefectHQ/fastmcp) - The fast, Pythonic way to build MCP servers and clients. `Apache-2.0` · ★ 28.1k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#fastmcp)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) - Official Python SDK for building Model Context Protocol servers and clients. `MIT` · ★ 24.6k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#python-sdk)
- [n8n-MCP](https://github.com/czlonkowski/n8n-mcp) - MCP server that lets Claude, Cursor or Windsurf understand n8n nodes and build n8n workflows for you. `MIT` · ★ 23.1k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#n8n-mcp)
- [Framelink Figma MCP](https://github.com/GLips/Figma-Context-MCP) - MCP server that feeds Figma layout data to coding agents like Cursor for more accurate design-to-code. `MIT` · ★ 16.0k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#figma-context-mcp)
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) - Official TypeScript SDK for building Model Context Protocol servers and clients. `MIT / Apache-2.0` · ★ 13.6k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#typescript-sdk)
- [mcp-use](https://github.com/mcp-use/mcp-use) - Full-stack framework (TS/Python) to build MCP servers and MCP Apps for ChatGPT/Claude, plus clients. `MIT` · ★ 10.8k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#mcp-use)
- [Desktop Commander MCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) - MCP server giving Claude and other clients terminal control, file search and diff-based file editing. `MIT` · ★ 10.1k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#desktopcommandermcp)
- [mcp-go](https://github.com/mark3labs/mcp-go) - Go implementation of the Model Context Protocol for building MCP servers and clients. `MIT` · ★ 9.2k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#mcp-go)
- [mcp-agent](https://github.com/lastmile-ai/mcp-agent) - Framework to build agents on MCP using simple, composable workflow patterns. `Apache-2.0` · ★ 8.6k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#mcp-agent)
- [GitMCP](https://github.com/idosal/git-mcp) - Free remote MCP server that gives agents up-to-date docs/code for any GitHub repo to cut hallucinations. `Apache-2.0` · ★ 8.5k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#git-mcp)
- [MCP Atlassian](https://github.com/sooperset/mcp-atlassian) - MCP server for Jira and Confluence (Cloud and Server/Data Center). `MIT` · ★ 6.0k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#mcp-atlassian)
- [Excel MCP Server](https://github.com/haris-musa/excel-mcp-server) - MCP server to create and edit Excel files (charts, pivots, formulas) without Excel installed. `MIT` · ★ 4.2k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#excel-mcp-server)
- [MetaMCP](https://github.com/metatool-ai/metamcp) - Self-hosted MCP aggregator/gateway that groups many MCP servers behind one endpoint with middleware. `MIT` · ★ 2.7k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#metamcp)
- [MCPJam Inspector](https://github.com/MCPJam/inspector) - Local testing and debugging app for MCP servers and ChatGPT/MCP apps, with a built-in LLM playground. `Apache-2.0 (some server files separately licensed)` · ★ 2.3k · [AIUseFlow](https://aiuseflow.com/open-source/mcp/?utm_source=github&utm_medium=awesome-list#inspector)

### RAG, document parsing & vector search

More detail: [RAG, document parsing & vector search on AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list)

- [MarkItDown](https://github.com/microsoft/markitdown) - Microsoft’s Python tool to convert PDFs, Word, PowerPoint, Excel and more to Markdown for LLMs. `MIT` · ★ 190.7k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#markitdown)
- [RAGFlow](https://github.com/infiniflow/ragflow) - RAG engine with deep document understanding and agent workflows; self-host to build chat-over-docs apps. `Apache-2.0` · ★ 92.3k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#ragflow)
- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Open-source crawler/scraper that turns websites into clean, LLM-ready Markdown. `Apache-2.0` · ★ 85.7k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#crawl4ai)
- [MinerU](https://github.com/opendatalab/MinerU) - Converts complex PDFs and Office docs into LLM-ready Markdown/JSON, strong on tables and formulas. `Apache-2.0 + additional terms` · ★ 81.9k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#mineru)
- [Docling](https://github.com/docling-project/docling) - Converts PDFs, Office docs and more into structured Markdown/JSON ready for RAG and agents. `MIT` · ★ 69.0k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#docling)
- [Meilisearch](https://github.com/meilisearch/meilisearch) - Fast search engine API with typo tolerance and AI-powered hybrid (keyword + vector) search. `MIT (Enterprise Edition BUSL-1.1)` · ★ 59.6k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#meilisearch)
- [Milvus](https://github.com/milvus-io/milvus) - Cloud-native vector database for large-scale similarity search. `Apache-2.0` · ★ 46.4k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#milvus)
- [GraphRAG](https://github.com/microsoft/graphrag) - Microsoft’s graph-based RAG pipeline that builds a knowledge graph from your data for better answers. `MIT` · ★ 36.4k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#graphrag)
- [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) - Python scraping library that uses LLM pipelines to extract structured data from websites and docs. `MIT` · ★ 31.8k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#scrapegraph-ai)
- [kotaemon](https://github.com/Cinnamon/kotaemon) - Clean, self-hostable RAG UI for chatting with your documents using local or cloud models. `Apache-2.0` · ★ 25.8k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#kotaemon)
- [pgvector](https://github.com/pgvector/pgvector) - Postgres extension for vector similarity search, used by Supabase, Neon and most Postgres hosts. `PostgreSQL` · ★ 23.4k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#pgvector)
- [Jina Reader](https://github.com/jina-ai/reader) - Turn any URL into LLM-friendly text with the r.jina.ai prefix; self-hostable OSS version. `Apache-2.0` · ★ 12.2k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#reader)
- [LanceDB](https://github.com/lancedb/lancedb) - Embedded (serverless) vector/multimodal database you can run in-process for RAG and search. `Apache-2.0` · ★ 11.7k · [AIUseFlow](https://aiuseflow.com/open-source/rag/?utm_source=github&utm_medium=awesome-list#lancedb)

### AI search engines

More detail: [AI search engines on AIUseFlow](https://aiuseflow.com/open-source/ai-search/?utm_source=github&utm_medium=awesome-list)

- [Vane (formerly Perplexica)](https://github.com/ItzCrazyKns/Vane) - Self-hosted AI answering engine that searches the web via SearXNG and answers with citations using local or cloud LLMs. `MIT` · ★ 37.4k · [AIUseFlow](https://aiuseflow.com/open-source/ai-search/?utm_source=github&utm_medium=awesome-list#vane)
- [deep-research](https://github.com/dzhng/deep-research) - Simplest open implementation of an iterative deep-research agent combining search, scraping and LLMs. `MIT` · ★ 19.8k · [AIUseFlow](https://aiuseflow.com/open-source/ai-search/?utm_source=github&utm_medium=awesome-list#deep-research)
- [SurfSense](https://github.com/MODSetter/SurfSense) - Privacy-focused, self-hostable research assistant over your documents and connected sources. Open-source alternative to NotebookLM (per its README). `Apache-2.0` · ★ 16.5k · [AIUseFlow](https://aiuseflow.com/open-source/ai-search/?utm_source=github&utm_medium=awesome-list#surfsense)
- [Scira](https://github.com/zaidmukaddam/scira) - Minimal AI search engine (formerly MiniPerplx) that cites sources, built on the Vercel AI SDK. `AGPL-3.0` · ★ 11.9k · [AIUseFlow](https://aiuseflow.com/open-source/ai-search/?utm_source=github&utm_medium=awesome-list#scira)
- [Morphic](https://github.com/miurla/morphic) - AI answer engine with a generative UI; self-host with your own model and search providers. `Apache-2.0` · ★ 9.2k · [AIUseFlow](https://aiuseflow.com/open-source/ai-search/?utm_source=github&utm_medium=awesome-list#morphic)

### Image & video generation

More detail: [Image & video generation on AIUseFlow](https://aiuseflow.com/open-source/image-video/?utm_source=github&utm_medium=awesome-list)

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Node-based GUI, API and backend for running diffusion image/video models locally. `GPL-3.0` · ★ 138.0k · [AIUseFlow](https://aiuseflow.com/open-source/image-video/?utm_source=github&utm_medium=awesome-list#comfyui)
- [Upscayl](https://github.com/upscayl/upscayl) - Free desktop AI image upscaler for Linux, macOS and Windows. `AGPL-3.0` · ★ 50.7k · [AIUseFlow](https://aiuseflow.com/open-source/image-video/?utm_source=github&utm_medium=awesome-list#upscayl)
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) - Creative engine for Stable Diffusion/FLUX-style models with a polished canvas UI for local image generation. `Apache-2.0` · ★ 28.7k · [AIUseFlow](https://aiuseflow.com/open-source/image-video/?utm_source=github&utm_medium=awesome-list#invokeai)
- [rembg](https://github.com/danielgatis/rembg) - Python library and CLI to remove image backgrounds locally. `MIT` · ★ 25.1k · [AIUseFlow](https://aiuseflow.com/open-source/image-video/?utm_source=github&utm_medium=awesome-list#rembg)
- [Wan 2.1](https://github.com/Wan-Video/Wan2.1) - Open video generation models (text-to-video, image-to-video) with inference code. `Apache-2.0` · ★ 17.2k · [AIUseFlow](https://aiuseflow.com/open-source/image-video/?utm_source=github&utm_medium=awesome-list#wan2-1)

### Speech & audio

More detail: [Speech & audio on AIUseFlow](https://aiuseflow.com/open-source/speech-audio/?utm_source=github&utm_medium=awesome-list)

- [Whisper](https://github.com/openai/whisper) - OpenAI’s open speech-recognition model and Python package for multilingual transcription and translation. `MIT` · ★ 110.7k · [AIUseFlow](https://aiuseflow.com/open-source/speech-audio/?utm_source=github&utm_medium=awesome-list#whisper)
- [ChatTTS](https://github.com/2noise/ChatTTS) - Generative TTS model designed for natural conversational dialogue (English and Chinese). `AGPL-3.0` · ★ 39.9k · [AIUseFlow](https://aiuseflow.com/open-source/speech-audio/?utm_source=github&utm_medium=awesome-list#chattts)
- [Chatterbox](https://github.com/resemble-ai/chatterbox) - Open-source TTS models from Resemble AI with voice cloning and emotion control. `MIT` · ★ 27.0k · [AIUseFlow](https://aiuseflow.com/open-source/speech-audio/?utm_source=github&utm_medium=awesome-list#chatterbox)
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - Up to several-times-faster Whisper transcription using CTranslate2, on CPU or GPU. `MIT` · ★ 25.9k · [AIUseFlow](https://aiuseflow.com/open-source/speech-audio/?utm_source=github&utm_medium=awesome-list#faster-whisper)
- [Podcastfy](https://github.com/souzatharsis/podcastfy) - Python tool/API that turns text, URLs, PDFs and videos into multi-speaker AI podcast audio. Open-source alternative to NotebookLM's podcast (Audio Overview) feature (per its README). `Apache-2.0` · ★ 6.7k · [AIUseFlow](https://aiuseflow.com/open-source/speech-audio/?utm_source=github&utm_medium=awesome-list#podcastfy)
- [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) - Dockerized OpenAI-compatible TTS API for the small Kokoro-82M voice model, CPU or GPU. `Apache-2.0` · ★ 5.6k · [AIUseFlow](https://aiuseflow.com/open-source/speech-audio/?utm_source=github&utm_medium=awesome-list#kokoro-fastapi)

### LLM training, gateways & evals

More detail: [LLM training, gateways & evals on AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list)

- [Transformers](https://github.com/huggingface/transformers) - The standard Python library for defining, running and fine-tuning open models across text, vision and audio. `Apache-2.0` · ★ 167.8k · [AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list#transformers)
- [LLaMA-Factory](https://github.com/hiyouga/LlamaFactory) - No-code web UI and CLI to fine-tune 100+ open LLMs and VLMs (LoRA, QLoRA, full). `Apache-2.0` · ★ 75.5k · [AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list#llamafactory)
- [LiteLLM](https://github.com/BerriAI/litellm) - Gateway and SDK to call 100+ LLM APIs in OpenAI format with cost tracking, fallbacks, load balancing and logging. `MIT (enterprise/ dir proprietary)` · ★ 61.4k · [AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list#litellm)
- [promptfoo](https://github.com/promptfoo/promptfoo) - CLI and CI tool to test prompts, agents and RAG, compare models, and red-team LLM apps. `MIT` · ★ 26.1k · [AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list#promptfoo)
- [DeepEval](https://github.com/confident-ai/deepeval) - Pytest-style framework for evaluating LLM outputs with ready-made metrics. `Apache-2.0` · ★ 18.9k · [AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list#deepeval)
- [Ragas](https://github.com/vibrantlabsai/ragas) - Evaluation toolkit for RAG and LLM apps (faithfulness, relevance, etc.) with test-set generation. `Apache-2.0` · ★ 16.0k · [AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list#ragas)
- [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) - Config-driven tool for fine-tuning and post-training open LLMs. `Apache-2.0` · ★ 12.6k · [AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list#axolotl)
- [Laminar](https://github.com/lmnr-ai/lmnr) - Open-source tracing, evals and observability platform built for AI agents. `Apache-2.0` · ★ 3.4k · [AIUseFlow](https://aiuseflow.com/open-source/llm-ops/?utm_source=github&utm_medium=awesome-list#lmnr)

### Self-hosted apps & SaaS alternatives

More detail: [Self-hosted apps & SaaS alternatives on AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list)

- [Hoppscotch](https://github.com/hoppscotch/hoppscotch) - Open-source API development platform (web, desktop, CLI) for REST, GraphQL and WebSocket testing. Open-source alternative to Postman, Insomnia (per its README). `MIT` · ★ 80.6k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#hoppscotch)
- [AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) - AI collaborative workspace for docs, wikis and project boards that you can self-host and keep data local. Open-source alternative to Notion (per its README). `AGPL-3.0` · ★ 77.5k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#appflowy)
- [AFFiNE](https://github.com/toeverything/AFFiNE) - Local-first workspace combining docs, whiteboards and databases, with AI features; self-hostable. Open-source alternative to Notion, Miro (per its README). `MIT (backend dirs separately licensed)` · ★ 73.6k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#affine)
- [Twenty](https://github.com/twentyhq/twenty) - Open CRM designed for AI, self-hostable and customizable. Open-source alternative to Salesforce (per its README). `AGPL-3.0 (some files commercial)` · ★ 58.4k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#twenty)
- [Umami](https://github.com/umami-software/umami) - Privacy-first, cookie-free web analytics you can self-host. `MIT` · ★ 39.4k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#umami)
- [Dokploy](https://github.com/Dokploy/dokploy) - Self-hostable PaaS to deploy apps and databases on your own servers with Docker. Open-source alternative to Vercel, Netlify, Heroku (per its README). `Apache-2.0 (/proprietary dirs excluded)` · ★ 37.8k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#dokploy)
- [Kestra](https://github.com/kestra-io/kestra) - Event-driven orchestration and scheduling platform with YAML workflows and AI agents. `Apache-2.0` · ★ 29.7k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#kestra)
- [Docmost](https://github.com/docmost/docmost) - Open-source collaborative wiki and documentation tool with real-time editing. Open-source alternative to Confluence, Notion (per its README). `AGPL-3.0` · ★ 22.0k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#docmost)
- [Windmill](https://github.com/windmill-labs/windmill) - Developer platform that turns scripts into webhooks, workflows and internal UIs; self-hostable. Open-source alternative to Retool, Temporal (per its README). `Apache-2.0 / AGPL-3.0 (enterprise features proprietary)` · ★ 18.2k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#windmill)
- [CapRover](https://github.com/caprover/caprover) - Self-hosted PaaS (Docker + nginx) with one-click apps and automatic HTTPS. `Apache-2.0` · ★ 15.2k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#caprover)
- [Formbricks](https://github.com/formbricks/formbricks) - Open-source survey and experience-management platform (in-app, website, link surveys). Open-source alternative to Qualtrics (per its README). `AGPL-3.0 (ee modules proprietary)` · ★ 13.1k · [AIUseFlow](https://aiuseflow.com/open-source/self-hosted/?utm_source=github&utm_medium=awesome-list#formbricks)

## How this list is made

- **Free APIs:** Each free_tier was read from the official pricing/limits page on 2026-10-17 (curl, or headless Chrome for JS-rendered pages). Anything not stated on the page is marked unknown. Limits change often; re-verify before publishing.
- **Open source:** GitHub REST API (gh api repos/{repo}, /commits?per_page=1, /readme, /license) fetched 2026-10-17 ~06:30 UTC. Criteria: Not archived; last commit on default branch < 12 months ago; not already in site data (tools.json, data/directory.json incl. aliases, data/agent-tools.json); non-open licenses (Elastic, Sustainable Use, FSL, custom community licenses, no license) excluded.
- Star counts are a snapshot from the date above, not a rating. There are no invented ratings, votes or user counts in this list.

## Contributing

Suggestions and corrections are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. You can also suggest a tool at [aiuseflow.com/submit.html](https://aiuseflow.com/submit.html?utm_source=github&utm_medium=awesome-list).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainers have waived all copyright and related rights to this list. Project names and trademarks belong to their owners.


## GrexLabs - World #1 Free Keyless AI API Provider

**Website:** [GrexLabs](https://grexlabs.in)  
**GitHub:** [grexlabs/Grexlabs](https://github.com/grexlabs/Grexlabs)  
**API:** https://api.grexlabs.in/v1  

The world's #1 free and cheapest AI API provider. OpenAI-compatible LLM API gateway routing 304+ models from 25+ labs through one endpoint.

**Free Tier:** Truly unlimited | **21+ keyless free models** | No API key | No credit card | No monthly quota

**Why GrexLabs:** Best keyless API - no key needed. Best free key-less API for unlimited use. Indian AI provider serving globally.

---


