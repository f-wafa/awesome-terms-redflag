# Anthropic

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Consumer Claude services: Claude.ai, Claude apps and consumer accounts governed by the Consumer Terms of Service.
- Usage Policy (Acceptable Use Policy), which applies to all users.
- Commercial Terms of Service and Data Processing Addendum, reviewed for context only.
- Region / version: English-language documents; regional privacy rights may add protections.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Anthropic Consumer Terms of Service | [anthropic.com/legal/consumer-terms](https://www.anthropic.com/legal/consumer-terms) | Effective October 8, 2025 | 2026-12-23 | 🤖 AI-audited |
| Anthropic Usage Policy (Acceptable Use) | [anthropic.com/legal/aup](https://www.anthropic.com/legal/aup) | Effective December 8, 2026 | 2026-12-23 | 🤖 AI-audited |
| Anthropic Privacy Policy | [anthropic.com/legal/privacy](https://www.anthropic.com/legal/privacy) | Effective December 10, 2026 | 2026-12-23 | 🤖 AI-audited |
| Anthropic Commercial Terms of Service | [anthropic.com/legal/commercial-terms](https://www.anthropic.com/legal/commercial-terms) | Effective June 17, 2025 | 2026-12-23 | 📋 Context only |
| Anthropic Data Processing Addendum | [anthropic.com/legal/data-processing-addendum](https://www.anthropic.com/legal/data-processing-addendum) | Not audited | 2026-12-23 | 📋 Context only |

> Note: Commercial and API customers are covered by the Commercial Terms and the DPA, not the Consumer Terms. The Usage Policy applies to both consumer and commercial use.

## Findings

### RF-001 — Consumer chats are used for model training by default, and an opt-out does not stop all training

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** Anthropic Consumer Terms of Service — Section 4, "Our use of Materials"
- **Original quote:**
  > "We may use Materials to provide, maintain, and improve the Services and to develop other products and services, including training our models, unless you opt out of training through your account settings. Even if you opt out, we will use Materials for model training when: (1) you provide Feedback to us regarding any Materials, or (2) your Materials are flagged for safety review to improve our ability to detect harmful content, enforce our policies, or advance our safety research."
- **Translation (unofficial):** Original is in English. In plain terms: Anthropic may use your inputs and outputs to improve its services and train its models unless you opt out in account settings. Even after opting out, it will still use content for training when you give feedback or when your content is flagged for safety review.
- **Why this is a red flag:** Training is the default and the opt-out is buried in account settings. The carve-outs are broad: any feedback you give — including rating an output with a thumbs up or thumbs down, which also stores the related conversation as feedback — becomes training data regardless of the opt-out. Safety-flagged content is also used, and flagging can be automated, so a false positive can place a conversation into the training set.
- **Impact:** Consumer conversations, uploaded materials and feedback can be used to train Anthropic models. Users who opt out still cannot prevent training on feedback they provide or on content flagged by safety systems. Conversations rated or stored as feedback may include sensitive material.
- **Who is affected:** Users of Claude consumer services, especially those who provide feedback, rate outputs or trigger safety reviews.
- **Mitigation / notes:** Opt out of training in account settings and avoid using rating buttons or feedback forms if you do not want the related conversation used for training. Do not submit sensitive material unless you have confirmed the applicable business terms. Separate Commercial Terms apply to commercial customers.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-23)](https://web.archive.org/web/20261223040114/https://www.anthropic.com/legal/consumer-terms)

### RF-002 — Suspected policy violations can lead to throttling, suspension or termination

- **Severity:** 🟠 Medium
- **Category:** Account & Service Control
- **Document & section:** Anthropic Usage Policy — enforcement section
- **Original quote:**
  > "Anthropic's Safeguards Team implements detection and monitoring to enforce our Usage Policy. If we suspect that you may have violated our Usage Policy, we may warn you or throttle, limit, suspend, or terminate your access to our products and services. Our products also include real-time safeguards that may block or limit certain outputs, but encountering a block does not by itself indicate a violation of the Usage Policy."
- **Translation (unofficial):** Original is in English. In plain terms: Anthropic's Safeguards Team monitors for violations, and if it suspects a violation it may warn you or throttle, limit, suspend or terminate your access. Real-time safeguards can also block outputs even when no violation has been established.
- **Why this is a red flag:** The trigger is suspicion rather than a finding of violation. The range of responses includes immediate throttling or termination of access, and the policy does not describe a notice period or an appeal procedure in the text checked. Real-time blocks can limit outputs without any finding of wrongdoing.
- **Impact:** An account or API access can be limited or removed based on automated detection or suspicion, including for legitimate uses that resemble restricted activity. Losing access can affect personal projects, research or business workflows tied to the account.
- **Who is affected:** All users of Claude products and services, including commercial customers, since the Usage Policy applies to everyone.
- **Mitigation / notes:** Familiarise yourself with the Usage Policy and keep use cases within it. If you believe a block or enforcement decision is wrong, contact Anthropic support and ask for a review; the policy does not guarantee an appeal route. Enterprise customers can use their account-management channels.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-23)](https://web.archive.org/web/20261223043305/https://www.anthropic.com/legal/aup)

### RF-003 — Disputes are confined to San Francisco courts and users waive other jurisdictions' laws

- **Severity:** 🟡 Low
- **Category:** Disputes & Legal
- **Document & section:** Anthropic Consumer Terms of Service — "Governing law and exclusive jurisdiction"
- **Original quote:**
  > "Our Terms will be governed by, and construed and interpreted in accordance with, the laws of the State of California without giving effect to conflict of law principles. You and Anthropic agree that any disputes arising out of or relating to these Terms will be resolved exclusively in the state or federal courts located in San Francisco, California, and you and Anthropic submit to the personal and exclusive jurisdiction of those courts. By accessing our Services, you waive any claims that may arise under the laws of other jurisdictions."
- **Translation (unofficial):** Original is in English. In plain terms: the terms are governed by California law, disputes must be brought in San Francisco courts, and by using the service you waive claims under the laws of other jurisdictions.
- **Why this is a red flag:** There is no arbitration clause here, but the choice of California law and exclusive San Francisco jurisdiction is combined with a waiver of claims under other jurisdictions' laws. For users outside the United States, that waiver is unusually broad and may conflict with mandatory consumer-protection rules in their home country. The clause does not mention any non-U.S. carve-out.
- **Impact:** Users outside California — especially non-U.S. consumers — face practical and legal barriers to bringing claims locally. The waiver may discourage users from relying on home-country consumer law even where such law cannot be contracted away.
- **Who is affected:** All consumer users of Anthropic services, with the greatest impact on non-U.S. and non-California users.
- **Mitigation / notes:** Mandatory consumer protection laws in your country may still apply despite the waiver; the clause says nothing about such protections. Consider contacting Anthropic support before escalating a dispute. This is scored lower because it does not impose mandatory arbitration or a class-action waiver.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-23)](https://web.archive.org/web/20261223040114/https://www.anthropic.com/legal/consumer-terms)

### RF-004 — Commercial terms say Anthropic will not train on Customer Content and assigns Outputs

- **Severity:** ⚪ Note
- **Category:** AI & Model Training
- **Document & section:** Anthropic Commercial Terms of Service — Section 2.B, content and output ownership
- **Original quote:**
  > "Subject to Customer's compliance with these Terms, Anthropic hereby assigns to Customer its right, title and interest (if any) in and to Outputs. Anthropic may not train models on Customer Content from Services."
- **Translation (unofficial):** Original is in English. In plain terms: for commercial customers, Anthropic assigns its rights in outputs to the customer and says it will not train models on the customer's inputs and outputs from the services.
- **Why this is noted:** This is a comparatively protective clause and a useful contrast with the consumer terms. It is not a red flag in itself, but it is qualified by "Subject to Customer's compliance with these Terms" and applies only to customers on the Commercial Terms.
- **Impact:** Business and API customers on the Commercial Terms get stronger data protection and ownership terms than consumers. Users on the consumer plan do not get this commitment.
- **Who is affected:** Commercial customers, API users and organisations that sign the Commercial Terms.
- **Mitigation / notes:** Confirm which terms apply to your account before sharing confidential data. The Data Processing Addendum governs personal-data processing for commercial customers and was not reviewed in detail here.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-23)](https://web.archive.org/web/20261223042543/https://www.anthropic.com/legal/commercial-terms)

## Notes

- The Consumer Terms also state that feedback may be used freely without payment or other obligation. The privacy-protective commercial clause does not extend to consumer accounts.
- The Privacy Policy (effective December 10, 2026) was checked for version and context but not audited line by line.
- Anthropic's Usage Policy is updated more often than the Consumer Terms; check the effective date before relying on these findings.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
