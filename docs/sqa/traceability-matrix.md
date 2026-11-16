# Traceability Matrix

## Metadata
| Key | Value |
| --- | --- |
| ID | TM-001 |
| CrossReference | [BC-001], [PP-001], [MIL-005] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-12 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added RC-014 (MIL-004 code review) | [9f3d01a] |
| 2026-11-12 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added RC-015 (published wiki checked) | [7cadbcb] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Updated for the baseline milestone MIL-005: added the domain education of the changed documents, the milestone MIL-005, the wiki and the review records RC-016 to RC-019; filled the concern coverage from the Go/No-Go criteria of the milestones; reviewed in autonomous mode, not independent | [fddbb3c] |

---

## Purpose

Tracks backward/forward links between artifact instances so that the Business Case's
cross-artifact traceability success criterion is measurable. A row is added or
updated whenever an artifact instance is created or reviewed.

## Traceability Table

| Artifact Instance | Type | Language | Domain | Upstream (Backward Link) | Downstream (Forward Link) | Last Reviewed (RC-ID) |
| --- | --- | --- | --- | --- | --- | --- |
| [BC-001] | BC | en | education | - | [SA-001], [PP-001], [MIL-005] | [RC-016], [RC-001] |
| [SA-001] | SA | en | it | [BC-001] | [PP-001] | [RC-002] |
| [PP-001] | PP | en | education | [BC-001], [SA-001] | [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005] | [RC-017], [RC-003] |
| [MIL-001] | MIL | en | it | [BC-001], [PP-001] | [ADR-0001] | [RC-004], [RC-009] |
| [MIL-002] | MIL | en | it | [BC-001], [PP-001] | - | [RC-005], [RC-010] |
| [MIL-003] | MIL | en | it | [BC-001], [PP-001] | - | [RC-006], [RC-011] |
| [MIL-004] | MIL | en | it | [BC-001], [PP-001] | [MIL-005] | [RC-007], [RC-012], [RC-013], [RC-014], [RC-015] |
| [ADR-0001] | ADR | - | - | [BC-001] | [MIL-001] | [RC-008] |
| [MIL-005] | MIL | en | education | [PP-001], [BC-001], [MIL-004] | - | [RC-018] |
| Wiki (`docs/wiki/`) | Wiki | en, da, ms | education | [MIL-004], [MIL-005] | - | [RC-019], [RC-015], [RC-013] |

## Concern Coverage

| Concern (CN-ID) | Views that answer it | Decisions (ADR) | Quality check (TP) | Status |
| --- | --- | --- | --- | --- |
| CN-001 | [MIL-002] (Go/No-Go criteria 2 to 5), [MIL-003] (criteria 1 to 6) | - | The tests under `tests/` | Covered |
| CN-002 | [PP-001] (one branch and one pull request per phase), [BC-001] (Constraints) | - | - | Covered |
| CN-003 | [MIL-002], [MIL-003] (the functions and their tests keep the assignment's names) | - | The tests under `tests/` | Covered |
| CN-004 | [MIL-001] (criteria 1 and 2), [MIL-004] (criterion 1) | - | The tests under `tests/` | Covered |
| CN-005 | [MIL-001] (criteria 3 and 4) | - | - | Covered |
| CN-006 | [BC-001] (success criterion 3), [MIL-001] (criterion 1) | - | - | Covered |
| CN-007 | [MIL-004] (criteria 3, 4, 7 and 8) | - | - | Covered |

## Open Inconsistencies

| # | Views | Inconsistency | Found in (RC-ID) | Status | Resolved in |
| --- | --- | --- | --- | --- | --- |
| - | - | none found | - | Closed | - |

## Coverage Notes

- In Upstream, `-` means foundational; in Downstream, `-` means nothing is built on it yet.
- The concerns CN-001 to CN-007 are those of [SA-001]; the project has no architecture description or test plan document, so they are answered by the Go/No-Go criteria of the milestones and by the tests under `tests/`.
- Code is traced through its milestone: [RC-009], [RC-010], [RC-011] and [RC-014] review the code of MIL-001 to MIL-004, and [RC-012] reviews the plan change of MIL-004. The wiki records are [RC-013], [RC-015] and [RC-019].
- The wiki (`docs/wiki/`) is documentation, not an artifact with an ID or a Language and Domain row. The domain of [BC-001], [PP-001], [MIL-005] and the wiki is `education` since [MIL-005]; the other documents keep the domain `it` they were accepted with (see the Open Issues of [PP-001]). [MIL-005] changes no source, test, notebook, data, image or wiki page; its only change of a wiki file is the removed comment line at the top of `_Sidebar.md`.
- The project has one ADR ([ADR-0001]) and no `AD`, `TP` or view.

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[MIL-001]: ../milestones/mil-001-foundation.md
[MIL-002]: ../milestones/mil-002-data-preparation.md
[MIL-003]: ../milestones/mil-003-charts.md
[MIL-004]: ../milestones/mil-004-docs-and-wiki.md
[RC-001]: ./reviews/rc-001-business-case.md
[RC-002]: ./reviews/rc-002-stakeholder-analysis.md
[RC-003]: ./reviews/rc-003-project-plan.md
[RC-004]: ./reviews/rc-004-mil-001-foundation.md
[RC-005]: ./reviews/rc-005-mil-002-data-preparation.md
[RC-006]: ./reviews/rc-006-mil-003-charts.md
[RC-007]: ./reviews/rc-007-mil-004-docs-and-wiki.md
[RC-008]: ./reviews/rc-008-adr-0001-pandas-in-infrastructure.md
[RC-009]: ./reviews/rc-009-mil-001-code.md
[ADR-0001]: ../adr/adr-0001-pandas-in-infrastructure.md
[RC-010]: ./reviews/rc-010-mil-002-code.md
[RC-011]: ./reviews/rc-011-mil-003-code.md
[RC-012]: ./reviews/rc-012-mil-004-delta.md
[RC-013]: ./reviews/rc-013-wiki.md
[RC-014]: ./reviews/rc-014-mil-004-code.md
[9f3d01a]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/commit/9f3d01a24a1a649e8b2d62518ae24f589cd61731
[RC-015]: ./reviews/rc-015-wiki-published.md
[7cadbcb]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/commit/7cadbcbf536d589aec461aaab5af8b236ba599df
[MIL-005]: ../milestones/mil-005-framework-baseline.md
[RC-016]: ./reviews/rc-016-business-case-baseline.md
[RC-017]: ./reviews/rc-017-project-plan-baseline.md
[RC-018]: ./reviews/rc-018-milestone-005.md
[RC-019]: ./reviews/rc-019-wiki-baseline.md
[fddbb3c]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/commit/fddbb3c54d19c73db0de9f780ecce3ab182a3bfe
