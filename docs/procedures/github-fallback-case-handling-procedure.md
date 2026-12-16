# GitHub Fallback Case Handling Procedure

**Type:** Procedure
**Owner:** Akrites SIRT
**Approver:** Akrites SIRT Director
**Status:** Draft — for Akrites SIRT review
**Formerly titled:** GitHub Lightweight CVD Playbook

*Temporary, manual process for the Akrites SIRT on how to manage and coordinate disclosures outside of the automation pipeline.*

This process is a lightweight, manual version of the broader [CVD](../processes/cvd-process.md) process. It is meant to be temporary, and only to be used as a stopgap when we need to operate outside of The Akrites Pipeline ("TAP").

> **All repositories used by this process are private.** Never open a vulnerability issue in a public repository; the only exception is a finding triaged as `action: public-intake-report` (below).

---
## Principles

- **Lean**: this is not a heavy, administrative process. It is laser-focused on operation.
- **Temporary**: we are not using this for long periods of time.
- **Flexibility**: while this is a written process, we acknowledge and understand that the need for operating outside of a structured automation requires us to adapt. This process is able to do that.

---

<details>
<summary>Involved Parties, Definitions and Tools used by the process</summary>

## Parties involved
- **Akrites SIRT**: A persistent "`SIRT-Team`" is available as a reviewer, assignee or just tagging in GitHub.
- **Akrites Case Coordinator**: Akrites staff on the Akrites SIRT, not a Member engineer. The Akrites Case Coordinator checks the issue list in GitHub every business day, picks up each report after the automated first triage, assigns it to a Member engineer based on severity and prioritization, and owns the case through Public Disclosure.
- **Member engineer**: an engineer seconded from a member organization. A Member engineer does the technical assessment (root cause, reproduction, scoring) and validates the proposed patch and report. If the patch or the report requires modifications and they are comfortable, the member engineer is encouraged to update it themselves. If not, they can return the proposal to the Akrites Case Coordinator with comments (see E10).

> Everyone (members) is able to see pre-disclosure material, so each member must be read in under the [Read-In Policy](../policies/read-in-policy.md) and the [Read-In Procedure](read-in-procedure.md) to review cases. Issues in these repositories are TLP:RED at intake, TLP:AMBER+STRICT through fix development and hand-off to upstream, and TLP:AMBER once the upstream maintainer joins the case (CVD Policy §8).

## Tools assisting this process
- **GitHub**: 
   - **Repositories**: designated by the prefix `AK-` (Akrites), followed by the project name. Repositories are at https://github.com/Akrites-Foundation/
   - **Issues**: designated by the prefix `ACT-` (Akrites Case Tracking), followed by the issue number. We rely on issues in the respective repositories.
- **Case discussion**: in comments on the case's issue in the private repository. Cases do not get their own Slack channels.
- **Templates**:
   - Upstream reporting template: [../templates/upstream-report-template.txt](../../templates/upstream-report-template.txt)
   - Agentic skill to generate a report based on the template: \<TBD\>

### Labels
We rely on the following labels, and their definitions:

| Label | When to use | Responsible party for action |
| --- | --- | --- |
| `action: need-triage` | This label is the starting point of the workflow and should not stick for long. It is used to explicitly force the Akrites Case Coordinator to look at and triage an issue asap. | Akrites Case Coordinator |
| `action: need-SME-review` | The assessment is inconclusive, or a proposal has been sent back for another look. The comment on the issue explains what needs review. | Member engineers |
| `action: need-SIRT-review` | Anything else the Member engineer wants the Akrites Case Coordinator's eyes on: changes they propose to the patch or report before it goes to upstream, if they would rather not make them themselves; questions about the issue. The Akrites Case Coordinator reviews first, and takes it to the Akrites SIRT Director only if a decision is needed. | Akrites Case Coordinator |
| `action: need-more-artifacts` | Something is missing. Use it when there is not enough information to validate the report (the Finder is asked), or when there is no usable draft patch and the Member engineer cannot generate one. The comment on the issue says what is missing. | Finder (missing information); Akrites Case Coordinator (patch) |
| `action: public-intake-report` | For post-triaged issues identified as non-vulnerabilities (hardening, defense-in-depth, non-security bugs) and can be filed publicly upstream. Anything that is a vulnerability goes through the private upstream submission path. | Akrites SIRT |
| `already-fixed-upstream` | The Member engineer confirmed that the upstream project has already fixed the reported issue. The assessment note records the fixed version and the commit or link. The Akrites Case Coordinator reviews the note and the label before the issue is closed. | Member engineer proposes and applies, Akrites Case Coordinator reviews |
| `action: ready-for-submission` | Use this label once the issue has completed human validation and is ready to be sent to the upstream project. A Member engineer proposes it; the Akrites Case Coordinator reviews it and, if they agree, takes the case to the upstream maintainers. | Member engineer proposes, Akrites Case Coordinator confirms |
| `submitted: not-acknowledged-yet` | Use this label once the issue has been sent to the upstream maintainers, but has yet to receive a receipt... this could be normal, but we want to make sure we do not let those linger | Akrites SIRT |
| `submitted: delayed-upstream-acceptance` | issue has been reported upstream, but seems stuck or is taking additional time to be accepted, somewhere... This may be an additional step on the upstream maintainers' side (for example, their validation process), a lack of response, or anything else. Subjective, but should get attention once tagged. | Akrites SIRT |
| `submitted: accepted-upstream` | Submission was accepted upstream. Keep the issue open until the **Before closing** checklist below is complete. | Akrites SIRT |
| `blocked: EMBARGOED` | Issue under special embargo, it stays here for now. | Akrites SIRT |
| `severity: critical` / `high` / `medium` / `low` | The provisional severity label from the assessment ([Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) §2). It sets the case's target time to Public Disclosure. | Member engineer proposes, Akrites Case Coordinator applies |

### Labels Workflow

```mermaid
flowchart TD
    intake([Report imported into the private repository]) --> triage["action: need-triage"]

    %% --- Akrites Case Coordinator picks up and assigns ---
    triage -->|Akrites Case Coordinator prioritizes and assigns a Member engineer| assess[Member engineer assesses]

    %% --- assessment outcomes ---
    assess -->|missing information, or no usable patch| artifacts["action: need-more-artifacts"]
    assess -->|invalid / duplicate / wontfix| label-before-close[Apply the right label - 'invalid'/'duplicate'/'wontfix'] --> closed
    assess -->|already fixed upstream| fixed-upstream["already-fixed-upstream"] --> closed
    assess -->|not a vulnerability: hardening / non-security bug| hardening["action: public-intake-report"]
    assess -->|inconclusive| sme["action: need-SME-review"]
    assess -->|proposed changes or questions for the Case Coordinator| sirt["action: need-SIRT-review"]
    assess -->|vulnerability, report well formed| proposed["action: ready-for-submission (proposed)"]

    artifacts -->|reporter supplies detail| triage
    artifacts -->|Case Coordinator arranges the patch| triage
    artifacts -->|stale, no response| closed

    %% --- more eyes ---
    sme -->|clear call, worth reporting| proposed
    sme -->|defense-in-depth| hardening
    sme -->|need evidence to decide| artifacts
    sme -->|disagreement| director["Akrites SIRT Director decides"]
    sirt --> coord["Akrites Case Coordinator acts"]
    coord -->|needs Director decision| director
    director -->|vulnerability| ready
    director -->|hardening or non-security bug| hardening
    director -->|invalid| label-before-close

    %% --- Akrites Case Coordinator review ---
    proposed -->|Akrites Case Coordinator agrees| ready["action: ready-for-submission"]
    proposed -->|Akrites Case Coordinator finds it inconclusive: remove label| sme

    %% --- Send it upstream ---
    ready -->|Not ack'd for a while by Project?| submitted-noack["submitted: not-acknowledged-yet"]
    ready -->|Something is delaying the acceptance of the patch..| submitted-stuck["submitted: delayed-upstream-acceptance"]
    submitted-noack --> submitted-stuck
    submitted-stuck --> submitted-noack

    ready -->|Accepted by Upstream| submitted-accept["submitted:  accepted-upstream"] --> closed
    submitted-noack --> submitted-accept
    submitted-stuck --> submitted-accept
```

</details>

<details>
<summary>SLOs and timelines</summary>

## SLOs and timelines we impose on ourselves

| Target | Measured Objective |
| --- | --- |
| **1 business day** | The Akrites Case Coordinator reviews the queue and responds to assigned tasks. |
| **2 days** | The Akrites SIRT Director runs the import and the initial scaffolding of the case. For Low and Medium this counts inside the 7 days below. |
| **2 business days** | The Akrites Case Coordinator acknowledges each new report to the reporting engineer (Template 1). The assigned Member engineer accepts the case, or says they cannot take it. |
| **7 days** | High and Critical: review. The Member engineer's assessment and the Akrites Case Coordinator's review are done, and the Akrites SIRT has confirmed the report is ready (everything in the [definition of done](#definition-of-done-for-an-assessment)). |
| **7 days after that** | High and Critical: the Akrites SIRT finalizes the report and patch and contacts upstream, first contact included. If upstream does not acknowledge, follow the [MoLR Procedure ladder](molr-procedure.md#contact-and-escalation-ladder) and log every attempt in the [contact attempt log](../../templates/contact-attempt-log.md). |
| **7 days from T0** | Low and Medium: review, report and patch are finished and upstream is contacted (CVD Policy §8; internal target 2 business days). |

The severity timelines in the lifecycle section set the time to Public Disclosure. These internal SLOs sit inside the public commitments in the CVD Policy §5 (acknowledge within 2 business days; initial assessment within 10). The severity label from the assessment sets the case's target time to Public Disclosure (CVD Policy §8). All the pipeline timelines are collected in [Pipeline Timelines](../reference/pipeline-timelines.md).

</details>

## Assessing a report: step by step

Use this whenever a report is in the queue. Reports come from Member engineers and Akrites Case Coordinators. Two roles share the work:

- **The Akrites Case Coordinator** picks up the case after the initial automated triage. Based on severity and prioritization, the Akrites Case Coordinator assigns it to a Member engineer for human validation review. Cases are not verified before they are assigned. The Akrites Case Coordinator reviews the Member engineer's work and owns the case until Public Disclosure.
- **The Member engineer doing the technical assessment** serves as the human validation step for the proposals produced by automation. They check:
   - **Severity:** verify the proposed score by reproducing the issue and confirming the root cause.
   - **Patch:** check the proposed patch for accuracy and completeness. A draft patch should already be in place based on automation. If it is not, the Member engineer can generate a draft patch themselves, or tag `action: need-more-artifacts` if they cannot.
   - **Report:** check the draft report for accuracy and completeness.

   If the assessment is inconclusive, tag `action: need-SME-review` and comment on what is needed.

The Member engineer can propose the report be `action: ready-for-submission`. The Akrites Case Coordinator reviews it and, if they agree, pursues the [coordination process with upstream](#after-the-assessment-from-ready-for-submission-to-public-disclosure). If something does not check out, such as an incomplete validation, a CVSS score that does not match the severity level, or gaps in the report, the Akrites Case Coordinator removes `action: ready-for-submission`, adds `action: need-SME-review`, and comments with what needs another look. Statuses are not linear. A case can move back and forth between labels as it needs to.

### Before you start (everyone)

- **Be read in.** You must be read in under the [Read-In Policy](../policies/read-in-policy.md) before you open the case. If you are not, stop and tell the Akrites Case Coordinator.
- **Keep it private.** Work only in the case's issue in the private repository. No public issues, pull requests or CI runs. Use only confidential, access-controlled AI tooling, never public AI services ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md)).
- **Tell the Akrites Case Coordinator about any interest.** If you maintain the affected project, or it is your employer's product or a competitor's, say so before you assess. The Akrites Case Coordinator decides whether you can proceed. If the Akrites Case Coordinator has the interest instead, the Akrites SIRT Director decides whether the Case Coordinator can proceed or must hand off the case.
- **Document your work and contribute to drafts.** Comment on the issue with everything you did. If you see something to fix in the patch or the report, update it yourself: you can commit to the pull requests, because everything is in draft. Doing more of this saves everyone time.

### What the Akrites Case Coordinator does to pick up and assign

| # | Step | Done when |
| --- | --- | --- |
| C1 | **Pick up the report.** Take issues labeled `action: need-triage` once the import and scaffolding are done. Check the report is TLP:RED and nobody who is not read in can see it. Acknowledge it to the reporting engineer within 2 business days (Template 1, [Notification Templates](../../templates/notification-templates.md)). | The report is acknowledged. |
| C2 | **Prioritize.** Order by source, then severity and age ([Prioritization](case-handling-procedure.md#prioritization)); a report with evidence of exploitation in the wild goes first. If there is such evidence, tell the Akrites SIRT Director now and follow the accelerated track in CVD Policy §9. | The priority is set, and the Director knows about any exploitation. |
| C3 | **Assign a Member engineer.** Assign the issue, comment with what you expect and when, and remove `action: need-triage`. If nobody accepts within 2 business days, find someone else. | A Member engineer has accepted. |
| C4 | **Review the proposal.** When the Member engineer proposes `action: ready-for-submission`, check the assessment note against the definition of done below. If you agree, apply the `severity:` label, tell the reporter the outcome where it is not a vulnerability (Template 2a or 2b), and move on to [After the assessment](#after-the-assessment-from-ready-for-submission-to-public-disclosure). If the note is inconclusive or the proposal does not meet the definition of done, remove `action: ready-for-submission`, add `action: need-SME-review`, and comment on what needs another look. | The definition of done is met and the next label is set. |

### What the Member engineer does in the assessment

| # | Step | Done when |
| --- | --- | --- |
| E1 | **Accept or decline** the assignment within 2 business days. If you cannot take it, say so and name someone who can. | You have accepted, or the Akrites Case Coordinator knows to find someone else. |
| E2 | **Check it is complete.** It needs the affected project, a version or commit, the impact, and steps to reproduce. If something is missing, comment with the exact list and set `action: need-more-artifacts`. | You have what you need, or you are waiting on the reporter. |
| E3 | **Check for duplicates.** Search the open and closed issues in the private repositories, and the upstream project's issues and security advisories. If it is a duplicate, link the original and tell the Akrites Case Coordinator. If the reporter found it independently, the Akrites Case Coordinator follows [Play 13 (co-finder)](../playbooks/communications-playbook.md). If the upstream project has already fixed the issue, see the already-fixed-upstream verdict in E4. | You have recorded what you searched and found. |
| E4 | **Make the first-pass call** using the table below. If you are not sure, set `action: need-SME-review`. For anything that is not a vulnerability, write the verdict and reason in the note and tell the Akrites Case Coordinator, who tells the reporter and applies the label. For already fixed upstream, you apply the label yourself (see the note below the table). | The note records one of the five verdicts. |
| E5 | **Reproduce it.** Use an isolated environment (a container, a VM, or a sanitizer build). Record what you ran and what you saw. If you cannot reproduce it, say exactly what you tried and ask the reporter for what is missing (`action: need-more-artifacts`). | Status is `reproduced` or `not reproduced`, with the environment and a one-line note. |
| E6 | **Confirm the affected versions and root cause.** Give an exact commit or version, not only a range. Say which versions you confirmed by running them and which you inferred from reading the code. Name the root cause as a CWE. | Versions and CWE are in the note. |
| E7 | **Check the threat model.** Find the project's threat model or security policy, if it has one. Say whether the issue is inside it, and link what you used. If the project has none, say so. | The note says inside, outside, or no threat model found. |
| E8 | **Score it.** Work out the CVSS v4.0 vector and base score with the FIRST calculator. Record the reporter's estimate too, and do not overwrite it. Choose the severity label from the ranges in the [Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) §2. Set it outside the range only for a technical reason, written down. Record a provisional SSVC outcome (Act, Attend, Track\*, Track) from the same guidelines (Layer 4), and whether there is evidence of exploitation. | Vector, score, severity label and SSVC outcome are in the note. |
| E9 | **Write the assessment note** (template below) as a comment on the issue and, for a vulnerability, start the [upstream report](../../templates/upstream-report-template.txt): sections 1 to 3 (description, impact, reproduction). | The note is posted. |
| E10 | **Hand it back.** For a vulnerability, propose `action: ready-for-submission`. If the patch or report needs changes and you are comfortable making them, update it yourself. If something is missing (not enough information to validate, or no usable patch and you cannot generate one), tag `action: need-more-artifacts` and comment on what is missing. If you want the Akrites Case Coordinator's eyes first (the changes you propose should be made before upstream, or you have questions about the issue), tag `action: need-SIRT-review` and comment. If the result is inconclusive, tag `action: need-SME-review` and comment why. Keep helping if the Akrites Case Coordinator or upstream has questions. | The Akrites Case Coordinator has the note and a label to act on. |

**First-pass verdicts**

| Verdict | It means | Label |
| --- | --- | --- |
| **Vulnerability** | An attacker can cross a security boundary the project promises to protect (for example, read or change data they should not, run code, take over an account, or deny service to others), using only the access the project's documentation allows. | Propose `action: ready-for-submission`. |
| **Hardening or defense in depth** | A weakness with no exploit path today. | `action: public-intake-report` |
| **Non-security bug** | Wrong behavior, but no security boundary is crossed. | `action: public-intake-report` |
| **Intended behavior, or outside the project's threat model** | The project documents the behavior, or the attacker already needs the access that would make the attack pointless. | `wontfix` or `invalid`, with the reason in the note |
| **Already fixed upstream** | The upstream project has already fixed the reported issue, in a released version or a merged commit. | `already-fixed-upstream` |

For an already-fixed-upstream verdict, record the fixed version and the commit or link in the assessment note, and apply `already-fixed-upstream` to the issue. Tell the Akrites Case Coordinator, who reviews the note and the label before the issue is closed and tells the reporter.

### Definition of done for an assessment

An assessment is done when all of these are true:

- [ ] The note records the verdict: vulnerability, hardening, non-security bug, intended behavior, or already fixed upstream.
- [ ] The duplicate check is recorded.
- [ ] For a vulnerability: reproduction status, affected versions, CWE, CVSS v4.0 vector and score, severity label, threat-model check and provisional SSVC outcome are all in the note.
- [ ] The Member engineer has proposed the next `action:` label, and the Akrites Case Coordinator has applied the `severity:` label.
- [ ] For anything that is not a vulnerability: the reporter has been told the outcome (Template 2a or 2b).
- [ ] For a vulnerability: sections 1 to 3 of the upstream report are drafted.

### The assessment note

Post this as a comment on the issue. Copy it and fill it in.

```
Assessment note: <issue>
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

Next step: <label you recommend>   Open questions: <anything left>
```

### If you disagree

If the Akrites Case Coordinator and the Member engineer disagree about the verdict or the severity, each writes their point of view as a comment on the issue, with their reasons and evidence, so the Director can see both sides. Then escalate to the **Akrites SIRT Director** right away; do not wait. The Director decides. Never close an issue only because people could not agree.

---

## After the assessment: from ready-for-submission to Public Disclosure

Once a report is `action: ready-for-submission`, the **Akrites Case Coordinator** owns the case until Public Disclosure (PD). They may pull in Member engineers for technical work. This section covers the same lifecycle as the [Case Handling Procedure](case-handling-procedure.md) (steps 4 to 9), done by hand.

### The clock

Times are calendar days from **T0**, the moment the report was received. The severity label sets the timeline ([CVD Policy §8](../policies/cvd-policy.md)); the picture is in [case timelines by severity](../reference/case-timelines-by-severity.png).

| Severity | Fix development | Hand-off to upstream | Embargo | Total to PD |
| --- | --- | --- | --- | --- |
| Low / Medium | Draft the patch, then bring in impacted Members and upstream as early as you can. No Akrites SIRT gate and no human patch review before it goes to upstream. | Up to 7 days (target: 2 business days) | 30 days | Under 37 days |
| High | 7 days to draft and confirm the patch, with the impacted Members' PSIRT leads, in a private fork | Up to 7 days | 30 days | Under 44 days |
| Critical | Up to 14 days to draft and confirm the patch, otherwise as High | Up to 7 days | 30 days | Under 51 days |

Hardening findings get no CVE. The upstream maintainer has the final say on the embargo and the PD date; negotiate length case by case. A declared Crit-Sit suspends every deadline.

### What the Akrites Case Coordinator does

| # | Step | Done when |
| --- | --- | --- |
| A1 | **Take the case and set it up.** Write T0, the severity label, the target PD from the clock above, and the **TLP restriction period** (the Charter default is 30 days) in the issue. Open the case record from the [Case Handling Procedure](case-handling-procedure.md#1-discover--intake--acknowledge--ack-within-2-business-days) (reporter, project, versions, TLP, maintainer contacts, PD date) and keep it current. | The case record exists and the dates are written down. |
| A2 | **Read in the people who need to be in.** Need-to-know only ([Read-In Policy](../policies/read-in-policy.md)). Tier 0: the Akrites Case Coordinator on the case. Tier 1: the impacted Members' PSIRT leads (look them up from each Member's prioritized package list; they are already vetted at onboarding) and the Member engineers you need for the fix. For each person: send the Read-In Notice, check the prerequisites, record their acceptance in the [case read-in log](../../templates/case-read-in-log-template.csv), and only then give them access to the case's issue and private fork. Read in Tiers 1.5 to 3.5 later, at the steps below. | Everyone with access is read in and logged. *(In the pipeline, Member invitations are automatic; here you do them by hand.)* |
| A3 | **Draft the patch** (every case, whoever works it; it goes to upstream with the report). Work in a private branch or fork, with Member engineers if you need them. Member engineers can also update the patch or the report themselves: everything is in draft pull requests. Do **not** trigger public CI or push to public branches: build logs and commits are public disclosure ([What counts as public disclosure](../guidelines/public-disclosure-guidelines.md)). Fix the root cause (the CWE), not only the symptom. Use only confidential AI tooling ([AI Operations Guidelines](../guidelines/ai-operations-guidelines.md)). | A patch is drafted in the private fork: within 7 days (High), 14 days (Critical), or before hand-off (Low/Medium). |
| A4 | **Hand off to upstream.** Finish the [upstream report](../../templates/upstream-report-template.txt) (sections 4 to 7: analysis, patch or mitigation, embargo, credit) and attach the drafted patch. Confirm the maintainer contact and an encrypted channel ([Case checkpoints](case-handling-procedure.md#case-checkpoints)). Send it as TLP:AMBER+STRICT, by GitHub private vulnerability reporting or the project's `security.md` contact. Change the label from `action: ready-for-submission` to `submitted: not-acknowledged-yet`, tell the Finder in writing the date the upstream period starts, and log the attempt in the [contact attempt log](../../templates/contact-attempt-log.md). | Upstream has the report and the patch within 7 days of the patch being ready (Low/Medium: within 7 days of T0). |
| A5 | **Get upstream to acknowledge.** Follow the [MoLR Procedure ladder](molr-procedure.md#contact-and-escalation-ladder) if they do not reply (re-send at 3 days, escalate at 7). When the maintainer acknowledges and joins the case, set `submitted: accepted-upstream`, change the TLP to AMBER, and read them in at Tier 1.5 (prerequisites 1, 3 and 5). Agree the PD date with them: propose a 30-day embargo, and record the date, who is participating and what the Finder may publish. | The maintainer has acknowledged, and the PD date is recorded and sent to the Finder. |
| A6 | **Test.** Run regression, smoke and relevant tests; confirm the issue is fixed and nothing else broke. Record before-and-after results, authorship, sign-offs and any AI-assistance disclosure. Prepare the release but do not cut it. | Test results are in the issue. |
| A7 | **Document.** Find the authoritative CNA (CVD Policy §2). If it is the Akrites CNA, reserve the CVE ID; otherwise coordinate with that CNA. Record affected and fixed versions, CWE, CVSS v4.0 score, Consumer actions and the patch location. Draft the advisory ([Template 4](../../templates/notification-templates.md)), a machine-readable OSV record, the Finder credit and the AI-use block ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md)). | The advisory draft and CVE are ready, and match the upstream release. |
| A8 | **Distribute: stage it.** Read in testers and distribution partners (Tier 2) when a testable patch exists. Send [Template 3](../../templates/notification-templates.md) to Tier 2 and Tier 3 recipients 7 to 14 days before PD and to Tier 3.5 at most 24 hours before. Prefer a Tuesday to Thursday PD and avoid holidays. Confirm receipt from each recipient and follow up directly; non-response never delays PD. | Every recipient is read in, has the notice and has acknowledged. |
| A9 | **Disclose.** On the PD date: publish the advisory with the CVE, cut the release, publish Template 4 to release notes and security-announce, link the OSV record, and flip the private patch branches public. Credit the Finder and participating maintainers. Move case material to TLP:CLEAR. | Everything is public on the agreed date. |
| A10 | **Close.** Work through [Before closing an issue](#before-closing-an-issue). Revoke read-in access within 72 hours of PD. | The checklist is complete and the issue is closed. |

### When something goes wrong

- **The embargo breaks** (details surface early): stop, tell everyone read in, and publish [Template 5](../../templates/notification-templates.md) with whatever guidance helps Consumers protect themselves, even before a full fix is ready. Then resume on an accelerated timeline.
- **Escalate to the Akrites SIRT Director** when there is active exploitation in the wild, the Finder intends to publish early, the issue spans several projects or vendors, or the PD date is at risk of slipping.
- **A Critical Situation is declared:** every deadline is suspended and the Akrites SIRT runs the case under the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md).
- **Upstream cannot be reached or will not act:** follow the [MoLR Procedure](molr-procedure.md). Do not publish on your own; the Akrites SIRT Director decides.

### What this fallback cannot do for you

The pipeline automates intake, deduplication, enrichment, Member invitations and (for Low and Medium) patch generation. In this fallback, you do those by hand, as described above. If a step is too slow by hand, tell the Akrites SIRT Director rather than skipping it.

---

## Manual Process in GitHub
At the high level, this process exists to allow us to ensure we do not drop vulnerabilities. We prioritize getting fixes upstream.

**Daily**
- The Akrites Case Coordinator checks the issues in the queue
- The Akrites SIRT ensures anything tagged with `action: ready-for-submission` or `action: public-intake-report` is reported upstream accordingly

### Responsibilities
**The Akrites Case Coordinator** ensures...
- the queue is getting attention every day, and every report has an owner
- reports with missing information get good questions and comments based on the [UPSTREAM REPORT TEMPLATE](../../templates/upstream-report-template.txt)
- every report is assigned to a Member engineer according to severity and prioritization
- all `action:` labels are acted upon daily, and each case reaches Public Disclosure on time
- every vulnerability is reported upstream with a drafted patch (see template and skill for assistance)
- anything that is stuck, or any disagreement, is escalated to the Akrites SIRT Director

**Member engineers** ensure...
- the assessment is done and written up as a comment on the issue
- the reported issues are well-formed, based on the [UPSTREAM REPORT TEMPLATE](../../templates/upstream-report-template.txt)
- the reported issues are checked against the project's Threat Model (usually found online)
- they find the right subject matter expert when the assessment is inconclusive (`action: need-SME-review`)

### Before closing an issue
Accepted upstream is not the end of the case. Close only when:
- [ ] Public Disclosure has happened, on the date the maintainer set (CVD Policy §8)
- [ ] A CVE is assigned by the authoritative CNA (CVD Policy §2) and the advisory is published ([Notification Template 4](../../templates/notification-templates.md))
- [ ] The Finder is credited per their choice and the AI-use block is included ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md))
- [ ] Read-in access for the case is revoked (Read-In Policy §8)
