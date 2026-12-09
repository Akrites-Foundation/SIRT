# TAP Member Portal API Specification

**Type:** Reference
**Owner:** Akrites SIRT
**Approver:** SIRT Director
**Status:** Draft — for Akrites SIRT review

Read the status of your organization's vulnerability reports, list its API tokens, and
revoke the one you present.

All access to this API requires **an organization API token**.

All responses are JSON.

---

## Transport

**TLS is required.** All requests must use `https://`. Do not disable certificate
verification.

---

## Base URLs

| Environment | Base URL |
|---|---|
| Production | `https://api.portal.tap.akrites.dev` |
| Staging | `https://api.portal.taptest.akrites.dev` |


---

## Organization API token

Every request must carry one of your organization's API tokens, e.g. `tap_v1_…`:

```
Authorization: Bearer <your-organization-api-token>
```

Any live token of your organization reads all of its submissions, whichever token filed
them. An expired, revoked or unrecognized token, or one of a disabled organization, is
refused with `401`; the response does not say which.

---

## Endpoints

| Route | Response |
|---|---|
| `GET /v1/submissions/` | A [page](#paging) of your organization's [submissions](#the-submission-object), newest first |
| `GET /v1/submissions/{receipt}` | The submission, with its [investigation](#the-investigation-object) results, if any, and [where it stands](#where-a-submission-stands) |
| `GET /v1/external-ids/{external_id}` | The same, found by the [`external_id`](tap-intake-api-specification.md#external-id) you filed it under |
| `GET /v1/vulns/` | A [page](#paging) of the [vulnerabilities your organization sees](#vulnerabilities-and-cases), newest first |
| `GET /v1/vulns/{vuln_id}` | The [vulnerability](#a-vulnerability), where it stands, and your organization's submissions on it |
| `GET /v1/cases/` | A [page](#paging) of the cases your organization sees, by disclosure deadline (soonest first, none last) or newest first |
| `GET /v1/cases/{case_id}` | The [case](#a-case), and those of its vulnerabilities your organization sees |
| `GET /v1/tokens/` | Your organization's [API tokens](#tokens), newest first |
| `DELETE /v1/tokens/{token_id}` | Revokes the token presented; see [Tokens](#tokens) |

A receipt or `external_id` your organization did not file, or a vulnerability or case it
doesn't see, is `404`, the same as one that doesn't exist. `{vuln_id}` and `{case_id}`
take the UUID or the `vuln_ref` or `case_ref` handle. A handle matches in any letter
case. The UUID and a receipt must match exactly.

### Paging

`GET /v1/submissions/` takes:

| Parameter | |
|---|---|
| `limit` | Required. The page's length: a positive integer. Values over `100` are read as `100`. |
| `cursor_time`, `cursor_receipt` | The previous page's `next_cursor_time` and `next_cursor_receipt`, together. Omit both for the first page. |

```json
{
  "submissions": [ … ],
  "count": 1,
  "next_cursor_time": "2026-11-30T17:04:11.482915Z",
  "next_cursor_receipt": "SUB-d2mhenw4iave42m4oe"
}
```

A full page carries `next_cursor_time` and `next_cursor_receipt`; a page without them is
the end of the set. Pass `next_cursor_time` back verbatim; while you may parse it, if you
change the precision you may skip rows unintentionally.

A missing or malformed `limit`, one cursor parameter without the other, a malformed
`cursor_time`, a `cursor_receipt` that isn't UTF-8 or holds a NUL, or a parameter given
twice is `400`.

`GET /v1/cases/` takes `sort=deadline`, the default, or `sort=created`, newest first.

`GET /v1/vulns/` and `GET /v1/cases/` take the same `limit`, and their own cursors,
passed back from a full page in the same way:

| List | Its page holds | A full page carries | Pass back as |
|---|---|---|---|
| `GET /v1/vulns/` | `vulns` and `count` | `next_before` | `before` |
| `GET /v1/cases/` | `cases` and `count` | `next_before`, `next_cursor_deadline` and `next_cursor_updated_at` | `before`, `cursor_deadline` and `cursor_updated_at`, together |
| `GET /v1/cases/?sort=created` | `cases` and `count` | `next_before` | `before` |

`next_cursor_deadline` is the last case's `disclosure_deadline`, or `none` if it has
none. A `before` that isn't a lower-case UUID, a malformed `cursor_deadline` or
`cursor_updated_at`, a deadline cursor missing any of its three parameters, a
`cursor_deadline` or `cursor_updated_at` with `sort=created`, or an unknown `sort` is
`400`.

An edit can move a case in the deadline order, so while you walk those pages a case can
appear twice or not at all. A vulnerability never moves, and neither does a case in
`sort=created`: walk that order to see each case once.

---

## The submission object

```json
{
  "receipt": "SUB-d2mhenw4iave42m4oe",
  "external_id": "run-1",
  "status": "done",
  "created_at": "2026-11-30T17:04:11Z",
  "updated_at": "2026-11-30T17:06:52Z",
  "software": "left-pad",
  "ecosystem": "npm",
  "ecosystem_version": "",
  "purl": "pkg:npm/left-pad",
  "versions": ["1.3.0"],
  "vuln_id": "019ad6c4-6f0e-7c3a-9b1e-2f4d8a7c5e10",
  "vuln_ref": "VUL-jwfhyxqq"
}
```

| Field | |
|---|---|
| `receipt` | The submission receipt |
| `external_id` | The [`external_id`](tap-intake-api-specification.md#external-id), if you provided one |
| `status` | `queued`, `processing` or `done`; see [Status](#status) |
| `created_at`, `updated_at` | When it was filed, and when its processing last changed; see [Status](#status) |
| `software`, `ecosystem`, `ecosystem_version`, `purl`, `versions` | As Akrites read your report. A versioned ecosystem such as `Debian:11` is split into `ecosystem` and `ecosystem_version` |
| `vuln_id`, `vuln_ref` | The vulnerability Akrites placed it on. `vuln_ref` is its short handle |

`GET /v1/submissions/{receipt}` and `GET /v1/external-ids/{external_id}` add
`investigations`, newest first. A `done` submission may have none, and gains another
whenever Akrites reinvestigates it.
Once the submission is on a vulnerability, both also add `vuln`, `case` and `vex`: see
[Where a submission stands](#where-a-submission-stands).

### The investigation object

What Akrites' automated analysis made of the report. Investigations by
Akrites' staff are not listed.

| Field | |
|---|---|
| `investigation_id`, `receipt` | The investigation, and the submission it investigates |
| `software`, `ecosystem`, `ecosystem_version`, `purl`, `versions`, `code_path`, `symbol_file`, `symbol_function`, `upstream_ids`, `introduced_commit`, `fixed_commit` | From your report |
| `reported_severity` | The severity your report claimed: `none`, `low`, `medium`, `high` or `critical` |
| `cwe_ids` | The [CWE](https://cwe.mitre.org/) IDs **†** |
| `severity` | as [OSV's `severity` array](https://ossf.github.io/osv-schema/#severity-field) **†** |
| `severity_band` | `severity` as one of `none`, `low`, `medium`, `high` or `critical` **†** |
| `affected` | [OSV's `affected` array](https://ossf.github.io/osv-schema/#affected-fields) **†** |
| `assessment_version` | The automated assessment's version **†** |
| `created_at` | When it was made **†** |

**†**: assigned by the automated assessment

### Field values

Only these fields can be absent:

- on a submission, `external_id`, `vuln_id` and `vuln_ref`;
- on a submission read by receipt or `external_id`, `vuln`, `case` and `vex`;
- on a [vulnerability read by `vuln_id`](#a-vulnerability), `case` and `vex`;
- on a [vuln](#the-vuln-object), `resolution`, `duplicate_of`, `duplicate_of_ref`,
  `case_id`, `case_ref`, `cve_id` and `severity_band`;
- on a [case](#the-case-object), `disclosure_deadline`;
- on [`vex`](#vex), `action_statement` and `impact_statement`;
- on an investigation, `reported_severity`, `severity`, `severity_band` and `affected`;
- on a [token](#tokens), `last_used_at` and `revoked_at`.

Every other field is always present, as `""` or `[]` when empty. No field is ever `null`.

Timestamps are [RFC 3339](https://datatracker.ietf.org/doc/html/rfc3339) in UTC, to the
second. Only `next_cursor_time` and `next_cursor_updated_at` are finer. `disclosure_deadline` is a date, `YYYY-MM-DD`.

### Status

| `status` | |
|---|---|
| `queued` | Filed, and not yet picked up |
| `processing` | Akrites' automated analysis is working on it, or retrying |
| `done` | Automated analysis is over. It may have produced no investigation, and the submission may not be on a vulnerability yet: see `vuln_id` |

Note: Intake's [deprecated](tap-intake-api-specification.md#get-v1submissionsreceipt)
status endpoints show `processing` as `queued`, and their `at` moves only on `done`.
Here `updated_at` moves each time a stage of the analysis picks the submission up, an
attempt fails, or the analysis ends. Being placed on a vulnerability and gaining an
investigation leave it unchanged: read the submission for those.

---

## Where a submission stands

Once a submission is on a vulnerability, `GET /v1/submissions/{receipt}` and
`GET /v1/external-ids/{external_id}` add:

| Field | |
|---|---|
| `vuln` | The [vulnerability](#the-vuln-object) the submission is on, or the one that vulnerability was merged into |
| `case` | The [case](#the-case-object) in which Akrites coordinates `vuln`'s disclosure, once it is in one |
| `vex` | A [VEX status](#vex) derived from `vuln` and `case` |

The submission's own `vuln_id` doesn't change, so after a merge it differs from
`vuln.vuln_id`.

### The vuln object

| Field | |
|---|---|
| `vuln_id`, `vuln_ref` | The vulnerability, and its short handle |
| `status` | `triage`, `confirmed`, `closed` or `duplicate` |
| `resolution` | Why a `closed` vulnerability was closed: `fixed`, `invalid`, `wontfix`, `out_of_scope` or `known_public` |
| `duplicate_of`, `duplicate_of_ref` | The vulnerability a `duplicate` was merged into |
| `case_id`, `case_ref` | Its case |
| `cve_id` | Its CVE, once one is assigned |
| `severity_band` | Akrites' assessment of its severity: `none`, `low`, `medium`, `high` or `critical` |
| `software`, `ecosystem`, `purl`, `versions` | What it affects, as Akrites now reads it |
| `created_at`, `updated_at` | When it was recorded, and last changed |

### The case object

| Field | |
|---|---|
| `case_id`, `case_ref` | The case, and its short handle |
| `status` | `new`, `assigned`, `upstream_waiting`, `upstream_already_fixed`, `upstream_wont_fix`, `upstream_fixed` or `closed` |
| `tlp` | Its [Traffic Light Protocol 2.0](https://www.first.org/tlp/) label: `CLEAR`, `GREEN`, `AMBER`, `AMBER+STRICT` or `RED` |
| `tier` | How far it has been disclosed: `T0` to Akrites only, then `T1` reviewers, `T2` affected organizations, `T3` upstream, `T4` coordinated partners, and `T5` the public |
| `disclosure_deadline` | When the embargo ends, once one is set |
| `maintainer_contacted` | Whether Akrites has contacted the upstream maintainer |
| `maintainer_responsive` | `unknown`, `responsive` or `unresponsive` |
| `created_at`, `updated_at` | When it was opened, and last changed |

### VEX

`vex` is a [CISA VEX](https://www.cisa.gov/sites/default/files/publications/VEX_Status_Justification_Jun22.pdf)
status for the versions your report named: `status`, and at most one of
`action_statement` and `impact_statement`.

| `vuln.status` | `case.status` | `vex.status` | Statement |
|---|---|---|---|
| `triage` | any | `under_investigation` | |
| `confirmed` | none, `new`, `assigned`, `upstream_waiting` or `closed` | `affected` | `action_statement`: `under coordinated disclosure; no fix is available yet` |
| `confirmed` | `upstream_fixed` or `upstream_already_fixed` | `affected` | `action_statement`: `fixed upstream; update to a fixed release` |
| `confirmed` | `upstream_wont_fix` | `affected` | `action_statement`: `upstream will not fix` |
| `closed`, `resolution` `fixed` | | `affected` | `action_statement`: `fixed upstream; update to a fixed release` |
| `closed`, `resolution` `invalid` | | `not_affected` | `impact_statement`: `SIRT found no vulnerability` |
| `closed`, `resolution` `wontfix` | | `affected` | `action_statement`: `no fix is planned` |
| `closed`, `resolution` `known_public` | | `affected` | `action_statement`: `already public` |
| `closed`, `resolution` `out_of_scope` | | no `vex` | |
| `duplicate` | | no `vex` | |

The statements are a fixed list, and their text won't change, so you can switch on them.

`vex.status` is never `fixed`: the versions you reported stay `affected` after an upstream
fix, with an action statement to update. There is no `justification` either, since a
justification names a condition of the product that Akrites doesn't record.
`not_affected` carries an `impact_statement` instead.

---

## Vulnerabilities and cases

Your organization sees the vulnerabilities its submissions are on, the ones those were
merged into, and every vulnerability of a case Akrites has attached your organization to
as affected, once that case reaches `T2`. It sees each case it's attached to once that
case reaches `T2`, and each case that holds a vulnerability it sees.

The lists, and a case's `vulns`, hold plain [vuln](#the-vuln-object) and
[case](#the-case-object) objects.

### A vulnerability

`GET /v1/vulns/{vuln_id}` is the [vuln object](#the-vuln-object), plus:

| Field | |
|---|---|
| `case`, `vex` | As on a [submission](#where-a-submission-stands): those of the vulnerability itself, or of the one it was merged into |
| `submissions` | Your organization's [submissions](#the-submission-object) on it, or on a vulnerability merged into it, newest first. Each names the vulnerability it's on in `vuln_id` |

A duplicate keeps its own `case_id`, where it was worked, so after a merge it can differ
from `case.case_id`. A duplicate merged into a vulnerability you don't see has no
`duplicate_of`, `duplicate_of_ref` or `vex`, and its `case` is its own.

### A case

`GET /v1/cases/{case_id}` is the [case object](#the-case-object), plus `vulns`: those of
its vulnerabilities your organization sees, newest first.

---

## Tokens

`GET /v1/tokens/` lists every token your organization holds, revoked and expired ones
included, newest first. It isn't paged and takes no parameters. A token's secret is never
shown.

```json
{
  "tokens": [
    {
      "token_id": "k7zq2m4x",
      "name": "ci",
      "created_at": "2026-11-30T17:04:11Z",
      "expires_at": "2027-11-30T17:04:11Z",
      "last_used_at": "2026-11-30T18:12:40Z"
    }
  ],
  "count": 1
}
```

| Field | |
|---|---|
| `token_id` | The token's id: the part of `tap_v1_…` between `tap_v1_` and the next `_` |
| `name` | The name Akrites gave it when issuing it |
| `created_at`, `expires_at` | When it was issued, and when it stops working |
| `last_used_at` | When it was last presented, to within an hour. Absent if never |
| `revoked_at` | When it was revoked. Absent unless it has been |

`DELETE /v1/tokens/{token_id}` revokes a token, which must be the one presented:

| | |
|---|---|
| The presented token's id | `200` with the token, as listed, carrying its `revoked_at` |
| Another of your organization's tokens | `403`. To revoke it, present it, or ask Akrites SIRT |
| Any other id | `404` |

A revoked token is refused with `401` from then on, here and at the
[intake API](tap-intake-api-specification.md).

---

## Errors

Errors are [RFC 9457](https://datatracker.ietf.org/doc/html/rfc9457) problem documents,
served as `application/problem+json`, all of type `about:blank`. `detail` is prose for
humans and may be reworded.

| Status | Meaning |
|---|---|
| `400` | A missing or malformed [paging](#paging) parameter, or conflicting `Authorization` headers. |
| `401` | Missing, unrecognized, expired or revoked [organization API token](#organization-api-token), or one of a disabled organization; the response does not say which. |
| `403` | Revoking one of your organization's tokens other than the one presented. |
| `404` | A receipt or `external_id` your organization has not filed, a vulnerability or case it doesn't see, a token it doesn't hold, or an unknown path. |
| `405` | Wrong method for the path; `Allow` names the right one. Answered only to a valid token. |
| `503` | Unavailable. Honor `Retry-After` and retry. |
