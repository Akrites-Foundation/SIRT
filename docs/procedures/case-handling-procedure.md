# Case Handling Procedure

**Type:** Procedure
**Owner:** Akrites SIRT
**Approver:** SIRT Director
**Version:** 0.7
**Formerly titled:** Intake Runbook
**Status:** Draft — for Akrites SIRT review. Open items for the TAP developers are marked **[TAP-Qnn]** and collected in [Appendix A](#appendix-a-open-questions-for-the-tap-developers).

Step-by-step actions for the Akrites Case Coordinator, Member engineers and the rest of the SIRT, keyed to the nine-phase
lifecycle in the [Akrites CVD Policy](../policies/cvd-policy.md). This is how we handle every case once The Akrites Pipeline ("TAP") is running. The [GitHub Fallback Case Handling Procedure](github-fallback-case-handling-procedure.md) is the temporary, manual version for when we have to work outside TAP; every step in it is carried into this procedure ([Appendix B](#appendix-b-github-fallback-parity-matrix)).
Templates referenced below are in [`templates/notification-templates.md`](../../templates/notification-templates.md). Default handling for pre-disclosure material follows the phased TLP table in CVD Policy §8 (TLP:RED at intake).  For the reasoning behind each step and what a good outcome looks like for each party, see the [CVD Process](../processes/cvd-process.md).

> **Short version:** a lean, visual working version of this procedure (decision tree, phases, clocks, verdicts, assessment note) is at [Case Handling Procedure (lean)](https://claude.ai/artifact/JkVBTB3oXob3ipyZdCgoTt). This page keeps the detail and the open questions.

> **Drafting notes (delete before approval).**
> - **[TAP-Qnn]** marks something we need from the TAP developers: how TAP does it, whether it is automated or human, or whether it exists at all. Where the text says what *we* expect, treat it as a requirement to confirm, not a description of TAP.
> - Text carried over from the GitHub fallback keeps its meaning. Platform words (issue, label, private repository, pull request) are replaced with TAP-neutral words (case, state, case workspace, draft patch) until TAP-Q01 and TAP-Q08 are answered.
> - Aligned with the [CVD Policy](../policies/cvd-policy.md) v1.10 (timelines as set in v1.9, 2026-12-01), the [Read-In Policy](../policies/read-in-policy.md) and [Read-In Procedure](read-in-procedure.md), [Pipeline Timelines](../reference/pipeline-timelines.md), and the [TAP Intake API](../reference/tap-intake-api-specification.md) and [Member Portal API](../reference/tap-member-portal-api-specification.md) specifications, as of repository commit `a96f0cf` (2026-12-18). Where this procedure and a policy differ, the policy governs.
> - Case states use the labels the GitHub fallback uses; whether TAP should change them is TAP-Q08. Tiers and TLP follow the Read-In Policy, which is more recent than the TAP API specifications; where the specifications differ, TAP is asked to change (TAP-Q27).
> - The GitHub fallback is not changed by this update; it stays in use for now.
> - Decisions that are the SIRT's, not the TAP developers', are in [Appendix C](#appendix-c-open-decisions-for-the-sirt).

```
Discover → Deduplicate & Triage → Validate → Coordination → Patch → Test → Document → Distribute → Disclose
```

---

## Roles and ground rules

### Roles

| Role | Who | Responsible for |
| --- | --- | --- |
| **Akrites Case Coordinator** | Akrites staff on the Akrites SIRT (not a Member engineer). The responder on duty. Tier 0. | Works the queue every business day; picks up each report after automated triage; prioritizes and assigns it to a Member engineer; reviews the assessment; approves each read-in (Three-Gate Test, prerequisites, exclusion check, tier) and keeps the case read-in log; is accountable for publication at PD; owns the case through Public Disclosure; escalates anything stuck. |
| **Member engineer** | An engineer seconded from a member organization. Tier 1 once read in to the case. | The human validation step: reproduces, confirms root cause and affected versions, scores, checks the proposed patch and draft report, and writes the assessment note. May edit the draft patch and report directly. |
| **Impacted Members' PSIRT leads** | Looked up from each Member's prioritized package list; vetted at onboarding. | Fix development and confirmation for High and Critical cases (Tier 1). |
| **Akrites SIRT Director** | Approver. | Decides disagreements, interest conflicts for the Case Coordinator, escalations and appeals (CVD Policy §15), and declares a Critical Situation (then brings in an Incident Commander; see the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md)). |
| **Akrites SIRT** | The persistent `SIRT-Team` group. | Can be tagged as reviewer or assignee; reports upstream anything marked ready for submission or public intake. |
| **Finder** | The reporter. Tier 0 under the [Read-In Policy](../policies/read-in-policy.md). | Receives the acknowledgement, outcome and timeline notices; credited per their choice (named, clearinghouse or anonymous). An anonymous Finder is not read in to the case workspace and gets no status updates; the SIRT relays information through the reporting channel. |
| **Upstream maintainer** | Owner of the affected project. | Has the final say on the embargo and the PD date. |

> **[TAP-Q05]** Needed from TAP developers: how TAP models these roles and per-case access, and how it enforces that nobody sees a case until read in. **[TAP-Q07]** How a case reaches the Case Coordinator queue and how the `SIRT-Team` group is represented.

### Before you start (everyone)

- **Be read in, for this case.** Read-in is per case and scoped to that case's workspace; Akrites membership does not confer it. You must be read in under the [Read-In Policy](../policies/read-in-policy.md) and [Read-In Procedure](read-in-procedure.md) before you open a case: the Akrites Case Coordinator checks and logs the three gates, the prerequisites and the exclusion check, and you acknowledge the Read-In Notice before access is enabled. If you are not read in, stop and tell the Case Coordinator.
- **Keep it private.** Work only inside the case in TAP. No public issues, pull requests or CI runs. Use only confidential, access-controlled AI tooling, never public AI services ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md)).
- **Tell the Akrites Case Coordinator about any interest.** If you maintain the affected project, or it is your employer's product or a competitor's, say so before you assess. The Case Coordinator decides whether you can proceed. If the Case Coordinator has the interest, the SIRT Director decides whether they can proceed or must hand off the case.
- **Document your work and contribute to drafts.** Record everything you did in the case. If you see something to fix in the draft patch or report, update it yourself; everything is in draft. Doing more of this saves everyone time.

> **[TAP-Q06]** Needed from TAP developers: where an interest declaration is recorded, whether TAP can detect likely conflicts (employer, maintainer) when assigning, and how a case is handed off if the Case Coordinator has the conflict.

---

## The case record and workspace

**Identifiers.** TAP already issues a **receipt** (`SUB-…`) for each submission, accepts an optional Member-supplied `external_id`, places the submission on a **vulnerability** (short handle `vuln_ref`, `VUL-…`), and coordinates that vulnerability's disclosure in a **case** (short handle `case_ref`); a case can hold several vulnerabilities, and a duplicate is merged into another vulnerability ([Member Portal API](../reference/tap-member-portal-api-specification.md)). This procedure uses the case handle as the tracking ID. In the fallback the ID is `ACT-<n>` (Akrites Case Tracking) on the issue in the private `AK-<project>` repository. A case imported from the fallback gets a new TAP case handle, and its fallback ID is recorded as the submission's `external_id`. TAP handles also start with `ACT-`, and issue numbers repeat across repositories, so write a fallback ID with its repository: `AK-<project>-<n>` (`external_id` does not accept `#`).

> **[TAP-Q01]** Needed from TAP developers: how case, vulnerability and project relate (one case per project?), where the case workspace (discussion, drafts, evidence) lives, and how cases opened in the GitHub fallback are imported into TAP with their T0, state and history preserved.

**Case discussion** happens in the case itself. Cases do not get their own Slack channels, and no private GitHub Security Advisory is opened for a case. Everything private (case, patch, reproducer, evidence) stays in the case workspace, never in a public repository.

> **[TAP-Q20]** Needed from TAP developers: confirm where case discussion, drafts and evidence live (the fallback uses comments on a private issue and draft pull requests), how a Finder read in at Tier 0 takes part, and what notifications people get. A report filed through GitHub private vulnerability reporting already exists as a draft advisory on the reporter's side; how it is brought into TAP is under TAP-Q02.

**The case record** is opened at intake and kept current as the case moves. It holds:

- Tracking ID, submission receipt, `external_id`, vulnerability and case handles, reporter (Finder), date received, **T0** (the moment the intake API receives the report)
- Project, claimed and confirmed versions, maintainer contacts
- Current TLP label and disclosure status
- Priority: source tier, provisional then confirmed SSVC outcome, any active-exploitation override, and any time spent in Needs info ([Prioritization](#prioritization))
- Severity label, CVSS v4.0 vector and score, CWE
- Assigned Member engineer, current state, and the reporter's own severity estimate (never overwritten)
- The Finder's credit choice (named, clearinghouse or anonymous; confirmed again before PD), and the AI-use record for the Finder and for the SIRT, including whether the Finder's tooling was a public service or a confidential one and the resulting embargo eligibility (CVD Policy §4.3, §8, §13)
- Target PD date, agreed PD date, the **TLP restriction period** (designated to run until the agreed PD date and recorded when the case opens, CVD Policy §8), who is participating, and the publication permissions agreed with the Finder and upstream
- Upstream submission attempts (see the [contact attempt log](../../templates/contact-attempt-log.md)) and acknowledgement status
- Each read-in, logged in the [case read-in log](../../templates/case-read-in-log-template.csv)
- CVE ID, authoritative CNA, advisory and OSV record references

> **[TAP-Q25]** Needed from TAP developers: which of these fields TAP stores natively, and whether the read-in log and contact attempt log are TAP records or the existing CSV and markdown templates.

---

## Case states

A case is always in one state. States are not linear: a case can move back and forth as it needs to. The names below are the labels the GitHub fallback uses, so a case reads the same in both procedures. TAP's own status values differ (see TAP-Q08).

| State | When it applies | Who acts |
| --- | --- | --- |
| `action: need-triage` | Starting point. Forces the Case Coordinator to look at the report and triage it. Should not stick for long. | Akrites Case Coordinator |
| `action: need-SME-review` | The assessment is inconclusive, or a proposal was sent back for another look. The comment says what needs review. | Member engineers |
| `action: need-SIRT-review` | Anything else the Member engineer wants the Case Coordinator's eyes on: changes they propose to the patch or report before it goes to upstream (if they would rather not make them), or questions about the issue. The Case Coordinator reviews first and takes it to the Director only if a decision is needed. | Akrites Case Coordinator |
| `action: need-more-artifacts` | Something is missing: not enough information to validate (ask the Finder), or no usable draft patch and the Member engineer cannot generate one. The comment says what is missing. | Finder (information); Case Coordinator (patch) |
| `action: public-intake-report` | Triaged as a non-vulnerability (hardening, defense-in-depth, non-security bug) that can be filed publicly upstream. Anything that is a vulnerability goes the private route. | Akrites SIRT |
| `already-fixed-upstream` | The Member engineer confirmed upstream already fixed it. The note records the fixed version and the commit or link. The Case Coordinator reviews before closing. | Member engineer proposes and applies; Case Coordinator reviews |
| `action: ready-for-submission` | Human validation is complete and the case is ready to go to upstream. | Member engineer proposes; Case Coordinator confirms |
| `submitted: not-acknowledged-yet` | Sent to upstream, no receipt yet. Normal for a while, but must not linger. | Akrites SIRT |
| `submitted: delayed-upstream-acceptance` | Reported upstream but stuck or slow to be accepted (their validation, no response, anything else). Subjective, but gets attention once tagged. | Akrites SIRT |
| `submitted: accepted-upstream` | Upstream accepted. The case stays open until [Before closing a case](#before-closing-a-case) is complete. | Akrites SIRT |
| `blocked: EMBARGOED` | Under a special embargo; it stays here for now. | Akrites SIRT |
| `severity: critical / high / medium / low` | The provisional severity from the assessment ([Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) §2). Sets the target time to Public Disclosure. | Member engineer proposes; Case Coordinator applies |
| `invalid` / `duplicate` / `wontfix` | Applied before closing a case that is not being worked. | Member engineer proposes; Case Coordinator applies |

```mermaid
flowchart TD
    intake([Report received by the intake API]) --> auto["Automated dedup, enrichment, triage"]
    auto --> triage["action: need-triage"]

    triage -->|Case Coordinator prioritizes and assigns a Member engineer| assess[Member engineer assesses]

    assess -->|missing information, or no usable patch| artifacts["action: need-more-artifacts"]
    assess -->|invalid / duplicate / wontfix| label-before-close[Apply 'invalid' / 'duplicate' / 'wontfix'] --> closed
    assess -->|already fixed upstream| fixed-upstream["already-fixed-upstream"] --> closed
    assess -->|not a vulnerability: hardening / non-security bug| hardening["action: public-intake-report"]
    assess -->|inconclusive| sme["action: need-SME-review"]
    assess -->|proposed changes or questions for the Case Coordinator| sirt["action: need-SIRT-review"]
    assess -->|vulnerability, report well formed| proposed["action: ready-for-submission (proposed)"]

    artifacts -->|reporter supplies detail| triage
    artifacts -->|Case Coordinator arranges the patch| triage
    artifacts -->|stale, no response| closed

    sme -->|clear call, worth reporting| proposed
    sme -->|defense-in-depth| hardening
    sme -->|need evidence to decide| artifacts
    sme -->|disagreement| director["SIRT Director decides"]
    sirt --> coord["Case Coordinator acts"]
    coord -->|needs Director decision| director
    director -->|vulnerability| ready
    director -->|hardening or non-security bug| hardening
    director -->|invalid| label-before-close

    proposed -->|Case Coordinator agrees| ready["action: ready-for-submission"]
    proposed -->|Case Coordinator finds it inconclusive: remove state| sme

    ready -->|no acknowledgement from the project| submitted-noack["submitted: not-acknowledged-yet"]
    ready -->|something delays acceptance| submitted-stuck["submitted: delayed-upstream-acceptance"]
    submitted-noack --> submitted-stuck
    submitted-stuck --> submitted-noack

    ready -->|accepted by upstream| submitted-accept["submitted: accepted-upstream"] --> closed
    submitted-noack --> submitted-accept
    submitted-stuck --> submitted-accept
```

> **[TAP-Q08]** Needed from TAP developers: should TAP use these labels? The Member Portal API publishes different status values. Also which transitions TAP allows (including backwards moves), who may set each state (propose versus confirm), and whether every change is audit-logged. **[TAP-Q04]** What the automated triage sets before the case reaches `action: need-triage`.

---

## Service levels and operating rhythm

These internal targets sit inside the public commitments in CVD Policy §5 (acknowledge within 2 business days; initial assessment within 10). The severity label sets the case's target time to Public Disclosure (CVD Policy §8). All pipeline timelines are collected in [Pipeline Timelines](../reference/pipeline-timelines.md).

| Target | Measured objective |
| --- | --- |
| **Under 2 hours** | Automated intake, deduplication and enrichment, for every severity. |
| **10 business days** | Initial SIRT assessment: whether the report is a vulnerability, a non-security bug or expected behavior (CVD Policy §5). |
| **1 business day** | The Akrites Case Coordinator reviews the queue and responds to assigned tasks. |
| **2 business days** | The Case Coordinator acknowledges each new report to the Finder (Template 1). The assigned Member engineer accepts the case, or says they cannot take it. |
| **7 days** | High and Critical: review. The Member engineer's assessment and the Case Coordinator's review are done, and the SIRT has confirmed the report is ready (the [definition of done](#definition-of-done-for-an-assessment)). |
| **7 days after that** | High and Critical: the SIRT finalizes the report and patch and contacts upstream, first contact included. If upstream does not acknowledge, follow the [MoLR Procedure ladder](molr-procedure.md#contact-and-escalation-ladder) and log every attempt in the [contact attempt log](../../templates/contact-attempt-log.md). |
| **7 days from T0** | Low and Medium: review, report and patch are finished and upstream is contacted (CVD Policy §8; internal target 2 business days). |
| **3 and 10 business days** | A Finder's or maintainer's appeal is acknowledged within 3 business days and the SIRT works to resolve it within 10 (CVD Policy §15). |

The 1-day, 2-day and 7-day internal targets are carried over from the fallback and sit inside the public commitments. Fix development for High and Critical follows the [timeline by severity](#timeline-by-severity): 7 days for High, up to 14 days for Critical. TAP-specific internal targets are to be confirmed ([Appendix C](#appendix-c-open-decisions-for-the-sirt), items 5 and 6).

**Daily:** the Case Coordinator checks the queue. The SIRT makes sure anything in `action: ready-for-submission` or `action: public-intake-report` is reported upstream accordingly. The goal is that no vulnerability is dropped, and fixes get upstream first.

**The Case Coordinator ensures** the queue gets attention every day and every report has an owner; reports with missing information get good questions based on the [upstream report template](../../templates/upstream-report-template.txt); every report is assigned to a Member engineer by severity and prioritization; every `action:` state is acted on daily; every case reaches Public Disclosure on time; every vulnerability is reported upstream with a drafted patch; anything stuck, and any disagreement, goes to the SIRT Director.

**Member engineers ensure** the assessment is written up in the case; reports are well formed against the upstream report template; the issue is checked against the project's threat model (usually found online); and the right subject-matter expert is found when the assessment is inconclusive (`action: need-SME-review`).

> **[TAP-Q09]** Needed from TAP developers: how TAP starts and stops these clocks (T0 definition, business-day calendar, pause for Needs info and for a declared Crit-Sit) and whether it alerts on a missed target. **[TAP-Q07]** Queue views, assignment, acceptance timers and daily reminders.

---

### 1. Discover — intake & acknowledge  ⏱ ack within 2 business days
- Confirm the channel (CVD Policy §4): the **TAP intake API** (Member organizations, with an organization API token), **GitHub private vulnerability reporting** on the SIRT repository, or encrypted email to
  `SIRT@Akrites.dev`, or a report entered by a Member engineer or Case Coordinator. Intake is open to member reports now; public and anonymous reports open later (CVD Policy §12). If it arrived the "wrong" way (public
  issue, wrong list), move it private and continue — don't penalize the Finder. **Never** open a vulnerability case in a public repository; the only exception is a finding triaged as `action: public-intake-report`.
- The intake API accepts the submission, issues a receipt and starts **T0**. Automation then deduplicates, enriches and triages it (under 2 hours) and places it on a vulnerability; Akrites coordinates that vulnerability's disclosure in a case.
- Check the report has what CVD Policy §4.3 asks for: affected project, version and repository link; environment; reproduction and PoC; impact; any embargo timing the Finder wants; whether and how to credit them; and **whether and how the Finder used AI or LLM tooling, and whether it was a public service or a confidential one**. A report developed with a public hosted AI service has **no embargo available** and is handled on an accelerated, assume-exposed basis (CVD Policy §8). Record the credit choice (named, clearinghouse or anonymous).
- Assign a tracking ID and open the case record ([The case record](#the-case-record-and-workspace)): reporter, date, project, claimed versions, current TLP label, disclosure status, maintainer contacts, and PD date (once set). Keep it current as the case moves; record each read-in in the [case read-in log](../../templates/case-read-in-log-template.csv).
- **Pick up the report.** The Case Coordinator takes cases in `action: need-triage` once import and scaffolding are done. Check the report is TLP:RED and that nobody who is not read in can see it.
- Send **Template 1 (Acknowledgement)** within 2 business days. Set the report to TLP:RED.
- Designate the **TLP restriction period** to run until the agreed PD date and record it when the case opens (CVD Policy §8). The Charter default is 30 days and every severity target runs past it.

> **[TAP-Q02]** Needed from TAP developers: the intake API spec covers submissions by Member organizations only. How do reports filed by GitHub private vulnerability reporting or email, and reports entered by staff, reach TAP? How is a wrong-channel report moved private, and when does T0 start for each? **[TAP-Q04]** The intake API can email the submitter at milestones (`notify`): does that replace or sit beside Template 1 and the outcome templates? **[TAP-Q28]** The API has no fields for the credit choice, public versus confidential AI tooling, requested embargo timing, environment or impact; how are they captured?

### 2. Deduplicate & Triage — is it new, and is it a security issue?
- **Automated first pass.** Check for duplicates against cases in flight and compare against prior risk assessments, threat models and bug bars. Automation proposes a verdict, a provisional SSVC outcome and any exploitation evidence. These are proposals; the human validation in step 3 confirms them.
- If duplicate, merge and send [Play 13 (co-finder)](../playbooks/communications-playbook.md) when the Finder found it independently.
- The **Case Coordinator prioritizes** (source tier, provisional SSVC outcome, any active-exploitation override, then age; see [Prioritization](#prioritization)). A report with evidence of exploitation in the wild goes first: tell the SIRT Director now and follow the accelerated track in CVD Policy §9. Record the tier, SSVC outcome and override in the case record.
- The Case Coordinator **assigns a Member engineer** by severity and prioritization, comments with what is expected and when, and removes `action: need-triage`. If nobody accepts within 2 business days, find someone else. Cases are not verified before they are assigned.
- The Member engineer must be **read in to the case first** (Tier 1: Three-Gate Test, prerequisites, Read-In Notice acknowledged, logged; [Read-In Procedure](read-in-procedure.md) §2). When Tier 1 analysis begins, the case is labelled **TLP:AMBER+STRICT** ([Read-In Policy](../policies/read-in-policy.md) §4).
- **Needs info:** a report missing what triage or validation needs moves to `action: need-more-artifacts`; ask the Finder for the exact list.
- Send **Template 2a or 2b** once the outcome is confirmed by a human (step 3). If not a vulnerability, explain the reasoning and close or route it ([Non-vulnerability outcomes](#non-vulnerability-outcomes)).

> **[TAP-Q03]** Needed from TAP developers: exactly what deduplication and enrichment check (open and closed cases, upstream issues and advisories), how confident a match must be to merge, and what a human sees afterwards. **[TAP-Q04]** What triage outputs are produced and whether any outbound message is ever sent without a human. **[TAP-Q05]** Whether Member invitations are still automatic by each Member's prioritized package list, and how a declined invitation is handled. **[TAP-Q07]** How assignment and the 2-business-day acceptance timer work.

### 3. Validate — confirm & reproduce
The Member engineer is the human validation step for what automation proposed. They check **severity** (reproduce and confirm the root cause), the **patch** (a draft should already be in place; if not, generate one or set `action: need-more-artifacts`), and the **report** (accuracy and completeness).

| # | Step | Done when |
| --- | --- | --- |
| E1 | **Accept or decline** the assignment within 2 business days. If you cannot take it, say so and name someone who can. | You have accepted, or the Case Coordinator knows to find someone else. |
| E2 | **Check it is complete.** It needs the affected project, a version or commit, the impact, and steps to reproduce. If something is missing, comment with the exact list and set `action: need-more-artifacts`. | You have what you need, or you are waiting on the Finder. |
| E3 | **Check for duplicates.** Search open and closed cases and the upstream project's issues and security advisories. If it is a duplicate, link the original and tell the Case Coordinator (who follows Play 13 for an independent co-finder). If upstream already fixed it, see the already-fixed-upstream verdict in E4. | You have recorded what you searched and found. |
| E4 | **Make the first-pass call** using the [verdict table](#first-pass-verdicts). If unsure, set `action: need-SME-review`. For anything that is not a vulnerability, write the verdict and reason in the note and tell the Case Coordinator, who tells the Finder and applies the state. For already fixed upstream, you apply it yourself. | The note records one of the five verdicts. |
| E5 | **Reproduce it** in an isolated environment (a container, a VM, or a sanitizer build). Record what you ran and saw. If you cannot reproduce it, say exactly what you tried and ask for what is missing (`action: need-more-artifacts`). | Status is `reproduced` or `not reproduced`, with environment and a one-line note. |
| E6 | **Confirm the affected versions and root cause.** Give an exact commit or version, not only a range. Say which you confirmed by running and which you inferred from reading code. Name the root cause as a CWE. | Versions and CWE are in the note. |
| E7 | **Check the threat model.** Find the project's threat model or security policy. Say whether the issue is inside it, and link what you used. If none, say so. | The note says inside, outside, or no threat model found. |
| E8 | **Score it.** Work out the CVSS v4.0 vector and base score with the FIRST calculator. Record the Finder's estimate too and do not overwrite it. Choose the severity label from the [Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) §2; set it outside the range only for a written technical reason. Confirm or adjust the provisional SSVC outcome (Act, Attend, Track\*, Track; Layer 4) and whether there is evidence of exploitation. | Vector, score, severity label and SSVC outcome are in the note. |
| E9 | **Write the [assessment note](#the-assessment-note)** as a comment on the case and, for a vulnerability, start the [upstream report](../../templates/upstream-report-template.txt): sections 1 to 3 (description, impact, reproduction). | The note is posted. |
| E10 | **Hand it back.** For a vulnerability, propose `action: ready-for-submission`. If the patch or report needs changes and you are comfortable, make them yourself. If something is missing, set `action: need-more-artifacts`. If you want the Case Coordinator's eyes first, set `action: need-SIRT-review`. If inconclusive, set `action: need-SME-review` and say why. Keep helping if the Case Coordinator or upstream has questions. | The Case Coordinator has the note and a state to act on. |

**Case Coordinator review.** When the Member engineer proposes `action: ready-for-submission`, check the note against the [definition of done](#definition-of-done-for-an-assessment). If you agree, apply the `severity:` label, tell the Finder the outcome where it is not a vulnerability (Template 2a or 2b), and move on to step 4. If the note is inconclusive or does not meet the definition of done (for example incomplete validation, a CVSS score that does not match the severity level, or gaps in the report), remove `action: ready-for-submission`, set `action: need-SME-review`, and comment on what needs another look.

**Also in this step:**
- **CNA and CVE.** Determine the authoritative CNA (CVD Policy §2). If the issue is within the Akrites SIRT's CNA scope, reserve the **CVE ID** now (CVD Policy §7, phase 3); otherwise coordinate with the authoritative CNA so that a single CVE ID is used. Hardening findings get no CVE.
- **AI use and embargo eligibility.** Record the Finder's AI use and classify the report's embargo eligibility: one developed with a public hosted AI service has no embargo available and is handled on an accelerated, assume-exposed basis (CVD Policy §8; [Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md) §4.3).
- No private GitHub Security Advisory is opened. The Owner and any needed maintainers are engaged through the hand-off in step 4, and a read-in Finder stays involved as a Tier 0 participant.
- **AI Tooling Guardrail:** Put case artifacts, PoCs, and code only through confidential, access-controlled AI tooling (self-hosted, enterprise with contractual no-training/confidentiality terms, or the SIRT environment) — never public AI services ([AI-use policy](../policies/attribution-and-ai-use-disclosure-policy.md)). Operational controls are in the [AI Operations Guidelines](../guidelines/ai-operations-guidelines.md).
- **If you disagree:** if the Case Coordinator and Member engineer disagree about the verdict or severity, each writes their point of view in the case with reasons and evidence. Then escalate to the **SIRT Director** right away; do not wait. The Director decides. Never close a case only because people could not agree.

> **[TAP-Q10]** Needed from TAP developers: whether the assessment note is a structured form (with the definition of done enforced) or free text, whether a CVSS v4.0 / SSVC calculator is built in, and that the Finder's estimate is stored separately. **[TAP-Q11]** Where reproducers, PoCs and evidence are stored, whether TAP offers an isolated reproduction environment, how automation's own AI use is logged, and where the Finder's AI use and embargo eligibility are recorded. **[TAP-Q06]** Interest declarations.

### 4. Coordination — embargo & disclosure date
Steps 4 and 5 overlap in practice. For High and Critical cases the draft patch (step 5) is ready before the hand-off to upstream, and the embargo is agreed once upstream acknowledges. The sub-steps below are in the order they happen. **[Appendix C, item 1]**

**4.1 Set up the case and read people in** — Case Coordinator
- Write T0, the severity label, the target PD from the [timeline](#timeline-by-severity), and the TLP restriction period in the case record.
- Identify read-in **Collaborators** (need-to-know only) and read each one in under the [Read-In Policy](../policies/read-in-policy.md), following [Read-In Procedure](read-in-procedure.md) §2: the person is nominated with a stated role; the Case Coordinator evaluates the **Three-Gate Test** (need-to-know, capacity to contribute, vetted identity), checks the prerequisites and the exclusion check, and assigns **one tier**; the person acknowledges the Read-In Notice **before** access is enabled; access is scoped to this case, logged in the case read-in log, and set to expire.
  - **Tier 0:** the Finder and the SIRT, including the Case Coordinator. A Finder needs prerequisites 1, 3 and 5 only. An anonymous Finder is not read in; the SIRT relays information through the reporting channel.
  - **Tier 1:** analysts and patch authors, including the impacted Members' PSIRT leads. The assigned Member engineer was read in at step 2. A PSIRT lead is vetted when their Member joins, and the Member's PSIRT lead vets the Member's engineers; the Case Coordinator relies on that vetting for Gate 3 and does not repeat it, and may rely on a PSIRT lead's onboarding vetting for Gate 2 as well. Gate 1 is assessed fresh and the exclusion check re-run ([Read-In Policy](../policies/read-in-policy.md) §2, §3 and §7). Look the leads up from each Member's prioritized package list.
  - **Tier 1.5:** the upstream maintainer or security team of the affected project, read in when the analysis and proposed patch are ready to share (see 4.4). Prerequisites 1, 3 and 5. A maintainer's verified identity and acknowledged Read-In Notice are kept on the roster and reused for later cases while the record is current (12 months, same project, same verified channel, unchanged Notice terms); the Case Coordinator still assesses Gate 1 fresh and re-runs the exclusion check ([Read-In Policy](../policies/read-in-policy.md) §7). If the project's published policy says its maintainers do not sign agreements, follow [Read-In Procedure](read-in-procedure.md) §7. See also the [Upstream Maintainer Relationship Process](../processes/upstream-maintainer-relationship-process.md) (draft).
  - **Tier 2:** patch testers (read in when a testable patch exists) and distribution partners or pre-disclosure rings (read in at a defined lead time before PD); see [step 8](#8-distribute--stage-for-simultaneous-availability).
  - **Tier 3:** second-order distributors (CDNs, package registries, Linux distributions), read in last, typically 7 to 14 days before PD.
  - **Tier 3.5 (optional):** international coordinators and strategic partners, at most 24 hours before PD.
- Automatic Member invitations do not grant access: the PSIRT lead still meets every prerequisite, including the Read-In Notice, first. Membership does not confer read-in. Emergency read-in (up to 72 hours) is an exception path only ([Read-In Procedure](read-in-procedure.md) §4).
- Decide whether an embargo is required.
- Prepare the **leak contingency** (Template 5): what to tell Consumers if details surface early.

> **[TAP-Q27]** Needed from TAP developers: this procedure uses the Read-In Policy tiers and TLP labels. Please update TAP's case `tier` and `tlp` values to match, and confirm what the Member Portal shows to organizations and when. **[TAP-Q05]** Will TAP refuse access until the Read-In Notice acknowledgement is logged?

**4.2 Hand off to upstream** — once a draft patch exists
- Finish the [upstream report](../../templates/upstream-report-template.txt) (sections 4 to 7: analysis, patch or mitigation, embargo, credit) and attach the drafted patch. Check the report and the patch before sending: reproduction evidence and upstream version recorded and a technical follow-up owner named; maintainers, recipients and delivery channel confirmed with encrypted delivery agreed for private patches and reproducers; and the actual recipients (including any addresses added automatically) match the agreed disclosure scope ([Case checkpoints](#case-checkpoints)).
- Send it as **TLP:AMBER+STRICT**, by GitHub private vulnerability reporting or the project's `security.md` contact (a pull request for Low and Medium, where the generated patch goes out as it is).
- Set `submitted: not-acknowledged-yet`, tell the Finder in writing the date the upstream disclosure period starts (CVD Policy §7), and log the attempt in the [contact attempt log](../../templates/contact-attempt-log.md). The 30-day upstream embargo starts when the SIRT hands the case off to upstream (CVD Policy §8).
- Timing: within 7 days of the patch being ready for High and Critical (Low/Medium: within 7 days of T0).

**4.3 Get upstream to acknowledge**
- If upstream does not reply, follow the [MoLR Procedure ladder](molr-procedure.md#contact-and-escalation-ladder): re-send at 3 days, escalate at 7. Log every attempt. If acceptance seems stuck for any reason, set `submitted: delayed-upstream-acceptance`.
- Upstream cannot be reached or will not act: follow the MoLR Procedure. **Do not publish on your own;** the SIRT Director decides.

**4.4 Agree the embargo and PD date**
- When the maintainer acknowledges and joins, set `submitted: accepted-upstream`, change the TLP to **AMBER**, and read them in at Tier 1.5.
- Propose the **Public Disclosure (PD)** date to the maintainer, who has final say. Proposed upstream embargo: 30 days (total target time to PD: **under 37 days** Low/Med, **under 44 days** High, **under 51 days** Critical). Keep the Finder informed.
- Record the agreed release trigger or date, who is participating, and the publication permissions agreed with the Finder and upstream. Align the advisory to the upstream release.
- A case under a special embargo goes to `blocked: EMBARGOED`.
- Defer to the upstream project's own disclosure policy where it has one; where several parties are involved the tightest binding constraint governs the synchronized window ([Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md)). The maintainer decides the PD date, including any extension; the SIRT advises, negotiates the date and consults the Finder; the SIRT Director is the SIRT's final decision point. A PD later than the severity target needs a written rationale and Governing Board awareness (CVD Policy §8; Embargo Handling Guidelines §6). For a case that spans several projects or vendors, see the [Multi-Party Coordination Process](../processes/multi-party-coordination-process.md) (draft).

> **[TAP-Q14]** Needed from TAP developers: which hand-off channels TAP can send through (GitHub private vulnerability reporting, `security.md` email, pull request), how encryption and TLP labels are applied to outbound material, what the Case Coordinator must approve before anything leaves, and the status of the agentic skill that drafts the report from the template (currently `<TBD>`). **[TAP-Q15]** Whether TAP detects acknowledgements and runs the 3-day and 7-day timers and the contact attempt log itself. **[TAP-Q16]** Whether the maintainer gets TAP access or works upstream-side, how the TLP change is recorded, and where the agreed PD date lives. **[TAP-Q19]** PD scheduling and slip detection.

### 5. Patch — develop the fix privately
- The patch is **drafted for every case**, whoever works it, and goes to upstream with the report. Automation provides the draft where it can. If there is no usable draft and the Member engineer cannot generate one, set `action: need-more-artifacts`; the Case Coordinator arranges the patch.
- For **Low and Medium**, there is no SIRT gate and no human patch review: once enrichment is done, the SIRT brings in the impacted Members and upstream as early as it can and the generated patch goes out as it is. Hardening findings follow this path and get no CVE.
- For **High and Critical**, the impacted Members' PSIRT leads and the SIRT develop and confirm the patch in a private fork: 7 days (High), up to 14 days (Critical).
- Develop and test on a private branch / temporary private fork so the fix isn't visible before users can apply it. Create a patch or work-around that addresses the **root cause (CWE)**, not only the symptom.
- Member engineers can update the patch or the report themselves; everything is in draft.
- **Avoid Public Leakage:** Do NOT trigger public CI/CD pipelines (e.g., public GitHub Actions runners) or commit to public branches, as public build logs and commits constitute a public disclosure ([What counts as public disclosure](../guidelines/public-disclosure-guidelines.md)). Use only confidential AI tooling ([AI Operations Guidelines](../guidelines/ai-operations-guidelines.md)).

> **[TAP-Q12]** Needed from TAP developers: when and how TAP generates the draft patch (which severities, which tooling), where drafts live (private fork, branch, draft pull request, or TAP storage), how Member engineers edit them, how "no usable patch" is signalled, and how authorship and AI-assistance provenance is recorded. **[TAP-Q13]** Where tests and builds run so nothing public is triggered, and whether TAP can detect or block a public commit or CI run.

### 6. Test — verify
- Run regression, smoke, and relevant tests; confirm the issue is resolved with no new regressions. Record before-and-after results, authorship, sign-offs and any AI-assistance disclosure ([AI Operations Guidelines](../guidelines/ai-operations-guidelines.md) §2 for AI-drafted patches). Prepare (but do not cut) the release.

> **[TAP-Q13]** Where test results are stored and whether TAP runs the tests itself.

### 7. Document — advisory & identifiers
- Confirm the CVE ID reserved in step 3 by the authoritative CNA (CVD Policy §2; MITRE is CNA of last resort), and that one CVE ID is used for the flaw across vendors. Hardening findings get no CVE.
- Capture: affected/fixed versions, CWE, **CVSS v4.0** score (CVSS v3.1 may be added for legacy comparison), Consumer actions, and patch location.
- Draft the advisory (**Template 4**), a machine-readable **OSV** record (and CSAF 2.0 and VEX where possible, CVD Policy §10), the Finder credit, and the AI-use statement for both the Finder and the SIRT ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md)). The advisory must match the upstream release.

> **[TAP-Q21]** Needed from TAP developers: whether TAP is integrated with the Akrites CNA for CVE reservation, how the authoritative CNA is determined, and whether the advisory, OSV record, credit and AI-use block are generated or hand-written.

### 8. Distribute — stage for simultaneous availability
- Stage patch + documentation so all Consumers get the fix at PD.
- Read in **patch testers** (Tier 2) when a testable patch exists, and **distribution partners** (Tier 2) and **second-order distributors** (Tier 3) at their lead time, following [Read-In Procedure](read-in-procedure.md) §2 for each.
- If an embargo list applies, send **Template 3 (Embargoed notification)** to read-in providers at the lead time for their tier (Tiers 2–3 typically 7–14 days; Tier 3.5, optional, at most 24 hours before PD). The notice carries the CVE ID, description, affected versions, how the patch will be made available, and the PD date (CVD Policy §6). Monitor replies for qualification problems. Prefer a **Tue–Thu** PD; avoid holidays.
- Confirm receipt from each staging recipient (Tiers 2–3.5); follow up directly with any who have not acknowledged. Non-response never delays PD.

> **[TAP-Q18]** Needed from TAP developers: how recipients, tiers and distribution lists are held, whether Template 3 is scheduled and sent by TAP, and how receipts and qualification problems are tracked. **[TAP-Q19]** Holiday calendar and Tue–Thu preference in scheduling.

### 9. Disclose — go public  ⏱ on the PD date
- Before PD, confirm the Finder's credit line with them (CVD Policy §11). If the choice cannot be confirmed, use the name or handle as submitted, and never name an organization without consent.
- On the PD date the **Akrites Case Coordinator** executes publication (CVD Policy §11): publish the advisory with the CVE ID, release the patched version(s), and publish **Template 4** to release notes / security-announce; for high-impact issues, the general community channel too. For a GitHub project the advisory is published as a GitHub Security Advisory at PD; none is opened privately during the case. The CVE Record is published to the CVE Program database by the Akrites SIRT as CNA, or by the authoritative CNA when the issue is outside the SIRT's scope.
- Reference the CVE ID; link the OSV record. Flip private patch branches public.
- Credit the Finder and participating maintainers following the [Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md), and include the AI-use statement. Move case material to TLP:CLEAR.
- Case access ends at PD or case closure, whichever comes first ([Read-In Policy](../policies/read-in-policy.md) §8). Revoke any that remains and log it, then close the case ([Before closing a case](#before-closing-a-case)).

> **[TAP-Q22]** Needed from TAP developers: which PD-day actions TAP performs (publish advisory, cut release, post to security-announce, flip branches public, move to TLP:CLEAR) and which stay manual, and whether there is a dry run or a rollback. **[TAP-Q23]** Access expiry and revocation after PD.

---

## Timeline by severity

Times are calendar days from **T0**, the moment the intake API receives the report. Intake, deduplication and enrichment are automated and take under 2 hours for every severity. The SIRT's internal targets, such as informing upstream within 2 business days, are business days. The timeline is set by [CVD Policy §8](../policies/cvd-policy.md).

| Severity | Member fix development | SIRT hand-off to upstream | Embargo | Total to Public Disclosure |
| --- | --- | --- | --- | --- |
| Low / Medium | No SIRT gate and no human patch review. Once automated enrichment is done, the SIRT brings in the impacted Members and upstream as early as it can. The generated patch goes out as it is (`security.md` or a pull request). Hardening findings follow this path and get no CVE. | Up to 7 days (target: 2 business days) | 30 days | Under 37 days |
| High | 7 days, by the impacted Members' PSIRT leads and the SIRT in a private fork. The SIRT confirms the fix, then informs upstream. | Up to 7 days | 30 days | Under 44 days |
| Critical | Up to 14 days, otherwise the High flow | Up to 7 days | 30 days | Under 51 days |

Member invitations are automatic, based on each Member's prioritized package list; an invitation does not grant access until every Read-In Policy prerequisite is met. Embargo length and later changes are negotiated with upstream case by case; the upstream maintainer has the final say on the embargo and the PD date. A declared Crit-Sit suspends every deadline, and the SIRT runs the case directly under the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md). Actively exploited or exposed issues follow [CVD Policy §9](../policies/cvd-policy.md) instead of these timelines. The numbered steps above apply in full to High and Critical cases; Low/Medium cases follow the flow in this table.

**TLP by tier** (the [Read-In Policy](../policies/read-in-policy.md) §4 governs; [CVD Policy §8](../policies/cvd-policy.md) shows the same labels by phase):

| Tier | Who | TLP |
| --- | --- | --- |
| **Tier 0** | The Finder and the SIRT (plus automated intake) | **TLP:RED** at intake |
| **Tier 1** | Analysts and patch authors, including the impacted Members' PSIRT leads | **TLP:AMBER+STRICT** |
| **Tier 1.5** | Upstream maintainer or security team | **TLP:AMBER+STRICT** for the SIRT's first message; **TLP:AMBER** once the maintainer has acknowledged and joined the case |
| **Tier 2** | Patch testers; distribution partners and pre-disclosure rings | **TLP:AMBER+STRICT** |
| **Tier 3** | Second-order distributors (CDNs, package registries, Linux distributions) | **TLP:AMBER** |
| **Tier 3.5** (optional) | International coordinators and strategic partners | **TLP:AMBER** |
| **Public** | Everyone, at Public Disclosure | **TLP:CLEAR** |

Material is never redistributed beyond what its current label permits without the Owner's explicit consent.

![SIRT case timelines by Akrites severity, showing the stages, TLP labels and timelines for Low/Medium, High and Critical cases](../reference/case-timelines-by-severity.png)

### Case checkpoints
Give each open item an owner and a next action, and mark items that do not apply as not applicable.

**Before upstream engagement**
- [ ] Reproduction evidence and the upstream version are recorded, and a technical follow-up owner is named.
- [ ] Maintainers, recipients and the delivery channel are confirmed, with encrypted delivery agreed for private patches and reproducers.

**Before sending a patch**
- [ ] The patch is tested, with before-and-after results recorded ([AI Operations Guidelines](../guidelines/ai-operations-guidelines.md) §2 for AI-drafted patches).
- [ ] Authorship, sign-offs and any AI-assistance disclosure are checked.
- [ ] The actual recipients, including any addresses added automatically, match the agreed disclosure scope.

**Before public follow-up and closure**
- [ ] Release timing, publication permissions and the order of distribution notices are checked.
- [ ] Released versions and the CVE status are recorded.

### Before closing a case
Accepted upstream is not the end of the case. Close only when:
- [ ] Public Disclosure has happened, on the date the maintainer set (CVD Policy §8)
- [ ] A CVE is assigned by the authoritative CNA (CVD Policy §2) and the advisory is published ([Notification Template 4](../../templates/notification-templates.md))
- [ ] The Finder is credited per their choice and the AI-use block is included ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md))
- [ ] Read-in access for the case has ended, at PD or closure, whichever came first, and any remaining access is revoked and logged (Read-In Policy §8; [Read-In Procedure](read-in-procedure.md) §5)
- [ ] Case material is reclassified to TLP:CLEAR

*(Non-vulnerability cases close under [Non-vulnerability outcomes](#non-vulnerability-outcomes) instead; hardening findings have no CVE.)*

> **[TAP-Q23]** Needed from TAP developers: whether TAP enforces this checklist before it allows a case to close, and how revocation is done.

---

## Prioritization

Every confirmed vulnerability is worked. Priority sets the **order**, never whether a report is handled ([Read-In Policy](../policies/read-in-policy.md) — no issue is dropped).

**1. Source tier sets the processing order.**

| Tier | Reporter |
| --- | --- |
| **P0** | Akrites member organizations |
| **P1** | Strategic partners (government security teams, vendor SIRTs, ISACs) and trusted OSS security teams (for example, the Linux kernel or ASF security teams) reporting an issue in a project other than their own |
| **P2** | The public, once public intake opens ([CVD Policy §12](../policies/cvd-policy.md)) |

A trusted OSS security team reporting a vulnerability in **its own** project is acting as the maintainer: help in place, with no queue position.

**2. Active exploitation goes first.** A report with confirmed exploitation in the wild (for example credible telemetry, a public working exploit, or a listing in CISA's Known Exploited Vulnerabilities catalog) moves to the front, whatever its tier, onto the accelerated track (CVD Policy §9: actionable guidance within 7 days of confirmed exploitation, even if no complete fix is ready; the embargo may be shortened or ended without unanimous agreement). Escalate to the SIRT Director.

**3. Within a tier: SSVC outcome, then age.** Order by SSVC outcome — **Act → Attend → Track\* → Track** ([Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md), Layer 4) — then oldest first. Set a provisional outcome at triage (step 2) and confirm it after validation (step 3).

**4. Needs info.** A report missing what triage or validation needs (for example, the affected project and version, or steps to reproduce) moves to **Needs info** (`action: need-more-artifacts`). Ask the Finder for what is missing. The report rejoins its tier when the information arrives, ordered from that date. A report with no response goes stale and may be closed.

**5. Source and validation.** A report from a trusted team may need less effort to validate, but every report is reproduced before coordination (step 3).

Record the tier, the SSVC outcome, any active-exploitation override, and any time in Needs info in the case record.

> **[TAP-Q07]** Needed from TAP developers: whether TAP computes the queue order from tier, SSVC outcome and age, how the exploitation override is set and flagged, and how tier (P0 to P2) is derived from the Finder's identity.

---

## Reference

### First-pass verdicts

| Verdict | It means | State |
| --- | --- | --- |
| **Vulnerability** | An attacker can cross a security boundary the project promises to protect (for example, read or change data they should not, run code, take over an account, or deny service to others), using only the access the project's documentation allows. | Propose `action: ready-for-submission`. |
| **Hardening or defense in depth** | A weakness with no exploit path today. | `action: public-intake-report` |
| **Non-security bug** | Wrong behavior, but no security boundary is crossed. | `action: public-intake-report` |
| **Intended behavior, or outside the project's threat model** | The project documents the behavior, or the attacker already needs the access that would make the attack pointless. | `wontfix` or `invalid`, with the reason in the note |
| **Already fixed upstream** | The upstream project has already fixed the reported issue, in a released version or a merged commit. | `already-fixed-upstream` |

For already fixed upstream, record the fixed version and the commit or link in the assessment note and apply `already-fixed-upstream`. Tell the Case Coordinator, who reviews the note and the state before the case is closed and tells the Finder.

### Non-vulnerability outcomes

- **Hardening, defense in depth, or non-security bug** (`action: public-intake-report`): these can be filed publicly upstream. They get **no CVE**. The Akrites SIRT reports them upstream through the public intake path. Anything that is a vulnerability never goes this way.
- **Intended behavior / outside threat model** (`wontfix`, `invalid`), **duplicate**, **already fixed upstream**: record the reason in the note, tell the Finder (Template 2a or 2b), apply the right state, then close.
- **Stale** `action: need-more-artifacts` with no response: close.

> **[TAP-Q17]** Needed from TAP developers: how TAP files public-intake reports upstream (who files, what content, which channel), how that is tracked, and how TAP guarantees nothing vulnerable is sent this way.

### Definition of done for an assessment

An assessment is done when all of these are true:

- [ ] The note records the verdict: vulnerability, hardening, non-security bug, intended behavior, or already fixed upstream.
- [ ] The duplicate check is recorded.
- [ ] For a vulnerability: reproduction status, affected versions, CWE, CVSS v4.0 vector and score, severity label, threat-model check and provisional SSVC outcome are all in the note.
- [ ] The Member engineer has proposed the next `action:` state, and the Case Coordinator has applied the `severity:` label.
- [ ] For anything that is not a vulnerability: the Finder has been told the outcome (Template 2a or 2b).
- [ ] For a vulnerability: sections 1 to 3 of the upstream report are drafted.

### The assessment note

Post this in the case. Copy it and fill it in.

```
Assessment note: <case ID>
Assessed by: <member engineer name>   Date: <date>

Verdict: <vulnerability | hardening | non-security bug | intended behavior | already fixed upstream>
Why: <two or three sentences; link the threat model or documentation used>
Fixed upstream (only for already fixed upstream): <fixed version>; <commit or link>

Duplicate check: <where you searched; result>
Exploited in the wild: <yes, with evidence | no evidence found>
Provisional SSVC outcome: <Act | Attend | Track* | Track>

Reproduction: <reproduced | not reproduced>; environment <...>; what you ran and saw <...>
Affected versions: <exact commits or versions>; confirmed by running: <...>; inferred from code: <...>
Root cause (CWE): <CWE-nnn (name)>
Threat model: <inside | outside | none found>; <link>

Reporter's severity estimate: <as submitted>
CVSS v4.0: <vector> (base score <n>)
Severity label: <Critical | High | Medium | Low>; <reason if outside the CVSS range>

Next step: <state you recommend>   Open questions: <anything left>
```

---

## When something goes wrong

- **The embargo breaks** (details surface early) at any point: stop, notify the read-in group, and publish **Template 5** with whatever guidance helps Consumers protect themselves — even before a full fix is ready. Then resume from the current phase on an accelerated timeline. Suspend access immediately for anyone involved in the breach and follow [Read-In Procedure](read-in-procedure.md) §8 and the [Embargo Break Playbook](../playbooks/embargo-break-playbook.md).
- **Escalate to the Akrites SIRT Director when:** active exploitation in the wild, the Finder intends to publish early, the issue spans multiple projects/vendors (multi-party coordination), or a PD date is at risk of slipping. Also for any disagreement, and anything stuck.
- **A Critical Situation is declared:** every deadline is suspended and the SIRT runs the case under the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md). The Incident Commander, not the Case Coordinator, then approves read-ins on the Case Coordinator's verification.
- **Actively exploited:** the accelerated track in [CVD Policy §9](../policies/cvd-policy.md) applies; publish what protects users even before a full fix is ready.
- **A Finder or maintainer disputes a SIRT decision** (for example a report assessed as not a vulnerability, or a proposed PD date): follow CVD Policy §15. Raise it with the Case Coordinator; if unresolved, request a review by a Case Coordinator not involved in the original decision; then escalate to the SIRT Director and the Governing Board. Appeals are acknowledged within 3 business days and the SIRT works to resolve them within 10.
- **Upstream cannot be reached or will not act:** follow the [MoLR Procedure](molr-procedure.md). Do not publish on your own; the SIRT Director decides.
- **A step is too slow by hand, or TAP cannot do it:** tell the SIRT Director rather than skipping the step.

> **[TAP-Q19]** Needed from TAP developers: how an embargo break is raised and who is notified. **[TAP-Q24]** Whether TAP flags the escalation triggers (exploitation evidence, early-publication intent, multi-vendor, PD slip) automatically, and how a Crit-Sit is declared, suspends every timer, and is lifted.

## If TAP is unavailable

Use the [GitHub Fallback Case Handling Procedure](github-fallback-case-handling-procedure.md). It is temporary and only a stopgap. When TAP returns, cases opened in the fallback are imported into TAP and continue from their current state. TAP has no importer: the SIRT, with agents where useful, submits each report to the intake API with its fallback ID as `external_id`, then opens its case in TAP.

> **[TAP-Q26]** Needed from TAP developers: how a TAP outage is declared and who declares it, how in-flight cases are exported to the fallback and imported back, and how T0, state history and the read-in log are preserved either way. **[TAP-Q01]**

---

## Appendix A: Open questions for the TAP developers

Priority: **F** = foundational (blocks the shape of the procedure), **I** = important, **L** = can follow later. "Assumed" is what this draft currently assumes; please correct it. Where the [TAP Intake API](../reference/tap-intake-api-specification.md) or [Member Portal API](../reference/tap-member-portal-api-specification.md) specification already answers part of a question, that part is stated.

| ID | Pri | Section | What we need to know | Assumed in this draft |
| --- | --- | --- | --- | --- |
| TAP-Q01 | F | Case record | TAP issues a submission receipt (`SUB-`), a vulnerability handle (`VUL-`) and a case handle, and a case can hold several vulnerabilities. How do case, vulnerability and project relate? Where does the case workspace (discussion, drafts, evidence) live? How are cases opened in the GitHub fallback (`ACT-` in `AK-` repos) imported, keeping T0, state and history? **Answered for the ID:** an imported case gets a new handle ([#301](https://github.com/Akrites-Foundation/SIRT/issues/301)). | The case handle is the tracking ID; fallback IDs are kept as a cross-reference in `external_id`. |
| TAP-Q02 | F | Step 1 | The intake API specification covers submissions by Member organizations with an organization API token. How do reports filed through GitHub private vulnerability reporting or email, and reports entered by staff, reach TAP? How is a wrong-channel report moved private? When does T0 start for each? | All channels end in the same intake; T0 is the moment of receipt. |
| TAP-Q03 | I | Step 2 | What deduplication and enrichment check (open and closed cases, upstream issues and advisories, prior assessments, threat models, bug bars). Match thresholds. What does a human see afterwards? Co-finder linking. | Automated, under 2 hours; humans confirm in step 3. |
| TAP-Q04 | F | Steps 1–2 | Which triage outputs TAP produces (verdict, provisional SSVC, severity, exploitation evidence, tier, draft patch, draft report). The intake API can email the submitter at milestones: does that replace or sit beside Template 1, 2a and 2b? | Outputs are proposals; the Case Coordinator sends Templates, and 2a/2b only after human confirmation. |
| TAP-Q05 | F | Roles, step 4.1 | Role and permission model (Case Coordinator, Member engineer, PSIRT lead, Director, `SIRT-Team`). Does TAP refuse access until the Read-In Notice acknowledgement is logged? Are Member invitations automatic by prioritized package list, and what happens on decline? | Access is gated on the logged read-in; invitations stay automatic and grant nothing by themselves. |
| TAP-Q06 | I | Ground rules | Where interest declarations are recorded. Can TAP detect conflicts (employer, maintainer) at assignment? Hand-off path when the Case Coordinator has the interest. | Manual declaration, recorded in the case. |
| TAP-Q07 | F | SLOs, Step 2 | Queue views, assignment, 2-business-day acceptance timer, reassignment, daily reminders. Is queue order computed from tier, SSVC and age? How is the exploitation override set? How is source tier P0–P2 derived? | TAP computes order; the Coordinator can override. |
| TAP-Q08 | F | Case states | This procedure uses the fallback's labels (`action: need-triage`, `need-SME-review`, `need-SIRT-review`, `need-more-artifacts`, `public-intake-report`, `ready-for-submission`, `already-fixed-upstream`, `submitted:` states, `blocked: EMBARGOED`, `severity:` labels). The Member Portal API publishes different values: vulnerability `status` (`triage`, `confirmed`, `closed`, `duplicate`) with `resolution` (`fixed`, `invalid`, `wontfix`, `out_of_scope`, `known_public`), and case `status` (`new`, `assigned`, `upstream_waiting`, `upstream_already_fixed`, `upstream_wont_fix`, `upstream_fixed`, `closed`). Should TAP adopt these labels, or keep its values and map them? Allowed transitions (including backwards), who may propose versus confirm, audit trail. `known_public`, `out_of_scope` and `upstream_wont_fix` have no label here. | TAP adopts the labels; all changes are logged. |
| TAP-Q09 | F | SLOs | How clocks start, pause and stop: T0, business-day calendar, pause for Needs info, suspension for Crit-Sit. TAP-specific internal targets. Breach alerts and dashboards. | TAP tracks every target in the SLO table and alerts the Coordinator. |
| TAP-Q10 | I | Step 3 | Is the assessment note a structured form with the definition of done enforced, or free text? Built-in CVSS v4.0 and SSVC calculators? Finder's estimate stored separately (the API keeps `reported_severity`)? | Structured, required fields enforced. |
| TAP-Q11 | I | Step 3 | Storage for reproducers, PoCs and evidence (the API stores attachments encrypted). Isolated reproduction environment. Logging of automation's own AI use. Where embargo eligibility is recorded. | Stored in the case workspace; all AI tooling is confidential. |
| TAP-Q12 | F | Step 5 | When and how the draft patch is generated (which severities and tooling). Where drafts live. How Member engineers edit them. How "no usable patch" is signalled. How authorship and AI provenance are recorded. | A draft exists for every case where automation can make one. |
| TAP-Q13 | I | Steps 5–6 | Where builds and tests run so nothing public is triggered. Can TAP detect or block a public commit or CI run? Where test results are stored. | Private runners only; TAP stores results. |
| TAP-Q14 | F | Step 4.2 | Hand-off channels TAP can use (private vulnerability reporting, `security.md` email, pull request). Encryption and TLP labelling of outbound material. What the Coordinator approves before sending. Status of the agentic skill that drafts the report from the template (currently `<TBD>`). | The Coordinator approves every outbound hand-off. |
| TAP-Q15 | I | Step 4.3 | Does TAP detect upstream acknowledgement, run the 3-day and 7-day MoLR timers, set `maintainer_contacted` and `maintainer_responsive`, and keep the contact attempt log? | Yes, automatically, with manual override. |
| TAP-Q16 | I | Step 4.4 | Does the maintainer get TAP access or work upstream-side? How the TLP change (AMBER+STRICT to AMBER) and Tier 1.5 read-in are recorded. Where the agreed PD date (`disclosure_deadline`), participants and publication permissions are stored. | Upstream-side; TAP records the outcome. |
| TAP-Q17 | I | Non-vulnerability outcomes | How public-intake reports are filed upstream, by whom, and tracked. Safeguards so a vulnerability is never sent this way. | A Coordinator-approved, tracked public filing. |
| TAP-Q18 | I | Step 8 | How recipients, tiers and distribution lists are held. Is Template 3 scheduled and sent by TAP at the tier lead times? How are receipts and qualification problems tracked? | TAP schedules and tracks; the Coordinator follows up directly. |
| TAP-Q19 | I | Steps 4, 8, failure | PD scheduling (Tue–Thu preference, holiday calendar), slip detection, leak contingency (Template 5) preparation, and how an embargo break is raised and who is notified. | TAP warns on slips and holidays; the Coordinator decides. |
| TAP-Q20 | F | Case record, Step 3 | Where case discussion, drafts and evidence live. How a Finder read in at Tier 0 takes part. What notifications people get. No private GitHub Security Advisory is opened, so how is a GitHub-reported draft advisory handled? | Discussion in the case; Finder participation through TAP. |
| TAP-Q21 | I | Steps 3, 7 | CNA integration (Akrites CNA CVE reservation at Validate, authoritative-CNA lookup, MITRE fallback). Generation of the advisory, OSV record, CSAF and VEX, Finder credit and AI-use statement. | CVE reservation integrated; documents generated as drafts for review. |
| TAP-Q22 | I | Step 9 | Which PD-day actions TAP performs (publish advisory, cut release, post notices, flip branches public, move to TLP:CLEAR, publish the CVE Record) and which stay manual. Dry run and rollback. | The Coordinator triggers; TAP performs. |
| TAP-Q23 | L | Closing | Is the closing checklist enforced? Is access expiry (at PD or closure) set automatically and revocation logged? | Enforced; expiry automatic. |
| TAP-Q24 | I | Failure | Automatic flags for the escalation triggers. How a Crit-Sit is declared, suspends all timers, hands approval to the Incident Commander, and is lifted. | TAP flags; the Director declares. |
| TAP-Q25 | L | Case record | Which record fields TAP stores natively. Are the case read-in log and contact attempt log TAP records or the existing CSV and markdown templates? Metrics and reporting. | All in TAP; templates remain as exports. |
| TAP-Q26 | I | Outage | How a TAP outage is declared and by whom. How in-flight cases move to the fallback and back with T0, history and read-in log preserved. | Export and import are supported. |
| TAP-Q27 | F | Step 4.1, Timeline | The TAP API specifications predate the Read-In Policy. Case `tier` is `T0` to `T5` (T1 reviewers, T2 affected organizations, T3 upstream, T4 coordinated partners, T5 public) and case `tlp` allows `GREEN`. This procedure uses the Read-In Policy: Tiers 0, 1, 1.5, 2, 3 and 3.5, and the TLP labels RED, AMBER+STRICT, AMBER and CLEAR. Please update TAP to match. Also: the Member Portal shows a case to affected organizations once it reaches T2, while the Read-In Policy says affected users are not read in; what should the portal show, to whom, and when? | The Read-In Policy governs; organizations see only their own submissions until PD. |
| TAP-Q28 | I | Step 1 | The intake API has no field for the Finder's credit choice, whether AI tooling was public or confidential (it has `discovery_method` and `discovery_tooling`), requested embargo timing, environment, or impact (CVD Policy §4.3). How are they captured? | Added as intake fields, or collected by the Case Coordinator at acknowledgement. |

## Appendix B: GitHub fallback parity matrix

Every part of the [GitHub Fallback Case Handling Procedure](github-fallback-case-handling-procedure.md) and where it lives in this procedure.

| Fallback item | Where it is now | TAP input |
| --- | --- | --- |
| Principles (lean, temporary, flexible) | Not carried over: they describe the fallback. | none |
| All repositories private; never a public vulnerability issue (except `public-intake-report`) | Step 1; Non-vulnerability outcomes | Q02, Q17 |
| Parties: Case Coordinator, Member engineer, SIRT-Team | Roles | Q05 |
| Read-in required before opening a case; TLP phases | Before you start; Timeline (TLP by tier) | Q05 |
| Tools: repos `AK-`, issues `ACT-`, case discussion in comments (no Slack channels) | The case record and workspace | Q01, Q20 |
| Upstream report template; agentic skill (TBD) | Steps 3 and 4.2 | Q14 |
| Labels table and workflow diagram | Case states | Q08 |
| SLOs and timelines | Service levels | Q09 |
| Roles split (Coordinator / Member engineer) | Roles; Step 3 | Q05 |
| Before you start: read in, private, interest declaration, document and contribute to drafts | Before you start | Q06, Q11 |
| C1 Pick up and acknowledge | Step 1 | Q04, Q07 |
| C2 Prioritize | Step 2; Prioritization | Q07 |
| C3 Assign a Member engineer | Step 2 (with Tier 1 read-in) | Q05, Q07 |
| C4 Review the proposal | Step 3 (Case Coordinator review) | Q10 |
| E1 to E10 | Step 3 | Q03, Q10, Q11 |
| First-pass verdicts and already-fixed-upstream rule | Reference | Q08 |
| Definition of done, assessment note | Reference | Q10 |
| If you disagree | Step 3 | none |
| The clock (severity timeline) | Timeline by severity | Q09 |
| A1 Take the case and set it up | Step 4.1 | Q01, Q25 |
| A2 Read-in tiers (0, 1, 1.5, 2, 3, 3.5) | Steps 2, 4.1, 4.4, 8, aligned to the Read-In Policy | Q05, Q18, Q27 |
| A3 Draft the patch | Step 5 | Q12, Q13 |
| A4 Hand off to upstream | Step 4.2 | Q14 |
| A5 Upstream acknowledgement, MoLR ladder, accepted upstream, PD date | Steps 4.3, 4.4 | Q15, Q16, Q19 |
| A6 Test | Step 6 | Q13 |
| A7 Document (CNA, CVE, OSV, advisory, credit, AI-use) | Steps 3 (CNA, CVE reservation) and 7; reservation moved to Validate per CVD Policy §7 | Q21 |
| A8 Distribute and stage | Step 8 | Q18, Q19 |
| A9 Disclose | Step 9 | Q22 |
| A10 Close, revoke read-in | Step 9; Before closing a case. Expiry per Read-In Policy §8; the fallback's 72-hour figure is not carried ([Appendix C](#appendix-c-open-decisions-for-the-sirt), item 4) | Q23 |
| When something goes wrong (embargo break, escalate, Crit-Sit, upstream unreachable) | When something goes wrong | Q19, Q24 |
| What this fallback cannot do (pipeline automates intake, dedup, enrichment, invitations, Low/Medium patches) | Steps 1, 2, 5; Timeline | Q03, Q05, Q12 |
| Daily queue check and ready-for-submission / public-intake reporting | Service levels | Q07 |
| Responsibilities lists | Service levels | none |
| Before closing an issue (4 items) | Before closing a case | Q23 |

## Appendix C: Open decisions for the SIRT

Inconsistencies and choices found while aligning this procedure to the policies. None needs the TAP developers, except where noted.

1. **Step order.** The nine phases put Coordination (4) before Patch (5), but the severity timeline in CVD Policy §8, and the fallback, work the other way for High and Critical: the draft patch exists first, goes to upstream with the report, and the embargo clock starts at hand-off. This draft keeps the nine-phase numbering (the CVD Policy §7 list governs) and orders the sub-steps of step 4 as they happen.
2. **GitHub Security Advisory.** Decision recorded: none is opened privately, and this procedure no longer says to. The CVD Policy still mentions one in §4.1 (a Finder is added as collaborator on the draft advisory), §8 (private development "in a temporary private fork / draft Security Advisory") and §11 (publishing the Security Advisory at PD). A report filed through GitHub private vulnerability reporting is itself a draft advisory. You may want to align those three places in the policy later.
3. **CVE reservation timing.** CVD Policy §7 reserves the CVE at Validate (phase 3). The fallback (A7) and the previous TAP text reserved it at Document (phase 7). This procedure follows the policy: step 3 reserves it, step 7 confirms it.
4. **Revocation timing.** Read-In Policy §8 ends case access at PD or closure, whichever is first, and the Read-In Procedure §5 sets expiry that way. The previous TAP text and the fallback said 72 hours after PD (the previous TAP text tied it to archiving). This procedure follows the Read-In Policy and drops the 72 hours. Say if you want a separate 72-hour backstop.
5. **Critical review time.** The fallback gives 7 days for review of High and Critical, while CVD Policy §8 allows up to 14 days of fix development for Critical. This draft reads it as assessment and review by day 7, patch confirmation up to day 14.
6. **SLO start points.** The fallback's "7 days" and "7 days after that" do not say what they count from. This draft assumes T0 and the patch-ready date, matching the clock table.
7. **Who reports.** Intake is open to member reports now; public and anonymous reports open later (CVD Policy §12). The fallback assumes reports come from Member engineers and Case Coordinators. Check wording for Finders who are not Members.
8. **TAP values with no label.** TAP's published values include the resolutions `known_public` and `out_of_scope` and the case status `upstream_wont_fix`, for which the fallback has no verdict or label. If TAP keeps them, decide what the procedure says for each (for example, how an already-public issue interacts with the accelerated track in CVD Policy §9, and what happens when upstream will not fix). See TAP-Q08.
9. **Portal visibility versus read-in.** The Member Portal shows a case to affected organizations at its `T2` tier, while the Read-In Policy says affected users are not read in and are served at public disclosure. This is a policy-level question for the SIRT Director, and is also raised with the TAP developers as TAP-Q27.
