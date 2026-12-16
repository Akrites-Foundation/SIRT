# Upstream Maintainer Relationship Process

**Type:** Process
**Owner:** Akrites SIRT
**Approver:** SIRT Director
**Status:** Draft — for Akrites SIRT review

*For the Akrites SIRT, Akrites Case Coordinators and member engineers who work with upstream maintainers.*

This process describes how the Akrites SIRT builds and keeps its relationships with upstream maintainers, before, between and after individual cases. A case itself runs under the [CVD Process](cvd-process.md); this process covers the relationship around it. It sets no rules of its own for cases: it points to the [CVD Policy](../policies/cvd-policy.md), [Read-In Policy](../policies/read-in-policy.md), [MoLR Policy](../policies/molr-policy.md), [Upstream Engagement Guidelines](../guidelines/upstream-engagement-guidelines.md) and [Communications Playbook](../playbooks/communications-playbook.md). Where this process and a policy differ, the policy governs.

A **maintainer** here is the owner of an affected upstream project: its maintainers or security team, whether or not the project is an Akrites member. The projects Akrites works with today are listed in the [Upstream Maintainer Register](../reference/upstream-maintainer-register.md), so this process stays generic.

---

## 1. Principles

The principles that govern every maintainer relationship are set in other documents, and this process does not restate them:

- The maintainer decides the fix and the Public Disclosure date ([CVD Policy](../policies/cvd-policy.md) §8).
- Akrites contributes and does not impose; one consistent person coordinates each relationship; each engagement leaves the project better off ([Upstream Engagement Guidelines](../guidelines/upstream-engagement-guidelines.md) §1.2, §3).
- A relationship grants no case access. A maintainer is read in per case at Tier 1.5 ([Read-In Policy](../policies/read-in-policy.md)).
- **Keep it light for the maintainer.** Akrites asks little of a maintainer: help checking a report for duplicates and against their threat model, and their decision on the fix and the Public Disclosure date (§5). Analysis, testing and the proposed patch are done by Akrites independently.
- Akrites never takes ownership of a project. The last resort is a MoLR release approved by the SIRT Director, with the Governing Board informed ([MoLR Policy](../policies/molr-policy.md) §5.2).

---

## 2. Types of maintainer relationship

Every maintainer is read in at Tier 1.5 for the case at hand. The type decides how the SIRT approaches and works with them.

| Type | How the SIRT works with them | Source |
| --- | --- | --- |
| **Project with its own mature CVD or CNA process** | Defer to its process. The SIRT adds its perspective and can record a deviation notice, without taking over. | Upstream Engagement Guidelines §1.6; CVD Process §4 |
| **Any other upstream project** | One front door through the project's published channel (private vulnerability reporting, `security.txt` or `SECURITY.md`). The maintainer keeps authority. | Upstream Engagement Guidelines §1 |
| **Foundation-hosted project** | Treated as any other upstream project. There is no formal agreement. Some also act as escalation contacts or tooling partners. | Akrites Relationships & Collaborations document |
| **Prolific maintainer** (stewards 1,000+ projects) | A tailored, low-friction path. Batching and cadence are agreed with them directly instead of sending individual reports. | Upstream Engagement Guidelines §1.6 |
| **Maintainer who cannot sign the Read-In Notice** | The SIRT records the project's own confidentiality and embargo terms in the case read-in log and sends the notice for information. | Read-In Policy §10; [Read-In Procedure](../procedures/read-in-procedure.md) |
| **Project supported by an ad hoc Working Group** | A Working Group is created only as necessary for the case and ends when the case ends. There are no standing Working Groups. | [WG Governance Policy](../policies/wg-governance-policy.md) |
| **Unresponsive, unmaintained or overwhelmed project** | Diagnose first, then follow the contact and escalation ladder (§4.6). | Upstream Engagement Guidelines §2; [MoLR Procedure](../procedures/molr-procedure.md) |

---

## 3. Roles

| Party | Role in the relationship | Source |
| --- | --- | --- |
| **Maintainer** | Owns the fix and the Public Disclosure date, and decides how their project is contacted. Is asked only for the help listed in §5. Is read in at Tier 1.5 per case. | Read-In Policy; CVD Policy §8 |
| **Relationship owner** | The Technical Program Management Director. Coordinates each maintainer relationship and keeps it warm. Makes first contact where no relationship exists yet, and helps a Case Coordinator when a maintainer goes quiet. | Upstream Engagement Guidelines §1.2 |
| **Akrites Case Coordinator** | Owns each case through Public Disclosure. Makes contact where a relationship already exists, logs every contact attempt, runs the escalation ladder, and closes the case with the maintainer. | MoLR Procedure; CVD Policy §6 |
| **Member engineers** | Share what they know about a project and its people, and can make a warm introduction. | Upstream Engagement Guidelines §1.1; MoLR Procedure |
| **SIRT Director** | The SIRT's final decision point. Approves each MoLR engagement (the fallback approvers are in MoLR Policy §5.2). Decides whether to pause or end a relationship. | CVD Policy §8; MoLR Policy §5.2 |
| **Governing Board** | Approved the MoLR Policy and is informed of every new MoLR engagement. Decides policy and legal matters, including government coordination. | MoLR Policy §5.2; Read-In Policy §13 |

**Recusal.** The rules on recusal, what counts as a dependency, and who approves when an approver is conflicted are in [MoLR Policy](../policies/molr-policy.md) §5.2. This process adds only who passes the request on (§4.8).

---

## 4. Lifecycle

A maintainer relationship moves through the stages below. Stages 4.2 to 4.4 happen inside a case and follow the CVD Process; they are listed so the relationship is not lost between cases. Where capacity allows, Akrites starts a relationship with an upstream maintainer before any case exists (4.5). While the SIRT is still being built up that will not always be possible, and the first contact then happens at the first case (4.2).

| Stage | What happens | Owner | Source |
| --- | --- | --- | --- |
| **4.1 Prepare** | Before first contact, research the project: its reporting channel, who is in charge, how it works, its state, and how it has handled past reports. Record this in the case file only. Keep no reputation score on a maintainer. | Akrites Case Coordinator | Upstream Engagement Guidelines §1.1 |
| **4.2 First contact** | A human sends a short, humble note through the project's published private channel, offers a proposed patch, and gives a way to verify that the message is from Akrites. State the commitments in MoLR Policy Part I. | Relationship owner where no relationship exists; otherwise the Akrites Case Coordinator | Upstream Engagement Guidelines §1.2; Communications Playbook Play 9 |
| **4.3 Work the case** | Share the report package. Where the maintainer is willing, ask them to check it for duplicates and against their threat model, so reports that are not vulnerabilities under it can be closed early (a disagreement follows the paragraph below). Do the analysis, testing and proposed patch independently; do not ask the maintainer to do them. Work to the maintainer's timeline, and defer to their fix and disclosure date. The narrow exceptions are confirmed exploitation and a public embargo break (CVD Policy §9). | Akrites Case Coordinator | CVD Process §3; Upstream Engagement Guidelines §1.3 to 1.5 |
| **4.4 Close the case** | Thank the maintainer, offer the leave-behind resources that fit the project, and invite their input to the retrospective. Update the maintainer's roster record with the outcome. | Akrites Case Coordinator | CVD Process §3; Upstream Engagement Guidelines §3 |
| **4.5 Keep it warm** | Between cases, check in respectfully and route needs beyond a fix (new maintainers, tooling, funding, governance help) to the group or foundation scoped to provide them. Offer the project a way to reach the SIRT when it needs help. Where capacity allows, do this before any case exists. There is no fixed cadence. | Relationship owner | Upstream Engagement Guidelines §1.7 |
| **4.6 When the project goes quiet** | Check the contact path first, then classify the project as unmaintained, unresponsive, overwhelmed or stable. Follow the MoLR Procedure's contact and escalation ladder, log every attempt, and lead with help. Tell the SIRT Director and the relationship owner when the ladder starts; they help as needed. Any reply returns the case to normal coordination. | Akrites Case Coordinator | Upstream Engagement Guidelines §2; MoLR Procedure |
| **4.7 Pause or end** | Record the outcome and keep the full attempt history for the retrospective. The door stays open: the maintainer can adopt, refine or replace our work, and reclaim their project, at any time. The SIRT Director decides whether to pause or end, on the relationship owner's recommendation, and the relationship owner tells the maintainer. | SIRT Director | Upstream Engagement Guidelines §2.5 |

**Escalation ladder, summarised.** First contact at T0. If there is no acknowledgement, re-send on a second verified channel after 3 business days, escalate to the umbrella organization, foundations and distribution security teams after 7 business days, and hand off to a coordinator before the decision point. The decision point is the case's Public Disclosure date. A MoLR release becomes possible only after the abandonment floor in the MoLR Policy. The MoLR Procedure owns these steps and timers; this summary does not change them.

**Getting a fix to users when upstream does not act**, in order of preference: the maintainer fixes it; the SIRT publishes a patch file and mitigation for consumers; a MoLR release as the last resort. Never a general-purpose fork.

**Disagreement and end-of-life.** A maintainer may decline a fix, declare a version end-of-life, or dispute a finding. The SIRT engages in a good-faith technical exchange. If the maintainer persuades the SIRT, the case is closed, no advisory is created and reserved CVEs are withdrawn. If the disagreement persists and the SIRT proceeds with an advisory, the maintainer may print their reasoning word for word in it. A decision not to fix, or a disputed finding, never leads to an Akrites release. A release for an end-of-life branch is possible only with SIRT Director approval and advance notice to the maintainer (MoLR Policy Part I §1, §2).

### 4.8 Hand-offs

| When | Who passes to whom | What passes |
| --- | --- | --- |
| A case opens and a relationship exists | None | The Akrites Case Coordinator uses the roster record and goes ahead. |
| A case opens and no relationship exists | Akrites Case Coordinator to relationship owner | The project and its reporting channel. The relationship owner makes first contact, or helps the Case Coordinator make it. |
| The Case Coordinator starts the escalation ladder | Akrites Case Coordinator to SIRT Director and relationship owner | Notice that the ladder has started. The Case Coordinator keeps running it; the others help as needed. |
| A MoLR engagement is proposed | Akrites Case Coordinator to SIRT Director | The request in the MoLR case issue, after the Case Coordinator has consulted the relationship owner. |
| An approver has a dependency | The first approver to recuse to the next approver | The recusal and its reason, recorded in the MoLR case issue. If both the SIRT Director and the Technical Program Management Director are recused, whichever recused first tells the Chief Technology Officer. |
| The case closes | None | The Case Coordinator closes, thanks the maintainer and updates the roster record. |
| A relationship is to be paused or ended | Relationship owner to SIRT Director, then back | The recommendation, then the decision. The relationship owner tells the maintainer. |

---

## 5. First engagement

A maintainer does not join Akrites. The [Member Onboarding and Offboarding Procedure](../procedures/member-onboarding-and-offboarding-procedure.md) points here for how to establish a relationship with a maintainer, and a maintainer is recorded on the Akrites roster as a maintainer contact, not as a member (§6). The relationship gives them no Slack workspace or mailing-list membership. What they get is a clear first engagement, delivered at the right point in the first case. It is meant to be easy and seamless for them: the ask is small, and the SIRT does the paperwork.

| What the maintainer gets | When | Source |
| --- | --- | --- |
| **A short first-contact note** from a named person, with a way to verify that Akrites sent it | First contact | Communications Playbook Play 9 |
| **What to expect from us**: what we offer, what we will never do, and that they keep authority over their project, the fix and the disclosure date | First contact | MoLR Policy Part I; Upstream Engagement Guidelines §1.2 |
| **The report package**: description, impact, reproducer, a proposed patch they may refine or replace, and a validating test | When they agree to receive it | Upstream Engagement Guidelines §1.3, 1.4 |
| **A small ask**: where they are willing, check the report for duplicates and against their threat model, so that reports that are not vulnerabilities under it can be closed early; say what they decide on the fix and the disclosure date; and review the proposed patch if they choose. Anything further, such as analysis or testing, Akrites does independently. | With the report package | Upstream Engagement Guidelines §1.3, §1.4 |
| **The proposed timeline**: a 30-day upstream embargo that defers to the project's own process and is open to extension | With the report package | Read-In Policy; [Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md) |
| **The read-in terms**: the Read-In Notice at Tier 1.5. Hardware-key 2FA only if they are given access to an Akrites case repository or issue. Where the project does not sign such notices, the SIRT records the project's own terms instead. The Akrites Case Coordinator prepares the read-in and sends the Notice, so the maintainer only has to acknowledge it. Read-in is per case. | Before case material is shared | Read-In Policy §3 |
| **One consistent contact** and the private channel for the case, which is the case's private GitHub issue where one is used | From first contact | Upstream Engagement Guidelines §1.2; [GitHub Fallback Case Handling Procedure](../procedures/github-fallback-case-handling-procedure.md) |
| **Answers on AI use**: what was automated, that a human reviewed it, and respect for any no-AI-content policy | On request or when they are wary | Upstream Engagement Guidelines §1.5; [Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md) |
| **Leave-behind resources** that fit the project, such as the Security Starter Kit | At case close | Upstream Engagement Guidelines §3 |

---

## 6. The relationship record

The SIRT keeps what it needs to reach a maintainer again and to show how it acted, and nothing that scores or labels the person.

- **The roster** holds a summary for each maintainer: verified contact channels, the project's policies that affect the work, agreed preferences such as batching and cadence, and the outcome of each case. The relationship owner keeps it; the Case Coordinator updates it when a case closes (Upstream Engagement Guidelines §1.1, §1.6).
- **The case** holds the channels verified for it, the project's own policies, every contact attempt (MoLR Procedure) and the read-in log (Read-In Policy).
- **Not kept:** a reputation score, a rating of how cooperative a maintainer is, or any note on how they handled past reports beyond the public record, which goes in the case file only. Personal data is held under the Data Retention and Privacy Policy once that policy exists.

---

## 7. Current relationships

The projects Akrites works with today, and the type of each, are in the [Upstream Maintainer Register](../reference/upstream-maintainer-register.md). The relationship owner keeps it up to date.

---

## 8. Open items

1. **Report the MoLR Policy change.** Version 1.6 of the MoLR Policy moves the recusal and dependency rules here from this process and adds the Chief Technology Officer as the last approver. Report it to the Governing Board. Define the Chief Technology Officer title, which version 1.3 removed as undefined. *(SIRT Director)*
2. **Lighten read-in for maintainers.** The Read-In Policy requires a verified identity, the signed Read-In Notice and SIRT authorization for each case at Tier 1.5, and its reduced-paperwork rule covers only people vetted for Working Group work (Read-In Policy §7). Decide whether a maintainer's verified identity and acknowledged Notice can be kept on the roster and reused across cases, leaving only the case-specific need-to-know check and SIRT authorization each time. The Tier 1.5 row of the Read-In Policy also describes maintainers as collaborating to analyze, validate and patch, which is wider than the small ask in §5; align the two. *(SIRT Director)*
3. **Confirm the register.** Check each project, the agreements status and the joint work noted in the [Upstream Maintainer Register](../reference/upstream-maintainer-register.md). *(Akrites SIRT)*
4. **Other partners.** Government, clearinghouse and distribution partners are not covered here. They need their own treatment. *(SIRT Director)*
