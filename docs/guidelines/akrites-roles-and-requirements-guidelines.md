# Akrites Roles and Requirements Guidelines

**Type:** Guidelines\
**Owner:** Akrites SIRT\
**Approver:** SIRT Director\
**Status:** Draft — for Akrites SIRT review\
**Audience:** Member organizations, PSIRT Leads, member engineers, Akrites staff\
**Companion docs:** [Read-In Policy](../policies/read-in-policy.md), [CVD Policy](../policies/cvd-policy.md), [MoLR Policy](../policies/molr-policy.md), [Member Onboarding and Offboarding Procedure](../procedures/member-onboarding-and-offboarding-procedure.md)

---

- [1. Purpose and scope](#1-purpose-and-scope)
- [2. Core principles](#2-core-principles)
- [3. Definitions](#3-definitions)
- [4. Member organization obligations](#4-member-organization-obligations)
- [5. Role definitions and requirements](#5-role-definitions-and-requirements)
  - [5.1 Akrites staff roles](#51-akrites-staff-roles)
  - [5.2 Member roles](#52-member-roles)
- [6. Engineer commitment by membership level](#6-engineer-commitment-by-membership-level)
- [7. Access and read-in requirements](#7-access-and-read-in-requirements)
  - [7.1 TLP by engagement mode](#71-tlp-by-engagement-mode)
  - [7.2 Standing access by group](#72-standing-access-by-group)
- [8. Follow-ups](#8-follow-ups)
- [Change history](#change-history)

## 1. Purpose and scope

This document defines every role in the Akrites program and what each role requires, with a focus on how member organizations contribute engineering capacity.

- **Tags:** a bracketed policy name and section, such as \[Read-In Policy §3\], shows where a requirement comes from in the [SIRT repository](../../README.md). \[Member Brief\] and \[Relationships draft\] mark content from those drafts that is not in written policy. \[Proposed\] marks new requirements not yet in written policy; where they are adopted in the final version, the SIRT policies and guidance will be updated to match.
- **Must** means mandatory. **Should** means expected unless the SIRT agrees otherwise.

## 2. Core principles

Seven rules apply to every role below and override anything a role description says.

1. **No relationship grants case access.** Embargoed case material is reached only through read-in under the Read-In Policy, based on a person’s role in that case. \[Read-In Policy §4.1\]
2. **Membership level gives no extra case access.** Premier, General or Associate members get the same case access; Premier membership adds a Governing Board seat the other membership levels do not have. \[Read-In Policy §4.1\]
3. **Maintainers own the fix.** Upstream maintainers keep final authority over the fix and the Public Disclosure date. Akrites never takes ownership of a project. \[CVD Policy §15; MoLR Policy Part I §3\]
4. **We always try to match casework to expertise, but queue priority may require flexibility.** Member engineers are normally engaged only where their package, language or ecosystem expertise fits a case. \[Read-In Policy §2, Gate 2\] Some priority cases must be worked even when no available member engineer has that specific expertise. For those, the case coordinator assigns a qualified member engineer from the pool who can learn an unfamiliar codebase and work the case. \[Proposed\]
5. **Members contribute to the cases they bring:** analysis, a patch, tests or staging. \[CVD Policy §12\]
6. **The SIRT handles all outside contact.** Member engineers contact outside parties directly only when the case coordinator authorizes it for a case \[Proposed\]. The SIRT Director is the SIRT’s final decision point; the Governing Board hears final appeals. \[CVD Policy §15; Read-In Policy §13\]
7. **TLP governs all sharing.** Akrites correspondence and case material are shared only as their TLP marking allows. \[CVD Policy §8\]

## 3. Definitions

Per the Glossary, “member” always means the organization; individuals are member engineers or staff.

| Term | Definition |
| --- | --- |
| Member | An organization that has joined Akrites under its Member Agreement, at Premier, General or Associate level. Associate members (pre-approved non-profits, open source projects and government entities) pay no fee, carry no Technical FTE requirement and have no obligations under this document. |
| Member engineer | An individual employed by a member who does hands-on casework: analysis, patching and testing. |
| Akrites staff | People employed by the Akrites Foundation, the Linux Foundation or its fiscal sponsor to run the program. Contractors count as staff. Staff are not members. |
| SIRT | Security Incident Response Team: the Akrites staff and infrastructure that run intake, disclosure and upstream engagement. |
| Read-in | SIRT approval for one person to access one case’s material, using the Three-Gate Test. |
| Three-Gate Test | Need-to-know for the specific case; capacity and commitment to contribute; vetted identity and affiliation. |
| Tier | The level of case access the SIRT assigns at read-in. It sets the TLP level. Tiers in use: 0 (Finder and SIRT at intake), 1 (analysts), 1.5 (upstream maintainers), 2 (TLP:AMBER+STRICT), 3 (TLP:AMBER), 3.5 (advisory and go-live at disclosure). |
| TLP | Traffic Light Protocol 2.0 (FIRST). Case material is TLP:RED at intake, TLP:AMBER+STRICT during fix development, TLP:AMBER once the upstream maintainer joins, and TLP:CLEAR at Public Disclosure (CVD Policy §8). |
| Finder | The person or organization that reported the vulnerability. |
| Public Disclosure (PD) | The date a vulnerability is made public. Set by the upstream maintainer; the SIRT Director is the final SIRT decision point. |
| Crit-Sit | A critical situation declared by the SIRT Director and run by the Incident Commander. |
| Priority case | A case the SIRT ranks high on risk, scored from factors such as the vulnerability’s severity, the number of packages affected and the number of members affected. A priority case may be staffed with an engineer who lacks expertise in the affected codebase. |
| Maintainer of Last Resort (MoLR) | Akrites support to build and test security releases for projects silent 90+ days or end-of-life branches, for up to 12 months, without taking ownership. |
| Clearinghouse | A trusted, verified neutral party that collects, normalizes, strips PII from and distributes vulnerability reports, including embargoed ones. Clearinghouses currently submit under a sponsoring member, so their reports are handled as that member’s reports. |
| Technical FTE | Full-time equivalents in technical resources available to support the Akrites effort, including developers taking part in remediation and the people who operate and support the infrastructure and technical services Akrites’s work depends on. \[Member Agreement\] |

## 4. Member organization obligations

Every member, Premier or General, must:

1. Designate a PSIRT Lead and an alternate. \[Onboarding Procedure §5\]
2. Identify member engineers for casework through the PSIRT Lead, and tell Akrites staff when someone joins or leaves. \[Onboarding Procedure §5, §9\]
3. Contribute technically to every case it brings: analysis, a patch, tests or staging. \[CVD Policy §12\]
4. Share Akrites correspondence internally only as its TLP marking allows. \[CVD Policy §8\]
5. Keep at least as many pre-vetted member engineers as its FTE commitment (10 for Premier, 1 for General) (vetted by its PSIRT Lead), so read-ins are not delayed. \[Proposed\]
6. Keep Akrites informed, through the PSIRT Lead, of the packages, languages and ecosystems its member engineers cover. \[Proposed\]
7. Confirm or decline a member engineer assignment within 2 business days, giving a reason if declining. \[Proposed\]
8. Meet its engineer commitment: 10.0 Technical FTE for Premier members, 1.0 for General members (see Engineer commitment by membership level). \[Proposed\]

Premier members must also ensure, through the Governing Board, that member engineering resources are available to the program. \[Member Brief\]

## 5. Role definitions and requirements

Roles fall into two groups: Akrites staff roles, and member roles held by member organizations and their employees. One person can hold several roles; for example, a PSIRT Lead may also be a member engineer.

### 5.1 Akrites staff roles

| Role | Held by | Responsibilities | Decides |
| --- | --- | --- | --- |
| Executive Director | Steve Fernandez | Top staff executive, reporting to the Board. Carries out Board strategy; leads staff; owns the budget and finances; grows and retains membership; represents Akrites externally; supports the Board and leads escalations to it | Operations, staffing, and spending within the approved budget; final fallback approver for a MoLR engagement \[MoLR Policy §5.2\] |
| CTO and Chief Security Architect | Christopher Robinson “CRob” | Sets Akrites’s technical strategy and security architecture, including case infrastructure, access controls and the Akrites Pipeline; maintains the SIRT repo; reviews policy and process changes; advises the Executive Director and Board on technical risk; represents Akrites technically to the open source and security communities and standards bodies | Technical strategy and architecture; security controls for Akrites systems; approves a MoLR engagement only as a fallback approver \[MoLR Policy §5.2\] |
| SIRT Director | Francis Perron | Leads the SIRT; owns the documentation audit; escalation step before the Board | Final SIRT decision point, incl. PD dates; declares Crit-Sits |
| Akrites Technical Program Management Director and Incident Commander | Christina Freeman | Runs the program; owns the policy and process framework and governance documentation, reviewed by the Executive Director, CTO and SIRT Director; owns member onboarding; owns upstream maintainer relationships and makes first contact where none exists \[Upstream Maintainer Relationship Process §3\]. As Incident Commander, runs the response in a Crit-Sit and names the Comms Lead | Program operations; Crit-Sit response; approves a MoLR engagement when the SIRT Director is conflicted \[MoLR Policy §5.2\] |
| SIRT Technical Lead | Julia Hopkins | The SIRT’s technical authority. First escalation point for technical issues or concerns with a case’s analysis, patches or tests; on escalated cases only, reviews triage and severity, guides member engineers and works through fix tradeoffs with read-in maintainers; sets technical direction for the Akrites Pipeline; builds playbooks for common vulnerability classes | Technical questions escalated to her, including whether a fix or validation is sufficient; severity on escalated cases (subject to the SIRT Director) |
| SIRT case coordinator | SIRT staff, per case | Owns each case from intake to close. Opens the case and its workspace; evaluates read-ins against the Three-Gate Test and assigns tiers; assigns member engineers to the case from those members have provided, based on who is best suited, including for priority cases; runs the case timeline and embargo toward the maintainer’s PD date; coordinates member engineers and read-in maintainers day to day; handles contact with Finders and pre-notification partners, and with maintainers where a relationship already exists \[Upstream Maintainer Relationship Process §3\]; escalates technical blockers to the Technical Lead and schedule or embargo risks to the SIRT Director, recommending a Crit-Sit when needed; publishes advisories; closes the case, spins down access and records case metrics, including member engineer contribution | Tier assignment; case schedule within the PD date; which member engineers to assign; when to escalate |
| CNA Coordinator | Pedro Sampio | Runs the Akrites SIRT’s CVE Numbering Authority (CNA) work. For each case, finds the authoritative CNA; reserves and assigns CVE IDs within the Akrites CNA scope; otherwise coordinates with the authoritative CNA; publishes CVE Records with the advisory at Public Disclosure; keeps one CVE ID for a flaw shared across projects or vendors; requests CVEs for MoLR releases. \[CVD Policy §2, §10\] | Whether Akrites is the authoritative CNA for a case; CVE Record content within the Akrites CNA scope |
| Comms Lead | SIRT staff (named by the IC in a Crit-Sit) | Public communication: press, public statements and community announcements. \[Proposed\] In a Crit-Sit, also runs contact with the Finder, upstream maintainers and pre-notification partners. \[Crit-Sit Playbook §2\] | Wording and timing of public statements, within the case’s PD date and subject to the SIRT Director \[Proposed\] |

Staff enter cases under the same read-in rules as everyone else. \[Read-In Policy §3\]

### 5.2 Member roles

Member roles are held by member organizations and their employees.

| Role | Held by | Responsibilities | Decides |
| --- | --- | --- | --- |
| Premier Members/ Governing Board member and alternate | Each Premier member’s designee and alternate | Sets strategy and budget, ratifies policy, creates committees, ensures member engineering resources are available | Policy and legal matters (incl. antitrust), government and critical-infrastructure coordination, final appeals |
| General members | Member organizations at General level (no Board seat) | Take part through their PSIRT Lead(s) and member engineers; meet the member organization obligations. | None at Board level |
| PSIRT Lead and alternate | Each member organization’s designee | The member’s main point of contact for everyday operations. Provides the member’s engineers and keeps Akrites informed of their expertise, joiners and leavers; shares Akrites correspondence only as TLP allows. Additional details below | Which of the member’s engineers are provided to Akrites |
| Member engineers | Member employees named to Akrites by their PSIRT Lead | Hands-on casework: validate findings, generate and test patches, and work with read-in maintainers. May be assigned priority cases outside their expertise. Details below | None; the SIRT case coordinator assigns their work |

**Engineer commitment:** each membership class carries an annual fee and a Technical FTE requirement, set in the Member Agreement.

- **Premier members:** $250,000 annual fee; 10.0 Technical FTE.
- **General members:** $200,000 annual fee; 1.0 Technical FTE.
- **Lump sum in lieu:** a member may pay a lump sum instead of providing FTE:
  - Premier Member (no FTE): $250,000 annual fee and 0.0 Technical FTE, plus $2,000,000 or alternative in-kind contributions approved by the Governing Board.
  - General Member (no FTE): $200,000 annual fee and 0.0 Technical FTE, plus $200,000 or alternative in-kind contributions approved by the Governing Board.
- **Associate members** (pre-approved non-profits, open source projects and government entities): no fee; no Technical FTE requirement listed.

Technical FTE means full-time equivalents in technical resources available to support the Akrites effort. That includes developers taking part in remediation and the people who operate and support the infrastructure and technical services Akrites’s work depends on. \[Member Agreement\]

Counting, continuity, shortfall and reporting rules are in Engineer commitment by membership level.

#### PSIRT Lead

**Definition:** the member’s main operational contact with the SIRT, usually the lead of its own Product Security Incident Response Team. Each member has one PSIRT Lead and one alternate (as appropriate).

**Responsibilities**

- Identify member engineers for casework by expertise, stating the specific task for each case. \[Member Brief\]
- Vet each member engineer and delegate the member provides to Akrites, and answer for that vetting. \[Read-In Policy §3\]
- Tell Akrites staff when an engineer joins or leaves. \[Onboarding Procedure §9\]
- Share Akrites correspondence internally only as its TLP marking allows. \[CVD Policy §8\]
- Help review SIRT policy, process and tooling; attend the bi-monthly PSIRT Leads meeting. \[Onboarding Procedure §4\]
- Confirm or decline engineer assignments within 2 business days. \[Proposed\]
- Keep Akrites up to date on the member’s engineers and their expertise, and review the SIRT’s quarterly contribution report. \[Proposed\]

**Requirements**

- Must be an employee of the member with authority to assign its engineers. \[Proposed\]
- Must not access case material unless read in; may work cases once read in. \[Read-In Policy §4.1\]

**Access:** designated repos and Slack channels; never case repos. \[Onboarding Procedure §4\]

#### Member engineer

**Definition:** a security engineer employed by a member and contributed to Akrites. Every donated engineer is a member engineer, whatever the assignment. Member engineers are named to Akrites by their member’s PSIRT Lead.

**Assignments**

| Assignment | What it involves | How assigned | Expertise match |
| --- | --- | --- | --- |
| Casework | Validate, generate and test patches for a specific reported vulnerability | PSIRT Lead names the engineer for a stated task; SIRT reads them in \[Read-In Policy §6\] | Matched wherever possible \[Read-In Policy §2, Gate 2\]. If no available member engineer has matching expertise, the case coordinator assigns the best-suited engineer, as for a priority case \[Proposed\] |
| Priority case | Work a high-risk case when no member engineer with matching expertise is available | Case coordinator assigns from the member engineer pool based on queue priority, and asks members for more only if no one is available \[Proposed\] | Not required; must be able to learn an unfamiliar codebase \[Proposed\] |
| MoLR release | Build and test security releases for projects silent 90+ days or end-of-life branches, for up to 12 months | SIRT assigns and publishes releases as needed; the SIRT Director is brought in if issues arise, and the Governing Board only for major issues \[Proposed\] | Preferred |
| SIRT repo contribution | Policy drafts, reviews, API spec updates and project-specific guidance | Open to all member engineers \[Relationships draft\] | None |

**Responsibilities**

- Validate and test findings with SIRT cases. \[Read-In Policy §2, Gate 2\]
- Generate and test patches at the tier the SIRT assigns, under the case’s TLP label: TLP:RED at intake, TLP:AMBER+STRICT during fix development, TLP:AMBER once the upstream maintainer joins. \[CVD Policy §8; Read-In Policy §4\]
- Write and/or validate patches and work with read-in upstream maintainers in the case workspace; maintainers review and accept patches and keep final authority over the fix. The SIRT case coordinator handles all outside contact unless they authorize direct contact for a case. \[Proposed\]
- Follow each project’s coding standards and conventions, and weigh compatibility, performance, upgrade friction and downstream impact. \[Proposed\]
- Design and run tests that guard against regressions and breaking changes. \[Proposed\]
- Monitor case correspondence and report new vulnerabilities through the Akrites reporting channel (SECURITY.md). \[Read-In Engineer Quick Reference\]
- Tell the SIRT case coordinator and the PSIRT Lead promptly if they can no longer complete an assignment. \[Proposed\]

**Requirements for all member engineers**

- Must be named to Akrites by the member’s PSIRT Lead. \[Onboarding Procedure §6\]
- Must acknowledge the Read-In Notice for each case before any case access \[Read-In Policy §3\]. The member organization accepts the Code of Conduct and antitrust acknowledgment once, in the Member Agreement, not each engineer. \[Read-In Policy §3\]
- Must pass the Three-Gate Test for each case. \[Read-In Policy §2\]
- Must declare their package, language and ecosystem expertise through their PSIRT Lead. \[Proposed\]
- Should have experience contributing to open source projects and their review processes. \[Proposed\]
- Must disclose any conflict of interest, such as their employer being a downstream consumer of the affected project; the case coordinator decides whether they stay on the case. \[Proposed\]

**Additional requirements by assignment**

- **Priority case:** knowledge of common vulnerability classes (injection, deserialization, memory safety, authentication and authorization weaknesses) in at least one ecosystem; a record of becoming effective in unfamiliar codebases; strong testing judgment. \[Proposed\]

**Access:** Casework and priority cases give the case workspace for that case, at the assigned tier. \[Read-In Policy §6\]

## 6. Engineer commitment by membership level

Each member’s commitment is:

- **Premier:** 10.0 Technical FTE, delivered through named member engineers.
- **General:** 1.0 Technical FTE, delivered through named member engineers.
- **Counting:** all Technical FTE counts toward the commitment: member engineers on assigned casework, priority cases and MoLR releases, and technical staff who operate and support the infrastructure and technical services Akrites’s work depends on. Time on a member’s own reported cases does not, since CVD §12 already requires it. \[Proposed\]
- **Continuity:** when a member engineer leaves, the member names a replacement within 30 days. \[Proposed\]
- **Shortfall:** delivering under 80% of the commitment in a quarter. The SIRT raises it with the PSIRT Lead first; if it continues into a second quarter, it goes to the Governing Board. \[Proposed\]
- **Measured by:** Technical FTE delivered and cases supported. The SIRT generates a quarterly report for each member organization from case coordinator records and sends it to the member to review; the Executive Director raises results with Governing Board representatives as needed. \[Proposed\]

## 7. Access and read-in requirements

A member engineer reaches case material only after five steps, all under the Read-In Policy (§2, §3, §6) unless marked.

1. **Identify:** the PSIRT Lead names the engineer by expertise and states the specific task for this case.
2. **Prerequisites:** the engineer acknowledges the Read-In Notice for the case. The PSIRT Lead has vetted the engineer, and the member accepted the Code of Conduct and antitrust acknowledgment in the Member Agreement.
3. **Three-Gate Test:** the SIRT confirms need-to-know for this case, capacity and commitment to contribute, and vetted identity and affiliation.
4. **Tier:** the SIRT approves the read-in and assigns the tier, which sets the TLP level.
5. **Spin-down:** access ends when the case or engagement ends, or when the PSIRT Lead reports the engineer has left. \[Read-In Policy §8\]

### 7.1 TLP by engagement mode

| Engagement mode | What it looks like | TLP level |
| --- | --- | --- |
| Case-based casework | Validating, generating and testing patches for a specific reported vulnerability | TLP:AMBER+STRICT during fix development; TLP:AMBER once upstream joins (CVD Policy §8) |
| MoLR support | Building and testing last-resort releases, up to 12 months, published by the SIRT | TLP:AMBER+STRICT |
| Upstream invitation | Direct contribution to a high-profile project (e.g., the kernel) at a maintainer’s invitation; outside Akrites casework | TLP:CLEAR, or the project’s own rules |

### 7.2 Standing access by group

| Group | Onboarded through | Meetings and updates | Access |
| --- | --- | --- | --- |
| Governing Board | LFX committee, mailing list, meetings; optional #all-akrites Slack invitation | Board meetings; weekly email on progress, metrics and membership | No live case detail |
| PSIRT Leads | Slack, LFX, GitHub | Bi-monthly PSIRT Leads meeting | Designated repos and Slack channels; never case repos |
| extended-sirt | LFX committee and mailing list | Monthly email | No case access |

## 8. Follow-ups

These items are owned by the SIRT Director unless another owner is named.

- [ ] Review total committed Technical FTE against expected case volume, clearinghouse intake and MoLR engagements each quarter, alongside the contribution report.
- [ ] SIRT Technical Lead: document the risk-scoring method, its full factor list and the score that makes a case a priority case.
- [ ] Revisit clearinghouse intake under CVD §12 as Akrites matures. Today clearinghouses submit under a sponsoring member, so no change is needed yet.
- **MoLR release:** explore and test staffing requirements before making any of them mandatory. Today the MoLR Procedure says the staffing member commits a named engineer and a backup for the full 12-month engagement, and both are read in under the Read-In Policy. \[MoLR Procedure, Step 0\]

---

## Change history

| Version | Date | Change |
| --- | --- | --- |
| 0.1 | 2026-12-17 | Initial draft. |
| 0.2 | 2026-12-18 | Renamed from "Member Engineering Roles and Requirements Guidelines". The document defines every Akrites role, not only member engineering. |
