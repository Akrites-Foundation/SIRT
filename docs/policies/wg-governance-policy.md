# Working Group Governance Policy

**Type:** Policy
**Owner:** Akrites SIRT
**Approver:** SIRT Director
**Status:** Draft — for Akrites SIRT review
**Formerly titled:** Working Group Governance and Operations Guide (Part I)
**Applies to:** Akrites Case Coordinators who chair a Working Group, Co-Chairs, and Read-In Members
**Related:** [Working Group Operating Procedure](../procedures/wg-operating-procedure.md), [Read-In Policy](read-in-policy.md)
**Precedence:** This policy governs structure, voting, and leadership rules. Where it conflicts with the [Working Group Operating Procedure](../procedures/wg-operating-procedure.md), this policy takes precedence.

---

## 1. Purpose & Precedence
Working Groups (WGs) are not the normal structure for technical work. The normal path is the Akrites Case Coordinator working the case with Member engineers under the Case Handling Procedures. A WG is an exception: a small team created ad hoc, only when a case needs more expertise or help developing a remediation than that path can provide. This section defines the formal rules, voting rights, lifecycle, and governance obligations for the Working Groups that are created.

**Working Groups are created ad hoc, only as necessary.** There are no standing Working Groups at present. A WG is created for a specific case, incident, or defined need, and it ends when the end condition stated at creation is met (§7). If a case needs more expertise, raise it with the Akrites Case Coordinator, who decides, or raises it to the Akrites SIRT Director if necessary (§6). The rules drafted for standing WGs are kept in §9 in case the Governing Board approves one; they do not apply today.

In the event of any contradiction or inconsistency between this Governance Policy and tactical operational documents (including the [Working Group Operating Procedure](../procedures/wg-operating-procedure.md)), this Governance Policy takes precedence.

---

## 2. Working Groups

Every WG today is an **as-needed WG**, an exception to the normal workflow: convened by the SIRT for a specific case, incident, or defined need, with an end condition stated at creation.

| Type | Purpose | Expected Duration | Examples |
| :--- | :--- | :--- | :--- |
| **As-needed** | Analysis, patching, testing, and coordination for a specific case, incident, or defined need. | Ephemeral (weeks to months), ending at the condition stated at creation. | A specific CVE requiring multi-party coordination; a declared Crit-Sit |

Standing WG types are described in §9 and are not in use.

---

## 3. Chair and Co-Chair Roles

The Akrites Case Coordinator for the case chairs an as-needed WG. A Co-Chair is optional and is a Member engineer with expertise in the matter.

### 3.1 Responsibilities
The Chair is an organizer and point of contact, not a manager. Responsibilities include:
* **Keeping the work visible**: Tracking the WG's tasks, blockers, and dependencies in the case issue.
* **Read-In**: Reading in new members when the WG needs additional expertise, under the Read-In Policy.
* **Staying on the case**: Because the Chair is the Akrites Case Coordinator, the WG's work and the case stay in one place. The Chair reports status, escalates blockers to the Akrites SIRT Director, and ensures hand-off checklists are complete before the case moves to upstream engagement.
* **Keeping the WG Functional**: Maintaining the private repository and read-in list, ensuring the agreed working cadence is followed, and flagging inactive members.
* **Escalation**: Raising issues the WG cannot resolve internally: disputed findings, resource shortfalls, or cases that may require Maintainer of Last Resort (MoLR) consideration.

### 3.2 Non-Responsibilities
A Chair does **not**:
* Unilaterally disclose or publish case material or advisories.
* Make policy decisions that belong to the Governing Board.
* Decide embargo timelines or upstream engagement outside the case's normal decision path.

### 3.3 Co-Chairs
* **Optional**: A Co-Chair is designated only if necessary. It is a Member engineer with expertise in the matter, and it shares the Chair's responsibilities except read-in approvals, which stay with the Akrites SIRT.
* **Replacement Chairs**: If the Akrites Case Coordinator for the case changes, the new Akrites Case Coordinator chairs the WG.

---

## 4. Chair Designation

### 4.1 Designation
The Akrites Case Coordinator for the case chairs the WG from creation. There is no separate designation or eligibility process. The SIRT records the Chair, and any Co-Chair, in the creation notice to the Governing Board (§6.2).

### 4.2 Stepping Down
If the Akrites Case Coordinator can no longer chair the WG, the Akrites SIRT Director assigns a new Akrites Case Coordinator to the case, who then chairs the WG.

---

## 5. Accountability, Stalls & Chair Changes

### 5.1 Accountability
Status is visible in the case issue and updated at least weekly, or on the agreed cadence. Inactive members are flagged for access revocation.

### 5.2 Stall Escalation Protocol
A WG is considered stalled when it is silent for more than two weeks without explanation:
1. **Week 1 (Inquiry)**: The Akrites Case Coordinator, as Chair, asks members what is blocking work.
2. **Week 2 (Plan)**: The Chair provides a written plan with blockers, resource needs, and a target date to resume work. The Akrites SIRT Director may add members, reassign work, or supply direct support.
3. **Week 3 (Decision)**: If work has not resumed without a credible plan, the Akrites SIRT Director may add or reassign members or end the WG. The Governing Board hears about it in the periodic summary (§8.2); there is no separate notification.

### 5.3 Chair Changes
The Akrites SIRT Director may reassign the case to another Akrites Case Coordinator at any time, and the new Akrites Case Coordinator chairs the WG. The Governing Board may require a change for cause (for example, a breach of confidentiality). The member vote does not apply to as-needed WGs.

---

## 6. WG Creation & Minimum Viable WG

### 6.1 Creation Triggers
An as-needed WG is warranted only when a case, incident, or defined need requires analysis, patching, or testing expertise, help developing a remediation before a fix exists, or cross-organization coordination, beyond what the Akrites Case Coordinator and the case's read-in participants can provide. Anyone working the case who sees this need raises it with the Akrites Case Coordinator.

### 6.2 Approval Authority
As-needed WGs are created directly by the SIRT. The Akrites Case Coordinator decides, or raises the question to the Akrites SIRT Director if necessary. The SIRT notifies the Governing Board within **5 business days**.

### 6.3 Minimum Viable WG
An as-needed WG needs:
* The Akrites Case Coordinator as Chair.
* Two additional members with relevant domain expertise.
* Members from at least **two distinct member organizations**, unless the creation decision states a reason why only one organization is involved. A single-organization WG with a stated reason is allowed.

A WG that has fallen below these minimums is raised to the Akrites SIRT Director, who adds members or ends the WG.

---

## 7. WG Lifecycle, Archival & Member Retirement

### 7.1 End of an As-Needed WG
An ephemeral WG has a defined end condition stated at creation (e.g., disclosure completed, fix shipped, or incident resolved). When met:
1. The Chair confirms all hand-off checklists are complete.
2. Open cases are closed or returned to the SIRT.
3. The SIRT archives the WG's private repository (read-only).
4. Read-in grants for that specific WG expire per the Read-In Policy.

### 7.2 Member Retirement
Individual members who cease active contribution are retired from the WG:
1. The Chair flags the inactive member to the Akrites SIRT.
2. The SIRT revokes repository and case access.
3. The case read-in log and Security Rolodex are updated accordingly.

---

## 8. Reporting & Governance Interfaces

### 8.1 Status Reporting
The Chair posts a short status on the case issue weekly, or on the agreed cadence: what is done, what is blocked, and what is next. The SIRT does not collect triage counts for as-needed WGs.

### 8.2 Governing Board Interface
* **SIRT to Board**: The SIRT provides periodic summaries covering the as-needed WGs created, stall escalations, and archival actions.

---

## 9. Standing Working Groups (deferred)

No standing WG exists and none is being formed. The rules below were drafted for standing WGs and are kept so they are available if the Governing Board approves one. Until then, none of this applies.

### 9.1 Standing WG types

| Type | Purpose | Expected Duration | Examples |
| :--- | :--- | :--- | :--- |
| **Technology or Component** | Ongoing coverage of a critical upstream project or component family. | Standing (reviewed every 6 months). | Kernel, OpenSSL, Apache ecosystem |
| **Sector or Vertical** | Cross-cutting security concerns for a specific industry or deployment context. | Standing (reviewed every 6 months). | Critical infrastructure, automotive, telco |
| **Clearinghouse Coordination** | Cross-WG coordination, deduplication, and triage routing. | Standing. | The SIRT intake function |
| **Enablement or Practice** | Developing tooling, processes, and best practices for use across WGs. | Standing (reviewed every 6 months). | Shared CI/build tooling, process enablement |

### 9.2 Creation and approval

A standing WG is warranted when:
* A critical upstream project or component family requires ongoing security coverage not provided by existing WGs.
* A sector or vertical has security concerns cutting across multiple technology WGs.
* An enablement or practice area (tooling, processes, standards) requires dedicated focus.

* **Standing WGs**: Require formal Governing Board approval based on a submitted proposal detailing scope, type, standing justification, proposed Chair/Co-Chair, initial member list, and covered upstream domains.

### 9.3 Co-Chairs and interim Chairs

* **Co-Chairs**: Every standing WG must have a Co-Chair, and the Co-Chair must be from a different member organization than the Chair.
* **Interim Chairs**: When a WG has no Chair or Co-Chair (due to vacancy, removal, or new WG formation), the SIRT Director or Technical PgM Director designates an Interim Chair from among existing WG members. Interim appointments are time-bounded to **30 days**, during which a permanent Chair selection must be completed. If no Chair is selected within 30 days, the SIRT escalates to the Governing Board.

### 9.4 Chair selection, terms & diversity

#### Selection process
1. **Nomination**: Any WG member may nominate themselves or another willing member. The outgoing Chair, the SIRT, or the Governing Board may also nominate candidates. Nominations remain open for **10 business days**.
2. **Discussion Period**: Candidates state their qualifications and time commitment; WG members may submit questions.
3. **Consensus & Voting**: The WG seeks consensus on selection. If consensus cannot be reached, a **simple majority vote** among active WG members decides. Ties are broken by the SIRT.
4. **Confirmation**: The SIRT confirms and records the selection. No formal Governing Board approval is required for Chair appointments, but the Board is notified.

#### Terms and rotation
* **Term Length**: **12 months**.
* **Consecutive Limit**: A Chair may serve a maximum of **two consecutive terms (24 months total)** in the same WG, after which they must stand down for at least **12 months** before becoming eligible for re-selection in that WG.
* **Renewal Process**: At the end of each term, the SIRT opens a 10-business-day renewal window. If no alternative candidate is nominated and no member objects, the incumbent is renewed for a second term. If an alternative is nominated or a member objects, the full selection process above runs. Incumbents hold no procedural advantage.

#### Organizational diversity cap
No single member organization may hold the Chair role in more than **one-third (1/3) of all standing WGs** (rounded up). If an organization reaches this threshold, candidates from that organization are ineligible for Chair selection in additional WGs until the ratio is restored. The SIRT maintains and publishes a current list of Chair assignments by organization to enforce this rule.

### 9.5 Review and archival

Standing WGs are formally reviewed every **6 months** by the Governing Board to evaluate scope relevance, triage throughput, membership levels, and organizational diversity.

A standing WG is archived when:
* The Governing Board determines its scope is no longer relevant.
* Membership remains below minimum viability (§6.3) for more than 30 days.
* The 6-month review recommends retirement.

Archival sets the private repository to read-only, transfers open cases, and preserves advisories and historical case logs.
