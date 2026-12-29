# Write protocol

How a credential turns a write into a proposal or a living change, the tool arguments, the proposal outcomes (`bundled`, `proposed`, `applied`), and the error codes are defined once in the platform skill. Do not restate them.

- `../../ideation-hub-platform/references/mcp.md` — tools and the write rule
- `../../ideation-hub-platform/references/rest-api.md` — the same operations over REST
- `../../ideation-hub-requirements-agent/SKILL.md` — authoring workflow, when a requirement's wording must change

This file is the extra rule for design writes. Implementation state is recorded directly, as `SKILL.md` and `implementation.md` describe, not as a proposal.

## Rule: always suggest

Pass `mode: "suggest"` on every design write (`ih_propose_requirement`, `ih_propose_edit`, `ih_propose_bulk_push`, `ih_link_requirements`, `ih_unlink_requirements`, `ih_lifecycle_action`). Use `mode: "edit"` only when the user, in this conversation, explicitly asks for a direct write to a named product, and `directEdit` is true for it. Repeat back what will change before doing it. Do not file an Implementation (IMPL) or a test record as a proposal while implementing.

Never call `ih_create_requirement`, `ih_update_requirement` or `ih_set_tags`.

Never author or edit a Business Need, User Need, Product Requirement, or a test's acceptance wording. Hand that to the requirements skill.

## Sequence for every design write

1. **Read.** `ih_get_requirement` on each record you will change, and on each link target. Note `revision`, `status`, `tags` and `pendingProposal`.
2. **Plan.** List each change: new record, edit, link add or remove, lifecycle action. Give a one-line reason and the justifying IDs for each.
3. **Confirm.** Show the plan. Changes the user explicitly asked for need no second confirmation. Changes you recommend, and every change to an accepted record, need the user's yes.
4. **Dry run.** For new records, call `ih_propose_bulk_push` with `dryRun: true`, `mode: "suggest"` and the same items and links you will file. A dry run stores nothing. It does **not** check link direction or allowed pairs; check both yourself against `GET /api/v0/link-pairs` (`traceability.md`). A passing dry run returns empty `items` and `links`, so the plan you show the user is your own list of records and links, not the server's reply. For a large push, keep the payload in a file and send the same file for the dry run and the real push, and split pushes above about 50 records by container. Single-record edits can use `ih_validate_against_trace` with `proposedPayload`.
5. **File.** Repeat the call without `dryRun`, with `mode: "suggest"`. For edits, use `ih_propose_edit` with `mode: "suggest"` and `expectedRevision`.
6. **Report.** For each result: proposal `id`, kind (add, edit, link, obsolete…), reserved human ID or target ID, link outcome, and the `reviewUrl`. Say that a person must Accept on www.ideationhub.me (avatar → Agent proposals, or the product's Review tab).

On 409 or 422, follow the platform `mcp.md`: amend the pending proposal, re-read after an `expectedRevision` mismatch, and do not retry an unchanged call. On 403, say which permission is missing and stop that write. Never work around it with another tool.

## Bulk push shape

```json
{
  "mode": "suggest",
  "dryRun": true,
  "items": [
    {"ref": "ctx", "type": "SD", "title": "System context: ShopTrack", "statement": "…", "tags": ["arch.context"], "parentId": "PRD-003"},
    {"ref": "api", "type": "CD", "title": "Shopping list API", "statement": "…", "tags": ["arch.interface"], "parentId": "ctx"}
  ],
  "links": [
    {"sourceId": "PRD-004", "type": "realized_by", "targetId": "ctx"}
  ]
}
```

- `parentId` on an SD, UXD, CD or IMPL writes `parent realized_by item`, as the platform schema states. Use `parentId` for the first justifying link, and `links` for the rest. Never list the same link twice. Never use a CD as the parent of a CD or an SD as the parent of an SD; send `refined_by` in `links`.
- The real push returns item results in the order sent. Map each `ref` to its `reservedHumanId` by position, and keep that map for the report and for later links.
- `ref` values let later items and links name earlier items in the same call.
- A real (non-dry) write requires `statement` on every item.
- Titles must be unique within a type in the product.

`tags` on an edit replaces the whole list. The tag format is in the platform schema. Send the full list, or omit `tags` to leave it unchanged.

## Retiring records

Follow the platform `mcp.md` and `rest-api.md` for `obsolete`, `withdraw_proposal`, and `withdraw_requirement`. Requirements are never hard-deleted, and human IDs are never reused.

There is no supersede action. To replace a decision, file the new decision SD, move links with `addLinks`/`removeLinks`, and propose `obsolete` on the old one after the user confirms.

To withdraw your own pending proposal, use `withdraw_proposal` with the **proposal id**. Use `withdraw_requirement` only when the user asks for exactly that. Never re-propose to get around a Reject. Ask the user.

## Direct writes that are not proposals

At handoff, call `ih_record_development_phase_event` with `phase: "design_ready"` for each in-scope Product Requirement, with `evidenceUrl` set to the design's Review URL or record URL if you have one. The tool is in the platform `mcp.md`. This use of it is a direct, append-only write; it is not requirement content, and retries with the same arguments return the same event. It requires `status:write` (legacy `delivery:write` also accepted). On 403, tell the user: "This credential cannot record development-phase events (it lacks status:write), so 'design ready' was not recorded." Then continue. Do not try other tools or credentials.

Confirmation reviews and status assessments are also direct writes. They are not design writes and they are not proposals. The calls are in the platform `mcp.md`. While implementing, record implementation completeness on each Product Requirement you work on with `ih_record_status_assessment`, as `implementation.md` describes. When you commit, push, or merge, update development status for each Product Requirement in that change, including `pushed_to_git`, `merged_to_main`, and a status assessment, as `implementation.md` describes. When you build or change a verification test, set that test's implementation status the same way (`implementationCompleteness` only; do not pass `testCoverage`). After you run tests, record each run with `ih_record_test_runs` (`status:write`), as `implementation.md` describes. Never edit run results by hand. When assessing, and after shipping, how to judge is `assessment.md` only. Status assessments require `status:write`, and that permission never changes a title, body, or trace link. On 403, tell the user which permission is missing and continue. Do not try other tools or credentials.

## What this skill will and will not do

Permission and outcome meanings are in the platform `mcp.md`. This is the behavior of this skill:

| Action | What this skill does |
| --- | --- |
| Read, search, validate, dry run | allowed |
| New SD/CD/UXD, or a design test link | proposal (`mode: "suggest"`) |
| IMPL record for existing code, when documenting as built (`as-built.md`) | proposal (`mode: "suggest"`) |
| Implementation completeness on a Product Requirement | direct, with `ih_record_status_assessment` as `implementation.md` describes; 403 without `status:write` |
| Implementation completeness on a verification test | direct, with `ih_record_status_assessment` (`implementationCompleteness` only) as `implementation.md` describes; 403 without `status:write` |
| Test run results | direct, with `ih_record_test_runs` as `implementation.md` describes; 403 without `status:write` (legacy `delivery:write` also accepted); never edit run results by hand |
| Change a pending design | amend its proposal |
| Change an accepted design | edit proposal, after confirmation; direct only on an explicit request |
| Change a requirement (BN/UN/PRD) or a test's wording | not done here; hand it to the requirements skill |
| Obsolete, withdraw, reclassify a design | proposal, after confirmation |
| `design_ready` event | direct; 403 without `status:write` (legacy `delivery:write` also accepted) |
| Confirmation review or status assessment | direct, as `assessment.md` describes; 403 without `status:write`; never changes title, body, or links |
| Accept or Reject | never |
