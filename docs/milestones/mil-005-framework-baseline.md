# MIL-005 Framework baseline

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-005 |
| CrossReference | [BC-001], [PP-001], [MIL-004] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version; accepted with the Go verdict of the review record (autonomous, not independent) | [fddbb3c] |

---

## Purpose

This gate decides whether the project has the baseline of the framework: the adopted framework release, the README in the framework template with an appendix that lists only the documents of the repository, licence and project URL metadata, the editor settings of the baseline, the environment template of the framework, a traceability matrix that follows the new documents, a passing test suite, an updated plan and reviewed documents, merged to the default branch with a green build. The wiki in English, Danish and Bahasa Malaysia already has the language line first on every page; this gate checks it again against the current checklist and makes one change: it removes the comment line at the top of the sidebar, so that the sidebar starts with its title as the checklist requires. The work is delivered on the branch `mil-005-framework-baseline` and one pull request. It changes no behaviour of the program, the notebook or the data.

## Deliverable

A merged pull request that holds: the updated Business Case, Project Plan, Traceability Matrix and Artifact Registry, this milestone and the review records of the changed documents and of the wiki; the README without the private framework files in its appendix; `pyproject.toml` with the licence file, the author, the project URLs and a build requirement that reads the licence expression; `.editorconfig` and `.env.example` of the framework baseline; the framework release adopted by the project; and `docs/wiki/_Sidebar.md` without its first comment line. The program (`src/`), the tests (`tests/`), the notebook (`notebooks/`), the data (`data/`), the screenshots (`docs/images/`) and the wiki pages do not change.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | BC-001, PP-001 and MIL-005 each have an `Accepted` Version History row and a review record with the verdict `Go`, and the wiki has a review record (`Go-with-conditions` while its criterion 14 waits for the published wiki) | Verdicts as stated | Any missing or `No-Go` |
| 2 | `python -m pytest` runs offline (69 tests, the notebook is executed by one of them) and `git diff origin/main --stat -- src tests notebooks data docs/images` lists no file | Exit code 0 and an empty diff | Any failure or any change |
| 3 | The notebook still runs top to bottom offline with the package installed (`python -m nbconvert --to notebook --execute notebooks/google_trends.ipynb --output-dir <a folder outside the repository>`, so the notebook file is not rewritten) | Exit code 0 | Any error |
| 4 | `docs/wiki/` has `_Sidebar.md` and the fourteen English pages (Home, Getting-Started, Step-1 to Step-11 and Summary) in en, da and ms (42 pages), directly in the folder, each page starting with the language line, and the sidebar starts with the title in bold, has one list of the English pages and the Languages section last; the published wiki is the same as the folder after the merge | 42 pages, the sidebar and the same content on the host | A page or language missing, a subfolder, a sidebar of another shape, a page without the language line first or a difference on the host |
| 5 | `framework/scripts/check-readme.sh`, `check-languages.sh`, `check-qc-tags.sh` and `check-editorconfig.sh` run, and the OpenGrep check of the pull request reports no finding | Exit code 0, 0 findings | Any failure or finding |
| 6 | `pyproject.toml` keeps the licence expression `AGPL-3.0-or-later`, has `license-files`, sets the author and the project URLs for the repository, the documentation and the issue tracker, and requires a setuptools version that reads the licence expression | All set | Any missing |
| 7 | `.env.example` is tracked and holds empty placeholders only (the program reads no environment variable); `git ls-files .env` is empty | Present, no real value, nothing listed | Missing, a real value present, `.env` tracked |
| 8 | `docs/sqa/traceability-matrix.md` lists every document of the project, the milestones MIL-001 to MIL-005 and the wiki included, with its upstream and downstream links and its last review | One row per document | A document missing |
| 9 | All CI checks of the pull request | Green | Red or pending |
| 10 | The pull request carries one `Closes #N` line per task of this milestone | Every issue is closed after the merge | An issue stays open |

## Dependencies

| Depends on | Reason |
| --- | --- |
| [MIL-004] accepted | Baselines the finished program, its tests, its notebook, its README, its screenshots and its wiki |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| Objectives 1 to 5 | Criteria 2 and 3 (the behaviour is unchanged, its tests pass and the notebook runs) |
| Objective 6 | Criteria 1, 4, 5, 6, 7, 8 and 10 (documents, wiki, README, metadata, environment template, traceability matrix and issues) |
| Success criterion 8 | Criteria 1, 2, 3, 4, 5 and 9 |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S01 (AI as stand-in, autonomous mode, not independent) |

## Target Date

2026-11-23: one week after the start, as the Business Case constraint for this milestone requires.

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Adopt the framework release | Move the `framework/` submodule to the newest release, track `.gitmodules` (lowercase repository URL), install the skills and hooks, add the framework baseline `.editorconfig` and bring `.env.example` to the framework's template, so the project follows the same rules as the other projects of the portfolio. | No | BC-001 objective 6 |
| 2 | Update and review the planning documents | Add this milestone to the Business Case and Project Plan, update the Traceability Matrix, set the domain of the changed documents and of the registry to education, name the PlantUML server in the Artifact Registry, link the earlier milestones on the git host and review each changed document against its QC checklist, so the plan-first gate is met. | No | BC-001 objective 6 |
| 3 | Check the wiki against the current checklist | Compare the sidebar and the 42 pages with the wiki checklist of the adopted framework release, remove the comment line that stands before the title in the sidebar, read the published wiki back from the host and add a review record for the wiki. | No | BC-001 objectives 4 and 6 |
| 4 | Bring the README to the framework template | Keep the text of the README, describe the framework files in the overview, name the licence expression, and give the appendix only the documents that are in the repository, so the README is complete and checkable. | No | BC-001 objectives 3, 4 and 6 |
| 5 | Complete the package metadata | Add `license-files`, the author and the repository, documentation and issue tracker URLs to `pyproject.toml`, and raise the build requirement to the setuptools version that reads a licence expression, so package tools can read them. | No | BC-001 objective 6 |

---

[BC-001]: ../business-case.md
[PP-001]: ../project-plan.md
[MIL-004]: ./mil-004-docs-and-wiki.md
[fddbb3c]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/075-google-trends-data/commit/fddbb3c54d19c73db0de9f780ecce3ab182a3bfe
