# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-12 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version; Go in RC-003 (autonomous, not independent) | [bc4fe74] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline gateway MIL-005 with its schedule row, scope coverage, dependency, risk and Gantt entries; filled the empty milestone column of the earlier gateways with links to their milestones on the git host; recorded the move of the end date, the domain, the open pull request #32, the prompt log, the missing workflow file and the sidebar comment in the Planning Assumptions and Open Issues; set the domain to education; reviewed in autonomous mode, not independent<br>Reviewed in RC-017: Go | [fddbb3c] |

---

## Purpose

Schedule the four phases that turn the Day 75 assignment into a tested, documented repository and, since the baseline gateway [MIL-005], a fifth gateway that brings the finished project to the baseline of the framework without changing the program. The Business Case sets no fixed deadline; the plan uses short phases of two to three days.

## Planning Assumptions

- Week 1 starts 2026-11-12; the plan ends 2026-11-22.
- Phase length: two to three days; one branch and one pull request per phase.
- No user stories exist: every task is technical (no actor goal), so the Stories column says `none`.
- S01 owns and approves every phase; the AI stands in as reviewer where a review record needs one (autonomous mode, `Mode: autonomous, not independent`).
- The baseline gateway MIL-005 starts 2026-11-16 and ends 2026-11-23, one week (source: [BC-001], Constraints). It brings the finished project to the baseline of the framework, a decision of S01. MIL-001 to MIL-004 were accepted on 2026-11-12, ahead of their planned windows; their rows keep the planned dates, so the end date of the plan moves from 2026-11-22 to 2026-11-23.
- For MIL-005 S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Constraints and Risks).
- The PO language is English; the domain is IT until [MIL-005] and education since.

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Foundation | [MIL-001] | 2026-11-12 to 2026-11-14 | 2026-11-14 | S01 | none | pyproject, .gitignore, README skeleton, repo metadata, opengrep | [Milestone 468][ms-468] |
| Data preparation | [MIL-002] | 2026-11-14 to 2026-11-16 | 2026-11-16 | S01 | none | load, clean, convert, resample functions with tests | [Milestone 469][ms-469] |
| Charts | [MIL-003] | 2026-11-16 to 2026-11-19 | 2026-11-19 | S01 | none | one chart function and PNG per lecture step | [Milestone 470][ms-470] |
| Documentation and wiki | [MIL-004] | 2026-11-19 to 2026-11-22 | 2026-11-22 | S01 | none | notebook, README screenshots, wiki en/da/ms | [Milestone 471][ms-471] |
| Framework baseline | [MIL-005] | 2026-11-16 to 2026-11-23 | 2026-11-23 | S01 | none | Branch `mil-005-framework-baseline` merged: the adopted framework release, the README, licence and project URL metadata, `.editorconfig`, `.env.example`, the traceability matrix, review records and the sidebar title line | [Milestone 596][ms-596] |

```plantuml
@startgantt
Project starts 2026-11-12
[Foundation] starts 2026-11-12 and ends 2026-11-14
[Data preparation] starts 2026-11-14 and ends 2026-11-16
[Charts] starts 2026-11-16 and ends 2026-11-19
[Documentation and wiki] starts 2026-11-19 and ends 2026-11-22
[Foundation Go/No-Go] happens 2026-11-14
[Data preparation Go/No-Go] happens 2026-11-16
[Charts Go/No-Go] happens 2026-11-19
[Documentation Go/No-Go] happens 2026-11-22
[Framework baseline] starts 2026-11-16 and ends 2026-11-23
[Framework baseline Go/No-Go] happens 2026-11-23
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| Python 3.13, venv, pyproject.toml, .gitignore, opengrep | MIL-001 |
| Loading, exploring and cleaning the CSV files; monthly resampling | MIL-002 |
| Tesla, Bitcoin, unemployment, rolling and 2020 charts | MIL-003 |
| Jupyter notebook, README, unit tests, wiki in en, da, ms | MIL-004 (tests in MIL-001 to MIL-003) |
| The baseline: framework release, README, licence and project URL metadata, editor settings, environment template, traceability matrix, review records (objective 6) | MIL-005 |

## Dependencies

```
MIL-001 → MIL-002 → MIL-003 → MIL-004 → MIL-005
```

A No-Go on a phase moves every later gateway and the end date by the rework time; S01 decides the new dates and records them in a new Version History row.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Course CSV files are unavailable | MIL-002 blocked | Ask S01 to supply or approve the download before MIL-002 |
| Token scope too narrow for topics or wiki | MIL-001 and MIL-004 blocked | Check scopes at the start of each phase and stop to report |
| Three-language wiki takes longer | MIL-004 slips | Keep pages short; English first |
| A continuous integration (CI) check fails on the pull request of MIL-005 | The merge is delayed past 2026-11-23 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 8 of [BC-001]) |

## Open Issues

- The CSV files must come from the course zip: S01 supplies them or approves the download from the course link. (Closed: the five files are in `data/` since MIL-002.)
- The `QC-PP-001` review of this plan is done by S01 accepting it in chat. (Closed: the review record is RC-003.)
- Domain: since [MIL-005] the plan, the Business Case and the baseline milestone have the domain `education`. The other documents (Stakeholder Analysis, milestones MIL-001 to MIL-004, ADR-0001 and the review records RC-001 to RC-015) keep the domain `it` they were accepted with; they are not changed by the baseline, and a change of their domain would need a new review of each. The project has no Domain Dictionary.
- The git host also has the open pull request #32 (framework submodule URL in lowercase); the baseline delivers the same change in the pull request of MIL-005, and S01 decides about #32 after the merge. The baseline does not close it.
- The prompt log `docs/ai-prompts/` is listed in `.gitignore` and not tracked (the repository is public); MIL-005 keeps its prompt log in the new session folder `session-002` there.
- The project has no workflow file of its own; the pull request of MIL-005 is checked by the shared CI checks of the git host.
- The wiki sidebar began with an HTML comment, but the wiki checklist requires the title in bold as its first element; MIL-005 removes that one comment line and changes no other wiki file. The comment said only that the sidebar is written by hand.
- The project is a Jupyter notebook backed by a small layered Python package (`src/google_trends_data`) with 69 tests; it has no server, no Dockerfile and no workflow file. The program reads no environment variable and no `.env` file, and no secret is in the repository. The baseline changes neither the program, the notebook nor the data.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-foundation.md
[MIL-002]: ./milestones/mil-002-data-preparation.md
[MIL-003]: ./milestones/mil-003-charts.md
[MIL-004]: ./milestones/mil-004-docs-and-wiki.md
[bc4fe74]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/commit/bc4fe74dfe75aeeeb4608c64d8dc3ec0b2f17d10
[MIL-005]: ./milestones/mil-005-framework-baseline.md
[ms-468]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/milestone/468
[ms-469]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/milestone/469
[ms-470]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/milestone/470
[ms-471]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/milestone/471
[ms-596]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/milestone/596
[fddbb3c]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/commit/fddbb3c54d19c73db0de9f780ecce3ab182a3bfe
