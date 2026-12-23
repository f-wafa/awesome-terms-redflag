# Google

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Consumer Google services: Search, Android, Chrome, Gmail, Google Drive, Google Photos, YouTube.
- Gemini apps (consumer) and the Gemini API / Google AI Studio (developer).
- Google Workspace and Google Cloud are governed by separate business terms and are **not** covered in depth in this pass.
- Region / version: global English documents as displayed on 2026-12-23; EEA, Switzerland and UK exceptions are noted where relevant.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Google Terms of Service | [policies.google.com/terms](https://policies.google.com/terms) | Effective July 30, 2026 | 2026-12-23 | 🤖 AI-audited |
| Google Privacy Policy | [policies.google.com/privacy](https://policies.google.com/privacy) | Effective December 10, 2026 | 2026-12-23 | 🤖 AI-audited |
| Gemini API Additional Terms of Service | [ai.google.dev/gemini-api/terms](https://ai.google.dev/gemini-api/terms) | Effective March 23, 2026 | 2026-12-23 | 🤖 AI-audited |

> Note: Google publishes service-specific and regional versions (for example, the [Service-Specific Terms](https://policies.google.com/terms/service-specific), [Google Workspace Terms](https://workspace.google.com/terms/premier_terms/) and [Google Cloud terms](https://cloud.google.com/terms)). They were not audited in this pass and can change the rules for individual products or account types.

## Findings

### RF-001 — Free Gemini API and AI Studio content is used to improve Google products and may be read by human reviewers

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** Gemini API Additional Terms of Service — "How Google Uses Your Data"
- **Original quote:**
  > "When you use Unpaid Services, including, for example, Google AI Studio and the unpaid quota on Gemini API, Google uses the content you submit to the Services and any generated responses to provide, improve, and develop Google products and services and machine learning technologies, including Google's enterprise features, products, and services, consistent with our Privacy Policy. To help with quality and improve our products, human reviewers may read, annotate, and process your API input and output."
- **Translation (unofficial):** Original is in English. In plain terms: on the free tier of AI Studio and the Gemini API, Google can use your prompts and the model's answers to improve its products and machine-learning technology, and human reviewers may read them.
- **Why this is a red flag:** The free tier is presented as a developer tool, but it doubles as a source of training and product-improvement data. The stated purpose reaches "Google's enterprise features, products, and services", and human review covers API input **and** output. There is no opt-out for this use while staying on the unpaid tier — the only alternative offered is to move to a Paid Service.
- **Impact:** Prompts, uploaded files, cached content and generated responses can be used to improve Google products and viewed by reviewers. Users who paste customer data, code or personal information into the free tier lose control over that data.
- **Who is affected:** Developers, students and hobbyists using the unpaid Gemini API quota or the free Google AI Studio. Users in the EEA, Switzerland and the UK are excluded from this specific rule (see notes).
- **Mitigation / notes:**
  - Paid Services do not use prompts or responses to improve products: "When you use Paid Services, including, for example, the paid quota of the Gemini API, Google doesn't use your prompts (including associated system instructions, cached content, and files such as images, videos, or documents) or responses to improve our products".
  - For users in the EEA, Switzerland and the UK the terms say: "If you're in the European Economic Area, Switzerland, or the United Kingdom, the terms under 'How Google uses Your Data' in 'Paid Services' apply to all Services, including Google AI Studio and unpaid quota in the Gemini API, even though they are offered free of charge."
  - The terms themselves warn: "Do not submit sensitive, confidential, or personal information to the Unpaid Services."
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-11-02)](https://web.archive.org/web/20261102111737/https://ai.google.dev/gemini-api/terms)

### RF-002 — Public web data is collected to train Google's AI models and build Gemini

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** Google Privacy Policy — "Why Google collects data" → "publicly accessible sources"
- **Original quote:**
  > "For example, we may collect information that's publicly available online or from other public sources to help train Google's AI models and build products and features like Google Translate, Gemini Apps, and Cloud AI capabilities."
- **Translation (unofficial):** Original is in English. In plain terms: Google may take information that is available online or from other public sources and use it to train its AI models and build products such as Google Translate, Gemini Apps and Cloud AI.
- **Why this is a red flag:** Data collected from the public web is used beyond operating the service a person signed up for. It trains foundation models that power separate products, and it is not limited to content posted inside Google. The Privacy Policy states this use without a dedicated account-level opt-out for model training.
- **Impact:** Published web pages, posts and other public material — and information about people mentioned in them — can be processed to train Google models. This matters for publishers, public figures and people who never signed up for a Google account.
- **Who is affected:** Anyone whose information appears in publicly accessible sources, including website owners, authors, business owners and non-users.
- **Mitigation / notes:**
  - This clause covers publicly accessible sources, not private content from Gmail, Drive or Photos; the policy elsewhere says private content is not used for ads and describes account controls.
  - Site owners can signal crawler preferences with `robots.txt`; Google also offers AI-related publisher controls and data-rights processes that were outside the scope of this pass.
  - The same Privacy Policy section also says Google collects information "from trusted partners" (for example directory and marketing partners) and applies to "Your activity" across services.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-22)](https://web.archive.org/web/20261222060404/https://policies.google.com/privacy)

## Notes

- The Google Terms of Service (effective July 30, 2026) use a purpose-limited licence over user content, and disputes are handled in California courts rather than mandatory arbitration ("Settling disputes, governing law, and courts"). This is recorded for context, not as a finding.
- Business data in Google Workspace and Google Cloud is governed by separate agreements, including the Cloud Data Processing Addendum. Workspace administrators have controls that do not exist for consumer accounts.
- The Gemini API terms also prohibit using the Services to develop competing models and reverse engineering the Services. Those restrictions affect some developers but were not scored as red flags in this pass.
- Google's documents refer to "Gemini Apps" while the product names change often; verify the current version before relying on this page.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
