# CVD Policy

**Type:** Policy
**Approver:** Governing Board
**Version:** 1.10
**Status:** Board-reviewed — v1.0, 2026-10-20 (later edits reported to the Board)
**Owner:** Akrites SIRT (Security Incident Response Team)
**Primary contact:** SIRT@Akrites.dev
**Canonical URL:** https://sirt.akrites.dev/security/policy
**Last updated:** 2026-12-01

> **Naming:** **Akrites SIRT** — the Security Incident Response Team hosted by the
> Akrites Foundation — is the standard name used throughout this document.
> "OSS-SIRT" appears in some earlier materials as a synonym for the same body.

---

## 1. Purpose

This policy describes how the Akrites SIRT receives, validates, coordinates, and
discloses security vulnerabilities. It exists so that **Finders**, **Owners**,
**Collaborators**, and **Consumers** all share one clear, predictable
understanding of how a report moves from first contact to public disclosure.

The Akrites SIRT operates on two commitments that must be held in balance:

- **Openness by default.** The process itself — this policy, our lifecycle,
  our role definitions, our templates, and (after disclosure) our advisories —
  is public and reviewable by anyone.
- **Confidentiality where it matters.** The specific, case-level details of an
  unpatched vulnerability are kept private among a strict need-to-know group
  until the agreed public disclosure date, so that users are not exposed to
  attack before a fix is available.

This work is informed by and based upon the FIRST [*Guidelines and Practices for
Multi-Party Vulnerability Coordination and Disclosure*](https://www.first.org/global/sigs/vulnerability-coordination/multiparty/guidelines-v1.1) and the FIRST [*PSIRT
Services Framework*](https://www.first.org/standards/frameworks/psirts/psirt_services_framework_v1.1).

## 2. Scope

This policy applies to the projects and components for which the Akrites SIRT acts
as coordinator or owner, and to all reports the SIRT receives through the channels
in Section 4. In most cases the SIRT is **not** the Owner; it acts as a neutral
clearinghouse and coordinator (see Section 6). Where a vulnerability affects
upstream or downstream open source projects, the SIRT coordinates disclosure with
those communities as described in this policy.

**Scope of CVE assignment.** The Akrites SIRT operates as a CVE Numbering
Authority (CNA) with a defined scope, and reserves and assigns CVE IDs only for
vulnerabilities that fall within that scope. The SIRT is not always the
authoritative CNA: where the affected project or vendor is itself a CNA, or
another CNA's scope covers the affected product, that CNA is responsible for
reserving the CVE ID and publishing the CVE Record. The roles are kept
separate — the SIRT's **coordination** role (Section 6) is distinct from the
**CVE assignment** role of the authoritative CNA. When the SIRT defers to
another CNA, it continues to coordinate the disclosure and works with that CNA so
that a single CVE ID is used for the flaw.

## 3. Definitions

Definitions for this policy are kept in the [Glossary](../reference/glossary.md), which is the single source for terms used across Akrites documents. The terms below are used in this policy with the meaning given there.

- **Roles & access:** [Finder](../reference/glossary.md#finder), [Owner](../reference/glossary.md#owner), [Collaborator](../reference/glossary.md#collaborator), [Consumers](../reference/glossary.md#consumer), [Need-to-Know](../reference/glossary.md#need-to-know), [Read-In](../reference/glossary.md#read-in), [Clearinghouse](../reference/glossary.md#clearinghouse).
- **Technical terms:** [Potential Vulnerability](../reference/glossary.md#potential-vulnerability), [Vulnerability](../reference/glossary.md#vulnerability), [Root Cause](../reference/glossary.md#root-cause), [Severity](../reference/glossary.md#severity), [Vulnerability Identifier](../reference/glossary.md#vulnerability-identifier), [CNA (CVE Numbering Authority)](../reference/glossary.md#cna), [CVE Reservation](../reference/glossary.md#cve-reservation), [CVE Assignment](../reference/glossary.md#cve-assignment).
- **Resolution & communication:** [Patch](../reference/glossary.md#patch), [Work-around](../reference/glossary.md#workaround), [Embargo](../reference/glossary.md#embargo), [Public Disclosure (PD)](../reference/glossary.md#pd), [Documentation](../reference/glossary.md#documentation).
- **AI tooling:** [AI / LLM tooling](../reference/glossary.md#ai-llm-tooling), [AI-use disclosure](../reference/glossary.md#ai-use-disclosure) (see Section 13 and the [Attribution and AI-Use Disclosure Policy](attribution-and-ai-use-disclosure-policy.md)).

## 4. How to report a vulnerability

We want reporting to be low-friction. Use whichever of the following is easiest
for you.

### 4.1 Preferred: GitHub private vulnerability reporting

If the affected project has its own private vulnerability reporting, you should report there directly; that report goes to the project's maintainers, not to Akrites. If you would like Akrites to coordinate, tell us at SIRT@Akrites.dev and reference the project's advisory.

To report to the Akrites SIRT directly, use private vulnerability reporting on the SIRT repository: https://github.com/Akrites-Foundation/SIRT/security/advisories/new. This keeps the report and discussion private and lets us add you as a collaborator on the draft advisory so you can stay involved through remediation.

### 4.2 Alternative: encrypted email

If GitHub reporting is unavailable or unsuitable, email **SIRT@Akrites.dev**.

- The intake address supports hop-to-hop transport encryption (MTA-STS /
  STARTTLS). For end-to-end protection of especially sensitive details, you may
  encrypt to our OpenPGP key once it is published at the Canonical URL; until then, use GitHub private vulnerability reporting for especially sensitive details.
- We would rather receive the report than have you struggle with encryption —
  if in doubt, send it.

### 4.3 What to include

To help us triage and reproduce quickly, please include where known:

- The affected project, component, and version(s).
- A link to the affected project's main website and/or source code repository.
- The environment where the issue was observed (OS, architecture, platform,
  configuration).
- Step-by-step reproduction details; proof-of-concept code or screenshots are
  very helpful.
- The potential impact and how an attacker might exploit the issue.
- Any embargo or disclosure timing you would like us to honor.
- Whether and how you wish to be credited.
- **Whether and how you used AI or LLM tooling** in finding, analyzing, or
  writing up the issue, and whether that tooling was a public service or a
  private/confidential one. This helps us credit the work accurately and, per
  Section 8 and Section 13, classify the report's embargo eligibility. It does
  not affect whether we accept your report.

Reports may be submitted in English. You may report anonymously; if you do, we
cannot send you status updates (anonymous public reporting opens in the final
rollout phase — see Section 12).

## 5. Our commitments to you

- **Acknowledge receipt:** within **2 business days**.
- **Triage and validate:** automated intake within 2 hours, and an initial SIRT assessment within **10 business days** confirming whether we consider the report a
  vulnerability, a non-security bug, or expected behavior. Where the issue is
  within the Akrites SIRT's CNA scope, we reserve a CVE ID and publish and
  maintain the CVE Record in due time; otherwise we coordinate with the
  authoritative CNA (see Section 2).
- **Target Public Disclosure:** within **37 days** (Low/Medium), **44 days** (High) or **51 days** (Critical) of receipt, incorporating a 30-day proposed upstream embargo (see Section 8). These are calendar days; the SIRT's internal targets are in business days
- **Consistent and reliable communication:** — we maintain an open dialogue, give status
  updates, and are transparent about anything that may delay resolution.
- **Respect confidentiality:** — we handle case material under TLP 2.0: **TLP:RED** at intake, **TLP:AMBER+STRICT** during fix development and the SIRT hand-off, **TLP:AMBER** once the upstream maintainer has joined the case, and **TLP:CLEAR** at the agreed public date (see the table in Section 8). We share only with those who need to know.
- **Credit you:** — by default we credit the Finder under the name or handle they reported with, confirm the credit line with them before disclosure, and honor any request for anonymity (see Section 11).
- **No NDA:** — we do not ask Finders to sign a non-disclosure agreement, and we cannot sign one on behalf of an Owner. Collaborators who are read in accept a confidentiality and embargo acknowledgement (the Read-In Notice).
- **Be transparent about AI use:** — every advisory states, for both you and the
  Akrites SIRT, whether and how AI/LLM tooling was used, at a capability level.
  See Section 13.

These timelines are defaults; more or less time may be appropriate depending on
severity, active exploitation, or patch complexity. We treat declared
timeframes as the start of a negotiation, not a hard wall.

## 6. The Akrites SIRT's role as coordinator

In most cases the Akrites SIRT is **not** the Owner of the affected code. Its role
is that of a neutral **clearinghouse and coordinator** — the single front door
that bridges Finders, Owners, Akrites members, and the public. The nine-phase
lifecycle in Section 7 describes the *vulnerability's* journey from report to
disclosure; this section describes the *SIRT's* actions across that journey.
Where the SIRT is itself the Owner, it performs both roles at once.

The coordinator function centers on three activities that are distinct from an
Owner's own vulnerability handling:

1. **Intake and routing.** Receive a report when the SIRT is not the Owner;
   deduplicate it against work already in progress; validate the finding and its
   severity; and identify the right upstream project(s) and maintainer(s) to
   engage, confirming or assigning ownership.
2. **Bridging Finder and Owner.** Establish a trusted channel between parties who
   often have no pre-existing relationship, carrying information in both
   directions while preserving each side's confidentiality obligations — the
   Finder's anonymity and the Owner's embargo alike.
3. **Synchronizing multi-project disclosure.** When a vulnerability spans
   dependencies, align independent Owners — who may have different timelines,
   release cadences, and disclosure policies — onto a single coordinated Public
   Disclosure, using one CVE ID to describe the same flaw across vendors.

This coordinator workflow is the program's primary operating mode, not an
exception: no neutral, centralized entity otherwise exists to efficiently
validate, route, and synchronize complex multi-party reports to upstream
maintainers.

```mermaid
flowchart LR
  F["Finder / member / vendor"] -->|report| S(("Akrites SIRT<br/>clearinghouse"))
  S -->|dedup · validate · severity| S
  S -->|identify & engage| O["Upstream Owner(s)"]
  S <-->|bridge · preserve confidentiality| F
  S <-->|coordinate fix & PD date| O
  O -->|patch + advisory| S
  S -->|synchronized disclosure| P["Consumers / public"]
```

In practice this means:

- The SIRT can act as coordinator when a Finder cannot reach an upstream Owner,
  or when a vulnerability spans multiple projects.
- A single CVE ID is used to describe the same flaw in unmodified code across
  vendors, so Consumers can understand their exposure.
- Where agreed with the participants, the SIRT provides advance notice to
  downstream providers under embargo (typically 7–14 days before PD for Tier 2–3
  staging parties, and at most 24 hours before PD for Tier 3.5 coordinators), including the CVE ID, description,
  affected versions, how the patch will be made available, and the PD date. The
  tiered pre-disclosure model is described in the
  [Read-In Policy](read-in-policy.md).

The operational detail for these activities during the Coordination phase —
determining the governing timeline, setting PD to the shortest applicable
window, setting Finder expectations at intake, and handling duplicates
transparently — is specified in the
[Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md) (§6, Operating
rules for the SIRT), incorporated here by reference.

## 7. The vulnerability lifecycle

**This section holds the canonical list of lifecycle phases.** The [CVD Process](../processes/cvd-process.md) and the [Case Handling Procedure](../procedures/case-handling-procedure.md) use these same nine phases and names; if they differ from this list, this list governs.

The lifecycle below traces the **vulnerability's** journey. In most cases the
Akrites SIRT acts as coordinator across these phases rather than as the Owner
(see Section 6).

```
Discover → Deduplicate & Triage → Validate → Coordination → Patch → Test → Document → Distribute → Disclose
```

1. **Discover** — A Finder identifies a potential vulnerability and reports it
   through the channels in Section 4.

2. **Deduplicate & Triage** — The report is first checked against work already in
   flight and merged if it duplicates a known case. Deduplication is the critical
   first step — a large share of reports arrive already known or in-flight. The
   Owner (or the SIRT, as coordinator) then reviews the report against prior risk
   assessments, threat models, and severity thresholds to decide whether it is a
   vulnerability, a bug, or intended behavior.

3. **Validate** — The finding is confirmed or refuted and reproduced, and its
   severity and root cause are enriched (CWE, CVSS, potential impact). Additional
   parties may be brought in to assist with review. A CVE ID is reserved for the
   issue if it is within the Akrites SIRT's CNA scope; otherwise by the authoritative CNA (Section 2).

4. **Coordination** — Trusted Collaborators with a need-to-know are read in to
   assist with remediation, distribution, and disclosure. The team:
   1) determines whether an **embargo** is required,
   2) sets a standard **30-day embargo window** to upstream maintainers,
   3) sets the **Public Disclosure (PD)** date, and
   4) prepares for the contingency that the embargo breaks early —
   deciding what can be shared with Consumers to protect themselves if details
   leak before PD.

5. **Patch** — The Owner and read-in Collaborators determine the best fix and
   create a patch or work-around that eliminates the root cause.

6. **Test** — The patch is run through regression, smoke, and other testing to
   confirm the vulnerability is resolved and no new regressions are introduced.

7. **Document** — The vulnerability is documented for downstream consumption:
   a vulnerability identifier (CVE), the affected package/versions, the
   weakness/root cause (CWE), a severity estimate (CVSS v4.0, or CVSS v3.1 for
   legacy comparison), the actions Consumers should take, where to obtain the
   patch, the **AI-use disclosure** for the case (Section 13), and any other
   relevant information. Optional collateral such as blogs, FAQs, or Q&As may
   also be produced.

8. **Distribute** — The patch and related documentation are staged so that
   Consumers gain access to the upstream remediation at the same time (at PD)
   from a public repository (preferably the upstream project's delivery channel).
   Documentation is shared with read-in Collaborators so they can prepare
   consistent, tailored communications for their own implementations. This
   includes Security Advisory texts, patches, work-arounds and/or mitigations,
   or other collateral the Maintainer and Finder deem relevant.

9. **Disclose** — On the PD date, the vulnerability is publicly disclosed, the
   patch and all associated documentation are released, and the CVE Record is
   published to the CVE Program's database (by the Akrites SIRT as CNA, or by the
   authoritative CNA when the issue is outside the SIRT's scope).

-  **Internal processing time** — the time Akrites takes to assess, deduplicate, enrich, and coordinate the finding.
-  **Upstream disclosure period** — the time provided to the affected project after Akrites formally engages with it (default 30 days).

The SIRT tells the Finder, in writing, the date the upstream disclosure period starts.

### Lifecycle phases mapped to the operational pipeline

The nine lifecycle phases nest within the four operational stages of the SIRT's
processing pipeline:

| Operational stage | Lifecycle phase(s) |
| --- | --- |
| 1. Deduplication (intake) | 1 Discover · 2 Deduplicate & Triage |
| 2. Enrichment (CWE, CVSS, blast radius; validate & assign ownership) | 3 Validate |
| 3. Fix development | 4 Coordination · 5 Patch · 6 Test |
| 4. Disclosure management | 7 Document · 8 Distribute · 9 Disclose |

## 8. Embargo and confidentiality handling

This is where the "open process, private data" balance is enforced.

- **Traffic Light Protocol (TLP 2.0).** Case material follows a phased TLP model so
  confidentiality scales with collaboration needs. Labels have their
  [FIRST TLP 2.0](https://www.first.org/tlp/) meanings:

  | Phase | Who has access | TLP |
  | --- | --- | --- |
  | Intake & automated pipeline (submission, deduplication, enrichment, preliminary triage) | Finder and SIRT (Tier 0) | **TLP:RED** — named recipients only |
  | Fix development & SIRT hand-off (patch development in a private fork with the impacted Members' PSIRT leads; the SIRT informs upstream) | Tier 0, Tier 1 (including impacted Members' PSIRT leads) and Tier 2 | **TLP:AMBER+STRICT** — recipient organization only, need-to-know |
  | Coordinated disclosure (upstream maintainers engaged; patch testing; downstream staging, second-order distributors and international coordinators) | Adds Tier 1.5 (upstream maintainers, once they have joined the case), and Tiers 3 and 3.5 as they are read in | **TLP:AMBER** — recipient organization and its clients, need-to-know; no onward sharing to other organizations |
  | Public Disclosure | Everyone | **TLP:CLEAR** |

  The SIRT's first message to upstream is TLP:AMBER+STRICT. Once the maintainer acknowledges and joins the case, the SIRT relabels the case material TLP:AMBER, so the maintainer can work with the people on the project who need the information to build and test the fix. The Read-In Notice and the limit on onward sharing to other organizations still apply.

  Material is never redistributed beyond what its current TLP label permits
  without the Owner's explicit consent. Tier definitions are in the
  [Read-In Policy](read-in-policy.md).

  The Akrites Charter (§1(e)(ii)) returns restricted TLP labels to TLP:CLEAR
  30 days after receipt unless the Governing Board or the SIRT designates a
  longer restriction period. Every severity target in this section ends after
  day 30 (at day 37, 44 or 51), so for every case the SIRT designates the
  restriction period to run until the agreed Public Disclosure date, and
  records the designation in the case when the case opens.

- **Need-to-know and read-in.** Access to embargoed details is restricted to the
  individuals required to resolve the issue. Collaborators are formally read in
  and are expected to maintain confidentiality until PD.
- **Private development.** Patches are developed and tested privately (for
  GitHub projects, in a temporary private fork / draft Security Advisory) so an
  observant attacker cannot spot the fix before users can apply it.
- **AI tooling and confidentiality.** Public, hosted AI/LLM services are not
  confidential. A report developed with public LLM tooling is treated as having
  **no embargo available** and is handled on an accelerated / assume-exposed
  basis; parties who need to preserve the embargo option must use private,
  confidential tooling. This is why AI use is captured at intake (Section 4.3).
  See the [Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md) §4.3.
- **Embargo duration.** The SIRT's default upstream embargo is **30 days**, starting when the SIRT hands the case off to upstream. Times are calendar days from T0, the moment the intake API receives the report. The total target from receipt to Public Disclosure (PD) is shown in the [case timelines by severity](../reference/case-timelines-by-severity.png) and below:
  - **Low / Medium: under 37 days.** There is no SIRT gate and no human patch review. Once automated enrichment is done (under 2 hours), the SIRT brings in the impacted Members and upstream as early as it can, so very little review happens after enrichment. The SIRT completes the hand-off to upstream within 7 days (internal target: 2 business days), and then a 30-day embargo runs. The generated patch goes out as it is (by `security.md` or a pull request). Hardening findings follow this path and receive no CVE.
  - **High: under 44 days** (intake under 2 hours, 7 days of fix development by the impacted Members' PSIRT leads and the SIRT in a private fork, a SIRT hand-off of up to 7 days to inform upstream, then a 30-day embargo). The SIRT confirms the fix before upstream is informed.
  - **Critical: under 51 days** (the High flow with fix development of up to 14 days).
  - **Crit-Sit.** When the SIRT Director declares a Critical Situation, every deadline above is suspended and the SIRT runs the case directly under the [Crit-Sit Playbook](../playbooks/crit-sit-playbook.md).
  - Member invitations are automatic, based on each Member's prioritized package list. Embargo length and later timeline changes are negotiated with upstream case by case.
  - The SIRT's internal targets, such as informing upstream within 2 business days, are business days. They sit inside these public targets and are not themselves commitments.
  The longer totals for High and Critical reflect Member and SIRT fix development *before* hand-off, so the upstream maintainer receives a validated patch; they do not lengthen the 30-day upstream embargo. Actively exploited or exposed issues follow Section 9 instead.
- Akrites SIRT will always **defer to the upstream project's own disclosure policy** where one exists. The disclosure timeline may be extended when additional time is reasonably required to develop and coordinate a fix. The upstream maintainer decides the PD date, including any extension; the SIRT advises, negotiates the date, and consults the Finder. Actively exploited issues follow Section 9. The SIRT Director is the final decision point for the SIRT: where the parties cannot agree, or a case would run past its severity target, the Director decides. The governing timeline is set by the precedence hierarchy in the
  [Embargo Handling Guidelines](../guidelines/embargo-handling-guidelines.md): a project's
  published policy or a coordinating list's cap takes precedence over the
  default, and where multiple parties are involved the tightest binding
  constraint governs the synchronized window. For reference, industry norms vary
  widely — the distros list prefers under 7 days (14-day maximum), CERT/CC
  commonly uses 45 days, and 90 days is the longest default entertained by major
  programs; the SIRT treats **90 days as an industry outer bound, not its own
  target.** Every day under embargo is a day of risk, so shorter is better when
  feasible. Any Public Disclosure later than the severity target above requires explicit written rationale and Governing Board awareness (EHG §6).
- **Leak contingency.** If an embargo breaks — for example the issue is
  published or exploited in the wild before PD — the SIRT may accelerate
  disclosure and publish whatever guidance helps Consumers protect themselves,
  even if a full fix is not yet ready (see Section 9).

## 9. Actively exploited vulnerabilities

Confirmed exploitation in the wild changes the risk assessment: defenders need
protection immediately, and a private embargo no longer serves users. When the
SIRT confirms active in-the-wild exploitation of a reported vulnerability — for
example through credible telemetry, a public working exploit, or listing in
CISA's Known Exploited Vulnerabilities (KEV) catalog — it moves to an
**accelerated disclosure** track:

- **Target: actionable guidance within 7 days** of confirmed exploitation
  (consistent with the Project Zero in-the-wild standard), even if a complete
  fix is not yet ready. The priority shifts from negotiating a private window to
  getting mitigations and consumer-protection guidance into defenders' hands.
- **Publish what protects users.** Where a full patch cannot ship inside the
  accelerated window, the SIRT publishes interim mitigations, affected-version
  information, and workarounds, and updates the advisory as remediation matures.
- **Coordinate, but do not wait.** The SIRT continues to work with the Owner and
  read-in parties, but active exploitation is grounds to shorten or end an
  embargo without unanimous agreement, consistent with the harm-reduction
  principle and the leak-contingency handling in Section 8.
- **Escalation.** Disputes over accelerating a timeline follow the dispute and
  appeals path in Section 15, with the Governing Board as the final escalation point.

A declared **Critical Situation (Crit-Sit)** suspends every deadline in
Section 8, and the SIRT runs the case directly under the
[Crit-Sit Playbook](../playbooks/crit-sit-playbook.md).

This accelerated track overrides the default and project-deferred timelines in
Section 8; it does not override a shorter timeline a project or coordinating list
has already set.

## 10. Severity, identifiers, and machine-readable data

- **Severity** is assessed with **CVSS v4.0** (current standard); **CVSS v3.1**
  may be included for comparison with legacy records.
- **Root cause** is categorized using **CWE**.
- **CVE IDs** are reserved by the Akrites SIRT (as CNA) when the vulnerability is
  within its scope; otherwise the SIRT defers reservation to the authoritative
  CNA (for example, when the affected project is itself a CNA). See Section 2.
- **Machine-readable advisories.** Where possible the SIRT publishes structured,
  machine-readable records so Consumers and their tooling can automatically match
  advisories to the versions they run and judge exploitability:
  - **OSV** — open source vulnerability records keyed to affected package
    versions.
  - **CSAF 2.0** — the OASIS Common Security Advisory Framework structured
    advisory format.
  - **VEX** — Vulnerability Exploitability eXchange statements (commonly
    expressed via CSAF 2.0) indicating whether a given product is actually
    affected.

## 11. Public disclosure and credit

At PD, the Akrites SIRT publishes the advisory (for GitHub projects, by
publishing the Security Advisory), releases the patched version(s), and
references the CVE ID(s). The Akrites Case Coordinator is accountable for
executing publication. High-impact issues are also announced to the relevant
community and security-announce channels. Where it does not aid attackers,
exploit detail may be briefly withheld to give Consumers time to update. Finders are credited by default under the name or handle they reported with, unless they request otherwise. At intake (and again before PD) a Finder may choose: (a) **named** — individual and, if they wish, organization; (b) **clearinghouse** — the reporting organization only; or (c) **anonymous** — no Finder credit, with the Akrites SIRT credited as coordinator. If the SIRT cannot confirm the choice before PD, it uses the name or handle as submitted and never names an organization without consent. The wording of each option is in the [Attribution and AI-Use Disclosure Policy](attribution-and-ai-use-disclosure-policy.md).
Every advisory also
carries an **AI-use statement** for both the Finder and the Akrites SIRT, per
Section 13.

## 12. Intake, membership, and phased rollout

Akrites is opening intake in stages, and the report channels available at any
given time depend on that rollout. Three classes of reporter are distinguished:

- **Member reports** *(available first)* — reports from Akrites member
  organizations and their working groups; the initial intake mode.
- **Clearinghouse reports** *(next)* — reports the SIRT receives as a neutral
  coordinator on behalf of, or routed from, trusted external coordinators (e.g.,
  national CERTs) and vendors, for upstream projects the SIRT does not own.
- **Unsolicited / public reports** *(final phase)* — reports from the general
  public, including anonymous submissions, opened once intake controls are
  mature.

The current rollout sequences these as **member reports first → clearinghouse
reports next → unsolicited / public reports in the final phase**. Until a class
is opened, reports outside the active class(es) may be deferred or handled
manually; the SIRT states the currently active intake modes at the Canonical URL. Intake is currently open to member reports; unsolicited / public reports are planned to open by the end of 2026. Anonymous reporting is not available in the earliest phase and opens with the
unsolicited / public class.

**Technical contribution is required for participation.** For member and
working-group reports, intake and read-in carry an expectation that the reporting
party contributes meaningfully to resolving the case — analysis, a patch, tests,
or staging — rather than only reporting. This keeps the coordination model
sustainable and underpins read-in access under the tiered model (see the
[Read-In Policy](read-in-policy.md)).

## 13. AI and LLM tooling disclosure

AI tooling — most notably large language models (LLMs) — is used across the
vulnerability lifecycle by both Finders and the Akrites SIRT. So that no
stakeholder has to guess, we disclose AI use plainly and consistently.

- **We state it both ways.** Every coordinated case records, and every public
  advisory states, whether AI/LLM tooling was used — for **both** the Finder and
  **the Akrites SIRT as Coordinator** — including an explicit "no AI tooling was
  used" when that is the case.
- **Capability level, not marketing.** The statement describes the phase(s) AI
  assisted (for example, "AI-assisted discovery and patch development" or
  "AI-assisted triage and advisory drafting"). Specific tool or model names are
  published only when the disclosing party requests it, from a controlled
  vocabulary. Prompts, model-plus-harness internals, and configuration are never
  published.
- **Human accountability is retained.** AI-assisted work is always reviewed and
  owned by a named human; disclosing AI use documents a tool, it does not shift
  responsibility for the finding, patch, or advisory.
- **Captured at intake.** Finders are asked whether and how they used AI tooling,
  and whether it was public or confidential, so the SIRT can classify embargo
  eligibility (Section 8).

The authoritative rules, the standard advisory wording, and the controlled
vocabulary are maintained in the
[Attribution and AI-Use Disclosure Policy](attribution-and-ai-use-disclosure-policy.md).

## 14. Safe harbor

The Akrites SIRT welcomes good-faith security research. If you make a good-faith
effort to comply with this policy during your research, we will consider your
research authorized, will work with you to understand and resolve the issue
quickly, and will not pursue or support legal action related to your report. This
is not a bug bounty program and confers no expectation of payment. Activities
must remain good faith: do not access more data than necessary to demonstrate the
issue, do not degrade services for others, and do not publicly disclose details
before the agreed PD date. This commitment is made by the Linux Foundation.

## 15. Disputes and appeals

Parties will sometimes disagree with a SIRT decision — a Finder may contest a
triage outcome (for example, a report assessed as "not a vulnerability"), or a
maintainer may object to a proposed Public Disclosure date. The SIRT commits to a
documented, good-faith path:

1. **Raise it with the Akrites Case Coordinator.** Reply within the case repo
   (or, if you do not have access, to the contact you were given when you
   reported) explaining the disagreement and the outcome you're seeking. The
   Akrites Case Coordinator re-examines the decision, shares the reasoning, and
   corrects it where warranted.
2. **Request an independent review.** If that does not resolve it, either party
   may request a formal review by an Akrites Case Coordinator not involved in
   the original decision.
3. **Escalate to the SIRT Director, then the Governing Board.** Unresolved technical
   or process disputes — contested severity, disclosure timing, or a decision not
   to act — may be escalated to the SIRT Director, and from there to the Governing Board, whose determination is final. Policy- or legal-level questions are referred
   to the Governing Board.

**Response times.** The SIRT acknowledges an appeal within **3 business days** and
works to resolve it within **10 business days**; where a matter needs longer (for
example, Governing Board scheduling), the SIRT tells the parties and gives a revised
timeframe.

Escalation never removes a party's own rights: a Finder retains the ability to
disclose on their own timeline (subject to the safe-harbor conditions in
Section 14), and a maintainer retains final authority over the fix and the
release of their own project. Raising a dispute in good faith does not affect
safe-harbor protection.

## 16. Policy maintenance

This policy is a living document maintained in the open. Proposed changes are
reviewed publicly; only case-specific embargoed data is ever kept private.
Questions and suggestions for improving this policy may be sent to
SIRT@Akrites.dev.

### Change history

| Version | Date       | Description    |
| ------- | ---------- | -------------- |
| 0.1     | 2026-06-03 | Initial draft. |
| 0.2     | 2026-07-08 | Updated for Akrites. |
| 0.3     | 2026-08-20 | Added AI/LLM tooling disclosure (§13, definitions, intake/embargo hooks, advisory statement). |
| 0.4     | 2026-08-24 | Feedback pass: added coordinator role (§6), actively-exploited policy (§9), disputes/appeals (§15), intake/membership (§12); aligned 30-day embargo default and phased TLP; harmonized 9-phase lifecycle with the 4-stage pipeline (dedup made explicit, numbering fixed, mapping table); added CSAF 2.0 / VEX; consolidated naming to "Akrites SIRT" and contact to SIRT@Akrites.dev; fixed Read-in Tier Policy link. |
| 0.5     | 2026-09-30 | Per discussions held at Board meeting on September 22. Updates surrounding TLP & Lifecycle Mapping, Embargo and Disclosure Timing, and Attribution Preferences |
| 0.6     | 2026-10-13 | Updates to default time to PD |
| 1.0     | 2026-10-20 | Board approved with minor notes from GKunz. |
| 1.1     | 2026-10-27 | Removal of TOC from document |
| 1.2     | 2026-10-27 | Fixed links and phase numbering; single TLP table (RED/AMBER+STRICT/AMBER/CLEAR); removed remaining TOC references; clarified ≤ PD targets; aligned credit default, NDA statement, reporting channel and CNA wording. |
| 1.3     | 2026-11-05 | Editorial only — no change to policy substance: Acknowledgements & Attribution Guidance merged into the Attribution and AI-Use Disclosure Policy (§11 link and AI-use link text updated); CNA wording corrected (§5, §7, §10); intake-status placeholder removed (§12); OpenPGP key availability stated accurately (§4.2); typo and markdown fixes. |
| 1.4     | 2026-11-09 | Board decision D1: §14 names the Linux Foundation as the entity making the safe-harbor commitment. |
| 1.5     | 2026-11-10 | Decision D3: §8 states the maintainer decides the PD date, with the SIRT Director as the SIRT's final decision point. Decision D4: §7 downstream lead time set to 7–14 days (Tiers 2–3) and at most 24 hours (Tier 3.5), matching the Read-In Policy. Reported to the Governing Board. |
| 1.6     | 2026-11-23 | Editorial only — no change to policy substance. §3: term definitions moved to the Glossary and replaced with links, so each term is defined in one place (definitions of Collaborator, Clearinghouse, Finder, Owner and others carried into the Glossary unchanged in meaning). §7: states that this section holds the canonical nine-phase list and that the CVD Process and Case Handling Procedure follow it. To be reported to the Governing Board. |
| 1.7     | 2026-11-23 | §5: the commitment "Communicate continuously" now reads "Consistent and reliable communication", since continuous communication cannot be promised (issue #105). To be reported to the Governing Board. |
| 1.8     | 2026-11-23 | §8: where a case's agreed Public Disclosure date is more than 30 days after receipt, the SIRT designates the TLP restriction period to run until that date, as Charter §1(e)(ii) allows. This closes a gap between the Charter's 30-day default and the §8 disclosure targets. To be reported to the Governing Board. |
| 1.9     | 2026-12-01 | Disclosure timelines replaced to match the SIRT Director's new timelines: 30-day upstream embargo (was 15 business days); total time to Public Disclosure under 37 / 44 / 51 days for Low-Medium / High / Critical (was ≤ 17 / 21 / 24 business days); calendar days for public targets. Low/Medium has no SIRT gate or human patch review; High and Critical add a 7 / 14-day Member fix phase before a hand-off of up to 7 days. TLP stages: AMBER+STRICT through fix development and hand-off, AMBER once the upstream maintainer acknowledges and joins the case; PSIRT leads of impacted Members sit in Tier 1. SIRT designates the TLP restriction period on every case (Charter §1(e)(ii)). A declared Crit-Sit suspends every deadline. To be reported to the Governing Board. |
| 1.10    | 2026-12-04 | §15 (Disputes): step 1 now says to reply within the case repo instead of "on the case channel", and the Akrites Case Coordinator is named the Akrites Case Coordinator (also in §15 step 2 and the CVE section). No change to the dispute path. To be reported to the Governing Board. |

## 17. References

- FIRST — [*Guidelines and Practices for Multi-Party Vulnerability Coordination and Disclosure*, v1.1](https://www.first.org/global/sigs/vulnerability-coordination/multiparty/guidelines-v1.1)
- FIRST — [*PSIRT Services Framework*](https://www.first.org/standards/frameworks/psirts/psirt_services_framework_v1.1)
- CERT-CC [*The CERT Guide to Coordinated Vulnerability Disclosure*](https://certcc.github.io/CERT-Guide-to-CVD/)
- OpenSSF — *OSS Vulnerability Guide* ([maintainer guide](https://github.com/ossf/oss-vulnerability-guide/blob/main/maintainer-guide.md), [finder guide](https://github.com/ossf/oss-vulnerability-guide/blob/main/finder-guide.md), [runbook](https://github.com/ossf/oss-vulnerability-guide/blob/main/runbook.md))
- CVSS v4.0 [calculator](https://www.first.org/cvss/calculator/4.0)
- [Common Weakness Enumeration (CWE)](https://cwe.mitre.org/)
- CVE/CNA [program](https://www.cve.org/programorganization/cnas)
- Open Source Vulnerabilities [database](https://osv.dev/), [schema](https://ossf.github.io/osv-schema/)
- OASIS — [*Common Security Advisory Framework (CSAF) 2.0*](https://docs.oasis-open.org/csaf/csaf/v2.0/csaf-v2.0.html)
- CISA — [*Vulnerability Exploitability eXchange (VEX)*](https://www.cisa.gov/resources-tools/resources/vulnerability-exploitability-exchange-vex-use-cases)
- [RFC 9116 — *A File Format to Aid in Security Vulnerability Disclosure* (`security.txt`)](https://datatracker.ietf.org/doc/rfc9116/)
- Akrites — [*Attribution and AI-Use Disclosure Policy*](attribution-and-ai-use-disclosure-policy.md)
