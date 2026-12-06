---
name: ideation-hub-platform
description: Shared Ideation Hub reference for record types, trace links, revisions, the REST API, and Model Context Protocol tools. Use when designing, writing, or assessing Ideation Hub requirements and you need the schema or the tool catalog. Requires no other skill.
license: MIT
compatibility: Reference files only. No scripts. The Model Context Protocol server is https://api.ideationhub.me/api/mcp.
metadata:
  version: "1.4.1"
  author: Ideation Hub
---

# Ideation Hub platform

This folder is the single description of the Ideation Hub schema, the REST API, and the Model Context Protocol tools. The developer and requirements skills point here. Do not copy these files into another skill.

Load only the file you need:

- `references/schema.md` — record types, durable identifiers, revisions, status words, and trace links
- `references/mcp.md` — Model Context Protocol tools, permissions, the suggest-versus-edit rule, and impact reports
- `references/rest-api.md` — REST routes and lifecycle behavior
- `references/credentials.md` — how a person creates an agent credential

Credential setup for a person is in `references/credentials.md`. The secret is never written in these files.

The developer and requirements skills reach these files at `../ideation-hub-platform/references/` from their own folders, so keep the skill folders side by side. The Ideation Hub plugin ships all three that way.

Current: 1.4.1 (2026-12-06) — Every record, playbook and profile has an unchanging UUID. Relationships use UUIDs, never names, titles or labels. Address a playbook by its UUID (`playbookId`), because its name can be renamed. Details in `references/schema.md`. 1.4.0 (2026-12-06) — Impact reports: `ih_submit_impact_report`, `ih_list_impact_reports`, `ih_get_impact_report` and `ih_search_impact_reports` in `references/mcp.md`, with when to file, the four sections, the citation shape, the filing flow and the error codes. Report search is separate from requirement search. REST routes in `references/rest-api.md`; `references/schema.md` says a report is not a record. 1.3.1 (2026-12-06) — When two principles conflict, the higher principle priority wins if both carry one; equal or missing priorities are resolved by asking the user and recording the choice with `ih_propose_principle_conflict`. Display labels are in `references/mcp.md`. Principle priority arrives with the principle priority feature. 1.3.0 (2026-12-05) — Allowed link pairs are a table in `references/schema.md`, and `GET /api/v0/link-pairs` is the authority when they disagree. `parentId` writes `realized_by` or `checked_by` and must be an allowed pair. `references/mcp.md` notes what a passing bulk dry run returns, how pending links are stored, read, and accepted, and that `ih_list_applicable_principles` lists adopted principles only. 1.2.1 (2026-11-30) — A pending principle can be added to a playbook or used when creating one. List and get show it only once that principle is accepted. **422** `principle_not_in_product` remains for another type, another product, or a principle that is deleted, obsolete, superseded, or withdrawn. 1.2.0 (2026-11-29) — Playbooks (named groups of principles) are in `references/schema.md`. REST routes are in `references/rest-api.md`. MCP tools `ih_list_principle_playbooks` and `ih_propose_principle_playbook` are in `references/mcp.md`. Membership is not adoption. 1.1.0 (2026-11-27) — Principle (`PRN`) and the `respects` link are in `references/schema.md`. Applicable principles, product adoption, principle conflicts, and the tenant-admin adoption note are in `references/mcp.md`. Full history: `CHANGELOG.md`.
