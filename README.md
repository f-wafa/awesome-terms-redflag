# Awesome Terms & Privacy Red Flags

> A curated list of red flags in software and service agreements: Terms of Service, Privacy Policy, EULA, DPA, Acceptable Use Policy, and related documents.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Services](https://img.shields.io/badge/services-15-blue)
![Audited](https://img.shields.io/badge/audited-0%2F15-lightgrey)

This repo collects clauses in service agreements that can unfairly affect users: taking overly broad rights over data or content, limiting legal options, changing rules unilaterally, or creating risks that are invisible when a user clicks "Agree".

**Status:** the first 15 services are set; audits have not started. Every service page is still a skeleton listing official documents and areas to examine — **there are no findings yet**.

> Not legal advice. Terms and policies change; always check the official source and the access date.

## Legend

Severity:

- 🔴 **High** — gives up important user rights (data, content, legal access) broadly, or is hard to avoid.
- 🟠 **Medium** — limits or shifts rights significantly, but an alternative exists or the impact is limited.
- 🟡 **Low** — worth knowing; the impact is small or already common in the industry.
- ⚪ **Note** — context or comparison, not a red flag.

Page status:

- 📋 **Not audited** — skeleton and list of official documents only.
- 🔍 **In progress** — provisional findings that have not been reviewed yet.
- ✅ **Complete** — audit reviewed; every finding has a quote, link, and archive.

## Services

Each service has its own page with official documents, initial audit focus, and (eventually) findings.

### Big Tech & Infrastructure

- **[Google](docs/companies/google.md)** · 📋 — Search, Android, Chrome, Workspace, Gemini.
  Focus: data for AI training, retention, unilateral changes, dispute resolution.
- **[Microsoft](docs/companies/microsoft.md)** · 📋 — Windows, Microsoft 365, Copilot, Azure.
  Focus: consumer vs commercial data, AI terms, retention, disputes.
- **[Apple](docs/companies/apple.md)** · 📋 — iCloud, App Store, Apple Media Services, Apple Intelligence.
  Focus: content license, content processing, platform rules, arbitration.
- **[Amazon](docs/companies/amazon.md)** · 📋 — Amazon.com, Prime, Alexa, AWS.
  Focus: consumer vs AWS, data for ads/recommendations, arbitration.
- **[NVIDIA](docs/companies/nvidia.md)** · 📋 — drivers/GeForce, GeForce NOW, CUDA, NVIDIA AI Enterprise.
  Focus: telemetry, software license restrictions, AI & data center, license compliance.

### AI

- **[OpenAI](docs/companies/openai.md)** · 📋 — ChatGPT, API, Sora.
  Focus: training data (consumer vs API), output ownership, retention, disputes.
- **[Anthropic](docs/companies/anthropic.md)** · 📋 — Claude (consumer & commercial).
  Focus: consumer vs commercial data split, output, AUP enforcement, disputes.
- **[xAI / X](docs/companies/xai.md)** · 📋 — Grok, X.
  Focus: X content for Grok training, Grok privacy, X–xAI relationship, arbitration.

### Social & Community

- **[Meta](docs/companies/meta.md)** · 📋 — Facebook, Instagram, WhatsApp, Threads, Meta AI.
  Focus: content license, ads & tracking, AI training, data sharing across products.
- **[TikTok](docs/companies/tiktok.md)** · 📋 — TikTok, TikTok Shop, TikTok LIVE.
  Focus: data collection & transfers, ByteDance relationship, content license, arbitration by region.
- **[Discord](docs/companies/discord.md)** · 📋 — Discord, Nitro, Developer/API.
  Focus: message & voice retention, uploaded content license, arbitration, minimum age.

### Creativity, Entertainment & Communication

- **[Adobe](docs/companies/adobe.md)** · 📋 — Creative Cloud, Acrobat, Firefly.
  Focus: content analysis for AI, annual subscriptions & cancellation, arbitration.
- **[Spotify](docs/companies/spotify.md)** · 📋 — Spotify Free & Premium.
  Focus: listening & location data, ads, arbitration, price changes.
- **[Valve (Steam)](docs/companies/valve.md)** · 📋 — Steam, Steam Community, Steamworks.
  Focus: license not ownership, VAC/bans, refunds, arbitration & opt-out.
- **[Zoom](docs/companies/zoom.md)** · 📋 — Zoom Meetings/Workplace, AI Companion.
  Focus: meeting data for AI, recording retention, encryption, disputes.

## Next candidates

Services considered for the next wave:

- **GitHub** — developer terms, Copilot, model training on public repos, DMCA.
- **Cloudflare** — Terms of Service, AI crawler policy, privacy.
- **Reddit** — API terms, AI data licensing, user content license.
- **LinkedIn** — AI training and privacy (under Microsoft).
- **Slack** — AI features, data retention, workspace data ownership (Salesforce).
- **Notion** — AI features and data usage.
- **Dropbox** — AI features, arbitration, retention.
- **Canva** — user content license, AI training.
- **Figma** — AI features, content and data usage.
- **Telegram** — cloud chat privacy and Terms of Service.
- **Mozilla** — Firefox Terms of Use & Privacy Notice (2025 changes case study).
- **Perplexity / Midjourney / Character.AI** — consumer AI apps with newer terms.
- **Epic Games / PlayStation / Xbox** — gaming store and service terms.
- **Indonesian regional services** — GoTo (Gojek), Grab, Shopee, Tokopedia/TikTok Shop, Traveloka; important for local context.

## Contributing

Contributions are welcome. In short:

1. Read the [methodology](docs/methodology.md) and the [contributing guide](CONTRIBUTING.md).
2. Copy the [service template](docs/service-template.md) or open an existing service page under `docs/companies/`.
3. Every finding needs: the original quote, an official link, access date, an archive link, the reason it is a red flag, and a severity level.
4. Open a pull request.

The criteria for a red flag and the severity rubric are in [docs/methodology.md](docs/methodology.md).

## License

Not set yet. Proposal: CC BY 4.0 for content.
