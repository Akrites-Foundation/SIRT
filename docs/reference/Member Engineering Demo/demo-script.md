# Demo script and transcript: DEMO-0001 (issue #284)

Recording: `Member-Engineer-Demo-DEMO-0001-v6.mp4`, 5:38. Two synthetic voices play the Case Coordinator and the Member Engineer
and hand the case back and forth, following the comment order of a real example case. Red circles on the screen mark what
is being discussed. The issue scenes are a rendering of the real content of [#284](https://github.com/Akrites-Foundation/SIRT/issues/284) laid out like a GitHub issue page;
they are not a live capture of github.com.

Pronunciation note: "Akrites" is said **uh-KREE-teez**.

## What the engineer receives (not starting from scratch)

When a Member engineer is assigned, the automated triage has already produced three things:

1. a **proposed severity scoring**,
2. a **proposed patch**,
3. a **proposed vulnerability report** (sections 1 to 3 drafted).

The engineer verifies and completes each one.

## How you validate

Validate with a **combination of your own cognitive skills and confidential AI tools**. Never use public AI services.

## The 2-day list review

After you receive your prioritized list of issues, **review it and let us know within 2 days** whether there are any concerns or reassignments needed.
If we do not hear from you, **we will assume you accept the list**, and you perform your human validation actions **within the week**.

## Access and where to ask

- **Access:** you must be **read in** under the Read-In Policy first. If you are not, stop and contact the **Akrites Program Manager**. Real cases live in private repositories only.
- **Queue, assignments and priority:** your Case Coordinator.
- When your review is done, **tag your Case Coordinator in your comment**; no separate message is needed to hand it over.
- For **issue-specific questions**, use the **`#sirt-ops-eng`** Slack channel. It is also the place to reach the SIRT Coordinators, and for anything that needs attention or additional engineering eyes.

## When the proposed patch is incomplete

In patch review (work package B), if the proposed patch is incomplete the engineer has two options: **fix the patch**, or **ask the Case Coordinator to get more artifacts (new patches) from the reporter**. In the demo the engineer asks the reporter by setting `action: need-more-artifacts`. **Work package C (report review) stays with the engineer** either way.

## Label flow in the demo

| Moment | Label change |
| --- | --- |
| Report arrives | `action: need-triage` |
| Coordinator assigns the case to the Member engineer | `action: need-triage` replaced by `action: need-SME-review` |
| Engineer finds the proposed patch (PR-1) incomplete and asks the Coordinator to get new patches from the reporter | `action: need-SME-review` replaced by `action: need-more-artifacts` |
| Coordinator brings the reporter's replacement patch (PR-2) | `action: need-more-artifacts` replaced by `action: need-SME-review` |
| Engineer verifies PR-2 is complete, pushes findings to the report draft, and proposes it | `action: need-SME-review` replaced by `action: ready-for-submission` |
| Coordinator reviews the report draft and agrees | `severity: high` added |
| Sent upstream | `action: ready-for-submission` replaced by `submitted: not-acknowledged-yet` |
| Maintainer joins | `submitted: not-acknowledged-yet` replaced by `submitted: accepted-upstream` |

"PR-1" and "PR-2" are fictional patch names, not real pull requests.

## Scenes

| # | Starts | Scene and procedure step | Comment on #284 | Agenda item |
| --- | --- | --- | --- | --- |
| 1 | 0:00 | Introduction | - | Vulnerability case handling |
| 2 | 0:18 | C1 Pick up the report | [issue body](https://github.com/Akrites-Foundation/SIRT/issues/284) | Vulnerability case handling |
| 3 | 0:34 | Automated first triage: proposed severity score, proposed patch (PR-1), proposed report | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444681485) | Vulnerability case handling |
| 4 | 0:49 | C2, C3 Prioritize, assign, hand over (not from scratch), review the list within 2 days; `need-triage` replaced by `need-SME-review` | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444683423) | Vulnerability case handling |
| 5 | 1:13 | E1 to E3 Accept after the list review, interests, completeness, duplicates | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444687275) | Vulnerability case handling |
| 6 | 1:33 | Work Package A, severity verification | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444691298) | Vulnerability case handling |
| 7 | 1:54 | Work Packages B and C: PR-1 is incomplete; two options (fix it, or ask for new patches from the reporter); the engineer asks the reporter with `need-more-artifacts`; C stays with the engineer | [same comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444691298) | Vulnerability case handling |
| 8 | 2:31 | Coordinator brings the reporter's replacement patch (PR-2); one discrepancy to re-test; back to `need-SME-review` | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444695607) | Vulnerability case handling |
| 9 | 2:55 | Member re-test, PR-2 verified complete, findings pushed to the report draft, proposes `ready-for-submission`, tags the Coordinator | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444699827) | Vulnerability case handling |
| 10 | 3:20 | C4 Review the report draft and the work against the definition of done; applies `severity: high`; owns the case until disclosure | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444703231) | Vulnerability case handling |
| 11 | 3:44 | A4 Review the updated report draft and send upstream | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444706887) | Expectations for working cases |
| 12 | 4:03 | A5 Upstream accepts | [comment](https://github.com/Akrites-Foundation/SIRT/issues/284#issuecomment-7444710519) | Expectations for working cases |
| 13 | 4:18 | What is expected of each of us: the Member engineer | - | Expectations for working cases |
| 14 | 4:37 | What is expected of each of us: the Case Coordinator | - | Expectations for working cases |
| 15 | 4:48 | Onboarding questions | - | Onboarding questions |
| 16 | 4:57 | Onboarding answers (access, tooling and validation, who to ask) | - | Onboarding questions |
| 17 | 5:28 | Wrap-up | - | Onboarding questions |

## What to copy: the Member engineer's comments

- **Work packages** (scenes 6 and 7): each package answered point by point, with evidence, exact versions and files. When the patch is incomplete, say so, show what you tested, then fix it or ask the Coordinator for new patches from the reporter with `action: need-more-artifacts`.
- **Re-test** (scene 9): paste **the exact tree**, **the exact literal inputs**, and a **verdict per finding** (F-1, F-2 ...). Withdraw a claim that does not reproduce, say plainly whether the new patch is complete, push your findings to the report draft, then tag your Case Coordinator.
- Document everything in **comments on the issue**.

## Transcript

**Case Coordinator:** Welcome. A Case Coordinator and a Member Engineer work one demo case together, following the Akrites fallback procedure. You will see how we triage, assess and prioritize, what is expected of each of us, and where to take onboarding questions. Everything here is fictional.

**Case Coordinator:** I am the Case Coordinator. This is the demo issue. A report lands in the queue labeled action need triage, with a receipt, the finder's write up, and seven sections. I check the queue every business day, and acknowledge the reporter within two business days.

**Case Coordinator:** The automated triage has already run. It calls the finding confirmed plausible, from static analysis only, and proposes a draft patch that was never compiled. That is a starting point, not a verdict. A person must verify it.

**Case Coordinator:** I prioritize by source, then severity and age. You get a prioritized list, and you are not starting from scratch: each case has a proposed severity score, a proposed patch, and a proposed report. Review your list within two days, and tell me about concerns or reassignments. Otherwise I assume you accept. I replace the need triage label with need SME review.

**Member Engineer:** Thanks. I reviewed my list within two days: no concerns, so I accept, and I will verify what I was handed within the week. My interests: none. The report is complete, and my duplicate search covered the private repos and upstream advisories. I document it all in a comment.

**Member Engineer:** Now my work packages. In A, severity verification, I confirm reachability, reproduce the issue statically and live, and say exactly what I ran. I keep the reporter's CVSS estimate, record the CWE, and split the affected versions into confirmed by running, and inferred from code.

**Member Engineer:** In B, patch review, the proposed fix is incomplete because it misses a second file. I tested a two file fix and the exploit stopped, with a negative control. At this point I have two options: fix the patch myself, or ask the coordinator to get more artifacts, such as new patches, from the reporter. Here I ask for new patches from the reporter, so I set need more artifacts. Either way, work package C, the report review, stays with me: the version range and mitigation text must change. My verdict, threat model check and SSVC outcome are in the assessment note.

**Case Coordinator:** You asked for more artifacts, so I went back to the reporter, who sent a replacement patch with one shared resolver. It passes every acceptance test, with a negative control. But reviewers could not reproduce one claim: a single link plus one extra dot dot. Please re-test, and paste the exact tree and literal strings you used. The label goes back to need SME review.

**Member Engineer:** Here are my re-test results, with the exact tree and literal inputs. The full chain from the report is fixed. The plain out of bounds link is fixed too. The single link claim does not reproduce, so I withdraw it. The replacement is a complete patch. I push my findings to the report draft so you can review them, then I propose ready for submission, and tag my coordinator in this comment.

**Case Coordinator:** That closes the discrepancy. I review your changes to the report draft. Every point is answered, with evidence, and one claim corrected. I agree, so I confirm ready for submission and apply severity high. The cache finding becomes a follow-up. If we had disagreed, we would each write our view and escalate to the SIRT Director. I now own the case until public disclosure.

**Case Coordinator:** I review the report draft you updated in work package C, then send it upstream as TLP amber plus strict, with the patch. I tell the finder and log the attempt. The label becomes submitted, not acknowledged yet. If upstream stays silent, I re-send at three days and escalate at seven.

**Case Coordinator:** The maintainer joins. We move to TLP amber, and agree the disclosure date. The label becomes accepted upstream. The issue stays open until disclosure, the CVE, finder credit, and read in revocation are complete.

**Member Engineer:** What is expected of me: be read in before I open a case. Work only in the private issue, with confidential AI tooling. Declare any interest. Document everything in comments on the issue. Review my list in two days, or it is accepted. Then validate within the week.

**Case Coordinator:** And of me: check the queue every business day. Give every report an owner. Act on the action labels daily, escalate anything stuck, and reach public disclosure on time.

**Member Engineer:** I have onboarding questions. How do I get access? Which tools do I use? And who do I ask for what?

**Case Coordinator:** Access first: you must be read in under the policy. If you are not, stop and contact the Akrites Program Manager. Tools: the private GitHub repositories, labels, comments, and report templates. Validate with a combination of your own cognitive skills and confidential AI tools. When your review is done, tag your coordinator in a comment. For issue specific questions, use the sirt-ops-eng Slack channel. Disagreements or slipping dates go to the SIRT Director. No question is too small.

**Case Coordinator:** That is the full path from intake to accepted upstream. The demo issue and recording live in the Member Engineering Demo folder. Thank you.
