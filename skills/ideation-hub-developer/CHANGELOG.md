# Changelog

## 0.7.1 (2026-12-15) — beta

- When the user asks you to commit, push, or merge work that implements Product Requirements, update each of those requirements' development status before you finish. Record `implementation_complete` if it is not already recorded, `pushed_to_git` when the branch is pushed, `merged_to_main` when the change merges to main, and a status assessment of the current revision. The skill description loads this skill for that request. If the hub is not connected, say which requirements were not updated. Do not invent another way to write the status.
- `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.

## 0.7.0 (2026-12-06) — beta

- New section "Impact report at the end of a task": after a design, implementation, assessment, or as-built task that read this product's records, file one `ih_submit_impact_report` with the four sections and citations (`moved_the_needle` or `considered`, each with the revision read and a note), a stable `sessionKey`, and an `idempotencyKey`. Report the `IR-###` id. Gaps are commentary only.
- Search earlier reports with `ih_search_impact_reports`; product search never returns them. Tool details are in the platform skill 1.4.0 `mcp.md`.
- `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.

## 0.6.0 (2026-12-05) — beta

- New phase I and `references/as-built.md`: document the design of an existing system from its code. Records are tagged `as-built`, describe the existing stack as fact, link only requirements the code delivers, and report built behaviour with no requirement as a gap. IMPL records for existing code are filed as proposals; `design-elements.md` has an IMPL template.
- Link rules now match the server. Read `GET /api/v0/link-pairs` once per session and file no pair it lacks. `SD refined_by CD`, `SD|UXD realized_by IMPL`, design `checked_by VER`, and `CD checked_by UT` arrive with the server release that brings the catalog to 40 rows; until then `traceability.md` gives the fallback link. A Product Requirement never links directly to a CD, so coverage counts SD, UXD, and IMPL.
- Set `implementedAt` when filing an IMPL for existing code; an edit cannot add it, and without it the Implementation never counts toward derived completeness.
- `parentId` on an SD, UXD, CD, or IMPL writes `realized_by`; never use a CD parent for a CD or an SD parent for an SD.
- A passing bulk dry run returns nothing, so show your own plan. Map push results to refs by order. Split pushes above about 50 records.
- Pending links are real rows (API change on 2026-12-05). Validation reads them with `includePending: true`, reports records joined only by a pending link as "linked by proposal", and tells the user to accept records first, then their link items.
- When `ih_list_applicable_principles` returns none, read the product's Principle records and ask which apply.
- `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.

## 0.5.5 (2026-11-29) — beta

- When you build or change a verification test, record its implementation status directly with `ih_record_status_assessment` (`unimplemented`, `partially_implemented`, or `fully_implemented` only; test coverage is rejected). Each revision keeps its own status, and a new revision starts unimplemented. Who set it and when is in `ih_get_revision_status`.
- After you run tests, record each run with `ih_record_test_runs` (`delivery:write`): a stable `runKey` (for example the CI run id plus the test id), plus the commit and an evidence link when you have them. A repeat with the same `runKey` and result does not duplicate; a different result for the same `runKey` is a conflict. Never edit run results by hand. List the history with `ih_list_test_runs`.
- `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.


## 0.5.4 (2026-11-29) — beta

- Align implementation guidance with PRD-182. Record implementation state directly with `ih_record_status_assessment` (`fully_implemented` or `partially_implemented` on the Product Requirement, plus `testCoverage` as `assessment.md` describes). Do not file an Implementation (IMPL) or a test record as a proposal while implementing. Design writes (SD, CD, UXD) stay proposals.
- A missing or conflicting upward trace no longer stops implementation: flag it to the user and continue. Do not propose a trace link or wording change during implementation. Design still flags and proposes through the requirements workflow.
- Follow every applicable Principle: those the requirement traces to (`respects`) and those adopted by the product or tenant (`ih_list_applicable_principles`). Technology choices still must not invent a language, framework, platform, cloud, or vendor; ask the human when no Principle covers that choice.
- There is no supported way to set implementation completeness on a verification test. Those records have `testPath` and `lastResult` only.
- `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.


## 0.5.3 (2026-11-28) — beta

- When you start implementing a requirement, record `phase: "implementation_started"` with `ih_record_development_phase_event` (`delivery:write`, no requester). The skill already records `implementation_complete`, `merged_to_main`, `deploy_completed`, and a status assessment after shipping.
- `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.


## 0.5.2 (2026-11-28) — beta

- While implementing, record development status on each in-scope Product Requirement with `ih_record_development_phase_event`: `implementation_complete` when the work is finished, `merged_to_main` when the pull request merges, and `deploy_completed` when production deployment completes. After shipping, record a status assessment with `ih_record_status_assessment`. There is no agent-writable phase for starting implementation; do not invent one.
- `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.

## 0.5.1 (2026-11-28) — beta

- Technology choices (language, framework, platform, cloud, or vendor) come from the product's and tenant's applicable Principles, read with `ih_list_applicable_principles`. If none apply, ask the human. This skill does not recommend a specific technology.
- Examples and references no longer prescribe a stack (for example a cross-platform codebase, a named database, or a managed provider). `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.


## 0.5.0 (2026-11-27) — beta

- A Principle is a `PRN` record, the broadest record, not a Product Requirement tagged `principle`. `respects` runs from a requirement to a Principle and is shown the other way as Respected by. This skill does not author a Principle and does not create that link. Applicable principles are read with `ih_list_applicable_principles`. Tenant-wide adoption is a human tenant admin action in the web app.
- An NFR stays a Product Requirement tagged `NFR`.
- `skills/ideation-hub-system-design/SKILL.md` metadata version tracks this release.

## 0.4.0 (2026-11-22) — beta

- This package is the Ideation Hub developer plugin. The agent skill name stays `ideation-hub-developer`, and `ideation-hub-system-design` remains a deprecated alias, so existing names still resolve.
- Schema, REST, and MCP details now live in the Ideation Hub platform plugin (`plugins/ideation-hub-platform`). This plugin points there. The requirements plugin keeps authoring rubrics only.
- Assessment procedure in `references/assessment.md` is unchanged (PRD-180).

## 0.3.0 (2026-11-22) — beta

- Before design or implementation, trace each in-scope Product Requirement up to its User Needs, then to the User Profiles and Business Needs behind them. Summarize who the user is, what they are trying to do, and why, and let that shape the work. A missing or conflicting User Need is flagged; the agent proposes a trace link or wording change and does not guess or edit the requirement. Procedure: `references/implementation.md`.
- Implementation approach in `references/implementation.md`: follow the codebase's patterns, take the smallest end-to-end slice, keep data model, API, and UI consistent, prefer reversible choices, write unit and verification tests with the change, keep pull requests small, and cite `PRD-xxx` in commits and pull requests. Implementation and test trace links are still recorded the way `SKILL.md` and `references/traceability.md` already describe.
- Schema, trace-link types, revision and status vocabulary, the MCP tool list, and REST routes are no longer restated. Those files point at `ideation-hub-requirements-agent` (`SKILL.md`, `references/retrieval.md`, `references/rest-api.md`). Design-link direction, revision pins, design `parentId`, and assessment tools stay here because that skill does not state them.
- Assessment procedure in `references/assessment.md` is unchanged (PRD-180, applying PRD-026, PRD-172, and PRD-179).
- `skills/ideation-hub-system-design/SKILL.md` remains a deprecated alias of this skill. Its metadata version tracks this release so existing installs still resolve the old name.

## 0.2.0 (2026-11-22) — beta

- Renamed the skill from `ideation-hub-system-design` to `ideation-hub-developer`. `skills/ideation-hub-system-design/SKILL.md` remains as a deprecated alias that points here, so existing installs still resolve the old name.
- Scope is system design, implementation, and assessment of implementation and test coverage status for Product Requirements.
- Assessment procedure in `references/assessment.md` (PRD-180). It applies the completeness rules in PRD-026 and the coverage rules in PRD-172, judges the current revision only, and records confirmation reviews and verdicts as PRD-179 describes (`status:write`).

## 0.1.0 (2026-11-21) — beta

- First release.
- Phases A–F (understand, first pass, collaborate, iterate, validate, handoff) as an iterative loop.
- Design artifacts mapped onto existing SD, CD and UXD records with `arch.*` tags; no server or schema changes.
- Write protocol: always `mode: "suggest"` unless the user explicitly asks for a direct write; dry-run before filing; amend the one pending proposal; `expectedRevision` on edits.
- Handoff always records the `design_ready` development-phase event per in-scope Product Requirement, and reports plainly when the credential lacks `delivery:write`.
- Test links follow Ideation Hub's rule: designs are verified by VER or UT.
- Adapters for Cursor, Claude Code, OpenAI Codex, Grok Build, Grok Bot and generic hosts.
