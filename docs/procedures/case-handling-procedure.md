# Case Handling Procedure

**Type:** Procedure
**Owner:** Akrites SIRT
**Approver:** SIRT Director
**Version:** 0.4
**Formerly titled:** Intake Runbook
**Status:** Draft — for Akrites SIRT review

Step-by-step actions for the responder on duty, keyed to the nine-phase
lifecycle in the [Akrites CVD Policy](../policies/cvd-policy.md).
Templates referenced below are in [`templates/notification-templates.md`](../../templates/notification-templates.md). Default handling for pre-disclosure material follows the phased TLP table in CVD Policy §8 (TLP:RED at intake).  For the reasoning behind each step and what a good outcome looks like for each party, see the [CVD Process](../processes/cvd-process.md).

```
Discover → Deduplicate & Triage → Validate → Coordination → Patch → Test → Document → Distribute → Disclose
```

### 1. Discover — intake & acknowledge  ⏱ ack within 2 business days
- Confirm the channel: **GitHub private vulnerability reporting** (preferred) or
  `SIRT@Akrites.dev`. If it arrived the "wrong" way (public
  issue, wrong list), move it private and continue — don't penalize the Finder.
- Assign a tracking ID and open the case record: reporter, date, project, claimed versions, current TLP label, disclosure status, maintainer contacts, and PD date (once set). Keep it current as the case moves; record each read-in in the [case read-in log](../../templates/case-read-in-log-template.csv).
- Send **Template 1 (Acknowledgement)**. Set the report to TLP:RED.

### 2. Deduplicate & Triage — is it new, and is it a security issue?
- Check for duplicates against cases in flight; if duplicate, merge and send [Play 13 (co-finder)](../playbooks/communications-playbook.md).
- Compare against prior risk assessments, threat models, and bug bars.
- Decide: vulnerability / non-security bug (including feature requests) / works-as-intended.
- Set the **priority**: source tier, a provisional SSVC outcome, and any active-exploitation override ([Prioritization](#prioritization)). Record them in the case record.
- Send **Template 2a or 2b**. If not a vulnerability, explain reasoning and close.

### 3. Validate — confirm & reproduce
- Reproduce the issue; confirm affected versions and impact.
- Confirm or adjust the SSVC outcome now that impact is known ([Prioritization](#prioritization)).
- Open a **private** GitHub Security Advisory; add the Finder as collaborator if
  they wish to stay involved. Engage the Owner and any needed maintainers.
- **AI Tooling Guardrail:** Put case artifacts, PoCs, and code only through confidential, access-controlled AI tooling (self-hosted, enterprise with contractual no-training/confidentiality terms, or the SIRT environment) — never public AI services ([AI-use policy](../policies/attribution-and-ai-use-disclosure-policy.md)). Record the Finder's AI use and classify embargo eligibility. Operational controls are in the [AI Operations Guidelines](../guidelines/ai-operations-guidelines.md).

### 4. Coordination — embargo & disclosure date
- Identify read-in **Collaborators** (need-to-know only); formally read them in following the [Read-In Policy](../policies/read-in-policy.md) and log each acceptance of the Read-In Notice.
- Decide whether an embargo is required; propose the **Public Disclosure (PD)** date to the maintainer, who has final say, and keep the Finder informed — tell the Finder in writing the date the upstream disclosure period starts (CVD Policy §7). Proposed upstream embargo: 30 days (total target time to PD: **under 37 days** Low/Med, **under 44 days** High, **under 51 days** Critical).
- Record the agreed release trigger or date, who is participating, and the publication permissions agreed with the Finder and upstream. Align the advisory to the upstream release.
- Prepare the **leak contingency** (Template 5): what to tell Consumers if
  details surface early.

### 5. Patch — develop the fix privately
- Develop and test the fix on a private branch / temporary private fork so the
  fix isn't visible before users can apply it. Create a patch or work-around
  that addresses the **root cause (CWE)**.
- **Avoid Public Leakage:** Do NOT trigger public CI/CD pipelines (e.g., public GitHub Actions runners) or commit to public branches, as public build logs and commits constitute a public disclosure ([What counts as public disclosure](../guidelines/public-disclosure-guidelines.md)).

### 6. Test — verify
- Run regression, smoke, and relevant tests; confirm the issue is resolved with
  no new regressions. Prepare (but do not cut) the release.

### 7. Document — advisory & identifiers
- Determine the authoritative CNA (CVD Policy §2). If the issue is in the Akrites SIRT CNA's scope, reserve the **CVE ID** there; otherwise coordinate with the authoritative CNA (MITRE is CNA of last resort).
- Capture: affected/fixed versions, CWE, **CVSS v4.0** score, Consumer actions, and patch location.
- Draft the advisory (**Template 4**) and a machine-readable **OSV** record.

### 8. Distribute — stage for simultaneous availability
- Stage patch + documentation so all Consumers get the fix at PD.
- If an embargo list applies, send **Template 3 (Embargoed notification)** to
    read-in providers at the lead time for their tier (Tiers 2–3 typically 7–14 days, Tier 3.5 at most 24 hours before PD). Monitor replies
  for qualification problems. Prefer a **Tue–Thu** PD; avoid holidays.
- Confirm receipt from each staging recipient (Tiers 2–3.5); follow up directly with any who have not acknowledged. Non-response never delays PD.

### 9. Disclose — go public  ⏱ on the PD date
- Publish the GitHub Security Advisory (populates the Security tab), cut the
  release, and publish **Template 4** to release notes / security-announce; for
  high-impact issues, the general community channel too.
- Reference the CVE ID; link the OSV record. Flip private patch branches public.
- Credit the Finder and participating maintainers following the [Attribution and AI-Use Disclosure Policy](../policies/attribution-and-ai-use-disclosure-policy.md). Reclassify case material to TLP:CLEAR and archive read-in coordination channels within 72 hours.

### Timeline by severity

Times are calendar days from **T0**, the moment the intake API receives the report. Intake, deduplication and enrichment are automated and take under 2 hours for every severity. The SIRT's internal targets, such as informing upstream within 2 business days, are business days. The timeline is set by [CVD Policy §8](../policies/cvd-policy.md).

| Severity | Member fix development | SIRT hand-off to upstream | Embargo | Total to Public Disclosure |
| --- | --- | --- | --- | --- |
| Low / Medium | No SIRT gate and no human patch review. Once automated enrichment is done, the SIRT brings in the impacted Members and upstream as early as it can. The generated patch goes out as it is (`security.md` or a pull request). Hardening findings follow this path and get no CVE. | Up to 7 days (target: 2 business days) | 30 days | Under 37 days |
| High | 7 days, by the impacted Members' PSIRT leads and the SIRT in a private fork. The SIRT confirms the fix, then informs upstream. | Up to 7 days | 30 days | Under 44 days |
| Critical | Up to 14 days, otherwise the High flow | Up to 7 days | 30 days | Under 51 days |

Member invitations are automatic, based on each Member's prioritized package list. Embargo length and later changes are negotiated with upstream case by case. A declared Crit-Sit suspends every deadline, and the SIRT runs the case directly under the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md). The numbered steps above apply in full to High and Critical cases; Low/Medium cases follow the flow in this table.

![SIRT case timelines by Akrites severity, showing the stages, TLP labels and timelines for Low/Medium, High and Critical cases](../reference/case-timelines-by-severity.png)

### Case checkpoints
Give each open item an owner and a next action, and mark items that do not apply as not applicable.

**Before upstream engagement**
- [ ] Reproduction evidence and the upstream version are recorded, and a technical follow-up owner is named.
- [ ] Maintainers, recipients and the delivery channel are confirmed, with encrypted delivery agreed for private patches and reproducers.

**Before sending a patch**
- [ ] The patch is tested, with before-and-after results recorded ([AI Operations Guidelines](../guidelines/ai-operations-guidelines.md) §2 for AI-drafted patches).
- [ ] Authorship, sign-offs and any AI-assistance disclosure are checked.
- [ ] The actual recipients, including any addresses added automatically, match the agreed disclosure scope.

**Before public follow-up and closure**
- [ ] Release timing, publication permissions and the order of distribution notices are checked.
- [ ] Released versions and the CVE status are recorded.

---

## Prioritization

Every confirmed vulnerability is worked. Priority sets the **order**, never whether a report is handled ([Read-In Policy](../policies/read-in-policy.md) — no issue is dropped).

**1. Source tier sets the processing order.**

| Tier | Reporter |
| --- | --- |
| **P0** | Akrites member organizations |
| **P1** | Strategic partners (government security teams, vendor SIRTs, ISACs) and trusted OSS security teams (for example, the Linux kernel or ASF security teams) reporting an issue in a project other than their own |
| **P2** | The public, once public intake opens ([CVD Policy §12](../policies/cvd-policy.md)) |

A trusted OSS security team reporting a vulnerability in **its own** project is acting as the maintainer: help in place, with no queue position.

**2. Active exploitation goes first.** A report with confirmed exploitation in the wild moves to the front, whatever its tier, onto the accelerated track (CVD Policy §9: actionable guidance within 7 days). Escalate to the SIRT Director.

**3. Within a tier: SSVC outcome, then age.** Order by SSVC outcome — **Act → Attend → Track\* → Track** ([Severity Scoring Guidelines](../guidelines/severity-scoring-guidelines.md), Layer 4) — then oldest first. Set a provisional outcome at triage (step 2) and confirm it after validation (step 3).

**4. Needs info.** A report missing what triage or validation needs (for example, the affected project and version, or steps to reproduce) moves to **Needs info**. Ask the Finder for what is missing. The report rejoins its tier when the information arrives, ordered from that date.

**5. Source and validation.** A report from a trusted team may need less effort to validate, but every report is reproduced before coordination (step 3).

Record the tier, the SSVC outcome, any active-exploitation override, and any time in Needs info in the case record.

---

**If the embargo breaks at any point:** stop, notify the read-in group, and
publish **Template 5** with whatever guidance helps Consumers protect
themselves — even before a full fix is ready. Then resume from the current
phase on an accelerated timeline.

**Escalate to the Akrites SIRT Director when:** active exploitation in the wild, the
Finder intends to publish early, the issue spans multiple projects/vendors
(multi-party coordination), or a PD date is at risk of slipping.

If the Director declares a Critical Situation, run the case under the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md).
