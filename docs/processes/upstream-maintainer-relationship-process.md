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

| Principle | What it means | Source |
| --- | --- | --- |
| **The maintainer decides** | The upstream project holds final authority over the fix and the Public Disclosure date. The SIRT advises and facilitates. | CVD Policy §8; Read-In Policy |
| **We contribute, we don't impose** | We bring a tested report and a proposed patch, and adapt to the project's workflow and tools. | Upstream Engagement Guidelines |
| **A relationship grants no case access** | A maintainer is read in per case at Tier 1.5, never because of who they are. | Read-In Policy |
| **A person, not a bot** | One consistent human coordinates each relationship, makes first contact, and is verifiable as Akrites. | Upstream Engagement Guidelines §1.2 |
| **Leave the project better off** | Each engagement should leave the project's security practice stronger than we found it. | Upstream Engagement Guidelines §3 |
| **We never take ownership** | The last resort is a MoLR release, approved by the SIRT Director, with the Governing Board informed. | MoLR Policy §5.2 |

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
| **Maintainer** | Owns the fix and the Public Disclosure date, and decides how their project is contacted. Is read in at Tier 1.5 per case. | Read-In Policy; CVD Policy §8 |
| **Relationship owner** | The Technical Program Management Director. Coordinates each maintainer relationship, makes first contact and keeps it warm. | Upstream Engagement Guidelines §1.2 |
| **Akrites Case Coordinator** | Owns each case through Public Disclosure, logs every contact attempt, and runs the escalation ladder. | MoLR Procedure; CVD Policy §6 |
| **Member engineers** | Share what they know about a project and its people, and can make a warm introduction. | Upstream Engagement Guidelines §1.1; MoLR Procedure |
| **SIRT Director** | The SIRT's final decision point. Approves each MoLR engagement. If the SIRT Director is conflicted, the Technical Program Management Director approves. If both are conflicted, the Chief Technology Officer approves. | CVD Policy §8; MoLR Policy §5.2 |
| **Governing Board** | Approved the MoLR Policy and is informed of every new MoLR engagement. Decides policy and legal matters, including government coordination. | MoLR Policy §5.2; Read-In Policy §13 |

**Recusal.** MoLR Policy §5.2 requires an approver with a commercial, personal or organizational dependency on the affected package to recuse. To recuse means to step out of the approval of that one engagement. The recused person does not approve the engagement or any additional vulnerability fixed during it, does not sign off its release, and does not argue for or against approval. They may answer questions when asked. The recusal and its reason are recorded in the MoLR case issue, and the next approver applies the same test to themselves. Recusal covers that package only and is not a finding of misconduct.

A **dependency** exists when:

- **Commercial:** the approver, or an organization that employs, contracts or pays them or in which they hold a financial stake, ships, sells, hosts or operates a product or service that includes the package, or receives payment from the project or its maintainers.
- **Personal:** the approver is, or recently was, a maintainer or significant contributor to the package, or has a close personal or financial relationship with one of its maintainers, beyond the working relationship.
- **Organizational:** the approver's organization has a formal agreement with the project or funds it. Hosting by the Linux Foundation alone is not a dependency for Akrites staff; individual ties to the project are. A Member staffing the engagement may have a dependency, but it does not approve the engagement or sign off its own releases (MoLR Procedure).

Owning the relationship with the maintainer, having worked the case, and using open source software in general are not dependencies. The approver declares any dependency in the MoLR case issue before approving. When in doubt, treat it as a dependency.

---

## 4. Lifecycle

A maintainer relationship moves through the stages below. Stages 4.2 to 4.4 happen inside a case and follow the CVD Process; they are listed so the relationship is not lost between cases.

| Stage | What happens | Owner | Source |
| --- | --- | --- | --- |
| **4.1 Prepare** | Before first contact, research the project: its reporting channel, who is in charge, how it works, its state, and how it has handled past reports. Record this in the case file only. Keep no reputation score on a maintainer. | Akrites Case Coordinator | Upstream Engagement Guidelines §1.1 |
| **4.2 First contact** | A human sends a short, humble note through the project's published private channel, offers a proposed patch, and gives a way to verify that the message is from Akrites. State the commitments in MoLR Policy Part I. | Relationship owner | Upstream Engagement Guidelines §1.2; Communications Playbook Play 9 |
| **4.3 Work the case** | Share the report, work to the maintainer's timeline, and defer to their fix and disclosure date. The narrow exceptions are confirmed exploitation and a public embargo break (CVD Policy §9). | Akrites Case Coordinator | CVD Process §3; Upstream Engagement Guidelines §1.3 to 1.5 |
| **4.4 Close the case** | Thank the maintainer, offer the leave-behind resources that fit the project, and invite their input to the retrospective. | Relationship owner | CVD Process §3; Upstream Engagement Guidelines §3 |
| **4.5 Keep it warm** | Between cases, check in respectfully and route needs beyond a fix (new maintainers, tooling, funding, governance help) to the group or foundation scoped to provide them. Offer the project a way to reach the SIRT when it needs help. There is no fixed cadence. | Relationship owner | Upstream Engagement Guidelines §1.7 |
| **4.6 When the project goes quiet** | Check the contact path first, then classify the project as unmaintained, unresponsive, overwhelmed or stable. Follow the MoLR Procedure's contact and escalation ladder, log every attempt, and lead with help. Any reply returns the case to normal coordination. | Akrites Case Coordinator | Upstream Engagement Guidelines §2; MoLR Procedure |
| **4.7 Pause or end** | Record the outcome and keep the full attempt history for the retrospective. The door stays open: the maintainer can adopt, refine or replace our work, and reclaim their project, at any time. | Relationship owner | Upstream Engagement Guidelines §2.5 |

**Escalation ladder, summarised.** First contact at T0. If there is no acknowledgement, re-send on a second verified channel after 3 business days, escalate to the umbrella organization, foundations and distribution security teams after 7 business days, and hand off to a coordinator before the decision point. The decision point is the case's Public Disclosure date. A MoLR release becomes possible only after the abandonment floor in the MoLR Policy. The MoLR Procedure owns these steps and timers; this summary does not change them.

**Getting a fix to users when upstream does not act**, in order of preference: the maintainer fixes it; the SIRT publishes a patch file and mitigation for consumers; a MoLR release as the last resort. Never a general-purpose fork.

**Disagreement and end-of-life.** A maintainer may decline a fix, declare a version end-of-life, or dispute a finding. The SIRT engages in a good-faith technical exchange. If the maintainer persuades the SIRT, the case is closed, no advisory is created and reserved CVEs are withdrawn. If the disagreement persists and the SIRT proceeds with an advisory, the maintainer may print their reasoning word for word in it. A decision not to fix, or a disputed finding, never leads to an Akrites release. A release for an end-of-life branch is possible only with SIRT Director approval and advance notice to the maintainer (MoLR Policy Part I §1, §2).

---

## 5. First engagement

A maintainer does not join Akrites. The [Member Onboarding and Offboarding Procedure](../procedures/member-onboarding-and-offboarding-procedure.md) points here for how to establish a relationship with a maintainer, and a maintainer is recorded on the Akrites roster as a maintainer contact, not as a member (§6). The relationship gives them no Slack workspace or mailing-list membership. What they get is a clear first engagement, delivered at the right point in the first case.

| What the maintainer gets | When | Source |
| --- | --- | --- |
| **A short first-contact note** from a named person, with a way to verify that Akrites sent it | First contact | Communications Playbook Play 9 |
| **What to expect from us**: what we offer, what we will never do, and that they keep authority over their project, the fix and the disclosure date | First contact | MoLR Policy Part I; Upstream Engagement Guidelines §1.2 |
| **The report package**: description, impact, reproducer, a proposed patch they may refine or replace, and a validating test | When they agree to receive it | Upstream Engagement Guidelines §1.3, 1.4 |
| **The proposed timeline**: a 30-day upstream embargo that defers to the project's own process and is open to extension | With the report package | Read-In Policy; [Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md) |
| **The read-in terms**: the Read-In Notice at Tier 1.5. Hardware-key 2FA only if they are given access to an Akrites case repository or issue. Where the project does not sign such notices, the SIRT records the project's own terms instead. | Before case material is shared | Read-In Policy §3 |
| **One consistent contact** and the private channel for the case, which is the case's private GitHub issue where one is used | From first contact | Upstream Engagement Guidelines §1.2; [GitHub Fallback Case Handling Procedure](../procedures/github-fallback-case-handling-procedure.md) |
| **Answers on AI use**: what was automated, that a human reviewed it, and respect for any no-AI-content policy | On request or when they are wary | Upstream Engagement Guidelines §1.5; [Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md) |
| **Leave-behind resources** that fit the project, such as the Security Starter Kit | At case close | Upstream Engagement Guidelines §3 |

---

## 6. The relationship record

The SIRT keeps what it needs to reach a maintainer again and to show how it acted, and nothing that scores or labels the person.

| Kept | Where | Source |
| --- | --- | --- |
| **Relationship summary**: the maintainer's verified contact channels, the project's policies that affect the work, agreed preferences such as batching and cadence, and the outcome of each case | Akrites roster, kept by the relationship owner | Upstream Engagement Guidelines §1.1, 1.6 |
| The channels verified for this case and the date each was verified | Case file | Upstream Engagement Guidelines §1.1, 2.1 |
| The project's own policies that apply to this case: reporting channel, CVD or CNA process, no-AI-content rule, whether it signs read-in notices | Case file; read-in log for confidentiality terms | Upstream Engagement Guidelines §1.1, 1.5; Read-In Policy |
| Every contact attempt, with date, channel and outcome | Contact attempt log | MoLR Procedure; Upstream Engagement Guidelines §2.3 |
| Who was read in, at which tier, and when | Case read-in log | Read-In Policy |
| The outcome of the case and what was offered at close | Case file; retrospective | CVD Process §3 |

**Not kept:** a reputation score, a rating of how cooperative a maintainer is, or any note on how they handled past reports beyond the public record, which goes in the case file only (Upstream Engagement Guidelines §1.1). Personal data is held under the Data Retention and Privacy Policy once that policy exists.

---

## 7. Current relationships

The projects Akrites works with today, and the type of each, are in the [Upstream Maintainer Register](../reference/upstream-maintainer-register.md). The relationship owner keeps it up to date.

---

## 8. Open items

1. **Move the recusal rules into policy.** MoLR Policy §5.2 does not define a dependency and does not name a third approver. Add the definition and the Chief Technology Officer fallback from §3 to the policy, which the Governing Board approved, and report the change to the Board. Version 1.3 of the policy replaced "CTO" as undefined, so the title needs defining too. *(SIRT Director)*
2. **Confirm the register.** Check each project, the agreements status and the joint work noted in the [Upstream Maintainer Register](../reference/upstream-maintainer-register.md). *(Akrites SIRT)*
3. **Other partners.** Government, clearinghouse and distribution partners are not covered here. They need their own treatment. *(SIRT Director)*
