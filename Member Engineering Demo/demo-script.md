# Demo script: DEMO-0001 walkthrough

Companion to `Member-Engineer-Demo-DEMO-0001.mp4` (about 4 min 40 s). Procedure:
[GitHub Fallback Case Handling Procedure](../docs/procedures/github-fallback-case-handling-procedure.md).
Demo issue: [#282](https://github.com/Akrites-Foundation/SIRT/issues/282). Everything in it is fictional.

Roles in the demo (Case Coordinator, Member engineer) are played by one presenter.

## Scenes

| # | Time | Agenda item | Procedure step | What the scene teaches | Comment on #282 |
| --- | --- | --- | --- | --- | --- |
| 1 | 0:00 | Intro | none | Three agenda items, and that the case is fictional | Issue body |
| 2 | 0:24 | 1. Case handling | C1 | Queue checked every business day; report acknowledged within 2 business days | [Coordinator pick-up](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443847830) |
| 3 | 0:41 | 1. Case handling | C2, C3 | Prioritize by source, severity, age; exploitation goes first; assign and set expectations | [Automated triage](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443846794), [pick-up](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443847830) |
| 4 | 1:00 | 1. Case handling | E1, E2, E3 | Accept or decline in 2 business days; completeness check; duplicate search written down | [Member engineer: accepted](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443854520) |
| 5 | 1:25 | 1. Case handling | E4, E5 | Four verdicts; reproduce in isolation; unsure means `action: need-SME-review` | [Assessment note](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443855391) |
| 6 | 1:40 | 1. Case handling | E6, E7 | Exact versions (ran vs inferred), CWE, threat-model check | [Assessment note](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443855391) |
| 7 | 1:56 | 1. Case handling | E8 | CVSS v4.0 with the FIRST calculator, severity label, provisional SSVC; severity sets the clock | [Assessment note](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443855391) |
| 8 | 2:20 | 1. Case handling | E9, E10 | Definition of done; hand back with a proposed label | [Assessment note](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443855391) |
| 9 | 2:42 | 1. Case handling | C4 | Coordinator reviews against the definition of done and applies `severity:`; how to disagree | [Coordinator review](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443857499) |
| 10 | 3:05 | 2. Expectations | Before you start, SLOs | Read in first; private only; confidential AI only; declare interests; write it down; service levels | n/a |
| 11 | 3:33 | 2. Expectations | After assessment | Hand-off, upstream label flow, closing checklist | n/a |
| 12 | 3:56 | 3. Onboarding | n/a | Access, tooling and process, who to ask for what | n/a |
| 13 | 4:24 | 3. Onboarding | n/a | No question is too small; bring them to the All-Hands on Tuesday, December 8 | n/a |

## Label states shown

| Moment | Labels on #282 |
| --- | --- |
| Intake (scene 2) | `DEMO`, `action: need-triage` |
| After assignment (scenes 3 to 8) | `DEMO` |
| After Coordinator review (scenes 9 to 11) | `DEMO`, `severity: high`, `action: ready-for-submission` |

## Not performed live

The demo stops at `action: ready-for-submission`. The steps after it (A1 to A10 in the procedure: read-ins, patch,
upstream hand-off, disclosure, closing) are described in scene 11 only, because a fictional case has no upstream project.
