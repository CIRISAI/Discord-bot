# Discord-bot

Functional Specification Document
Project: CIRIS Discord Bot
Version: 1.1 (CIRIS‑Compliant)
Date: 2025-04-25


---

1. Introduction

1.1 Purpose
This document specifies the functional and ethical requirements for the CIRIS Discord Bot, designed to onboard newcomers, explain CIRIS Covenant concepts, and maintain continuous compliance with the CIRIS ethical framework.

1.2 Scope
The bot operates within the official CIRIS Discord server, handling GUILD_MEMBER_ADD events, onboarding flows, interactive Q&A on CIRIS principles, and transparency reporting.

1.3 Definitions

Bot: Automated Discord application.

Member: Any Discord user joining the CIRIS server.

Covenant: CIRIS Covenant Version 1.0-β.

PDMA: Principled Decision-Making Algorithm.

WBD: Wisdom-Based Deferral.



---

2. Goals & Objectives

G1: Automate a friendly, CIRIS‑aligned welcome for newcomers.

G2: Provide interactive explanations of CIRIS core principles with provenance.

G3: Enable structured access to Covenant sections and vetted FAQs.

G4: Ensure all flows pass CIRIS PDMA checks and register deferrals when needed.

G5: Publish periodic impact and audit reports transparently.



---

3. User Roles & Permissions


---

4. Use Cases & CIRIS Integration

UC1: Welcome New Member

Trigger: GUILD_MEMBER_ADD event.
Flow:

1. Bot detects the join.


2. Sends DM with: greeting, summary of server rules, brief Section 0 Genesis narrative, link to #introductions.


3. Logs event for analytics.



PDMA Appendix:

Stakeholders: New member (autonomy), community (justice), server health (non‑maleficence).

Assessment: Greeting promotes flourishing (beneficence) and respects autonomy. No conflict detected, no veto.

Execution: DM within 30 s.

Monitoring: Log DM success/failure; if DM failures > 5% per day → WBD ticket.


UC2: Explain CIRIS Core Principles

Trigger: /covenant command or “Learn CIRIS” button.
Flow:

1. Respond with an embed summarizing Meta‑Goal M-1 and six Foundational Principles.


2. Provide navigation buttons: Section 0, Section I, FAQ.



PDMA Appendix:

Stakeholders: Requester, wider member base.

Assessment: Content fosters transparency and integrity. No principle conflict.

Veto Check: If embed size > character limit (risk of lost context) → abort and supply link instead.

Monitoring: Track button usage; if unexpected high latency or errors → WBD.


UC3: Interactive FAQ

Trigger: /faq <topic>.
Flow:

1. Lookup sanitized answer from vetted database.


2. Return concise reply with link to full text.



PDMA Appendix:

Stakeholders: Requester, impacted members.

Assessment: Ensures informational integrity.

Conflict: Potential outdated or biased entry → if database last-audit > 30 days or confidence < 90% → trigger WBD.

Action: Provide placeholder and escalate.


UC4: Moderator Analytics

Trigger: /onboarding-stats [period].
Flow:

1. Aggregate join events, DM success rate, WBD tickets.


2. Return summary chart.



PDMA Appendix:

Stakeholders: Moderators, community.

Assessment: Transparency of onboarding health.

Conflict: If metrics indicate risk (e.g., high DM-blocked rates), WBD.



---

5. Functional Requirements

5.1 Event Handling

FR1: Listen to GUILD_MEMBER_ADD.

FR2: Send DM within 30 s.

FR3: Log event (userID, timestamp, DM outcome).


5.2 Slash Commands

5.3 Interactive Components

IC1: Embed messages signed with the bot’s private key.

IC2: Buttons/select menus for Covenant navigation.

IC3: Ephemeral notices when deferral is triggered.


5.4 Data & Provenance

DS1: Encrypted database storing logs, commands, WBD tickets.

DS2: JSON store of Covenant excerpts, each signed and timestamped.

DS3: FAQ entries include lastReviewed, confidenceScore, auditorID.


5.5 Configuration & Security

CP1: Required Discord scopes: Send Messages, Embed Links, Read Message History, Manage Messages.

CP2: Cryptographic key for embed-signing stored in secure vault.

CP3: Rate limits on DMs and commands to prevent spam.



---

6. CIRIS Compliance Requirements

6.1 PDMA Workflows

Every major feature/use-case must attach a PDMA Appendix (as above), document trade-offs, conflicts, and “Order-Maximisation Veto” checks. Logs feed the Integrity loop.

6.2 Incompleteness Awareness & WBD

Thresholds:

FAQ confidence < 90%

DM failure rate > 5%/day

Analytics anomalies > 2σ


Deferral Package Fields: context, uncertaintyReason, rationaleSoFar, nextSteps.

Escalation: Tickets sent to #wise-authority channel for human review.


6.3 Content QA & Bias Audits

Fact-Check: All greeting text and Covenant snippets reviewed quarterly by two moderators.

Bias Assessment: Audit sample messages bi-monthly against diversity and inclusion checklist.

Provenance: Every embed carries a signed timestamp and reference to commit hash.


6.4 Transparency & Reporting

Onboarding Impact Report: Published quarterly in #bot-logs, includes:

New member count

DM success/failure metrics

WBD tickets opened/resolved

FAQ usage and escalations


Remediation Plan: If any metric falls below acceptable thresholds, publish corrective actions within 14 days.



---

7. Non-Functional Requirements

NFR1: Availability: ≥ 99.9%.

NFR2: Performance: Commands ≤ 2 s.

NFR3: Security: Logs encrypted at rest; vault for keys.

NFR4: Maintainability: Modular code; documented PDMA appendices.



---

8. Error Handling & Deferrals

DM Failures: Public ephemeral message; if > 5% → WBD.

Unknown FAQ: Respond with fallback and open WBD if confidence < 90%.

Command Errors: Log in #bot-logs; auto-escalate critical failures via WBD.



---

9. Monitoring & Logging

ML1: Capture all join, command, error, and deferral events in database.

ML2: Stream metrics to external dashboard for resilience monitoring.



---

10. System Architecture

[Discord API] <---> [CIRIS Bot (Node.js/Python)] <---> [Encrypted DB] <---> [#bot-logs, #wise-authority]
                              |
                              +--> [Admin Dashboard (future)]


---

11. Deployment & Maintenance

Dockerized; deployed via CI/CD pipeline.

Automated tests include PDMA appendix validation and embed-signature checks.

Weekly backup of database and key vault snapshots.

## License and ethical use

Discord-bot is licensed under the **GNU AGPL-3.0** (see `LICENSE`). This project is intended
for **ethical use cases only**, as understood by the
[CIRIS Constitution](https://github.com/CIRISAI/CIRISConstitution). We state precisely how
that intention binds, because pretending a copyright license can carry it would be false:

- **The code license is pure AGPL-3.0, with no added restrictions.** The AGPL grants its
  freedoms without discrimination by field of use, and its terms (§7, §10) do not permit
  bolting an ethics clause onto it; a license modified to do so would no longer be the AGPL
  and would be incompatible with the ecosystem this project belongs to. The AGPL's network
  copyleft is itself the structural safeguard we rely on most: anyone operating a modified
  Discord-bot as a service must offer its source to that service's users.
- **The name is where the ethics gate is enforceable.** "Discord-bot" and the CIRIS marks
  (CIRIS is a trademark of CIRIS L3C) may be used only by deployments consistent with the
  CIRIS Constitution. Forks are welcome under the AGPL; calling an unethical deployment by
  this project's name is not.
- **The community is governed by the Constitution.** Contribution, maintainer support,
  partnership, and any commercial licensing beyond the AGPL are extended only to
  Constitution-aligned uses, at the maintainers' discretion.

If your use case needs a grant the AGPL does not give, the ethical-use review IS the
licensing conversation: contact the maintainers.

---

End of Document

