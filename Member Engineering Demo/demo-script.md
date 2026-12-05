# Demo script: DEMO-0001 walkthrough

Companion to `Member-Engineer-Demo-DEMO-0001.mp4` (about 4 minutes). Procedure:
[GitHub Fallback Case Handling Procedure](../docs/procedures/github-fallback-case-handling-procedure.md).
Demo issue: [#282](https://github.com/Akrites-Foundation/SIRT/issues/282). Everything in it is fictional.

Two roles pass the case back and forth, following the comment order on the issue:

- **Case Coordinator** (CC): picks up, prioritizes, assigns, reviews, sends upstream, and owns the case until Public Disclosure.
- **Member Engineer** (ME): accepts, assesses, and writes up the work packages.

*Akrites* is pronounced ah-KREE-teez.

## Scenes

| # | Time | Speaker | Agenda item | Procedure step | On screen (issue #282) |
| --- | --- | --- | --- | --- | --- |
| 1 | 0:00 | CC | Intro | none | Title slide |
| 2 | 0:21 | CC | 1. Case handling | C1 | Issue body with `action: need-triage` |
| 3 | 0:40 | CC | 1. Case handling | Automated triage | [Automated triage comment](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443846794) |
| 4 | 0:53 | CC | 1. Case handling | C2, C3 | [Coordinator pick-up](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443847830), then `need-triage` removed |
| 5 | 1:07 | ME | 1. Case handling | E1, E2, E3 | [Accepted, completeness, duplicates](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443854520) |
| 6 | 1:23 | ME | 1. Case handling | E4 to E8 | [Work Package A](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443855391): severity verification |
| 7 | 1:43 | ME | 1. Case handling | E9, E10 | Same comment: Work Packages B and C, assessment note in the collapsed block; handed back |
| 8 | 2:08 | CC | 1. Case handling | C4 | [Coordinator review](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7443857499), then `severity: high` and `action: ready-for-submission` |
| 9 | 2:25 | CC | 2. Expectations | A4 | [Sent upstream](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7444013970), then `submitted: not-acknowledged-yet` |
| 10 | 2:43 | CC | 2. Expectations | A5 | [Accepted upstream](https://github.com/Akrites-Foundation/SIRT/issues/282#issuecomment-7444018098), then `submitted: accepted-upstream` |
| 11 | 2:57 | ME | 2. Expectations | n/a | Slide: what a Member engineer owes the case |
| 12 | 3:16 | CC | 2. Expectations | n/a | Slide: what the Case Coordinator owes the case |
| 13 | 3:26 | ME | 3. Onboarding | n/a | Slide: the three questions |
| 14 | 3:33 | CC | 3. Onboarding | n/a | Slide: access, tooling and process, who to ask |
| 15 | 3:54 | CC | Wrap-up | n/a | Closing slide |

The case ends at `submitted: accepted-upstream`. The issue stays open until the closing checklist is complete.

## What the issue view is

The issue scenes show the real content of #282 (comment text, label events) laid out like a GitHub issue page, with the
sidebar labels as they stood at each step. It is a rendering, not a live capture of github.com.

## Dialogue transcript

Use this to re-record the walkthrough in your own voices.

**1 · CC:** Welcome. In this walkthrough, a Case Coordinator and a Member Engineer work one demo case together, following the Akrites fallback case handling procedure. You will see how we triage, assess and prioritize a case, what good looks like at each step, what is expected of each of us from start to finish, and where to take your onboarding questions. Everything here is fictional.

**2 · CC:** I am the Case Coordinator. This is issue two eighty two. A report lands in the queue labeled action need triage, with a receipt, the package, the finder's write up, and seven sections from description to credit. I check the queue every business day, and I acknowledge the reporter within two business days.

**3 · CC:** The automated triage has already run. It calls the finding confirmed plausible, from static analysis only, and its draft patch was never compiled. That is a starting point, not a verdict. A person must verify it.

**4 · CC:** I prioritize by source, then severity and age. Exploitation in the wild would go first. I assign a Member engineer, say what I expect and by when, and remove the need triage label. Over to you.

**5 · ME:** Thanks. I accept within two business days. I checked my interests: none. The report is complete, and my duplicate search covered the private repos and the upstream advisories, with the exact search terms I used. I write all of it down in the issue.

**6 · ME:** Now my work packages. In A, severity verification, I confirm reachability, reproduce the issue statically and live, and say exactly what I ran. I keep the reporter's CVSS estimate, record the CWE, and split the affected versions into confirmed by running, and inferred from code.

**7 · ME:** In B, patch review, the proposed fix is incomplete because it misses a second file. I applied both fixes, and the proof of concept stopped working, with a negative control. In C, report review, the version range and the mitigation text must change before this goes upstream. My verdict, threat model check and SSVC outcome are in the assessment note below. Handing it back to you.

**8 · CC:** I review against the definition of done: every point answered, with evidence. I agree, so I apply severity high and ready for submission. If we had disagreed, we would each write our view as a comment and escalate to the SIRT Director. From here, I own the case until public disclosure.

**9 · CC:** I update the report from work package C, then send it upstream as TLP amber plus strict, with the patch. I tell the finder the date and log the attempt. The label becomes submitted, not acknowledged yet. If upstream stays silent, I re-send at three days and escalate at seven.

**10 · CC:** The maintainer joins. We move to TLP amber, and agree the disclosure date. The label becomes accepted upstream. The issue stays open until disclosure, the CVE, finder credit, and read in revocation are complete.

**11 · ME:** What is expected of me: be read in before I open a case. Work only in the private issue, with confidential AI tooling. Declare any interest. Write everything down, and fix the patch or report myself. Accept in two business days, and finish High and Critical reviews in seven days.

**12 · CC:** And of me: check the queue every business day. Give every report an owner. Act on the action labels daily, escalate anything stuck, and reach public disclosure on time.

**13 · ME:** I have onboarding questions. How do I get access? Which tools do I use? And who do I ask for what?

**14 · CC:** Access first: you must be read in. If you are not, stop and tell me. Tools: the private GitHub repositories, labels, issue comments, and the report templates. For the queue, assignments and priorities, ask me. Tag the SIRT team for reviews. Take disagreements, exploitation, or slipping dates to the SIRT Director. No question is too small.

**15 · CC:** That is the full path from intake to accepted upstream. The demo issue and this recording live in the Member Engineering Demo folder, next to the process documentation. Thank you.
