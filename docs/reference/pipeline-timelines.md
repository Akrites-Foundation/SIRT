# Pipeline Timelines

**Type:** Reference
**Approver:** SIRT Director
**Status:** Draft — for Akrites SIRT review
**Owner:** Akrites SIRT
**Scope:** One place to look up the timelines and durations in the pipeline. It restates numbers set elsewhere and sets none of its own. If this page and the source differ, the source governs.
**Sources:** [CVD Policy](../policies/cvd-policy.md) §5, §8, §9; [GitHub Fallback Case Handling Procedure](../procedures/github-fallback-case-handling-procedure.md); [Read-In Policy](../policies/read-in-policy.md); [MoLR Policy](../policies/molr-policy.md); [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md)

---

## How to read the clocks

- **T0** is the moment the intake API receives the report (in the GitHub fallback, when the report is received).
- Public and policy targets are **calendar days from T0**. Internal targets are **business days** and sit inside the public targets; they are not commitments to finders.
- The **upstream embargo** is 30 days, and it starts when the SIRT hands the case off to upstream.
- A declared **Crit-Sit** suspends every deadline below. The case runs under the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md).
- **Actively exploited** issues follow CVD Policy §9 instead of these timelines.

## 1. Time to Public Disclosure by severity

Severity comes from the assessment ([Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md)). Calendar days from T0.

| Stage | Low / Medium | High | Critical |
| --- | --- | --- | --- |
| Automated intake and enrichment | Under 2 hours | Under 2 hours | Under 2 hours |
| Fix development (private fork, impacted Members' PSIRT leads and the SIRT) | None separate; no human patch review | 7 days | Up to 14 days |
| Hand-off to upstream (SIRT informs upstream) | Within 7 days of T0 (internal target: 2 business days) | Up to 7 days | Up to 7 days |
| Upstream embargo | 30 days | 30 days | 30 days |
| **Total from receipt to Public Disclosure (PD)** | **Under 37 days** | **Under 44 days** | **Under 51 days** |

The longer totals for High and Critical come from fix development *before* hand-off, so upstream receives a validated patch. They do not lengthen the 30-day upstream embargo.

The [case timelines by severity](case-timelines-by-severity.png) picture shows the same flow.

**Changes to these dates.** The upstream project's own disclosure policy takes precedence where one exists. The upstream maintainer decides the PD date, including any extension, and the SIRT Director is the SIRT's final decision point. A PD later than the severity target needs a written rationale and Governing Board awareness ([Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md) §6).

## 2. Commitments to the finder

| Commitment | Target | Source |
| --- | --- | --- |
| Acknowledge receipt | 2 business days | CVD Policy §5 |
| Initial assessment (vulnerability, non-security bug, or expected behavior) | 10 business days | CVD Policy §5 |
| Target PD | 37 / 44 / 51 days (Low–Medium / High / Critical) | CVD Policy §5, §8 |
| Appeal: acknowledged | 3 business days | CVD Policy §15 |
| Appeal: resolved | 10 business days, longer if the matter needs it | CVD Policy §15 |

## 3. Internal targets (GitHub fallback)

Business days unless noted.

| Target | What |
| --- | --- |
| 1 business day | The Akrites Case Coordinator reviews the queue and responds to assigned tasks. |
| 2 days | The Akrites SIRT Director runs the import and initial scaffolding of the case. For Low and Medium this counts inside the 7 days below. |
| 2 business days | The Akrites Case Coordinator acknowledges the report. The assigned Member engineer accepts the case or says they cannot. |
| 7 days | High and Critical: the Member engineer's assessment and the Akrites Case Coordinator's review are done, and the Akrites SIRT has confirmed the report is ready. |
| 7 days after that | High and Critical: the Akrites SIRT finalizes the report and patch and contacts upstream. |
| 7 days from T0 | Low and Medium: report and patch are finished and upstream is contacted. |

## 4. Confidentiality and access durations

| Item | Duration |
| --- | --- |
| TLP:RED | From intake, until fix development starts. |
| TLP:AMBER+STRICT | Through fix development and the SIRT's first message to upstream. |
| TLP:AMBER | From when the upstream maintainer joins the case, until PD. |
| TLP:CLEAR | At PD. |
| Charter default for restricted labels | 30 days from receipt. The SIRT designates the restriction to run until the agreed PD date, and records it when the case opens, because every severity target ends after day 30. |
| Downstream staging (Tiers 2 and 3) | Typically 7 to 14 days before PD. |
| Tier 3.5 coordinators | At most 24 hours before PD. |

## 5. Exceptions and special tracks

| Track | Duration |
| --- | --- |
| Actively exploited or exposed | Actionable guidance within 7 days of confirmed exploitation, even if no complete fix is ready (CVD Policy §9). |
| Report developed with a public hosted AI service | No embargo available; accelerated, assume-exposed handling (CVD Policy §8). |
| Crit-Sit | All deadlines suspended while declared. |

## 6. Maintainer of Last Resort (MoLR)

| Item | Duration |
| --- | --- |
| Abandonment floor | At least 90 calendar days of silence across all attempted channels. Any sign of life resets the clock. |
| Engagement notice (M1) to the maintainer | At least 14 days before the fork is made public (Step 3). |
| Engagement | 12 months, starting at the first public release. |
| Notice before a freeze | Proposed 30 days (open item in the [MoLR Procedure](../procedures/molr-procedure.md)). |

## Not yet defined

- Stage durations for cases where the upstream embargo is longer than 30 days.
- A separate total for Low and Medium in the GitHub fallback procedure (it uses the CVD Policy §8 figure).
