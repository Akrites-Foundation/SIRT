# Multi-Party Coordination Process

**Type:** Process
**Owner:** Akrites SIRT
**Approver:** SIRT Director
**Status:** Draft — for Akrites SIRT review

*For the Akrites SIRT and for organizations that coordinate one vulnerability through the SIRT, for example because their products share code lineage.*

This process describes how the Akrites SIRT coordinates a single vulnerability that affects the products or projects of two or more participating organizations. It adds the multi-party steps to the [CVD Process](cvd-process.md) and sets no rules of its own: the numbers and rules live in the policies, and this document points to them. Where this process and a policy differ, the policy governs.

A **participating organization** is any organization that has agreed to coordinate through the Akrites SIRT under this process. It may or may not be an Akrites Member. For its own project, a participating organization acts as the Maintainer in the [CVD Process](cvd-process.md). The process is written to be reused for any set of participants.

---

## 1. Roles

| Party | Role in a multi-party case | Source |
| --- | --- | --- |
| **Akrites SIRT** | Neutral clearinghouse and coordinator. It is not the owner of the affected code. An Akrites Case Coordinator owns each case through Public Disclosure. | [CVD Policy](../policies/cvd-policy.md) §6 |
| **SIRT Director** | The SIRT's final decision point where the parties cannot agree. | CVD Policy §8 |
| **Participating organization** | Checks the report against its own code, nominates engineers for read-in, and develops and tests its own fix privately. It keeps final authority over the fix and release of its own project. | [Read-In Policy](../policies/read-in-policy.md) §4 |
| **Finder** | Reports the vulnerability and may help with analysis. | CVD Policy §11 |
| **Governing Board** | Policy and legal matters, and the final escalation point for disputes. It does not run cases. | CVD Policy §15 |

---

## 2. Lifecycle

A case follows the nine-phase lifecycle in [CVD Policy](../policies/cvd-policy.md) §7. The steps below are what is added when more than one participating organization is involved.

| Phase | What is added for a multi-party case |
| --- | --- |
| **Discover** | A report that a participating organization receives first is forwarded to the SIRT promptly, and within 2 business days at the latest, unless the organization and the Finder agree it stays outside the shared process. Intake and acknowledgement follow CVD Policy §4 and §5. |
| **Deduplicate & Triage** | The SIRT deduplicates against work in progress and handles duplicates transparently ([Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md) §6). If a participating organization has its own deduplication process, the parties agree how it fits with the SIRT's. |
| **Validate** | The SIRT validates the finding and root cause. Each participating organization then checks whether it is affected ([§3](#3-cross-validating-affected-status)). |
| **Coordination** | The SIRT reads in the people who need to be in ([§5](#5-read-in-and-tlp)) and agrees one synchronized Public Disclosure date, deferring to each project's own disclosure policy (CVD Policy §8). |
| **Patch** | Each organization develops its fix privately, in a private fork or its own private build pipeline. Nobody pushes commits, pull requests or issue notes to public branches, or runs public CI jobs, before disclosure. |
| **Test** | Each organization validates the fix against its own test suites. Patch diffs and technical summaries are exchanged inside the case workspace, limited to what the receiving party needs to verify the fix. |
| **Document** | Advisories, mitigations and release notes are drafted together, with the AI-use statement required by the [Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md). |
| **Distribute** | Advance notice to downstream parties follows CVD Policy §6 and the Read-In Policy tiers. |
| **Disclose** | Packages, advisories and CVE Records are published together at the agreed date and time (CVD Policy §10, §11). |

---

## 3. Cross-validating affected status

Each participating organization decides for itself whether, and in which versions, its own products are affected. The SIRT compares the answers so that every party works from the same facts.

1. **Share the validated report.** Once the people involved are read in, the SIRT gives each organization the affected component, root cause (CWE), reproduction steps and the SIRT's provisional affected versions.
2. **Each organization checks its own code.** It replies within 2 business days with one of three answers: *affected* (with the versions), *not affected* (with the reason, such as the code is absent, unreachable or already mitigated), or *unable to determine* (with what it needs). Each answer states how it was reached: confirmed by running the code, or inferred from reading it.
3. **The SIRT records and compares.** The Akrites Case Coordinator logs every answer in the case. If the answers agree, the case moves on.
4. **Differences are resolved on evidence.** If one organization says affected and another says not affected, or the version ranges differ, the Case Coordinator asks each side to share its evidence, such as the commit or version checked and the reproduction output, and facilitates a comparison. If they still disagree, the matter follows the dispute path in [§6](#6-disputes-and-escalation).
5. **Unaffected organizations step back.** An organization that is not affected is excused from the remaining coordination, but can ask to stay informed. Its "not affected" statement can be published as a VEX statement (CVD Policy §10).
6. **Answers are revisited when facts change.** A new reproduction, a patch that changes the scope, or a newly found variant reopens the answers, and the Case Coordinator records the change.

---

## 4. Severity and CVE assignment

**Severity.** The SIRT assesses severity under the [Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md) and CVD Policy §10. Each participating organization's own score is kept alongside the SIRT's, and neither is overwritten. Where assessments differ materially, the SIRT publishes a deviation notice with the advisory. A severity dispute the parties cannot settle follows [§6](#6-disputes-and-escalation).

**CVE identifiers.** The CVE is issued by whichever CNA is the right one for the affected product, as set out in CVD Policy §2 and §10. Where one flaw sits in code shared by several parties, they use one CVE ID across all their advisories (CVD Policy §6). Before disclosure, the parties agree in the case which CNA reserves the ID, and the Case Coordinator records the decision. A fix is never held back waiting for a CVE ID (Embargo Handling Guidelines §6).

---

## 5. Read-in and TLP

- **Read-in.** Nobody sees non-public case detail until they are read in under the [Read-In Policy](../policies/read-in-policy.md). Each person passes the Three-Gate Test and the prerequisites. Nomination by the person's participating organization is how Gate 3 is met, and organizational membership alone confers no access. Tiers follow the person's role in the case (Read-In Policy §4): engineers working the fix with the SIRT, including the PSIRT leads of impacted Akrites Members, are Tier 1, and an upstream maintainer or security team is Tier 1.5, whether or not it is an Akrites Member.
- **TLP.** Case material is handled under TLP 2.0 as set out in CVD Policy §5 and §8: TLP:RED at intake, TLP:AMBER+STRICT through fix development and the hand-off to upstream, TLP:AMBER once the upstream maintainer has joined, and TLP:CLEAR at Public Disclosure.
- **Timelines.** All clocks are collected in [Pipeline Timelines](../reference/pipeline-timelines.md). Where participating organizations have their own disclosure policies, the tightest binding constraint governs the synchronized window (CVD Policy §8, Embargo Handling Guidelines §4 and §6).

---

## 6. Disputes and escalation

Disagreements over severity, CVE applicability, embargo length, patch adequacy or the disclosure date follow the dispute and appeals path in CVD Policy §15: the Akrites Case Coordinator, then an independent review by another Case Coordinator, then the SIRT Director, then the Governing Board, whose determination is final. Embargo extension requests and escalation limits follow Read-In Policy §9. A participating organization keeps final authority over the fix and release of its own project.

---

## 7. Confidentiality, AI tooling and safe harbor

- **Confidentiality.** Case material is shared only with people who are read in. Nobody discloses details publicly before the agreed Public Disclosure date, except under the actively exploited track (CVD Policy §9) or the leak contingency (CVD Policy §8).
- **AI tooling.** Public, hosted AI or LLM services are not confidential. A report developed with public LLM tooling is treated as having no embargo available. See CVD Policy §8, Embargo Handling Guidelines §4.3 and the [Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md). Where a participating organization's own policy sets different confidentiality terms for its project, those terms govern that project's part of the case and are recorded in the case (Embargo Handling Guidelines §6).
- **Safe harbor.** This process adds no safe harbor. CVD Policy §14 applies.

---

## 8. Open items

- Timelines a participating organization wants to apply, if they differ from the Akrites timelines. Record any difference under the precedence rule in CVD Policy §8.
- How a participating organization's own deduplication process fits with the SIRT's.
- Whether the 2-business-day forwarding rule (§2) and the 2-business-day affected-status response (§3) suit the participants.
- A procedure for regulatory reporting duties that arise while a case is under embargo. No Akrites procedure covers this yet.
- Review by LF counsel of anything that reads as a commitment between organizations.

---

*Maintained by the Akrites Policy/Process work stream. Propose changes via pull request or the repo Discussions.*
