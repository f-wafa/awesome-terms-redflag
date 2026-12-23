# Apple

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Apple Media Services (App Store, Apple Music, Apple TV, Apple Books, Podcasts) consumer terms.
- iCloud and iCloud+ consumer terms.
- Apple Privacy Policy (including Applebot and Apple's foundational AI models).
- Apple Developer Program License Agreement and App Store Review Guidelines are separate and were **not** audited in depth in this pass.
- Region / version: U.S. English pages; Apple publishes country/region-specific versions.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Apple Media Services Terms and Conditions | [apple.com/legal/internet-services/itunes](https://www.apple.com/legal/internet-services/itunes/) | Last Updated: September 14, 2026 | 2026-12-23 | 🤖 AI-audited |
| iCloud Terms and Conditions | [apple.com/legal/internet-services/icloud](https://www.apple.com/legal/internet-services/icloud/) | No version date shown on page | 2026-12-23 | 🤖 AI-audited |
| Apple Privacy Policy | [apple.com/legal/privacy](https://www.apple.com/legal/privacy/) | Updated July 30, 2025 | 2026-12-23 | 🤖 AI-audited |

> Note: Apple's documents use country/region choosers and can differ outside the United States. The U.S. English version was checked for this page.

## Findings

### RF-001 — A failed iCloud payment can lead to blocked access, deleted stored Content or account termination

- **Severity:** 🟠 Medium
- **Category:** Commercial & Subscriptions
- **Document & section:** iCloud Terms and Conditions — Section III.A, "Payment"
- **Original quote:**
  > "If Apple is unable to successfully charge your credit card or payment account for fees due, Apple reserves the right to revoke or restrict access to your stored Content, delete your stored Content, or terminate your Account."
- **Translation (unofficial):** Original is in English. In plain terms: if a recurring iCloud charge fails, Apple may revoke or restrict access to your stored content, delete it, or terminate your account.
- **Why this is a red flag:** A payment failure — which can be caused by an expired card, a bank block or a temporary balance issue — is met with a remedy that includes deleting stored personal data. The clause sets no grace period, no requirement to warn you first, and no proportionality limit tying the response to the amount overdue.
- **Impact:** Photos, documents, device backups and other iCloud content can become inaccessible or be deleted. Other Apple services tied to the same account may also be affected.
- **Who is affected:** iCloud+ subscribers, especially those whose card expires or is declined around a renewal date.
- **Mitigation / notes:**
  - Keep a valid payment method on file and watch renewal emails; the same section lets you change payment details online.
  - Maintain a local or independent backup of important iCloud content; do not rely on iCloud as the only copy of photos or documents.
  - The clause is a reserved right ("reserves the right"), not a statement that Apple always deletes immediately; applicable consumer law may still require notice before deletion of paid storage.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-20)](https://web.archive.org/web/20261220174215/https://www.apple.com/legal/internet-services/icloud/)

### RF-002 — Apple may suspend or terminate an account without prior notice for listed causes

- **Severity:** 🟠 Medium
- **Category:** Account & Service Control
- **Document & section:** iCloud Terms and Conditions — Section VII.B, "Termination by Apple"
- **Original quote:**
  > "Apple may at any time, under certain circumstances and without prior notice, immediately terminate or suspend all or a portion of your Account and/or access to the Service. Cause for such termination shall include: (a) violations of this Agreement or any other policies or guidelines […] (e) unexpected technical or security issues or problems; (f) your participation in fraudulent or illegal activities; or (g) failure to pay any fees owed by you in relation to the Service, provided that in the case of non-material breach, Apple will be permitted to terminate only after giving you 30 days' notice and only if you have not cured the breach within such 30-day period."
- **Translation (unofficial):** Original is in English. In plain terms: Apple may immediately suspend or terminate your account without prior notice for reasons including policy violations, security problems, fraud or non-payment; for a non-material breach Apple says it will give 30 days' notice to cure.
- **Why this is a red flag:** The list of causes is broad and includes "unexpected technical or security issues or problems" and "failure to pay any fees", and the default rule is immediate action without prior notice. The 30-day cure exception applies only to a "non-material breach", leaving serious consequences for account access with no general notice or appeal procedure in this section.
- **Impact:** An account and access to iCloud — and to other Apple services tied to that Apple Account — can be suspended or terminated without prior notice, including in situations that might be errors or harmless technical issues.
- **Who is affected:** iCloud users.
- **Mitigation / notes:**
  - Back up important content independently and keep account contact details current so Apple can reach you.
  - The clause says Apple "will not be responsible to you or any third party for any damages" resulting from termination or suspension; local law may override that.
  - The separate iCloud section on voluntary termination explains how to delete your account and content.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-20)](https://web.archive.org/web/20261220174215/https://www.apple.com/legal/internet-services/icloud/)

### RF-003 — Submissions to Media Services get a perpetual licence for marketing and Apple internal purposes

- **Severity:** 🟠 Medium
- **Category:** Content & IP
- **Document & section:** Apple Media Services Terms and Conditions — Section L, "Your Submissions to Our Services"
- **Original quote:**
  > "Except to the extent prohibited by law, you hereby grant Apple a worldwide, royalty-free, perpetual, nonexclusive license to use the materials you submit within the Services and related marketing as well as to use the materials you submit for Apple internal purposes."
- **Translation (unofficial):** Original is in English. In plain terms: for material you submit through features of the Media Services, Apple gets a worldwide, royalty-free, perpetual, non-exclusive licence to use it inside the Services, in related marketing, and for Apple's internal purposes.
- **Why this is a red flag:** The licence is perpetual, royalty-free and explicitly covers "related marketing" as well as unspecified "Apple internal purposes". Those purposes are broader than displaying the submission in the Service, and the licence does not end when you delete the submission. Only uses "prohibited by law" are excluded.
- **Impact:** Reviews, ratings, photos or other material you submit can be used by Apple in marketing and internally indefinitely, without payment. You cannot revoke the licence by deleting the submission.
- **Who is affected:** Users who submit content through Apple Media Services features (for example reviews, ratings or user-submitted content in App Store, Apple Music, Apple Books or Podcasts).
- **Mitigation / notes:**
  - Do not submit material you are not happy to license perpetually for marketing and internal use; consider whether a submission can be made without personal or identifying content.
  - The section also says Apple "may monitor and decide to remove or edit any submitted material, including via automated content filters and/or human review".
  - This is a content-submission licence, not a licence over your general device content or purchases; Apple's other terms can still cover those separately.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-19)](https://web.archive.org/web/20261219125545/https://www.apple.com/legal/internet-services/itunes/)

### RF-004 — Public web pages are crawled as a source for Apple's foundational AI models

- **Severity:** 🟡 Low
- **Category:** AI & Model Training
- **Document & section:** Apple Privacy Policy — "Apple's Use of Personal Data" / web-crawling disclosure
- **Original quote:**
  > "To power features such as search and as a source for our foundational AI models, Apple uses Applebot, a web crawler, to crawl information that is publicly available on the internet. […] Your private personal data is not used to train our foundational AI models. To exercise your right as an individual to opt out of processing, visit the Apple Intelligence Privacy Inquiries form. […] For research and development purposes, we may use datasets such as those that contain images, voices, or other data that could be associated with an identifiable person."
- **Translation (unofficial):** Original is in English. In plain terms: Apple crawls public websites with Applebot for search and as a source for its foundational AI models; it says private personal data is not used for training and offers an inquiry form to opt out; it also uses R&D datasets that may contain identifiable images, voices or other data.
- **Why this is a red flag:** Public web content is being used as model training input beyond the immediate search function. The individual opt-out is an "Inquiries form" rather than a clear account or publisher setting, and Apple separately processes R&D datasets that it acknowledges could be associated with identifiable people, relying on legal acquisition and a no-reidentification attempt rather than consent from those people.
- **Impact:** Website owners and people appearing in public web content or in R&D datasets may have their data used to develop Apple's AI models, with only a web form to object after the fact.
- **Who is affected:** Publishers, website owners, public figures and other people whose data appears in public web sources or in third-party datasets. Private accounts and device data are not covered by this finding.
- **Mitigation / notes:**
  - Apple states "we do not attempt to reidentify individuals who may appear" in R&D datasets and acquires such datasets in accordance with applicable law.
  - Apple publishes documentation on Applebot and its opt-out mechanisms; site owners can use crawler controls, and individuals can use the Apple Intelligence Privacy Inquiries form.
  - This is scored low because the disclosure concerns public sources plus a stated no-private-data position and an available opt-out route, rather than hidden collection of private user content.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-20)](https://web.archive.org/web/20261220222557/https://www.apple.com/legal/privacy/)

## Notes

- Apple's iCloud content licence for publicly accessible or shared Content is purpose-limited: it applies "solely for the purpose for which such Content was submitted or made available", so it is recorded as context rather than a finding.
- The Apple Media Services terms contain detailed regional and service-specific sections (App Store, Apple Music, Apple Books, etc.) that were not audited line by line.
- The App Store and Apple Developer terms govern distribution of apps and were not reviewed in this pass.
- Apple's privacy policy is dated July 30, 2025 and refers to Apple Intelligence; verify the current version before relying on this page.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
