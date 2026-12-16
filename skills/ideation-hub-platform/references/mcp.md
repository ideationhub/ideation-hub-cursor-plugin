# MCP tools

Canonical catalog of the Ideation Hub MCP server. Tool arguments, permissions, and the suggest-versus-edit rule live here. The requirements skill says when to author a record. The developer skill says when to design, implement, or assess. Neither plugin repeats this catalog.

## Endpoint and auth

Streamable HTTP JSON-RPC at `POST https://api.ideationhub.me/api/mcp` (also `/api/v0/mcp` and `/mcp`). No SSE. `GET` returns server metadata.

Preferred headers: `X-IH-Client-Id: ${IH_CLIENT_ID}` and `X-IH-Client-Secret: ${IH_CLIENT_SECRET}`. The plugin `mcp.json` sends those headers. A bearer token from `POST /api/oauth/token` also works. Token request and errors: `rest-api.md`.

`initialize` returns protocol `2025-03-26` (or `2024-11-05` when requested), server `ideation-hub-mcp`. `tools/list` and `tools/call` require an agent credential. Omit `productId` to use the credential's current product. A product outside the grant is **403**. `ih_list_products` returns only granted products.

Never paste, echo, log, or print the client secret or an access token.

## Permissions

| Permission | Effect |
| --- | --- |
| `read` | Read and search. |
| Suggest (`propose`) | Writes land in the issuer's Review queue until a human Accepts. `suggest` and `propose` are the same permission. |
| Edit (`editDirectlyProductIds` or an `edit` scope) | A write without `mode: "suggest"` or `"propose"` changes the living record. Pass `mode: "suggest"` to queue a proposal anyway. |
| `delivery:write` | Append a development-phase event. Direct. Not a proposal. |
| `status:write` | Record a confirmation review or a status assessment. Direct. Never edits a title, a body, or a trace link. |

`review` is not a scope. Agents cannot Accept or Reject (**403**). Missing permission is **403**. Do not work around a 403 with another tool or credential.

**Write rule.** If the credential has direct edit on the target product and the call does not pass `mode: "suggest"` or `"propose"`, the change is applied to the living record and audited with the agent client id and the issuer user id, except that a direct edit while a proposal is pending is **409** `pending_proposal_exists`. Amend that proposal instead. Otherwise the call is a pending proposal (`proposalId`, `reservedHumanId`, `status: "pending"`, `reviewUrl`) on the issuer's Review queue. A trace link with exactly one pending-add end is stored with that requirement instead of a standalone proposal (`outcome: "bundled"`). Both ends existing: `outcome: "proposed"`. Direct edit: `outcome: "applied"`. Two pending adds stay one pending proposal and are hidden from standalone Review until both ends are approved. `mode: "edit"` without direct edit is **403**.

The developer skill always passes `mode: "suggest"` on design and implementation writes unless the user, in that conversation, explicitly asks for a direct write. That is a plugin rule on top of this mechanism.

### Trace link review

A Suggest link is a real trace-link row in a pending state. Live reads, the chain, validation, and coverage leave it out. `ih_get_chain`, `ih_get_requirement`, and `GET /api/trace-links` return it, marked pending with the proposal that carries it, only when you pass `includePending: true`.

- **Link from a pending add:** carried by that requirement's proposal (`outcome: "bundled"`, `bundledWith` is its Human Readable Durable ID) and shown on its Review card. Accepting the requirement accepts the links where it is the **source**, unless the reviewer accepts it without them (`includeUpstreamLinks: false`), which moves each link to its own Review item. Reject or withdraw of the add closes them. A requirement with only a pending edit counts as existing.
- **Link into a pending add, or between existing requirements:** its own Review item (`outcome: "proposed"`, `proposalId`). Accepting the record at the target end never accepts it. While either end is still a pending add, accepting the link is **409** `ends_pending`, so accept the records first, then the links.
- Removing a pending link closes the row outright; the proposal that carried it reflects that. Removing a live link: Suggest files a removal proposal; direct edit soft-removes it.
- Direct edit writes the row (`outcome: "applied"`). Read-only is **403**.

Soft delete is a proposal for Suggest, and applies immediately when that credential has direct edit.

## Tools

| Tool | Permission | What it does |
| --- | --- | --- |
| `ih_list_products` | read | `{folderId?}`. Granted products (`directEdit` per product) and visible folders |
| `ih_get_chain` | read | `{productId?, includePending?, includeObsolete?, tag?, tags?}`. Profiles, requirements, and links. `includePending` keeps unapproved rows. `includeObsolete` defaults to true; pass false for living records. Optional `tag` or `tags` (AND, case-insensitive). There is no type filter, and a whole product with full revisions can be hundreds of kilobytes: narrow by tag, or have your client write the result to a file and read it selectively |
| `ih_search` | read | `{query, types?, status?, includePending?, tag?, tags?, limit?, cursor?, productId?}`. Hybrid meaning and keyword search across requirements, profiles, PRD sections, verification specs, evidence, and pending proposals. Returns each match with its best passage, `score`, and `matchReason`. An exact human id ranks first |
| `ih_search_requirements` | read | `{query, types?, status?, productId?, limit?, tag?, tags?}`. Keyword listing by human id, title, and body. Not meaning-based. Tag filters are AND. `query` must not be empty (**422** `query is required`); to list every record of a type, use `ih_get_chain` and filter, or `ih_search` with `types` |
| `ih_get_requirement` | read | `{id, productId?}`. Human id (`PRD-001`) or UUID, revision, design fields, tags, inbound and outbound links, `pendingProposal` (null or the one pending add or edit, including `payload` and `canAmend`), `pendingProposalIds` |
| `ih_get_neighbors` | read | `{id, direction?: up\|down\|both, depth?, includePending?, includeObsolete?, productId?}`. `depth` defaults to 1. Pending neighbors are kept and obsolete ones dropped unless you pass otherwise |
| `ih_validate_against_trace` | read | `{id?, proposedPayload?, productId?}`. Duplicate title, missing profile or parent, orphan. Does not write |
| `ih_list_review_queue` | read | `{status?, source?: all\|agent\|human\|mine, type?, productId?, tag?, tags?}`. Each item's tags merge the payload and the target requirement |
| `ih_list_sections` | read | PRD sections in order, with summaries |
| `ih_propose_requirement` | suggest or edit | `{type, statement, title?, profileNameOrId?, parentId?, mockupUrl?, repoPath?, prUrl?, commitSha?, implementedAt?, testPath?, lastResult?, tags?, mode?, productId?}`. Add BN/UN/PRD/PRN/SD/UXD/CD/IMPL/VT/VER/UT. A User Need needs `profileNameOrId`: the profile uuid or its exact name, not its `UP-` id. A Product Requirement needs a User Need `parentId`. `implementedAt` can be set only on create; `ih_propose_edit` has no such field |
| `ih_propose_edit` | suggest or edit | `{id, title?, statement?, expectedRevision?, proposalId?, mockupUrl?, repoPath?, prUrl?, commitSha?, testPath?, lastResult?, tags?, addLinks?, removeLinks?, addProfileIds?, removeProfileIds?, mode?, productId?}`. Revise. Amends the one pending add or edit on that requirement in place (`amended: true`, same `proposalId`). `addLinks` and `removeLinks` are arrays of `{type, targetId \| targetProfileId}`. On a User Need, `addProfileIds` and `removeProfileIds` are shorthand. Link changes apply with the edit at Accept. A conflict then is **409** `link_conflict` or `duplicate_link`. **409** `pending_proposal_exists` or `ambiguous_proposal`: amend or pass that `proposalId`. `expectedRevision` mismatch is **409**. A no-op is **422** |
| `ih_propose_bulk_push` | suggest or edit | `{items, links?, dryRun?, mode?, productId?}`. `dryRun` does not persist or consume human ids. It checks types, required fields, duplicate titles, and that parents and link ends exist. It does not check link direction or allowed pairs. A dry run that passes returns `items: []` and `links: []`; it does not echo planned ids or outcomes, so show the user your own plan. A dry run that fails returns the first problem as **422**. A real push returns one result per item, in the order sent (`reservedHumanId`, `proposalId`), and one per link (`outcome`); map each `ref` to its id by that order. A dry run does not check `profileNameOrId`, so a bad profile fails only the real push (422, nothing stored). `links` take `targetId` only; add a User Need's further profiles afterwards with `ih_link_requirements` and `targetProfileId`. A link from a new item comes back `bundled` with that item; a link into a new item from an existing record comes back `proposed` as its own Review item. Both are pending rows, read with `includePending: true` |
| `ih_propose_profile` | suggest or edit | `{action: add\|edit, id?, name, roleIntent, mode?, productId?}` |
| `ih_create_requirement` / `ih_update_requirement` | edit only | Direct aliases. Optional `tags`. Suggest-only is **403** |
| `ih_set_tags` | edit only | `{id, tags, productId?}`. Replaces tags. Does not create a revision. Suggest-only is **403** |
| `ih_link_requirements` | suggest or edit | `{sourceId, type: addresses\|respects\|realized_by\|checked_by\|refined_by, targetId?, targetProfileId?, productId?}`. Pass exactly one of `targetId` or `targetProfileId`. A User Need to User Profile link uses type `addresses` and `targetProfileId` only. `respects` runs from a requirement to a principle: the source is the requirement and the target is the principle. The inverse is shown as Respected by. Outcomes: `applied`, `bundled` (`bundledWith`), or `proposed` (`proposalId`). Read `outcome`: a `bundled` result can also carry `applied: true`, which means the link was stored with the pending record, not that it is live. **422** `link_pair_not_allowed`, `profile_not_in_product`, or `link_target`. **409** `duplicate_link`. Proposing the same pending link again returns the existing proposal |
| `ih_unlink_requirements` | suggest or edit | `{linkId?, sourceId?, type?, targetId?, targetProfileId?, productId?}`. Soft-remove by `linkId` or source + type + target. To remove a User Need to User Profile link, pass `targetProfileId` instead of `targetId`. Reject or withdraw leaves the link |
| `ih_lifecycle_action` | suggest or edit | `{id, action, targetType?, reason?, mode?, productId?}`. Actions: `withdraw_proposal` (proposal id only), `withdraw_requirement`, `reopen_proposal` (withdrawn add-link at version 1), `reopen_requirement` (edit), `obsolete`, `delete_draft`, `reclassify` |
| `ih_restore_draft_title` | suggest | Title-only repair of the caller's pending add. Does not change the proposal |
| `ih_create_section` | suggest or edit | Add a PRD section |
| `ih_rename_section` | suggest or edit | Rename or nest a PRD section |
| `ih_delete_section` | suggest or edit | Delete a PRD section. Requirements in it become unassigned |
| `ih_reorder_sections` | suggest or edit | Reorder all PRD sections |
| `ih_set_section_summary` | suggest or edit | Set a PRD section summary |
| `ih_assign_sections` | suggest or edit | Place many PRDs into sections in one change |
| `ih_list_applicable_principles` | read | `{productId?}`. Principles that apply to this product. See below |
| `ih_propose_principle_adoption` | suggest or edit | `{principleId, action: adopt\|stop, mode?, productId?}`. Adopt or stop on this product. See below |
| `ih_list_principle_conflicts` | read | `{unresolved?, productId?}`. Conflicts for this product and the tenant. See below |
| `ih_propose_principle_conflict` | suggest or edit | `{principleA, principleB, priorityPrincipleId?, reason?, mode?, productId?}`. See below |
| `ih_list_principle_playbooks` | read | `{productId?}`. Named playbooks on this product and the accepted principles each holds. A pending member is left off until it is accepted. See below |
| `ih_propose_principle_playbook` | suggest or edit | `{action: create\|rename\|delete\|add\|remove, name?, playbookId?, principleIds?, principleId?, mode?, productId?}`. See below |
| `ih_record_development_phase_event` | delivery:write | `{requirement, phase, sourceId?, requester?, evidenceUrl?, occurredAt?, productId?}`. Append one development-phase event. Direct, not a proposal. The developer skill records `phase: "design_ready"` at handoff, then `implementation_started` and `implementation_complete` while implementing. When that work is committed, pushed, or merged to main, it records `pushed_to_git`, `merged_to_main`, and a status assessment. It records `deploy_completed` when production deployment completes |
| `ih_get_revision_status` | read | `{id, productId?}`. Per revision: derived completeness and coverage, the latest assessment or null, and `differs`, `completenessDiffers`, `coverageDiffers`, `completenessComment`, `coverageComment`. REST: `GET /api/requirements/{id}/revision-status` |
| `ih_record_confirmation_review` | status:write | See below. Direct. Do not pass `mode` |
| `ih_record_status_assessment` | status:write | See below. Direct. Do not pass `mode` |
| `ih_subscribe_requirement_status` | read | `{id, revisionAccepted?, deploymentCompleted?, statusChanged?, productId?}`. Ask to be notified about one Product Requirement. Sending the same subscription again updates the flags. Notices stay in an inbox. There is no outbound webhook |
| `ih_list_requirement_notifications` | read | Inbox for this credential, newest first |
| `ih_submit_impact_report` | read + suggest | `{workSummary, whyConsulted, movedTheNeedle, gaps, citations?, sessionKey?, idempotencyKey?, productId?}`. File one impact report at the end of a task. Direct and append-only: never a proposal, never in Review, never changes a requirement. See Impact reports below |
| `ih_list_impact_reports` | read | `{agent?, sessionKey?, citedId?, citedType?, since?, until?, includeHidden?, order?, cursor?, limit?, productId?}`. Reports newest first; `order: "asc"` for a session, oldest first |
| `ih_get_impact_report` | read | `{id, productId?}`. One report by UUID or `IR-###`, with every citation, the revision read and the current revision |
| `ih_search_impact_reports` | read | `{query, section?, agent?, since?, until?, cursor?, limit?, productId?}`. The only search over report text. `ih_search` and `ih_search_requirements` never return reports |

Section tools are listed with the purpose the product documents. If `tools/list` shows a more specific argument schema for a section tool, use that schema. Do not invent arguments.

How to retrieve a small slice versus a whole product is the requirements skill's `references/retrieval.md`. How to judge implementation and test coverage is the developer skill's `references/assessment.md`. Those files use the tools above. They do not redefine them.

## Impact reports

An impact report is a short retrospective an agent files when it finishes a task. It says how the product's requirements, principles, User Needs, User Profiles and playbooks affected the work. Reports feed the product's Impact dashboard, the "Cited by agents" list on each cited record, and the hotness of requirements and principles. A report is not a requirement: it has its own id (`IR-001`, `IR-002`, …), never enters Review, and never changes a requirement or a trace link.

### When to file

File one report when you finish a task in which you read this product's records: a design, an implementation, an assessment, or a requirements change. Use one report per task, not one per tool call. Skip it when you read nothing from the product. Grouping several tasks into one session is what `sessionKey` is for.

### Fields

| Field | Required | What to write |
| --- | --- | --- |
| `workSummary` | yes | What you were building or designing, in one or two sentences |
| `whyConsulted` | yes | What you were trying to achieve when you consulted the requirements and principles |
| `movedTheNeedle` | yes | Which records guided your decisions, and how. Cite each one in `citations` |
| `gaps` | yes | One paragraph on where requirements or principles were missing or insufficient. Commentary only: it does not create or change a requirement. Write "None found." when that is true |
| `citations` | no | The records you used. At most 200 |
| `sessionKey` | no | A stable key for your working session, so a reader can open every report from it in order. At most 200 characters |
| `idempotencyKey` | no | A key unique to this filing. A retry with the same credential and key returns the first report (`replayed: true`) instead of a duplicate. At most 200 characters |

The four sections are Markdown, at most 8,000 characters each. `workSummary` must not be empty. Write in your own words, and never include credentials, tokens or secrets.

### Citation shape

Each citation names exactly one record and a role:

```json
{ "targetId": "PRD-012", "role": "moved_the_needle", "revision": 3,
  "note": "Set the retry limit the client uses." }
```

- `targetId`: a requirement or principle display id (`PRD-012`, `PRN-003`) or its UUID. A User Profile is `targetProfileId` (`UP-###` or UUID); a playbook is `playbookId` (UUID).
- `role`: `moved_the_needle` when the record shaped a decision; `considered` when you read it but it did not change what you did. Cite what you considered too: it shows a reader what was checked.
- `revision`: the revision you read. Omit it to pin the current revision. Profiles and playbooks have no revisions; omit it for them.
- `note`: optional. One or two sentences on how the record affected the work. Markdown, at most 2,000 characters. Notes are searchable.

### Filing flow

1. While you work, keep a list of the records you read and the revision of each (`ih_get_requirement` returns `revision`).
2. At the end of the task, sort them into `moved_the_needle` and `considered`, and write the four sections.
3. Call `ih_submit_impact_report` once. Pass an `idempotencyKey` so a retry after a timeout does not file twice.
4. Report the returned `humanId` (for example `IR-014`) to the user.

Every citation must resolve to a living record in this product, or the whole filing fails and nothing is stored:

- **422** `citation_unresolved`: the record is not in this product, or a citation names zero or two records.
- **422** `citation_retired`: the record is deleted, obsolete, superseded or withdrawn. Cite the living record that replaced it.
- **422** `citation_revision`: that revision does not exist, or a revision was given for a profile or playbook.
- **422** `citation_role`: `role` is missing or not one of the two values.
- **422** `missing_section` or `section_too_long`: a section is absent, empty, or over 8,000 characters.

Filing needs the read and suggest (`propose`) permissions. A credential without them gets **403**; tell the user which permission is missing.

### Reading and searching reports

- `ih_list_impact_reports` filters by `agent` (credential name or id), `sessionKey`, `citedId` (a record's display id or UUID), `citedType` (a requirement type such as `principle`, or `user_profile` or `playbook`), and `since` and `until` (`yyyy-MM-dd` or ISO-8601). `limit` defaults to 20 and is at most 50; pass `nextCursor` as `cursor`. Hidden reports are left out unless `includeHidden` is true.
- `ih_get_impact_report` takes a UUID or an `IR-###` id.
- `ih_search_impact_reports` searches the work summary, the three sections and every citation note, by keyword and by meaning. `section` limits it to `work_summary`, `why_consulted`, `moved_the_needle`, `gaps` or `citation_note`. Each hit has `reportId`, `humanId`, `createdAt`, `agentName`, `section`, the matched `passage` with `highlights`, `score` (comparable only within one response) and `matchReason`. `mode` is `hybrid`, or `full_text` with a `message` when only keyword matches are available. Hidden reports are never returned.
- Report search and requirement search are separate. `ih_search` and `ih_search_requirements` never return a report, and `ih_search_impact_reports` never returns a requirement. To find recurring gaps, search reports with `section: "gaps"`.

A product owner can hide a report from the Impact list, search and hotness on www.ideationhub.me. Agents cannot hide, edit or delete a report.

## Principles

Tenant-wide adoption is done by a human tenant admin in the web app, not through MCP. `ih_propose_principle_adoption` adopts a principle on the granted product only.

### Applicable principles

`ih_list_applicable_principles`. Read.

| Argument | Value |
| --- | --- |
| `productId` | Granted product |

Principles that apply to this product. Read. Only adopted principles are listed: a principle recorded in the product but never adopted does not appear, so an empty list does not mean the product has no principles. When the list is empty or looks short, also read the product's Principle records (`ih_search` with `types: ["PRN"]`, or `ih_get_chain`) and ask the user which of them apply. Each entry is an active adoption: `principleId`, `humanId`, `title`, `statement`, `revision`, `sourceProductId`, `sourceProductName`, `source` (`product` or `tenant`), `adoptionId`, and `adoptedAt`. `source` `product` is the product that recorded the principle. `source` `tenant` means the tenant adopted it, and that entry is included for every product in the tenant. A principle adopted at both scopes is listed once, with `source` `tenant`. Title, statement, revision, and source product name are returned even when this credential cannot open the product that recorded the principle. Ended adoptions are omitted.

### Product adoption

`ih_propose_principle_adoption`. Suggest or edit.

| Argument | Value |
| --- | --- |
| `principleId` | Required. Principle human id or uuid recorded in this product |
| `action` | Required. `adopt` or `stop` |
| `mode` | `suggest`, `propose`, or `edit`. Defaults to `suggest` |
| `productId` | Granted product |

Adopt a principle on this product, or stop adopting it. `principleId` is the principle human id or uuid. `action` is `adopt` or `stop`. `mode` defaults to `suggest`. `suggest` or `propose` files one Review proposal with `targetType` `principle_adoption`: `kind` `add` for adopt, `kind` `obsolete` for stop. `mode` `edit` writes the row when this product is in `editDirectlyProductIds` or the credential has edit scope, and is **403** without that grant. Only a principle recorded in this product can be adopted; anything else is **422**. A second active adoption is **409**. Stop sets `ended_at` and keeps the row. It does not change the principle, its revisions, or its links. Stopping a tenant adoption is **403**.

### Principle conflicts

`ih_list_principle_conflicts`. Read.

| Argument | Value |
| --- | --- |
| `unresolved` | When true, only pairs that apply here and have no recorded priority |
| `productId` | Granted product |

Conflicts recorded for this product and the tenant. Read. `unresolved` true returns only pairs where both principles apply to this product, a live conflict exists at this product or the tenant, and no live row at this product or the tenant has a priority. A tenant priority resolves the pair for every product. Each entry includes the two principles, the priority when one is recorded, the reason, and scope `product` or `tenant`.

`ih_propose_principle_conflict`. Suggest or edit.

| Argument | Value |
| --- | --- |
| `principleA` | Required. Principle human id or uuid |
| `principleB` | Required. Principle human id or uuid |
| `priorityPrincipleId` | Optional. One of the two principles. Records which one takes priority |
| `reason` | Required when `priorityPrincipleId` is set. Why that principle takes priority |
| `mode` | `suggest`, `propose`, or `edit`. Defaults to `suggest` |
| `productId` | Granted product |

Mark two principles as conflicting, or record which one takes priority. `principleA` and `principleB` are human ids or uuids. They are stored in uuid order, so A,B and B,A are the same pair. `priorityPrincipleId` is optional and must be one of the pair. `reason` is required when a priority is set. `mode` defaults to `suggest`. `suggest` or `propose` files one Review proposal with `targetType` `principle_conflict`. Accept applies it. `mode` `edit` writes the row when this product is in `editDirectlyProductIds` or the credential has edit scope, and is **403** without that grant. A second live mark of the same pair is **409**.

When two principles conflict, decide which one wins as follows:

1. An already-recorded conflict priority (product or tenant) for the pair still decides that pair.
2. When both principles carry a principle priority, the higher value wins. Principle priority is 1 to 5, with no zero. Show the number with its label (for example `5 - Essential`):

| Value | Label |
| --- | --- |
| 5 | Essential (always applies) |
| 4 | Strong |
| 3 | Standard (the normal default) |
| 2 | Preferred |
| 1 | Optional |

3. If both have the same principle priority, or if one or both do not carry one, do not resolve it automatically. Ask the user who is acting (normally the product owner) which principle should win, then record that choice for the product with `ih_propose_principle_conflict`, passing `priorityPrincipleId` and a reason.

Principle priority arrives with the principle priority feature. Until then, treat principles as not carrying one and use step 3.

## Playbooks

A playbook is a named group of principles on one product. Membership is not adoption: `ih_propose_principle_adoption` still adopts or stops one principle at a time, and those calls do not change a playbook. Create and add accept a pending (`unapproved`) principle in this product. The playbook list shows that principle only after it is accepted, with no second playbook proposal. Agent credentials are typically propose-only, so pass `mode` `suggest` (the default).

### List playbooks

`ih_list_principle_playbooks`. Read.

| Argument | Value |
| --- | --- |
| `productId` | Granted product |

Named playbooks of principles on this product. Read. Each playbook has a name and the accepted principles it holds, in position order. A pending principle can already be a member and is left off this list until that principle is accepted. A principle can sit in more than one playbook. Adoption does not change a playbook. An obsoleted, superseded, withdrawn, deleted, or reclassified principle is left off the list and the playbook stays.

### Propose a playbook change

`ih_propose_principle_playbook`. Suggest or edit.

| Argument | Value |
| --- | --- |
| `action` | Required. `create`, `rename`, `delete`, `add`, or `remove` |
| `name` | Playbook name. Required for create and rename. Trimmed, at most 255 characters |
| `playbookId` | Playbook uuid. Required for rename, delete, add, and remove |
| `principleIds` | Principles for create. Uuids or PRN human ids. At least one. A pending principle in this product is allowed and stays off the list until accepted |
| `principleId` | Principle uuid or PRN human id. Required for add and remove. Add allows a pending principle in this product. It stays off the list until accepted |
| `mode` | `suggest`, `propose`, or `edit`. Defaults to `suggest` |
| `productId` | Granted product |

Create, rename, delete, or change the principles in a playbook. `mode` defaults to `suggest`. `suggest` or `propose` files one Review proposal with `targetType` `principle_playbook`. Accept applies it. `mode` `edit` writes the rows when this product is in `editDirectlyProductIds` or the credential has edit scope, and is **403** without that grant. `create` needs `name` and `principleIds` (at least one). `rename` needs `playbookId` and `name`. `delete` needs `playbookId`. `add` and `remove` need `playbookId` and `principleId`. Create and add accept a principle in this product that is not deleted, including one whose add is still pending. The playbook list shows that principle only after it is accepted, with no second playbook proposal. Another type, another product, or a principle that is deleted, obsolete, superseded, or withdrawn is **422**. A playbook holds at least one principle. Removing the last one is **422**. Delete and remove set `removed_at` and do not change the principle, its revisions, or its links. A duplicate live name is **409**. A principle already in the playbook is **409**.

## Confirmation review

`ih_record_confirmation_review`. REST: `POST /api/requirements/{id}/confirmation-reviews`.

| Argument | Value |
| --- | --- |
| `id` | Product Requirement human id or uuid |
| `revision` | Revision number |
| `recordKind` | `implementation`, `deployment_event`, or `test` |
| `recordId` | Implementation or test human id or uuid, or the deployment completed event uuid |
| `evidenceUrl` | Optional http(s) link |
| `productId` | Granted product, when you are naming one |

The same revision, record, and evidence returns the existing row. Pass `productId` when the credential can open more than one product.

## Status assessment

`ih_record_status_assessment`. REST: `POST /api/requirements/{id}/status-assessments`.

| Argument | Value |
| --- | --- |
| `id` | Product Requirement human id or uuid |
| `revision` | Revision number |
| `implementationCompleteness` | `unimplemented`, `partially_implemented`, or `fully_implemented` |
| `testCoverage` | `untested`, `partially_tested`, or `comprehensively_tested` |
| `completenessComment` | Optional |
| `coverageComment` | Optional |
| `evidenceUrl` | Optional http(s) link |
| `productId` | Granted product, when you are naming one |

An identical latest assessment for that revision returns the existing row. Say verdicts to a person in words. Pass the snake_case values to the tool. If the tool schema on the call lists different spellings, use the schema.

When to confirm, what counts as complete, and what counts as tested are PRD-180 in the developer skill. This catalog only names the calls.
