# Changelog

## 1.4.1 (2026-12-06)

- `schema.md` states the identifier rule: every record, profile and playbook has an unchanging UUID, names, titles and labels are display text and never identifiers, and every relationship refers to UUIDs. A playbook is addressed by its UUID (`playbookId`), never by its name.

## 1.4.0 (2026-12-06)

- `mcp.md` documents agent impact reports: the four tools, when to file (once per task that read this product's records), the required sections (`workSummary`, `whyConsulted`, `movedTheNeedle`, `gaps`), optional `citations`, `sessionKey` and `idempotencyKey`, the citation shape (`targetId`, `targetProfileId` or `playbookId`; `role` `moved_the_needle` or `considered`; optional `revision` and `note`), the filing flow, and the 422 codes `citation_unresolved`, `citation_retired`, `citation_revision`, `citation_role`, `missing_section` and `section_too_long`.
- Report search is its own tool, `ih_search_impact_reports`, with `section`, `agent`, `since` and `until` filters. `ih_search` and `ih_search_requirements` never return reports.
- `rest-api.md`: impact report routes, cited-by routes and hotness. `schema.md`: a report is not a record type.

## 1.3.1 (2026-12-06)

- When two principles conflict, the higher principle priority wins if both carry one (1 to 5, no zero). Equal or missing priorities are not auto-resolved: ask the user who is acting (normally the product owner) and record the choice for the product with `ih_propose_principle_conflict`. An already-recorded conflict priority still decides that pair.
- Display labels (shown as the number with its label, for example `5 - Essential`): 5 Essential (always applies), 4 Strong, 3 Standard (the normal default), 2 Preferred, 1 Optional.
- Principle priority arrives with the principle priority feature; until then, treat principles as not carrying one.

## 1.3.0 (2026-12-05)

- `schema.md` lists every allowed link pair as a table and names `GET /api/v0/link-pairs` as the authority. When this file and that list disagree, the list wins. The previous bullet list allowed pairs the server refused (Implementation → System Design or UX Design, Verification Test → designs, Unit Test → Component Design, Validation Test → Business Need).
- Eight design pairs are marked as arriving with the server release that brings the catalog to 40 rows (`SD refined_by CD`, `SD|UXD realized_by IMPL`, `SD|UXD|CD|IMPL checked_by VER`, `CD checked_by UT`), each with the nearest allowed link to file until then.
- A Product Requirement never links directly to a Component Design.
- `parentId` writes `realized_by` for SD, UXD, CD, and IMPL, and `checked_by` for VT, VER, and UT. Never use a CD parent for a CD or an SD parent for an SD; send `refined_by` in `links`.
- `mcp.md`: a passing bulk dry run returns empty `items` and `links`; a real push returns results in the order sent; `ih_search_requirements` needs a non-empty query; `ih_get_chain` has no type filter; `ih_list_applicable_principles` lists adopted principles only, so read Principle records when it is empty.
- `mcp.md` Trace link review matches the API change of 2026-12-05: a Suggest link is a pending row, read with `includePending: true`. Accepting a new record accepts its pending links where it is the source, unless the reviewer declines them. Any other link is its own Review item, and accepting it while an end is still a pending add is 409 `ends_pending`.
- `mcp.md`: a User Need's `profileNameOrId` is the profile uuid or exact name, not its `UP-` id, and a bulk dry run does not check it; bulk `links` cannot carry `targetProfileId`; `implementedAt` can be set only on create.
- `rest-api.md`: the link-pair read route.

## 1.2.1 (2026-11-30)

- A pending (`unapproved`) principle in this product can be added to a playbook or used when creating one. List and get show accepted principles only; a pending member appears once that principle is accepted, with no second playbook proposal.
- **422** `principle_not_in_product` is returned for another type, another product, or a principle that is deleted, obsolete, superseded, or withdrawn — not for a pending principle.

## 1.2.0 (2026-11-29)

- A playbook is a named group of principles on one product. It is not a requirement type. Membership is not adoption.
- REST routes under `/api/products/{productId}/principles/playbooks` list, read, create, rename, and delete playbooks, and add or remove principles.
- MCP catalog: `ih_list_principle_playbooks` and `ih_propose_principle_playbook` (`create`, `rename`, `delete`, `add`, `remove`). Mode defaults to suggest. A still-pending (unapproved) principle cannot be added.

## 1.1.0 (2026-11-27)

- Principle (`PRN-NNN`) is a record type. It is the broadest record in the specificity order.
- `respects` links a requirement to a Principle. The inverse is shown as Respected by.
- MCP catalog: `ih_list_applicable_principles`, `ih_propose_principle_adoption`, `ih_list_principle_conflicts`, and `ih_propose_principle_conflict`.
- Tenant-wide adoption is done by a human tenant admin in the web app, not through MCP.

## 1.0.0 (2026-11-22)

- First release of the platform plugin. Schema, REST API, and MCP catalog live here. The developer and requirements plugins point here.
