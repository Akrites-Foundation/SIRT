# GitHub Fallback Case Handling Procedure

**Type:** Procedure
**Owner:** Akrites SIRT
**Approver:** SIRT Director
**Status:** Draft — for Akrites SIRT review
**Formerly titled:** GitHub Lightweight CVD Playbook

*Temporary, manual process for the SIRT on how to manage and coordinate disclosures outside of the automation pipeline.*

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
- **Akrites SIRT** ("The SIRT"): A persistent "`SIRT-Team`" is available as a reviewer, assignee or just tagging in GitHub.
- **The Rotation**: Akrites SIRT staff on triage duty. They triage the issue list in GitHub every business day and decide what each report is and what happens next.
- **Akrites engineer**: the Akrites SIRT staff member who owns a case from `action: ready-for-submission` through Public Disclosure. The Rotation assigns one to every vulnerability. Akrites SIRT is Akrites staff, not member engineers.
- **Member engineer**: an engineer seconded from a member organization, pulled in for technical work such as reproducing, scoring or fixing a vulnerability. Member engineers help; they do not own cases.

> Everyone above sees pre-disclosure material, so each must be read in under the [Read-In Policy](../policies/read-in-policy.md) and the [Read-In Procedure](read-in-procedure.md). Issues in these repositories are TLP:RED at intake, TLP:AMBER+STRICT through fix development and hand-off to upstream, and TLP:AMBER once the upstream maintainer joins the case (CVD Policy §8).

## Tools assisting this process
- **GitHub**: 
   - **Repositories**: https://github.com/Akrites-Foundation/
   - **Issues**: We rely on issues in the respective repositories.      
- **Slack**: 
   - **Slack Notification / bots**: Each case is discussed in a private Slack channel set up by the SIRT. *(Channel naming to be confirmed; the old `#wg-` shape is retired.)*
- **Templates**:
   - Upstream reporting template: [../templates/upstream-report-template.txt](../../templates/upstream-report-template.txt)
   - Agentic skill to generate a report based on the template: \<TBD\>

### Labels
We rely on the following labels, and their definitions:

| Label | When to use | Responsible party for action |
| --- | --- | --- |
| `action: need-triage` | This label should not stick for long, and is used to explicitly force the Rotation to look at and triage an issue asap. | Rotation |
| `action: need-SME-review` | First-pass SME review when the Rotation can't decide alone. | Rotation, member engineers, Akrites engineers |
| `action: need-additional-SME-review` | We need subject matter experts to weigh in more in this issue. This could mean we are not aligned on what the severity is, or what we need to do on this. | Rotation, member engineers, Akrites engineers | 
| `action: need-more-artifacts` | We need more information or artifacts to this report. Typically used when we need patches or proof of concept attached. | Finder |
| `action: public-intake-report` | For post-triaged issues that are not vulnerabilities (hardening, defense-in-depth, non-security bugs) and can be filed publicly upstream. Anything that is a vulnerability goes through the private path. | SIRT |
| `action: ready-for-submission` | Ready for sending to the project upstream. | SIRT |
| `submitted: not-acknowledged-yet` | Sent up, but yet to be getting a receipt... this could be normal, but we want to make sure we do not let those linger | SIRT |
| `submitted: delayed-upstream-acceptance` | issue is reported upstream, but seem stuck on something, somewhere... subjective, but should get attention once tagged. | SIRT |
| `submitted: accepted-upstream` | Submission was accepted upstream. Keep the issue open until the **Before closing** checklist below is complete. | SIRT |
| `blocked: EMBARGOED` | Issue under special embargo, it stays here for now. | SIRT |
| `severity: critical` / `high` / `medium` / `low` | The provisional severity label from the assessment ([Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) §2). It sets the case's target time to Public Disclosure. | The engineer who assessed it proposes, Rotation applies |
| `exploited` | There is evidence of exploitation in the wild. Escalate to the SIRT Director at once. | Rotation |

### Labels Workflow

```mermaid
flowchart TD
    intake([Report lands in the private repository]) --> triage["action: need-triage"]

    %% --- triage outcomes ---
    triage -->|report missing something| artifacts["action: need-more-artifacts"]
    triage -->|plausible vuln, but need extra eyes| sme["action: need-SME-review"]
    triage -->|invalid / duplicate / wontfix| label-before-close[Apply the right label - 'invalid'/'duplicate'/'wontfix'] --> closed
    triage -->|not a vulnerability: hardening / non-security bug| hardening["action: public-intake-report"]
    triage -->|clearly a vuln, well formed report| ready

    artifacts -->|reporter supplies detail| triage
    artifacts -->|stale, no response| closed

    %% --- SME review ---
    sme -->|clear call, worth reporting| ready["action: ready-for-submission"]
    sme -->|inconclusive| sme2["action: need-additional-SME-review"]
    sme -->|defense-in-depth| hardening

    sme2 -->|consensus reached| ready
    sme2 -->|need evidence to decide| artifacts
    sme2 -->|no consensus within the time-box| director["SIRT Director decides"]
    director -->|vulnerability| ready
    director -->|hardening or non-security bug| hardening
    director -->|invalid| label-before-close
    sme2 -->|downgraded| hardening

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

| Target (business days) | Measured Objective |
| --- | --- |
| **<= 1 day**: | **The Rotation** will perform a review of their queue every business day. |
| | **The SIRT** will respond to assigned tasks within 1 business day. |
| **<= 3 days**: | The maximum number of days we will keep something in our queue. |
| **3 days**: | Re-send to upstream on un-ack'd reports, widening contacts (steps 2 and 3 of the [MoLR Procedure ladder](molr-procedure.md#contact-and-escalation-ladder)). |
| **2 days**: | The Rotation acknowledges each new report to the reporting engineer (Template 1). An engineer responds to an `action: need-SME-review` request, or says they cannot take it. *(proposed)* |
| | A disagreement between the Rotation and the engineer who assessed the report goes to the SIRT Director after 2 business days. *(proposed)* |
| **5 days**: | The assessment note is complete and the report is `ready-for-submission` or closed with a reason. *(proposed)* |
| **7 days**: | Escalate un-ack'd reports (umbrella org, foundations, distro security teams) and log every attempt in the [contact attempt log](../../templates/contact-attempt-log.md). The full ladder is in the [MoLR Procedure](molr-procedure.md#contact-and-escalation-ladder). |

These internal SLOs sit inside the public commitments in the CVD Policy §5 (acknowledge within 2 business days; initial assessment within 10). The severity label from the assessment sets the case's target time to Public Disclosure (CVD Policy §8).

</details>

## Assessing a report: step by step

Use this whenever a report is in the queue. Reports come from member engineers and Akrites engineers. Three roles share the work:

- **The Rotation** decides what the report is, how urgent it is, and what happens next.
- **The engineer doing the assessment** reproduces the issue, finds the root cause, and scores it. The Rotation asks for this with `action: need-SME-review`. It is a member engineer or an Akrites engineer, whoever the Rotation asks. *(to confirm with the SIRT Director)*
- **The Akrites engineer** takes the case once the assessment is done and runs it to Public Disclosure ([After the assessment](#after-the-assessment-from-ready-for-submission-to-public-disclosure)).

The Rotation owns the case until it is `ready-for-submission`. The engineer doing the assessment hands it back when the note is written.

### Before you start (everyone)

- **Be read in.** You must be read in under the [Read-In Policy](../policies/read-in-policy.md) before you open the case. If you are not, stop and tell the Rotation.
- **Keep it private.** Work only in the private repository and the case's private Slack channel. No public issues, pull requests or CI runs. Use only confidential, access-controlled AI tooling, never public AI services ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md)).
- **Tell the Rotation about any interest.** If you maintain the affected project, or it is your employer's product or a competitor's, say so before you assess. The Rotation decides whether you proceed.
- **Write down what you did.** If it is not in the issue, it did not happen.

### What the Rotation does

| # | Step | Done when |
| --- | --- | --- |
| R1 | **Pick up the report.** Take issues labeled `action: need-triage`. Order: anything `exploited` first, then reports from Akrites members before other sources, then oldest first ([Prioritization](case-handling-procedure.md#prioritization)). Check the report is TLP:RED and nobody who is not read in can see it. Acknowledge it to the reporting engineer within 2 business days (Template 1, [Notification Templates](../../templates/notification-templates.md)). | The report is acknowledged and you have started the assessment note. |
| R2 | **Check it is complete.** It needs the affected project, a version or commit, the impact, and steps to reproduce. If something is missing, comment with the exact list and set `action: need-more-artifacts`. | You have what you need, or you are waiting on the reporter. |
| R3 | **Check for duplicates.** Search the open and closed issues in the private repositories, and the upstream project's issues and security advisories. If it is a duplicate, link the original, thank the reporter, label it `duplicate` and close it. If the reporter found it independently, follow [Play 13 (co-finder)](../playbooks/communications-playbook.md). | You have recorded what you searched and found. |
| R4 | **Make the first-pass call** using the table below. If you are not sure, do not close it: set `action: need-SME-review`. | The note records one of the four verdicts, or an engineer has been asked. |
| R5 | **Check urgency.** Is there evidence the vulnerability is exploited in the wild? If yes, add `exploited`, tell the SIRT Director now, and follow the accelerated track in CVD Policy §9. Record a provisional SSVC outcome (Act, Attend, Track\*, Track) from the [Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) (Layer 4). | Exploitation is checked and recorded. |
| R6 | **Hand over or decide.** A likely vulnerability goes to an engineer (`action: need-SME-review`) unless you can complete steps E2 to E5 yourself. Anything else gets its label and a short explanation to the reporter (Template 2a or 2b). | An engineer has accepted the request, or the report has its final label. |
| R7 | **Review the note and decide.** Check the assessment note against the definition of done below. Apply the `severity:` label, assign an Akrites engineer, and set `action: ready-for-submission`, or ask for more. | The definition of done is met, an Akrites engineer is assigned and the next label is set. |

**First-pass verdicts**

| Verdict | It means | Label |
| --- | --- | --- |
| **Vulnerability** | An attacker can cross a security boundary the project promises to protect (for example, read or change data they should not, run code, take over an account, or deny service to others), using only the access the project's documentation allows. | Continue to R5. |
| **Hardening or defense in depth** | A weakness with no exploit path today. | `action: public-intake-report` |
| **Non-security bug** | Wrong behavior, but no security boundary is crossed. | `action: public-intake-report` |
| **Intended behavior, or outside the project's threat model** | The project documents the behavior, or the attacker already needs the access that would make the attack pointless. | `wontfix` or `invalid`, with the reason in the note |

### What the engineer doing the assessment does

| # | Step | Done when |
| --- | --- | --- |
| E1 | **Accept or decline** the `action: need-SME-review` request within 2 business days. If you cannot take it, say so and name someone who can. | You have accepted, or the Rotation knows to find someone else. |
| E2 | **Reproduce it.** Use an isolated environment (a container, a VM, or a sanitizer build). Record what you ran and what you saw. If you cannot reproduce it, say exactly what you tried and ask the reporter for what is missing (`action: need-more-artifacts`). | Status is `reproduced` or `not reproduced`, with the environment and a one-line note. |
| E3 | **Confirm the affected versions and root cause.** Give an exact commit or version, not only a range. Say which versions you confirmed by running them and which you inferred from reading the code. Name the root cause as a CWE. | Versions and CWE are in the note. |
| E4 | **Check the threat model.** Find the project's threat model or security policy, if it has one. Say whether the issue is inside it, and link what you used. If the project has none, say so. | The note says inside, outside, or no threat model found. |
| E5 | **Score it.** Work out the CVSS v4.0 vector and base score with the FIRST calculator. Record the reporter's estimate too, and do not overwrite it. Choose the severity label from the ranges in the [Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) §2. Set it outside the range only for a technical reason, written down. | Vector, score and severity label are in the note. |
| E6 | **Write the assessment note** (template below) and, for a vulnerability, start the [upstream report](../../templates/upstream-report-template.txt): sections 1 to 3 (description, impact, reproduction). | The note is posted as a comment on the issue. |
| E7 | **Hand it back.** Tell the Rotation in the issue and remove the `action: need-SME-review` label. Keep helping if the Rotation or upstream has questions. | The Rotation has the note. |

### Definition of done for an assessment

An assessment is done when all of these are true:

- [ ] The note records the verdict: vulnerability, hardening, non-security bug, or intended behavior.
- [ ] The duplicate check is recorded.
- [ ] For a vulnerability: reproduction status, affected versions, CWE, CVSS v4.0 vector and score, severity label, threat-model check and provisional SSVC outcome are all in the note.
- [ ] The `severity:` label and the next `action:` label are set.
- [ ] The reporter has been told the outcome (Template 2a or 2b).
- [ ] For a vulnerability: sections 1 to 3 of the upstream report are drafted.

### The assessment note

Post this as a comment on the issue. Copy it and fill it in.

```
Assessment note: <issue>
Assessed by: <name>   Date: <date>   Role: <Rotation | member engineer | Akrites engineer>

Verdict: <vulnerability | hardening | non-security bug | intended behavior>
Why: <two or three sentences; link the threat model or documentation used>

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

If the Rotation and the engineer disagree about the verdict or the severity, both write their view in the note and talk it through in the case's Slack channel. If you still disagree after 2 business days *(proposed)*, the **SIRT Director decides**. Never close an issue only because people could not agree.

---

## After the assessment: from ready-for-submission to Public Disclosure

Once a report is `action: ready-for-submission`, the **Akrites engineer** assigned by the Rotation owns the case until Public Disclosure (PD). They may pull in member engineers for technical work. This section covers the same lifecycle as the [Case Handling Procedure](case-handling-procedure.md) (steps 4 to 9), done by hand.

### The clock

Times are calendar days from **T0**, the moment the report was received. The severity label sets the timeline ([CVD Policy §8](../policies/cvd-policy.md)); the picture is in [case timelines by severity](../reference/case-timelines-by-severity.png).

| Severity | Fix development | Hand-off to upstream | Embargo | Total to PD |
| --- | --- | --- | --- | --- |
| Low / Medium | No SIRT gate and no human patch review. Bring in impacted Members and upstream as early as you can. | Up to 7 days (target: 2 business days) | 30 days | Under 37 days |
| High | 7 days, with the impacted Members' PSIRT leads, in a private fork | Up to 7 days | 30 days | Under 44 days |
| Critical | Up to 14 days, otherwise as High | Up to 7 days | 30 days | Under 51 days |

Hardening findings get no CVE. The upstream maintainer has the final say on the embargo and the PD date; negotiate length case by case. A declared Crit-Sit suspends every deadline.

### What the Akrites engineer does

| # | Step | Done when |
| --- | --- | --- |
| A1 | **Take the case and set it up.** Assign yourself. Write T0, the severity label, the target PD from the clock above, and the **TLP restriction period** (the Charter default is 30 days) in the issue. Open the case record from the [Case Handling Procedure](case-handling-procedure.md#1-discover--intake--acknowledge--ack-within-2-business-days) (reporter, project, versions, TLP, maintainer contacts, PD date) and keep it current. | The case record exists and the dates are written down. |
| A2 | **Read in the people who need to be in.** Need-to-know only ([Read-In Policy](../policies/read-in-policy.md)). Tier 0: SIRT staff on the case. Tier 1: the impacted Members' PSIRT leads (look them up from each Member's prioritized package list; they are already vetted at onboarding) and the member engineers you need for the fix. For each person: send the Read-In Notice, check the prerequisites, record their acceptance in the [case read-in log](../../templates/case-read-in-log-template.csv), and only then add them to the repository and Slack channel. Read in Tiers 1.5 to 3.5 later, at the steps below. | Everyone with access is read in and logged. *(In the pipeline, Member invitations are automatic; here you do them by hand.)* |
| A3 | **Develop the fix privately** (High and Critical; for Low and Medium see the clock). Work in a private branch or fork. Do **not** trigger public CI or push to public branches: build logs and commits are public disclosure ([What counts as public disclosure](../guidelines/public-disclosure-guidelines.md)). Fix the root cause (the CWE), not only the symptom. Use only confidential AI tooling ([AI Operations Guidelines](../guidelines/ai-operations-guidelines.md)). | A fix exists in the private fork, within 7 days (High) or 14 days (Critical). |
| A4 | **Hand off to upstream.** Finish the [upstream report](../../templates/upstream-report-template.txt) (sections 4 to 7: analysis, patch or mitigation, embargo, credit). Confirm the maintainer contact and an encrypted channel ([Case checkpoints](case-handling-procedure.md#case-checkpoints)). Send it as TLP:AMBER+STRICT, by GitHub private vulnerability reporting or the project's `security.md` contact. Change the label from `action: ready-for-submission` to `submitted: not-acknowledged-yet`, tell the Finder in writing the date the upstream period starts, and log the attempt in the [contact attempt log](../../templates/contact-attempt-log.md). | Upstream has the report within 7 days of the fix being ready (Low/Medium: within 7 days of T0). |
| A5 | **Get upstream to acknowledge.** Follow the [MoLR Procedure ladder](molr-procedure.md#contact-and-escalation-ladder) if they do not reply (re-send at 3 days, escalate at 7). When the maintainer acknowledges and joins the case, set `submitted: accepted-upstream`, change the TLP to AMBER, and read them in at Tier 1.5 (prerequisites 1, 3 and 5). Agree the PD date with them: propose a 30-day embargo, and record the date, who is participating and what the Finder may publish. | The maintainer has acknowledged, and the PD date is recorded and sent to the Finder. |
| A6 | **Test.** Run regression, smoke and relevant tests; confirm the issue is fixed and nothing else broke. Record before-and-after results, authorship, sign-offs and any AI-assistance disclosure. Prepare the release but do not cut it. | Test results are in the issue. |
| A7 | **Document.** Find the authoritative CNA (CVD Policy §2). If it is the Akrites CNA, reserve the CVE ID; otherwise coordinate with that CNA. Record affected and fixed versions, CWE, CVSS v4.0 score, Consumer actions and the patch location. Draft the advisory ([Template 4](../../templates/notification-templates.md)), a machine-readable OSV record, the Finder credit and the AI-use block ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md)). | The advisory draft and CVE are ready, and match the upstream release. |
| A8 | **Distribute: stage it.** Read in testers and distribution partners (Tier 2) when a testable patch exists. Send [Template 3](../../templates/notification-templates.md) to Tier 2 and Tier 3 recipients 7 to 14 days before PD and to Tier 3.5 at most 24 hours before. Prefer a Tuesday to Thursday PD and avoid holidays. Confirm receipt from each recipient and follow up directly; non-response never delays PD. | Every recipient is read in, has the notice and has acknowledged. |
| A9 | **Disclose.** On the PD date: publish the advisory with the CVE, cut the release, publish Template 4 to release notes and security-announce, link the OSV record, and flip the private patch branches public. Credit the Finder and participating maintainers. Move case material to TLP:CLEAR. | Everything is public on the agreed date. |
| A10 | **Close.** Work through [Before closing an issue](#before-closing-an-issue). Archive the case channel and revoke read-in access within 72 hours of PD. | The checklist is complete and the issue is closed. |

### When something goes wrong

- **The embargo breaks** (details surface early): stop, tell everyone read in, and publish [Template 5](../../templates/notification-templates.md) with whatever guidance helps Consumers protect themselves, even before a full fix is ready. Then resume on an accelerated timeline.
- **Escalate to the SIRT Director** when there is active exploitation in the wild, the Finder intends to publish early, the issue spans several projects or vendors, or the PD date is at risk of slipping.
- **A Critical Situation is declared:** every deadline is suspended and the SIRT runs the case under the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md).
- **Upstream cannot be reached or will not act:** follow the [MoLR Procedure](molr-procedure.md). Do not publish on your own; the SIRT Director decides.

### What this fallback cannot do for you

The pipeline automates intake, deduplication, enrichment, Member invitations and (for Low and Medium) patch generation. In this fallback, you do those by hand, as described above. If a step is too slow by hand, tell the SIRT Director rather than skipping it.

---

## Manual Process in GitHub
At the high level, this process exists to allow us to ensure we do not drop vulnerabilities. We prioritize getting fixes upstream.

**Daily**
- The Rotation checks the issues in the queue
- The SIRT ensures anything tagged with `action: ready-for-submission` or `action: public-intake-report` is reported upstream accordingly

### Responsibilities of the groups
**The Rotation** ensures...
- the queue is getting attention every day
    - If there are tagged issues needing attention, they should get it
        - escalate or fetch experts on the slack channel as needed
        - if escalation is not working out, escalate to the SIRT
- issues get good questions and comments when unclear or missing information based on the [UPSTREAM REPORT TEMPLATE](../../templates/upstream-report-template.txt).

**The SIRT** ensures...
- every vulnerability has an Akrites engineer from `action: ready-for-submission` until Public Disclosure
- all reporting `action:` labels are acted upon daily
- Reports are properly generated (see template and skill for assistance)
- Escalations from the Rotation are handled swiftly

**Member engineers and Akrites engineers** ensure...
- a response is provided, or find The Right SME to get involved when needed or requested by the Rotation (when issues are tagged with `action: need-SME-review` or `action: need-additional-SME-review` or similar)
- the issues reported are well-formed
    - we want to base this on the [UPSTREAM REPORT TEMPLATE](../../templates/upstream-report-template.txt).
    - the reported issues are within the project's Threat Model
        - these can be fetched online for the most part.

### Before closing an issue
Accepted upstream is not the end of the case. Close only when:
- [ ] Public Disclosure has happened, on the date the maintainer set (CVD Policy §8)
- [ ] A CVE is assigned by the authoritative CNA (CVD Policy §2) and the advisory is published ([Notification Template 4](../../templates/notification-templates.md))
- [ ] The Finder is credited per their choice and the AI-use block is included ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md))
- [ ] Read-in access for the case is revoked (Read-In Policy §8)
