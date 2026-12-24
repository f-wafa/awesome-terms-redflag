![Built with AI assistance](https://img.shields.io/badge/%F0%9F%A4%96-Built%20with%20AI%20assistance-121214?style=flat-square&labelColor=f0a03c)

# Awesome Terms & Privacy Red Flags

> A curated list of red flags in the agreements we accept: Terms of Service, Privacy Policy, EULA, DPA, Acceptable Use Policy, and other documents that govern software and online services.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Services](https://img.shields.io/badge/services-15-blue)
![AI-audited](https://img.shields.io/badge/AI--audited-15%2F15-orange)
![Human review](https://img.shields.io/badge/human%20review-pending-yellow)

Every day we click "Agree" on documents we never read. This list reads them, quotes the clauses that matter, and explains what they mean for users: overly broad licences over content, data used to train AI, legal options signed away, rules changed unilaterally, and other terms that deserve a second look.

## Project status

> **Early stage — AI-audited, pending human review.**
>
> All 15 services now have a first audit pass, but this is an **early-stage project**. The findings were produced with **AI assistance** and have **not yet been fully verified by a human reviewer**. They can contain mistakes, outdated quotes, missed context, or severity calls that a human would grade differently. Manual audits by humans will be carried out **periodically** to check each page; until then every page is marked 🤖 **AI-audited — pending human review** and the status is not final.
>
> **Not legal advice.** Terms change frequently. Every finding records the date it was checked, quotes the original clause, and links to an archived copy where available — always confirm against the official document before relying on a finding.

## Contents

- [Project status](#project-status)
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

Each service page lists the exact documents in scope, including consumer vs business terms and regional versions. This first pass is not exhaustive: it focuses on the main consumer-facing documents for each service, with 2–4 findings per service, and notes what was left out.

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
| 🔍 **In progress** | draft findings not yet ready for review |
| 🤖 **AI-audited** | first-pass findings produced with AI assistance; **pending human review** |
| ✅ **Complete** | a human has reviewed the page; every finding has a quote, official link, and archive where available |

Manual human review is planned periodically. A page moves from 🤖 to ✅ only after a person re-checks the quotes, links, versions, and severity ratings. The reviewer's name and date are recorded in the page's audit history.

## Services

Each service has its own page with the official documents in scope, findings, notes, and audit history. All 15 pages are currently 🤖 **AI-audited — pending human review**.

### Big Tech & Infrastructure

- **[Google](docs/companies/google.md)** · 🤖 AI-audited · 2 findings — Search, Android, Chrome, Gemini apps, Gemini API.
- **[Microsoft](docs/companies/microsoft.md)** · 🤖 AI-audited · 4 findings — Windows, Microsoft 365 consumer, Copilot, Bing, Xbox.
- **[Apple](docs/companies/apple.md)** · 🤖 AI-audited · 4 findings — iCloud, Apple Media Services, Applebot & AI models.
- **[Amazon](docs/companies/amazon.md)** · 🤖 AI-audited · 3 findings — Amazon.com, Prime, Alexa, devices.
- **[NVIDIA](docs/companies/nvidia.md)** · 🤖 AI-audited · 4 findings — GeForce NOW, NVIDIA software licence, CUDA, AI/AV data.

### AI

- **[OpenAI](docs/companies/openai.md)** · 🤖 AI-audited · 3 findings — ChatGPT, DALL·E, general services.
- **[Anthropic](docs/companies/anthropic.md)** · 🤖 AI-audited · 4 findings — Claude consumer, Usage Policy, commercial terms.
- **[X (Twitter) / xAI](docs/companies/xai.md)** · 🤖 AI-audited · 4 findings — X posts, Grok, SpaceXSI terms.

### Social & Community

- **[Meta](docs/companies/meta.md)** · 🤖 AI-audited · 3 findings — Facebook, Threads, Meta AI, WhatsApp.
- **[TikTok](docs/companies/tiktok.md)** · 🤖 AI-audited · 3 findings — TikTok rest-of-world terms and privacy policy.
- **[Discord](docs/companies/discord.md)** · 🤖 AI-audited · 3 findings — Discord servers, messages, content, privacy.

### Creativity, Entertainment & Communication

- **[Adobe](docs/companies/adobe.md)** · 🤖 AI-audited · 3 findings — Creative Cloud, Acrobat, subscriptions, cloud content.
- **[Spotify](docs/companies/spotify.md)** · 🤖 AI-audited · 4 findings — Free & Premium, user content, privacy, AI.
- **[Valve (Steam)](docs/companies/valve.md)** · 🤖 AI-audited · 4 findings — Steam, Community, Workshop, subscriptions.
- **[Zoom](docs/companies/zoom.md)** · 🤖 AI-audited · 4 findings — Meetings, Workplace, AI features, subscriptions.

Known gaps from this pass (see each page's Scope and Notes):

- **Meta:** Instagram Terms of Use could not be loaded or archived on the audit date and were not audited.
- **Business / enterprise terms** (Google Workspace and Cloud, Microsoft Product Terms, AWS, Anthropic Commercial/DPA, OpenAI DPA, Adobe enterprise) are listed for context only or left for a later pass.
- **Regional versions** (EU/UK/EEA, US state supplements, India, etc.) were not audited systematically; the main global English or U.S. pages were used.
- Some pages have no Wayback snapshot for their current version; this is noted on the page with the closest snapshot or live link.

## What a finding looks like

Every finding follows the same format so it can be checked:

> ### RF-001 — Short, descriptive title
>
> - **Severity:** 🔴 High
> - **Category:** AI & Model Training
> - **Document & section:** Terms of Service — "Section X"
> - **Original quote:** "..."
> - **Translation (unofficial):** plain-English explanation (this repo is English-only; quotes stay in their original language)
> - **Why this is a red flag:** ...
> - **Impact:** ...
> - **Who is affected:** ...
> - **Mitigation / notes:** ...
> - **Accessed:** YYYY-MM-DD
> - **Archive:** Wayback Machine link or a note explaining why none is available

The field names, severity levels, and categories are defined in [docs/methodology.md](docs/methodology.md). The full page template is in [docs/service-template.md](docs/service-template.md).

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

Contributions are welcome, especially **human review** of the current AI-assisted findings. In short:

1. Read the [methodology](docs/methodology.md) and the [contributing guide](CONTRIBUTING.md).
2. Copy the [service template](docs/service-template.md) or open an existing service page under `docs/companies/`.
3. Every finding needs: the original quote, an official link, access date, an archive link where available, the reason it is a red flag, and a severity level.
4. To review an AI-audited page, verify the quote against the official document, check the version date, confirm the archive link, and reconsider the severity; then update the page status and audit history.
5. Open a pull request.

## License

[MIT](LICENSE) © 2026 Faiz.

The audit text is provided for information only and is not legal advice.
