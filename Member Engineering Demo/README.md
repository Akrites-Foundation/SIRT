# Member Engineering Demo

Training material for Member Engineers and PSIRT Leads. A Case Coordinator and a Member Engineer work one **fictional**
case together, following the
[GitHub Fallback Case Handling Procedure](../docs/procedures/github-fallback-case-handling-procedure.md),
step by step, from intake to `submitted: accepted-upstream`.

**All-Hands:** PSIRT Leads and Member Engineers, Tuesday, December 8.

## What the demo covers

| Agenda item | Where it appears in the recording |
| --- | --- |
| **Vulnerability case handling:** how we triage, assess and prioritize cases, and what good looks like at each step | Scenes 2 to 8: Coordinator pick-up (C1 to C3), Member engineer assessment (E1 to E10, including the work package write-up), Coordinator review (C4) |
| **Expectations for working cases:** what is expected of you from start to finish | Scenes 9 to 12: hand-off to upstream and acceptance, then what a Member engineer and the Case Coordinator each owe the case |
| **Onboarding questions:** access, tooling, processes, and who to ask for what | Scenes 13 to 15: the questions, the answers, and where to ask |

## The example to copy: the work package comment

The Member engineer's comment on [#282](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443855391)
is the model for what we expect you to provide. It answers each work package point by point, with evidence:

- **Work Package A, Severity verification:** reachability, vulnerability assessment (how it was reproduced), CVSS score,
  CWE, affected versions (confirmed by running versus inferred from code).
- **Work Package B, Patch review:** is the fix complete, does it build, are there regressions.
- **Work Package C, Report review:** what must change in the upstream report before it is sent (impacted versions,
  Patch / Mitigation).

The procedure's assessment note template sits inside the same comment, in a collapsed block.

## Contents of this folder

| File | What it is |
| --- | --- |
| `Member-Engineer-Demo-DEMO-0001.mp4` | The recorded, narrated walkthrough (about 4 minutes), two voices: Case Coordinator and Member Engineer |
| `demo-script.md` | Scene-by-scene script with timings, procedure steps, links to each comment, and the full dialogue transcript |
| This README | Overview |

## The demo issue

**[Issue #282: DEMO-0001](https://github.com/Akrites-Foundation/SIRT/issues/282)** mirrors the structure of a real case
(receipt table, untrusted-input banner, attachments table, report sections 1 to 7, and the comment trail from automated
triage through work packages and review to upstream acceptance). It ends at `submitted: accepted-upstream` and stays open,
as the procedure requires until the closing checklist is complete.

> **Everything in DEMO-0001 is fictional.** The project (`widgetlib`), versions, receipt, hashes, finder and upstream
> links do not exist. In the recording, the issue scenes show the real content of #282 laid out like a GitHub issue page;
> it is a rendering, not a live capture of github.com.
>
> **Real cases are never filed in this repository.** Real vulnerability issues live only in the private triage
> repositories (TLP:RED at intake). This public repo holds the demo because it contains no real vulnerability.

## Labels used in the demo

`DEMO`, `action: need-triage`, `action: ready-for-submission`, `severity: high`, `submitted: not-acknowledged-yet`,
`submitted: accepted-upstream`. The full label set and workflow are in the
[procedure](../docs/procedures/github-fallback-case-handling-procedure.md#labels).
