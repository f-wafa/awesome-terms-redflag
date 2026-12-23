# Amazon

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Amazon.com consumer services: marketplace, Prime, Amazon Devices (Alexa, Ring, Echo), Amazon Ads and related features.
- Amazon.com Conditions of Use and Privacy Notice.
- AWS (Amazon Web Services) business services: the AWS Customer Agreement was checked for context only and was not audited in depth.
- Region / version: U.S. English consumer pages; Amazon publishes regional versions for other marketplaces.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Amazon Conditions of Use | [amazon.com/gp/help/customer/display.html?nodeId=GLSBYFE9MGKKQXXM](https://www.amazon.com/gp/help/customer/display.html?nodeId=GLSBYFE9MGKKQXXM) | Last updated: August 14, 2026 | 2026-12-23 | 🤖 AI-audited |
| Amazon.com Privacy Notice | [amazon.com/privacy](https://www.amazon.com/privacy) (canonical: [amazon.com/gp/help/customer/display.html?nodeId=GX7NJQ4ZB8MHFRNJ](https://www.amazon.com/gp/help/customer/display.html?nodeId=GX7NJQ4ZB8MHFRNJ)) | Last updated: June 30, 2026 | 2026-12-23 | 🤖 AI-audited |
| AWS Customer Agreement | [aws.amazon.com/agreement](https://aws.amazon.com/agreement/) | Last Updated: October 29, 2026 | 2026-12-23 | 📋 Context only |

> Note: The AWS Customer Agreement, AWS Service Terms and AWS Privacy Notice govern business customers and were not reviewed in detail. The findings below concern Amazon.com consumer terms.

## Findings

### RF-001 — Content you post or submit gets a perpetual, irrevocable, sublicensable licence

- **Severity:** 🔴 High
- **Category:** Content & IP
- **Document & section:** Amazon Conditions of Use — "REVIEWS, COMMENTS, COMMUNICATIONS, AND OTHER CONTENT"
- **Original quote:**
  > "If you do post content or submit material, and unless we indicate otherwise, you grant Amazon a nonexclusive, royalty-free, perpetual, irrevocable, and fully sublicensable right to use, reproduce, modify, adapt, publish, perform, translate, create derivative works from, distribute, and display such content throughout the world in any media."
- **Translation (unofficial):** Original is in English. In plain terms: when you post content or submit material, you give Amazon a permanent, non-exclusive, royalty-free, irrevocable and fully sublicensable right to use, modify, adapt, publish, translate, create derivative works from, distribute and display it worldwide in any media.
- **Why this is a red flag:** The licence is expressly perpetual and irrevocable, and includes adaptation, derivative works and sublicensing to others. It is not limited to the purpose of showing your content on Amazon; it covers "any media". Once posted, you cannot withdraw the rights you granted even if you delete the content later.
- **Impact:** Reviews, photos, videos, comments and other submissions can be reused, edited, incorporated into Amazon products or marketing, and shared with sublicensees indefinitely, without payment or approval. You also warrant that you own or control all rights in the content.
- **Who is affected:** Anyone who posts a review, uploads photos or videos, answers questions, or otherwise submits content to Amazon.
- **Mitigation / notes:**
  - The licence applies only to content you "post or submit" and only "unless we indicate otherwise" — check whether a particular programme says something different.
  - Keep the warranty in mind: the next sentence says you represent and warrant that you own or otherwise control all rights to the content you post.
  - If a submission is personal or valuable, consider not posting it, or post only material you are comfortable licensing permanently.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221122144/https://www.amazon.com/gp/help/customer/display.html?nodeId=GLSBYFE9MGKKQXXM)

### RF-002 — Disputes must go to binding arbitration and class actions are waived

- **Severity:** 🔴 High
- **Category:** Disputes & Legal
- **Document & section:** Amazon Conditions of Use — "DISPUTES"
- **Original quote:**
  > "YOU AND WE AGREE THAT ANY DISPUTE OR CLAIM RELATING IN ANY WAY TO YOUR USE OF ANY AMAZON SERVICE, OR TO ANY PRODUCTS OR SERVICES SOLD OR DISTRIBUTED BY AMAZON OR THROUGH AMAZON.COM, WILL BE RESOLVED BY BINDING ARBITRATION RATHER THAN IN COURT. […] All other disputes, claims, and requests for relief must be arbitrated, regardless of when they arose, which means you and we are each waiving our right to sue in court and have a judge or jury trial. […] Class Action Waiver. YOU AND WE AGREE THAT ANY ARBITRATION PROCEEDING WILL BE CONDUCTED ONLY ON AN INDIVIDUAL BASIS AND NOT IN A CLASS OR REPRESENTATIVE ACTION."
- **Translation (unofficial):** Original is in English. In plain terms: disputes relating to any Amazon Service, or to products or services sold on Amazon.com, must be resolved by binding arbitration instead of court; you give up court proceedings, jury trials and class actions.
- **Why this is a red flag:** The clause is broad and applies by default to everyday shopping, including claims about products sold by third-party sellers through Amazon.com. It eliminates the ordinary court route and class mechanism, and no general opt-out was found in the Conditions of Use. The agreement is governed by the Federal Arbitration Act and Washington law.
- **Impact:** Consumers and small businesses lose the right to a judge, jury trial and class proceeding for most claims, including small claims where the amounts are impractical to arbitrate individually.
- **Who is affected:** Anyone who uses Amazon.com or buys products or services sold or distributed through Amazon.com, and users of other Amazon consumer services.
- **Mitigation / notes:**
  - The only exceptions listed are: small claims court, injunctive relief for IP infringement or misuse (and certain public-interest injunctions), and disputes about compliance with the pre-arbitration procedure.
  - The clause directs users to first try to resolve the dispute informally before starting arbitration; see the "DISPUTE RESOLUTION PROCEDURE" help page linked in the Conditions of Use.
  - Business customers have a separate dispute clause in the AWS Customer Agreement.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221122144/https://www.amazon.com/gp/help/customer/display.html?nodeId=GLSBYFE9MGKKQXXM)

### RF-003 — Personal information is used to develop and deploy generative AI models

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** Amazon.com Privacy Notice — "For What Purposes Does Amazon Use Your Personal Information?" → "Provide, troubleshoot, and improve Amazon Services"
- **Original quote:**
  > "In so doing, we use machine learning and artificial intelligence to support and enhance the customer experience across our products and services. This includes using data to develop or deploy our generative AI models and services. See our Generative AI Development Disclosure for more information."
- **Translation (unofficial):** Original is in English. In plain terms: Amazon uses machine learning and AI to improve its products and services, including using data to develop or deploy its generative AI models and services.
- **Why this is a red flag:** The Privacy Notice links ordinary personal information to generative AI model development and deployment as part of general "improve" purposes. It points readers to a separate Generative AI Development Disclosure instead of identifying data categories, retention or opt-out rights in the main notice, so an ordinary user cannot tell what data is used for this purpose or how to object.
- **Impact:** Shopping, device, Alexa, browsing and other personal data may be used to develop or deploy Amazon's generative AI systems. Users who do not want their data used for AI development have no clear opt-out in the notice itself.
- **Who is affected:** Amazon.com customers and users of Amazon devices and services covered by the Privacy Notice.
- **Mitigation / notes:**
  - Check the linked "Generative AI Development Disclosure" and the ads/personalisation controls in the Privacy Notice (Amazon offers opt-outs for tailored advertising and some data uses, but these are not described as an opt-out from AI model development).
  - Alexa voice data has separate controls in the Alexa app; the Privacy Notice says voice and other data are used to respond to requests and improve services.
  - Data processed by AWS as a business customer is governed by the AWS Customer Agreement / DPA, not this consumer notice.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-22)](https://web.archive.org/web/20261222060230/https://www.amazon.com/gp/help/customer/display.html?nodeId=GX7NJQ4ZB8MHFRNJ)

## Notes

- The Conditions of Use say Amazon "reserves the right (but not the obligation) to remove or edit" posted content and "does not regularly review posted content"; that moderation position is context for the broad content licence in RF-001.
- Amazon's Privacy Notice states: "We do not sell our customers' personal information." It also notes that some data sharing with third parties may be considered a "sale" or "share" under some U.S. state laws, with opt-out rights described there.
- The AWS Customer Agreement permits AWS to suspend services immediately upon notice after reasonable determinations such as security risk, material breach or non-payment (Sections 4.1–4.2). This is recorded as context only; business terms were not audited.
- Amazon's Conditions of Use also require compliance with the Conditions of Use and policies, and include disclaimers and liability limitations that were not scored separately.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
