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
- **Akrites SIRT staff on triage duty** ("The Rotation"): Akrites SIRT staff triage the issue list in GitHub every business day. The Rotation is staffed by SIRT staff, not by member engineers or a standing Working Group.
- **Working Group Members**: subject matter experts in a Working Group convened for the case, who can both weigh in and help with vulnerabilities.

> The Rotation and WG members see pre-disclosure material, so each must be read in under the [Read-In Policy](../policies/read-in-policy.md) and the [Read-In Procedure](read-in-procedure.md). Issues in these repositories are TLP:RED at intake and TLP:AMBER+STRICT once shared with the WG.

## Tools assisting this process
- **GitHub**: 
   - **Repositories**: https://github.com/Akrites-Foundation/
   - **Issues**: We rely on issues in the respective repositories.      
- **Slack**: 
   - **Slack Notification / bots**: Every vulnerability working group has a slack channel they ought to use for communicating. These follow the `#wg-<workingGroupName>` shape.
- **Templates**:
   - Upstream reporting template: [../templates/upstream-report-template.txt](../../templates/upstream-report-template.txt)
   - Agentic skill to generate a report based on the template: \<TBD\>

### Labels
We rely on the following labels, and their definitions:

| Label | When to use | Responsible party for action |
| --- | --- | --- |
| `action: need-triage` | This label should not stick for long, and is used to explicitly force the Rotation to look at and triage an issue asap. | Rotation |
| `action: need-SME-review` | First-pass SME review when the Rotation can't decide alone. | Rotation, Working Group Members |
| `action: need-additional-SME-review` | We need subject matter experts to weigh in more in this issue. This could mean we are not aligned on what the severity is, or what we need to do on this. | Rotation, Working Group Members | 
| `action: need-more-artifacts` | We need more information or artifacts to this report. Typically used when we need patches or proof of concept attached. | Finder |
| `action: public-intake-report` | For post-triaged issues that are not vulnerabilities (hardening, defense-in-depth, non-security bugs) and can be filed publicly upstream. Anything that is a vulnerability goes through the private path. | SIRT |
| `action: ready-for-submission` | Ready for sending to the project upstream. | SIRT |
| `submitted: not-acknowledged-yet` | Sent up, but yet to be getting a receipt... this could be normal, but we want to make sure we do not let those linger | SIRT |
| `submitted: delayed-upstream-acceptance` | issue is reported upstream, but seem stuck on something, somewhere... subjective, but should get attention once tagged. | SIRT |
| `submitted: accepted-upstream` | Submission was accepted upstream. Keep the issue open until the **Before closing** checklist below is complete. | SIRT |
| `blocked: EMBARGOED` | Issue under special embargo, it stays here for now. | SIRT |
| `severity: critical` / `high` / `medium` / `low` | The provisional severity label from the assessment ([Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) §2). It sets the case's target time to Public Disclosure. | Assessing engineer proposes, Rotation applies |
| `exploited` | There is evidence of exploitation in the wild. Escalate to the SIRT Director at once. | Rotation |

### Labels Workflow

```mermaid
flowchart TD
    intake([Report lands in wg-]) --> triage["action: need-triage"]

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
| **2 days**: | The Rotation acknowledges each new report to the reporting engineer (Template 1). An assessing engineer responds to an `action: need-SME-review` request, or says they cannot take it. *(proposed)* |
| | A disagreement between the Rotation and an assessing engineer goes to the SIRT Director after 2 business days. *(proposed)* |
| **5 days**: | The assessment note is complete and the report is `ready-for-submission` or closed with a reason. *(proposed)* |
| **7 days**: | Escalate un-ack'd reports (umbrella org, foundations, distro security teams) and log every attempt in the [contact attempt log](../../templates/contact-attempt-log.md). The full ladder is in the [MoLR Procedure](molr-procedure.md#contact-and-escalation-ladder). |

These internal SLOs sit inside the public commitments in the CVD Policy §5 (acknowledge within 2 business days; initial assessment within 10). The severity label from the assessment sets the case's target time to Public Disclosure (CVD Policy §8).

</details>

## Assessing a report: step by step

Use this whenever a report is in the queue. Reports come from member engineers and SIRT engineers. Two roles share the work:

- **The Rotation** (Akrites SIRT staff on triage duty) decides what the report is, how urgent it is, and what happens next.
- **The assessing engineer** (a seconded member engineer in the Working Group) confirms the technical facts: reproduces the issue, finds the root cause, and scores it.

The Rotation owns the case from start to finish. The assessing engineer is pulled in with `action: need-SME-review` and hands the case back when the assessment note is written.

### Before you start (everyone)

- **Be read in.** You must be read in under the [Read-In Policy](../policies/read-in-policy.md) before you open the case. If you are not, stop and tell the Rotation.
- **Keep it private.** Work only in the private repository and the `#wg-` Slack channel. No public issues, pull requests or CI runs. Use only confidential, access-controlled AI tooling, never public AI services ([Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md)).
- **Tell the Rotation about any interest.** If you maintain the affected project, or it is your employer's product or a competitor's, say so before you assess. The Rotation decides whether you proceed.
- **Write down what you did.** If it is not in the issue, it did not happen.

### What the Rotation does

| # | Step | Done when |
| --- | --- | --- |
| R1 | **Pick up the report.** Take issues labeled `action: need-triage`. Order: anything `exploited` first, then reports from Akrites members before other sources, then oldest first ([Prioritization](case-handling-procedure.md#prioritization)). Check the report is TLP:RED and nobody who is not read in can see it. Acknowledge it to the reporting engineer within 2 business days (Template 1, [Notification Templates](../../templates/notification-templates.md)). | The report is acknowledged and you have started the assessment note. |
| R2 | **Check it is complete.** It needs the affected project, a version or commit, the impact, and steps to reproduce. If something is missing, comment with the exact list and set `action: need-more-artifacts`. | You have what you need, or you are waiting on the reporter. |
| R3 | **Check for duplicates.** Search the open and closed issues in the Working Group repositories, and the upstream project's issues and security advisories. If it is a duplicate, link the original, thank the reporter, label it `duplicate` and close it. If the reporter found it independently, follow [Play 13 (co-finder)](../playbooks/communications-playbook.md). | You have recorded what you searched and found. |
| R4 | **Make the first-pass call** using the table below. If you are not sure, do not close it: set `action: need-SME-review`. | The note records one of the four verdicts, or an engineer has been asked. |
| R5 | **Check urgency.** Is there evidence the vulnerability is exploited in the wild? If yes, add `exploited`, tell the SIRT Director now, and follow the accelerated track in CVD Policy §9. Record a provisional SSVC outcome (Act, Attend, Track\*, Track) from the [Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) (Layer 4). | Exploitation is checked and recorded. |
| R6 | **Hand over or decide.** A likely vulnerability goes to an assessing engineer (`action: need-SME-review`) unless you can complete steps E2 to E5 yourself. Anything else gets its label and a short explanation to the reporter (Template 2a or 2b). | An engineer has accepted the request, or the report has its final label. |
| R7 | **Review the note and decide.** Check the assessment note against the definition of done below. Apply the `severity:` label and set `action: ready-for-submission`, or ask for more. | The definition of done is met and the next label is set. |

**First-pass verdicts**

| Verdict | It means | Label |
| --- | --- | --- |
| **Vulnerability** | An attacker can cross a security boundary the project promises to protect (for example, read or change data they should not, run code, take over an account, or deny service to others), using only the access the project's documentation allows. | Continue to R5. |
| **Hardening or defense in depth** | A weakness with no exploit path today. | `action: public-intake-report` |
| **Non-security bug** | Wrong behavior, but no security boundary is crossed. | `action: public-intake-report` |
| **Intended behavior, or outside the project's threat model** | The project documents the behavior, or the attacker already needs the access that would make the attack pointless. | `wontfix` or `invalid`, with the reason in the note |

### What the assessing engineer does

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
Assessed by: <name>   Date: <date>   Role: <Rotation | assessing engineer>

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

If the Rotation and the assessing engineer disagree about the verdict or the severity, both write their view in the note and talk it through in the `#wg-` channel. If you still disagree after 2 business days *(proposed)*, the **SIRT Director decides**. Never close an issue only because people could not agree.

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
- all reporting `action:` labels are acted upon daily
- Reports are properly generated (see template and skill for assistance)
- Escalations from the Rotation are handled swiftly

**The Akrites Working Groups Members** ensure...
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
