# OpenAI

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Consumer and general OpenAI services: ChatGPT, DALL·E, and related web, app and API services governed by the general Terms of Use.
- OpenAI Privacy Policy and Terms of Use.
- Usage Policies and Data Processing Addendum were reviewed only for context; the enterprise/EU data-processing terms were not audited in detail.
- Region / version: global English pages, except where the EEA/UK/Swiss regional privacy version applies.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| OpenAI Terms of Use | [openai.com/policies/terms-of-use](https://openai.com/policies/terms-of-use/) | Effective January 1, 2026 | 2026-12-23 | 🤖 AI-audited |
| OpenAI Privacy Policy | [openai.com/policies/privacy-policy](https://openai.com/policies/privacy-policy/) | Updated December 10, 2026 | 2026-12-23 | 🤖 AI-audited |
| OpenAI Data Processing Addendum | [openai.com/policies/data-processing-addendum](https://openai.com/policies/data-processing-addendum/) | Not audited | 2026-12-23 | 📋 Context only |
| OpenAI Usage Policies | [openai.com/policies/usage-policies](https://openai.com/policies/usage-policies/) | Not audited | 2026-12-23 | 📋 Context only |

> Note: Business, API and enterprise customers may be offered different data-processing terms. The consumer-facing Terms of Use and Privacy Policy were checked for this page.

## Findings

### RF-001 — Content may be used to train OpenAI models by default, with an opt-out

- **Severity:** 🟠 Medium
- **Category:** AI & Model Training
- **Document & section:** OpenAI Terms of Use — "Our use of content"; Privacy Policy — "How we use personal data"
- **Original quote:**
  > "Our use of content. We may use Content to provide, maintain, develop, and improve our Services, comply with applicable law, enforce our terms and policies, and keep our Services safe. […] Opt out. If you do not want us to use your Content to train our models, you can opt out by following the instructions in this article."
- **Translation (unofficial):** Original is in English. In plain terms: OpenAI may use your inputs and outputs to run, maintain, develop and improve its services, and you can opt out of having your content used to train its models by following the linked instructions.
- **Why this is a red flag:** Training on user content is the default. The main terms do not spell out how to opt out, how far the opt-out reaches, or what happens to data already used for training; the instructions live in a separate Help Center article. The Privacy Policy repeats that OpenAI "may use Content you provide us to improve our Services, for example to train the models that power ChatGPT."
- **Impact:** Chats, uploaded files, images and other content can be used to improve and train OpenAI models unless the user actively opts out. Even after opting out, some data may already have been processed in earlier training runs. Opting out can reduce the service's ability to personalise or address specific use cases.
- **Who is affected:** Consumer ChatGPT users and other users covered by the general Terms of Use. Enterprise and API customers may have separate terms.
- **Mitigation / notes:** Follow the instructions in OpenAI's Help Center article on opting out of model training, and review the data-controls settings in your account. Do not submit sensitive or confidential information unless you have confirmed the applicable data terms. Users in the EEA, UK and Switzerland should check the regional privacy version linked from the Privacy Policy.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221154546/https://openai.com/policies/terms-of-use/) · [Privacy (2026-12-23)](https://web.archive.org/web/20261223031355/https://openai.com/policies/privacy-policy/)

### RF-002 — Mandatory arbitration and class-action waiver, with a 30-day opt-out form

- **Severity:** 🟠 Medium
- **Category:** Disputes & Legal
- **Document & section:** OpenAI Terms of Use — "Dispute resolution"
- **Original quote:**
  > "YOU AND OPENAI AGREE TO THE FOLLOWING MANDATORY ARBITRATION AND CLASS ACTION WAIVER PROVISIONS: MANDATORY ARBITRATION. You and OpenAI agree to resolve any claims arising out of or relating to these Terms or our Services, regardless of when the claim arose, even if it was before these Terms existed (a "Dispute"), through final and binding arbitration. You may opt out of arbitration within 30 days of account creation or of any updates to these arbitration terms within 30 days after the update has taken effect by filling out this form."
- **Translation (unofficial):** Original is in English. In plain terms: disputes with OpenAI go to final and binding arbitration, including claims that arose before the current terms. You can opt out within 30 days of creating your account, or within 30 days after an update to the arbitration terms, using an online form.
- **Why this is a red flag:** The waiver covers all claims related to the terms or the services and applies automatically unless the user finds the opt-out form in time. The arbitration agreement and class waiver are buried in the dispute-resolution section, and the opt-out window is short. Users who continue using the service after an update without submitting the form lose the new opt-out opportunity for that update.
- **Impact:** Users lose access to court proceedings, jury trials and class or representative actions for most claims against OpenAI. Small-value claims become impractical to pursue individually.
- **Who is affected:** All users of OpenAI consumer services who do not opt out within the 30-day window.
- **Mitigation / notes:** If you want to keep the right to sue in court, submit the opt-out form within 30 days of account creation or of an arbitration-terms update, and keep a copy of the submission. The terms also say class arbitrations, class actions and representative actions are prohibited and only individual relief is available.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221154546/https://openai.com/policies/terms-of-use/)

### RF-003 — Output ownership is assigned, but other users may receive the same output

- **Severity:** ⚪ Note
- **Category:** Content & IP
- **Document & section:** OpenAI Terms of Use — "Ownership of content" and "Similarity of content"
- **Original quote:**
  > "As between you and OpenAI, and to the extent permitted by applicable law, you (a) retain your ownership rights in Input and (b) own the Output. We hereby assign to you all our right, title, and interest, if any, in and to Output. […] Our assignment above does not extend to other users' output or any Third Party Output."
- **Translation (unofficial):** Original is in English. In plain terms: you keep ownership of your inputs and own the outputs, and OpenAI assigns its rights in the output to you, but that assignment does not cover output that other users or third parties receive.
- **Why this is noted:** The ownership clause is user-friendly, but it is qualified: the model is non-deterministic, other users can obtain similar output from the same prompts, and third-party content may be embedded in outputs. Ownership of an output is therefore not a guarantee of exclusivity or of being able to use it freely in commercial contexts.
- **Impact:** Two users may hold similar outputs for the same prompt, and outputs may reproduce third-party material or be similar to existing works. Users should not treat generated output as necessarily unique.
- **Who is affected:** Users who publish, sell or rely on OpenAI outputs, especially in commercial or creative work.
- **Mitigation / notes:** Keep records of prompts and outputs, check outputs for similarity to third-party content before publishing, and review OpenAI's separate terms if you use outputs in products. This is a contextual note, not a claim that OpenAI abandons ownership of outputs.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-21)](https://web.archive.org/web/20261221154546/https://openai.com/policies/terms-of-use/)

## Notes

- The Terms of Use also say that OpenAI may use content to enforce its policies and keep services safe; those purposes are not opt-out based.
- OpenAI publishes a separate Privacy Policy for the EEA, UK and Switzerland. If you live in those regions, check the regional version linked at the top of the Privacy Policy.
- The Usage Policies and Data Processing Addendum were not audited line by line. Enterprise and API customers should rely on their own agreements.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
