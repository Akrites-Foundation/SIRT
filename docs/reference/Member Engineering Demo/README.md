# Member Engineering Demo

Training material for Member Engineers and PSIRT Leads. A Case Coordinator and a Member Engineer work one **fictional**
case together, following the
[GitHub Fallback Case Handling Procedure](../../procedures/github-fallback-case-handling-procedure.md),
step by step, from intake to `submitted: accepted-upstream`.

## What the demo covers

| Agenda item | Where it appears in the recording |
| --- | --- |
| **Vulnerability case handling:** how we triage, assess and prioritize cases, and what good looks like at each step | Scenes 2 to 10: Coordinator pick-up and hand-over (C1 to C3), Member engineer assessment (E1 to E10, including the work package write-up), the incomplete patch (the engineer asks the reporter for new patches), the reporter's replacement patch, the re-test and findings pushed to the report draft, Coordinator review and approval (C4) |
| **Expectations for working cases:** what is expected of you from start to finish | Scenes 11 to 14: hand-off to upstream and acceptance, then what is expected of each of us (Member engineer and Case Coordinator) |
| **Onboarding questions:** access, tooling, processes, and who to ask for what | Scenes 15 to 17: the questions, the answers, and where to ask |

## Your prioritized list: review it within 2 days

After you receive your prioritized list of issues, **review it and let us know within 2 days** whether there are any concerns or
reassignments needed. If we do not hear from you, **we will assume you accept the list**, and you perform your human validation
actions **within the week**.

## You are not starting from scratch

For each case, the automated triage has already produced a **proposed severity scoring**, a **proposed patch** and a **proposed
vulnerability report**. Your job is to verify and complete each one. When your review is done, **tag your Case Coordinator in
your comment**.

## How you validate

You are expected to use a **combination of your own cognitive skills and confidential AI tools** for validation. Use only
confidential, access-controlled AI tooling, never public AI services.

## Access and where to ask

- **Access:** you must be **read in** under the Read-In Policy before you work a case. If you are not read in yet, stop and
  contact the **Akrites Program Manager**. Real cases live in private repositories only.
- **Queue, assignments and priority:** your Case Coordinator.
- **Issue-specific questions:** the **`#sirt-ops-eng`** Slack channel. It is also the place to reach the SIRT Coordinators,
  and for anything that needs attention or additional engineering eyes. Everything about a case is documented in **comments on the issue**.

## The examples to copy

The Member engineer's comments on [#284](https://github.com/Akrites-Foundation/SIRT/issues/284) are the model for what we
expect you to provide.

- **[Work packages](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444691298)**, answered point by point, with evidence:
  - **A, Severity verification:** reachability, vulnerability assessment (how it was reproduced), CVSS score, CWE,
    affected versions (confirmed by running versus inferred from code).
  - **B, Patch review:** is the fix complete, does it build, are there regressions. If the patch is incomplete, say so, show
    what you tested, and then either fix it yourself or ask the Case Coordinator to get more artifacts (new patches) from the
    reporter by setting `action: need-more-artifacts`. In the demo the engineer asks the reporter.
  - **C, Report review:** what must change in the upstream report before it is sent. Work package C stays with the engineer
    either way.
  - The procedure's assessment note template sits inside the same comment, in a collapsed block.
- **[Re-test](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444699827)**, when the Coordinator brings the reporter's replacement patch:
  **the exact tree**, **the exact literal inputs**, a **verdict per finding** (F-1, F-2 ...), and whether the new patch is complete.
  Withdraw what does not reproduce, and route what is not addressed. Then push your findings to the report draft so the
  Coordinator can review them, and propose `action: ready-for-submission`.

## Contents of this folder

| File | What it is |
| --- | --- |
| `Member-Engineer-Demo-DEMO-0001-v6.mp4` | The recorded, narrated walkthrough (5:38), two voices: Case Coordinator and Member Engineer, with red circles on what is being discussed |
| `demo-script.md` | Scene-by-scene script with timings, the label flow, links to each comment, and the full dialogue transcript |
| This README | Overview |

## The demo issue

**[Issue #284: DEMO-0001](https://github.com/Akrites-Foundation/SIRT/issues/284)** mirrors the structure of a real case
(receipt table, untrusted-input banner, attachments table, report sections 1 to 7, and the comment trail from automated
triage through work packages, an incomplete patch with new patches requested from the reporter, a replacement patch and re-test, to upstream acceptance).
It ends at `submitted: accepted-upstream` and stays open, as the procedure requires until the closing checklist is complete.
Issues #282 and #283 were earlier drafts and are closed as superseded. "PR-1" and "PR-2" in the demo are fictional patch names,
not real pull requests.

> **Everything in DEMO-0001 is fictional.** The project (`widgetlib`), versions, receipt, hashes, finder and upstream
> links do not exist. In the recording, the issue scenes show the real content of #284 laid out like a GitHub issue page;
> it is a rendering, not a live capture of github.com.
>
> **Real cases are never filed in this repository.** Real vulnerability issues live only in the private triage
> repositories (TLP:RED at intake). This public repo holds the demo because it contains no real vulnerability.

## Labels used in the demo

`DEMO`, `action: need-triage`, `action: need-SME-review`, `action: need-more-artifacts`, `action: ready-for-submission`,
`severity: high`, `submitted: not-acknowledged-yet`, `submitted: accepted-upstream`. The full label set and workflow are in the
[procedure](../../procedures/github-fallback-case-handling-procedure.md#labels).
