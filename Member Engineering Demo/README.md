# Member Engineering Demo

Training material for Member Engineers and PSIRT Leads. It walks one **fictional** case through the
[GitHub Fallback Case Handling Procedure](../docs/procedures/github-fallback-case-handling-procedure.md),
step by step.

**All-Hands:** PSIRT Leads and Member Engineers, Tuesday, December 8.

## What the demo covers

| Agenda item | Where it appears in the recording |
| --- | --- |
| **Vulnerability case handling:** how we triage, assess and prioritize cases, and what good looks like at each step | Scenes 2 to 9: Coordinator pick-up (C1 to C3), Member engineer assessment (E1 to E10), Coordinator review (C4) |
| **Expectations for working cases:** what is expected of you from start to finish | Scenes 10 and 11: ground rules, service levels, hand-off to upstream, closing checklist |
| **Onboarding questions:** access, tooling, processes, and who to ask for what | Scenes 12 and 13: access, tooling, who to ask, and where to bring questions |

## Contents of this folder

| File | What it is |
| --- | --- |
| `Member-Engineer-Demo-DEMO-0001.mp4` | The recorded, narrated walkthrough (about 4 min 40 s) |
| `demo-script.md` | Scene-by-scene script mapped to the procedure steps and to the comments on the demo issue |
| This README | Overview |

## The demo issue

**[Issue #282: DEMO-0001](https://github.com/Akrites-Foundation/SIRT/issues/282)** mirrors the structure of a real case
(receipt table, untrusted-input banner, attachments table, report sections 1 to 7, and the comment trail from automated
triage to review).

> **Everything in DEMO-0001 is fictional.** The project (`widgetlib`), versions, receipt, hashes and finder do not exist.
> The recording's frames reproduce the real activity on issue #282; they are not a live screen capture.
>
> **Real cases are never filed in this repository.** Real vulnerability issues live only in the private triage
> repositories (TLP:RED at intake). This public repo holds the demo because it contains no real vulnerability.

## Labels used in the demo

`DEMO`, `action: need-triage`, `severity: high`, `action: ready-for-submission`. The full label set and workflow are in the
[procedure](../docs/procedures/github-fallback-case-handling-procedure.md#labels).
