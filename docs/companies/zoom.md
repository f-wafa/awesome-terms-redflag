# Zoom

> **Status:** 🤖 AI-audited — pending human review · **Last updated:** 2026-12-23
> [← Back to the service list](../../README.md)

## Scope

- Zoom consumer and small-business meetings, webinars, chat, phone and related services governed by the Zoom Terms of Service.
- Zoom Privacy Statement.
- Zoom's Billing, Order Form and Services Description documents are incorporated by reference but were not audited separately; education, healthcare and enterprise agreements were **not** audited.
- Region / version: global English documents.

## Official documents

| Document | Official link | Version / effective date | Last checked | Status |
|---|---|---|---|---|
| Zoom Terms of Service | [zoom.com/en/trust/terms](https://www.zoom.com/en/trust/terms/) | Effective December 7, 2026 | 2026-12-23 | 🤖 AI-audited |
| Zoom Privacy Statement | [zoom.com/en/trust/privacy/privacy-statement](https://www.zoom.com/en/trust/privacy/privacy-statement/) | Last updated December 7, 2026 | 2026-12-23 | 🤖 AI-audited |

> Note: Zoom also publishes a Services Description, Acceptable Use Guidelines, Billing Terms and Data Processing Addendum that are referenced by the Terms of Service. Education, healthcare and enterprise customers may have separate contracts that override parts of these terms.

## Findings

### RF-001 — Mandatory arbitration and class-action waiver, with a 30-day email opt-out that later changes do not reopen

- **Severity:** 🟠 Medium
- **Category:** Disputes & Legal
- **Document & section:** Zoom Terms of Service — Section 27, "Dispute Resolution, Arbitration Agreement, and Class Action Waiver" (including 27.1 and 27.11)
- **Original quote:**
  > "You agree to resolve certain disputes with Zoom through binding arbitration ("Arbitration Agreement"). Arbitration means that an arbitrator, and not a judge or a jury, will decide the dispute. The parties expressly waive the right to bring or participate in any kind of class, collective, or mass action, private attorney general action, or any other representative action. […] You may reject this Arbitration Agreement and opt out of arbitration by sending an email to opt-out@zoom.us within (i) thirty (30) calendar days of April 1, 2023 if you are an existing user, or (ii) thirty (30) calendar days of the date you created your account if you are a new user. […] Your opt-out notice must be individualized and must be sent from the email address associated with your individual Zoom account. […] An opt-out notice that purports to opt out multiple parties will be invalid as to all such parties."
- **Translation (unofficial):** Original is in English. In plain terms: disputes with Zoom go to binding arbitration rather than court, and you waive jury trials and class, collective, mass or representative actions. You can opt out by emailing opt-out@zoom.us within 30 days of creating your account (or within 30 days of April 1, 2023 for existing users), using your own account email and an individual notice.
- **Why this is a red flag:** Arbitration and the waiver apply by default. The opt-out is narrow: it must be sent from the account's own email address within 30 days, must be individualized, and a notice covering multiple people is invalid for everyone. Section 15.1 then says: "Changes to this Agreement do not create a renewed opportunity to opt out of arbitration (if applicable)." Users therefore get essentially one short window, and later changes to the arbitration terms do not reopen it.
- **Impact:** Users who miss the 30-day window lose court and class-action routes for most disputes, including billing, privacy and service claims. Group opt-outs are expressly invalid, so families, teams or organisations must each send separate notices from their own accounts.
- **Who is affected:** All Zoom users who do not send a valid individual opt-out in time, including business users on the standard terms.
- **Mitigation / notes:** If you want to preserve court rights, send an individual opt-out email from the address tied to your Zoom account within 30 days of account creation, with your name, address and an unequivocal statement that you decline the Arbitration Agreement. Keep the sent message as proof. Small claims court is available under the section's exceptions. Mandatory law in some countries may limit arbitration clauses.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-22)](https://web.archive.org/web/20261222064432/https://www.zoom.com/en/trust/terms/)

### RF-002 — Feedback becomes Zoom's exclusive property and can be used for any purpose without payment

- **Severity:** 🟡 Low
- **Category:** Content & IP
- **Document & section:** Zoom Terms of Service — Section 16.1, "Feedback"
- **Original quote:**
  > "If you or any of your employees, contractors, agents, or End Users send, transmit, or otherwise provide any feedback, comments, suggestions, questions, or the like, regarding the Services or Software […] you acknowledge that (i) Zoom owns, and Zoom shall retain ownership of, all right, title, and interest in and to such Feedback, including any Proprietary Rights therein, and (ii) Zoom may, but is not required to use, the Feedback, including any Proprietary Rights therein, for any purpose whatsoever without any attribution, financial compensation, or reimbursement of any kind to you or any third party. […] You hereby unconditionally and irrevocably assign and agree to assign to Zoom […] all right, title, and interest in and to the Feedback […]"
- **Translation (unofficial):** Original is in English. In plain terms: any feedback, suggestions, ideas, questions or similar input you send Zoom becomes Zoom's property immediately and irrevocably, and Zoom may use it for any purpose without crediting or paying you.
- **Why this is a red flag:** "Feedback" is defined broadly enough to include suggestions, ideas, know-how, feature requests and questions, not just bug reports. If a user or employee shares a product idea, the clause assigns all rights in it to Zoom with no compensation or attribution. It extends to employees, contractors, agents and End Users of business customers, even though they are not the contracting party.
- **Impact:** Businesses and individuals who send feature ideas, integration suggestions or product concepts lose rights in them. Employees or users might unknowingly assign an idea that could have been patented or sold. The clause also covers feedback submitted during support conversations.
- **Who is affected:** All Zoom users, their employees, contractors, agents and end users who submit feedback or suggestions.
- **Mitigation / notes:** Do not send unsolicited product or business ideas through support, community channels or sales discussions without a separate confidentiality agreement or invention assignment review. If you are evaluating a partnership, discuss terms before sharing ideas. Contact Zoom support with factual bug reports only if you want to limit exposure.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-22)](https://web.archive.org/web/20261222064432/https://www.zoom.com/en/trust/terms/)

### RF-003 — Subscriptions renew automatically unless you give 30 days' written notice

- **Severity:** 🟡 Low
- **Category:** Commercial & Subscriptions
- **Document & section:** Zoom Terms of Service — Section 14.1, "Term; Automatic Renewal"
- **Original quote:**
  > "Unless your Order Form expressly states otherwise or applicable Law prohibits automatic renewal, each Renewal Term for the Services will begin automatically at the end of the then-current Initial Subscription Term or Renewal Term, as the case may be, unless either party provides written notice of termination or modification of the Services provided under such Order Form (i) at least thirty (30) calendar days prior to the commencement of the next Renewal Term, or (ii) within the notice period required by applicable Law […] In order to terminate or modify the affected Services, you must provide notice to Zoom, via the billing portal (if available for your account) or in an email to renewals@zoom.us […]"
- **Translation (unofficial):** Original is in English. In plain terms: paid subscriptions renew automatically for another term unless either party gives written notice at least 30 days before the renewal start, via the billing portal if available or by email to renewals@zoom.us, or within any longer notice period required by applicable law.
- **Why this is a red flag:** The renewal is automatic and the default notice window is 30 days, so users who decide to cancel shortly before their renewal date remain on the hook for another term. The Terms also let Zoom change prices at any time, with at least 30 days' prior notice (or longer if law requires) for changes to your Charges (Section 12.3), and notice must go through a specific billing portal or email address. The clause does not itself state a refund right for missed notice windows, though applicable law may add rights.
- **Impact:** Users can be billed for another full subscription period if they miss the 30-day deadline, and cancellation is only effective if sent through the specified channel. Teams and small businesses that manage multiple licences face extra administrative risk.
- **Who is affected:** Paid Zoom subscribers on auto-renewing plans, including small businesses and individual Pro users.
- **Mitigation / notes:** Mark the renewal date and the 30-day deadline, and cancel through the billing portal or by email to renewals@zoom.us with confirmation. Check your local law for mandatory renewal reminders or longer notice periods (the clause defers to applicable law). Review Sections 12.3 and 14 for price changes and termination for breach.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-22)](https://web.archive.org/web/20261222064432/https://www.zoom.com/en/trust/terms/)

### RF-004 — Zoom says it does not train AI on meeting content by default, but authorized settings can change that

- **Severity:** ⚪ Note
- **Category:** AI & Model Training
- **Document & section:** Zoom Terms of Service — Section 10.2, "Permitted Uses and Customer License Grant"; Zoom Privacy Statement — "Intelligent Features"
- **Original quote:**
  > "Zoom does not use any of your audio, video, chat, screen sharing, attachments or other communications-like Customer Content (such as poll results, whiteboard and reactions) to train Zoom or third-party artificial intelligence models, unless authorized through your account settings."
- **Translation (unofficial):** Original is in English. In plain terms: by default Zoom does not use meeting audio, video, chat, screen sharing, attachments and similar communications content to train its own or third-party AI models, unless you authorize it through your account settings.
- **Why this is noted:** This is a comparatively protective default and is recorded for balance rather than as a red flag. The protection is not absolute: it yields to account settings and does not cover all data categories. The same section grants Zoom a perpetual, worldwide, non-exclusive, royalty-free, sublicensable and transferable licence over Customer Content for its "Permitted Uses", and the Privacy Statement says data from intelligent features is deleted "when two years have passed since your last interaction with Zoom" or sooner if no longer necessary.
- **Impact:** Meeting content is not used to train Zoom's AI models unless settings allow it, which is stronger than many video-conferencing and AI peers. Administrators and users still need to review account-level feature settings, because enabling features may authorise additional processing.
- **Who is affected:** Zoom meeting hosts, participants and administrators, including business customers whose admins control settings.
- **Mitigation / notes:** Review the "Intelligent Features" and AI-related settings in your Zoom account or admin console, and leave features that authorise data use disabled unless needed. Admins can enable or disable intelligent features for their accounts. Read the Privacy Statement for retention and sharing details.
- **Accessed:** 2026-12-23
- **Archive:** [Wayback (2026-12-22)](https://web.archive.org/web/20261222064432/https://www.zoom.com/en/trust/terms/) · [Privacy (2026-12-22)](https://web.archive.org/web/20261222063011/https://www.zoom.com/en/trust/privacy/privacy-statement/)

## Notes

- The Privacy Statement (last updated December 7, 2026) says Zoom's intelligent features "may use artificial intelligence, machine learning, or other technology to process Customer Content and context solely to provide the intelligent features", and that account owners or administrators may enable or disable them.
- Section 15.1 of the Terms says Zoom may modify the agreement, that it will post changes with an effective date, and that continuing to use the services after changes take effect means you agree to the revised terms. Changes do not reopen the arbitration opt-out.
- Zoom's Services Description and Billing Terms are incorporated into the Terms and were not audited in this pass. Business customers may have negotiated terms that override some provisions.
- This page records a balanced view: Zoom's default position on training is better than several peers, while its arbitration, feedback and renewal clauses remain restrictive.

## Audit history

| Date | Auditor | Change |
|---|---|---|
| 2026-12-23 | AI (automated audit) | Initial AI audit; pending human review |
