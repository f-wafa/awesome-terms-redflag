# Awesome Terms & Privacy Red Flags

> A curated list of red flags in the agreements we accept: Terms of Service, Privacy Policy, EULA, DPA, Acceptable Use Policy, and other documents that govern software and online services.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Services](https://img.shields.io/badge/services-15-blue)
![Audited](https://img.shields.io/badge/audited-0%2F15-lightgrey)

Every day we click "Agree" on documents we never read. This list reads them, quotes the clauses that matter, and explains what they mean for users: overly broad licences over content, data used to train AI, legal options signed away, rules changed unilaterally, and other terms that deserve a second look.

**Status:** the first 15 services are set; audits have not started. Every service page lists its official documents and what will be examined — **there are no findings yet**.

> Not legal advice. Terms change; each finding records the date it was checked and links to an archived copy.

## Contents

- [What counts as a red flag](#what-counts-as-a-red-flag)
- [What we audit](#what-we-audit)
- [Severity and status](#severity-and-status)
- [Services](#services)
- [What a finding looks like](#what-a-finding-looks-like)
- [Next candidates](#next-candidates)
- [Related resources](#related-resources)
- [Contributing](#contributing)
- [License](#license)

## What counts as a red flag

A clause is listed when it is **explicit** in an official document, **has a real impact** on users, and is **disproportionate or unexpected** for the service. Typical forms:

- a licence over user content broader than the service needs;
- user data used to train AI models by default, with no clear opt-out;
- terms, prices, or features changed unilaterally with little notice;
- mandatory arbitration and class action waivers that limit legal options;
- mass scanning of private content, or data shared with affiliates and third parties without a clear reason;
- restrictions on software, output, or purchased content that are easy to miss.

Strict-looking clauses are not automatically red flags. Licences needed for the service to function, security measures, and legal obligations are recorded as notes, not findings. Full criteria and the severity rubric: [docs/methodology.md](docs/methodology.md).

## What we audit

Not just Terms of Service. Depending on the service, an audit covers:

| Document | What it usually governs |
|---|---|
| Terms of Service / Terms of Use | the core contract: accounts, acceptable use, liability, disputes |
| Privacy Policy / Privacy Statement | what data is collected, why, for how long, and who it is shared with |
| EULA / Software License Agreement | licence rights and restrictions for installed software |
| Data Processing Addendum (DPA) | how business and API data is processed on the customer's behalf |
| Acceptable Use Policy | what users may not do, and how it is enforced |
| Additional / Service-Specific Terms | rules for individual products, regions, or account tiers |
| Subscription & Refund Terms | billing, renewal, cancellation, refunds |
| Developer / API Terms | rules for bots, apps, and integrations built on the service |

Each service page lists the exact documents in scope, including consumer vs business terms and regional versions.

## Severity and status

**Severity**

| Level | Meaning |
|---|---|
| 🔴 **High** | gives up important user rights (data, content, legal access) broadly, or is hard to avoid |
| 🟠 **Medium** | limits or shifts rights significantly, but an alternative exists or the impact is limited |
| 🟡 **Low** | worth knowing; the impact is small or already common in the industry |
| ⚪ **Note** | context or comparison, not a red flag |

**Page status**

| Status | Meaning |
|---|---|
| 📋 **Not audited** | skeleton and list of official documents only |
| 🔍 **In progress** | provisional findings that have not been reviewed yet |
| ✅ **Complete** | audit reviewed; every finding has a quote, link, and archive |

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

## What a finding looks like

Every finding follows the same format so it can be checked:

> ### RF-001 — Short, descriptive title
>
> - **Severity:** 🔴 High
> - **Category:** AI & Model Training
> - **Document & section:** Terms of Service — "Section X"
> - **Original quote:** "..."
> - **Why this is a red flag:** ...
> - **Impact:** ...
> - **Who is affected:** ...
> - **Mitigation / notes:** ...
> - **Accessed:** YYYY-MM-DD
> - **Archive:** Wayback Machine link or local copy

The full template is in [docs/service-template.md](docs/service-template.md).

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

## Related resources

- [ToS;DR](https://tosdr.org) — community ratings of terms of service and privacy policies.
- [Privacy Guides](https://www.privacyguides.org) — practical privacy recommendations and tool comparisons.

## Contributing

Contributions are welcome. In short:

1. Read the [methodology](docs/methodology.md) and the [contributing guide](CONTRIBUTING.md).
2. Copy the [service template](docs/service-template.md) or open an existing service page under `docs/companies/`.
3. Every finding needs: the original quote, an official link, access date, an archive link, the reason it is a red flag, and a severity level.
4. Open a pull request.

## License

Not set yet. Proposal: CC BY 4.0 for content.
