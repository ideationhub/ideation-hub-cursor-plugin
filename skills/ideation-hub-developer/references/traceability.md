# Traceability for designs

Ideation Hub's trace links are the only traceability store. Never keep a separate trace table, spreadsheet or file as the authority.

Link type names, stored direction, allowed pairs, revision pins, and how to file a link are defined once in the platform skill. From this file:

- `../../ideation-hub-platform/references/schema.md`
- `../../ideation-hub-platform/references/mcp.md`
- `../../ideation-hub-platform/references/rest-api.md`

This skill does not create `addresses` or `respects` links. During design, a missing or wrong User Need link is proposed through the requirements skill's authoring workflow (`implementation.md`), not written here. During implementation, flag it to the user and continue; do not propose the link. A Principle (`PRN`) is the broadest record. `respects` runs from a requirement to a Principle and is shown the other way as Respected by. Applicable principles are `ih_list_applicable_principles` in the platform catalog. Tenant-wide adoption is done by a human tenant admin in the web app, not through MCP.

Check direction yourself before every link, using the platform schema. Never create a link the table below does not allow, and never file a pair that the server's list (`GET /api/v0/link-pairs`) lacks. Read that list once per session. Rows marked ¹ below arrive with the server release that brings the catalog to 40 rows; until the list shows them, use the fallback in the last column.

## Design links this skill creates

| Meaning | Link (source → target) | Fallback until the server lists it |
| --- | --- | --- |
| A design delivers a requirement (including an NFR) | `PRD realized_by SD`, `PRD realized_by UXD` | — |
| A container or decision details the context | `SD refined_by SD` | — |
| A decision shapes a container | `SD(decision) refined_by SD` | — |
| A decision shapes a component | `SD(decision) refined_by CD` ¹ | `SD(decision) realized_by CD` |
| A component belongs to a system or container | `SD realized_by CD` | — |
| A sub-component, interface or data model details a component | `CD refined_by CD` | — |
| An implementation delivers a component | `CD realized_by IMPL` | — |
| An implementation delivers a system or screen with no CD | `SD realized_by IMPL` ¹, `UXD realized_by IMPL` ¹ | Add a CD, or `PRD realized_by IMPL` from the requirement it delivers |

A Product Requirement never links directly to a CD. When you file an IMPL while documenting existing code (`as-built.md`), file it as a proposal like any other design record. When this skill is asked to implement, record implementation state as `SKILL.md` (Implementation) describes, not by filing an IMPL proposal.

<!-- Test-link rule: the single place this skill states it. Change only this line if the rule changes. -->
**Test links:** a design is verified by `SD checked_by VER` ¹, `UXD checked_by VER` ¹, `CD checked_by VER` ¹, `IMPL checked_by VER` ¹ or `CD checked_by UT` ¹; an implementation by `IMPL checked_by UT`. Until the server lists a ¹ pair, link the Verification Test from the Product Requirement it verifies (`PRD checked_by VER`) and the Unit Test from the implementation (`IMPL checked_by UT`). Validation Tests (VT) check User Needs, so a design is never `checked_by` a VT.

## Filing a design link

File the link the way the platform schema and `mcp.md` describe (`parentId`, `links` on a bulk push, `addLinks` / `removeLinks`, or `ih_link_requirements` / `ih_unlink_requirements`), with `mode: "suggest"`. `parentId` on an SD, UXD, CD, or IMPL writes `parent realized_by` the new record, so never pass a CD as the parent of a CD or an SD as the parent of an SD; send `refined_by` in `links` instead. Do not also put the `parentId` link in `links`. A bulk dry run checks neither direction nor allowed pairs. Check both yourself.

## Revision pins

Revision pins and staleness are defined in the platform schema. Use them to find designs affected by a requirement change.

## Checks you run (Phase E and after any change)

Run these from Ideation Hub data (`ih_get_chain` with `includePending: false` for accepted state, and again with `includePending: true` for the state including your proposals). Report each result as **verified**, because it comes straight from data.

1. **Coverage:** every in-scope PRD (including NFRs) has at least one outbound `realized_by` to an SD, UXD or IMPL. List the PRDs with none.
2. **Justification:** every SD, UXD, CD and IMPL has at least one inbound `realized_by` or `refined_by` from a PRD or a broader design. A link between two pending records is hidden until both are accepted, so a new record whose only inbound link is such a link looks orphaned; check your own push results and report it as "linked by proposal", not as an orphan. List real orphans. An orphan is either justified (add the missing link) or unnecessary (propose `obsolete` after the user confirms).
3. **Direction:** every link touching a design matches the table above. List violations.
4. **Staleness:** every link touching a design pins the current revision of both ends. List stale links with old and new revision.
5. **Open items:** every design record still tagged `arch.assumption` or `arch.open-question`.
6. **NFR response:** every in-scope PRD tagged `NFR` is `realized_by` at least one design record whose body states the response. A Principle is a `PRN`, not a tag on a PRD. This skill does not author a Principle and does not create a `respects` link.
7. **Verification:** in-scope PRDs and CDs with no `checked_by` link. Report as a gap; tests are authored through the requirements skill.

## Impact analysis

When a requirement changes (new revision, obsolete or withdrawn):

1. `ih_get_neighbors` from it, `direction: "down"`, `depth: 3`.
2. For each design reached, read the link pin. A pin older than the current revision means the design was reviewed against old text.
3. Compare the old and new requirement revisions (`revisions[]` on `ih_get_requirement`) and decide per design: no change needed, body change, or structural change.
4. Tell the user the list, with your proposed change for each. File changes as proposals after they agree.
5. If a design stays valid unchanged, say so; the link pin stays as is until someone re-links it at the new revision (pass `targetRevision` on `ih_link_requirements` only if the user asks to re-pin).

When a design decision changes, walk its outbound `refined_by` links the same way.

## Never

- Never invent a link to make coverage look complete.
- Never link a design to a pending requirement without labelling it a proposal.
- Never remove a link without saying why and getting agreement; removal is a proposal too.
