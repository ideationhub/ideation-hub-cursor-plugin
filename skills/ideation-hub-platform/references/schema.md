# Ideation Hub schema

Canonical description of record types, identifiers, revisions, statuses, trace links, and the fields those records carry. The developer and requirements skills point here. They do not keep a second copy.

**Product:** `https://www.ideationhub.me` · **API:** `https://api.ideationhub.me`

Ideation Hub is a requirements workspace built on **design controls**: a traceable chain from business intent to verified product behavior. Each record answers one question. Links show how records connect.

## Record types

- **Principle** (`PRN-NNN`) — the broadest record. *Purpose:* a rule that requirements respect. It has a title, a statement, and revisions. Adopting it on a product, or for a whole tenant, does not change the principle, its revisions, or its links. A human tenant admin adopts it for the whole tenant in the web app. There is no MCP tool for tenant-wide adoption.
- **Business Need** (`BN-NNN`) — a business objective. *Purpose:* why the business invests. *Good one:* one outcome the business wants, measurable where possible, free of solution detail. A Business Need is what the owning business must accomplish for itself (revenue, cost, compliance, strategy, or operations), not for the sake of a customer.
- **User Profile** — who the product serves. *Purpose:* anchor needs to a real role. *Good one:* a clear `name` plus a `roleIntent` saying what that role is trying to get done. It declares only the actual person (who they are, their role and context), never their needs. Those are User Needs. It is a role or type of person with a job to do, never one capability. The API identifies it by `UP-` id, UUID, or exact name.
- **User Need** (`UN-NNN`) — what a user must be able to do. *Purpose:* the user's view of value. *Good one:* a verb phrase, one objective, linked to every Profile it serves. It states WHAT the user wants to achieve, never HOW. It `addresses` the Business Needs it serves.
- **Product Requirement** (`PRD-NNN`) — WHAT the product must do. *Purpose:* a buildable, checkable commitment. It `addresses` the User Needs and Business Needs it satisfies. It does not link directly to a User Profile.
- **Design & Implementation** (`SD-NNN`, `UXD-NNN`, `CD-NNN`, `IMPL-NNN`) — System Design, UX Design (`mockupUrl`), Component Design, and Implementation (`repoPath`, `prUrl`, `commitSha`).
- **Verification & Validation Tests** (`VT-NNN`, `VER-NNN`, `UT-NNN`) — Validation Tests (check User Needs and Business Needs), Verification Tests (check Product Requirements, designs, and implementations), and Unit Tests (`testPath`, `lastResult`: `pass` | `fail` | `not_run`). `passed` and `failed` are accepted spellings of the last result.

A **playbook** is a named group of principles on one product. It is not a requirement type and has no human ID. A product can have zero or more playbooks. Each playbook has a name and lists the accepted principles it holds, in order. A pending principle can already be a member and is left off that list until it is accepted. A principle can sit in more than one playbook. A playbook holds at least one principle. Membership is not adoption: putting a principle in a playbook does not adopt it, and adopting or stopping a principle does not change its playbooks.

How to write a good title or body is the requirements skill's rubric, not this file.

## Identifiers and revisions

Every requirement has a **Human Readable Durable ID** (`PRN-`, `BN-`, `UN-`, `PRD-`, `SD-`, `UXD-`, `CD-`, `IMPL-`, `VT-`, `VER-`, `UT-` + number, sequenced per type inside a Product) plus a UUID and a revision `@n`. Human Readable Durable IDs never get renumbered or reused. A former ID still resolves; the record shows its new ID. Profiles use `UP-` ids the same way.

Every record, profile and playbook also has a UUID that never changes. A name, title or label is display text and can change, so it is never an identifier. Every relationship (trace link, playbook membership, adoption, conflict, tag application, impact citation) refers to UUIDs. A playbook has no human ID: address it by its UUID (`playbookId`), never by its name, and read the UUID from `ih_list_principle_playbooks`. A human ID or uuid is accepted as input and is resolved to the UUID before anything is stored.

A revision label such as `@3` pins a version. Cite the ID, and the revision when the exact wording matters. Requirements are never hard-deleted.

## Status

`status` tells you whether a record is accepted (`proposed` or `approved`), pending (`unapproved`), or withdrawn, obsolete, or superseded. Default reads show accepted, living records. Ask for pending or obsolete records only when the task is about them.

`proposed` and `approved` both mean **accepted and living**. Only `unapproved` means a pending add. `obsolete`, `superseded`, and `withdrawn` are retired.

## Trace links

There are five link types:

- `addresses` — the more specific record is the source: UN addresses BN; PRD addresses UN or BN; a User Need addresses a User Profile (`targetProfileId`, not `targetId`).
- `respects` — a requirement to a Principle. Shown the other way as "Respected by". The requirement is the source and the Principle is the target.
- `refined_by` — a record is refined by a more detailed one. The broader record is the source.
- `realized_by` — a requirement or design is realized by a downstream design or implementation. The broader record is the source.
- `checked_by` — shown as "Verified by". A need, requirement, design, or implementation is checked by another record, such as a test. The broader record is the source.

Walking **up** answers *why* this exists. Walking **down** answers *how* it is delivered and checked. Every trace is many-to-many, with zero or more on each side, and existing links are always preserved. A record with no upward trace is allowed. Flag it as a coverage gap. It is not by itself a defect.

### Stored direction

`addresses` runs from the more specific record to the broader one.

`respects` runs from a requirement to a Principle. The requirement is the source. The Principle is the target. The inverse is shown as "Respected by".

`realized_by`, `refined_by`, and `checked_by` run from the **broader** record to the more specific one. The broader record is the source of the stored link.

Specificity order: PRN < BN < UN < PRD = VT < SD = UXD = VER < CD < IMPL < UT. A Principle is the broadest record. The target of `realized_by`, `refined_by`, and `checked_by` must be at least as specific as the source.

The server checks direction strictly only on some paths. Check direction before every link.

### Allowed pairs

The server keeps the allowed pairs as rows and refuses any other link with **422** `link_pair_not_allowed`. The live list is `GET /api/v0/link-pairs` (also `/api/trace-link-pairs`), readable with the `read` permission. Each row has `sourceType`, `linkType`, `targetType`, and `enabled`. A disabled row keeps old links readable and blocks new ones. **When this file and that list disagree, the list wins.** Read it once per session before you file links, and do not file a pair it lacks.

The table below is the stored direction (source → target). A Business Objective is also called a Business Need.

| Source | Link | Target |
| --- | --- | --- |
| User Need | `addresses` | Business Need, User Profile (`targetProfileId`) |
| Product Requirement | `addresses` | User Need, Business Need |
| Any requirement type | `respects` | Principle |
| Business Need, User Need, Product Requirement | `refined_by` | the same type |
| Product Requirement | `realized_by` | System Design, UX Design, Implementation |
| System Design | `refined_by` | System Design, Component Design ¹ |
| UX Design | `refined_by` | UX Design |
| System Design, UX Design | `realized_by` | Component Design |
| System Design, UX Design ¹ | `realized_by` | Implementation |
| Component Design | `refined_by` | Component Design |
| Component Design | `realized_by` | Implementation |
| User Need | `checked_by` | Validation Test |
| Product Requirement | `checked_by` | Verification Test |
| System Design, UX Design, Component Design, Implementation ¹ | `checked_by` | Verification Test |
| Implementation | `checked_by` | Unit Test |
| Component Design ¹ | `checked_by` | Unit Test |
| Validation Test, Verification Test, Unit Test | `refined_by` | the same type |

¹ Added in the server release that brings the catalog to 40 rows. Until `GET /api/v0/link-pairs` lists the row, file the nearest allowed link instead: `SD realized_by CD` for `SD refined_by CD`; `SD/UXD realized_by CD` then `CD realized_by IMPL` for an implementation; `PRD checked_by VER` for a design's Verification Test; `IMPL checked_by UT` for a component's Unit Test.

**Hard rules:** a Product Requirement never links directly to a User Profile; it reaches a profile only through a User Need. A Product Requirement never links directly to a Component Design; it reaches one through a System Design or UX Design. A User Profile is never linked to a design. A design is never `checked_by` a Validation Test. Validation Tests check User Needs.

Which of these links a particular skill creates is that skill's procedure. This file is the allowed set.

### `parentId` on a new record

- A Product Requirement takes `parentId` or `unId`. Accept writes `addresses` to that User Need.
- `parentId` on an SD, UXD, CD, or IMPL writes `parent realized_by` the new record. `parentId` on a VT, VER, or UT writes `parent checked_by` the new record. The pair must be a row in the table above: a Product Requirement for an SD, UXD, or IMPL; an SD or UXD for a CD; a CD (or an SD or UXD, once allowed) for an IMPL. Never pass a CD as the parent of a CD, or an SD as the parent of an SD: `realized_by` between them is not a pair. Leave `parentId` out and send `CD refined_by CD` or `SD refined_by SD` in `links`.
- Use `parentId` for the first justifying link. Do not also send that same link in `links` (`duplicate_link`).

### Revision pins

Every link records `sourceRevision` and `targetRevision` (shown as `@n`). A link is **stale** when either record it connects now has a higher current revision than the pin. Staleness is how you find records reviewed against old text.

## Impact reports are not records

An impact report (`IR-001`, `IR-002`, …) is an agent's retrospective on how the product's records affected one task. It is not a requirement type: it has no revisions, no status words, no trace links and no Review proposal. Each of its citations points at a requirement, principle, User Profile or playbook and pins the revision the agent read. Tools and fields are in `mcp.md` (Impact reports).

## Tags and design fields

Tags are a free-form list (`tags: string[]`). Each tag is 1–32 characters from letters, numbers, spaces, and `_-./`, at most 20, trimmed and de-duplicated without regard to case. Omit `tags` to leave them unchanged. `[]` clears them. Responses always include `tags` (an empty list when there are none). `ih_set_tags` and `PUT /api/requirements/{id}/tags` replace the list without a new revision. `tags` on an edit replaces the whole list.

Design fields on UXD / IMPL / VT / VER / UT: `mockupUrl`, `repoPath`, `prUrl`, `commitSha`, `testPath`, `lastResult` (`pass`, `fail`, `not_run`). A User Need takes `profileNameOrId`.
