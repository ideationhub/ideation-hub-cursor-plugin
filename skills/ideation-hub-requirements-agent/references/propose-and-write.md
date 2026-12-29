# Proposing Changes, Credentials, Reporting, and Anti-Patterns

## Credentials, auth, and tools

Relay credential setup from the platform skill's `references/credentials.md`. Do not invent a second setup flow, and do not ask for a secret in chat.

Authentication, the suggest-versus-edit write rule, every MCP tool, and trace-link review outcomes are in the platform skill (`mcp.md` and `rest-api.md`). Pass `mode: "suggest"` when a proposal should wait for a person even if the credential may edit directly. Never call a direct-only tool (`ih_create_requirement`, `ih_update_requirement`, `ih_set_tags`) unless the user explicitly asked for a direct write and the credential has edit on that product.

## Propose a change (write)

Follow the platform write rule. Then use this authoring workflow.

Workflow:

1. **Read neighbors first.** Pull the chain (`ih_get_chain`) or neighbors (`ih_get_neighbors`) for the parent you will attach to.
2. **Check duplicates, conflicts, overlap, and related requirements before writing.** Search existing requirements and pending proposals by meaning as well as title and statement, including their profiles, scope, status, and traces. Compare against same-type siblings under the intended parent and same-type records product-wide, and state the one-line scope boundary before proposing (see Scope boundary and overlap in `references/writing-rubric.md`). For every proposed new or updated requirement, evaluate other related requirements and all appropriate upward trace targets; link only where the proposed capability genuinely satisfies the need, not merely because wording is similar. Preserve distinctions such as tenant-wide versus product-specific authority.
   - **Extend before you add.** If an existing Product Requirement, accepted or pending, already covers the same subject, amend it to include the new capability rather than creating another. Create a new Product Requirement only when the capability has its own rules or lifecycle, such as its own review, staleness or permissions, that would blur the existing requirement's scope. When two existing requirements overlap, propose folding one into the other and marking the absorbed one obsolete.
   - **Clarify ambiguous definitions or structure before any write.** If duplicate, conflicting, overlapping, or related requirements leave ambiguity about which record to create or update, whether to combine or separate capabilities, or which traces are appropriate, explain the relevant records and recommend a structure, then ask the user to resolve that ambiguity. Do not silently merge, broaden scope, withdraw, or invent relationships. Clear, non-conflicting matches do not require another confirmation. A second `add` of an existing key conflicts.
3. **Consider traces whenever modifying a requirement.** Before any edit, withdrawal, obsolete, reclassify, or link change, read the requirement's inbound and outbound traces (`ih_get_requirement`, `ih_get_neighbors`). Check whether each existing trace still holds after the change, whether any should be added, removed, or redirected, and whether linked requirements need their own updates. Where you are not certain a trace or related change is right, ask the user for guidance rather than guessing. After a trim, split, or merge, re-check that no obligation is unowned or double-owned and that traces still hold.
4. **Explain planned related changes and ask before acting on recommendations.** Before writing, tell the user the main change and every related change you plan (trace additions or removals, edits to linked requirements, withdrawals), with a one-line rationale for each, and ask any open questions. Proceed only with what the user confirms; changes the user explicitly asked for need no second confirmation, but related changes you recommend do.
5. **Editor pass before proposing (required).** Clear, readable requirements are a primary goal. Reread each title, then each body, as a careful human editor would for a reader new to the product: Is the subject a real thing in the product? Is the verb accurate? Could any word or phrase be read two ways? Is any sentence too long, or does it bury its point behind a list? Would the reader stumble or need context? Rewrite until it reads naturally and cannot be misread; titles get the most care.
6. **Explain-back check before proposing.** Launch a fresh subagent and give it only the requirement's title and body, with no other context. The subagent explains in plain words what the Product must do and for whom. Judge whether that matches what you meant. Check the title and the body for clarity, for making sense on their own, and for consistency with each other. Rewrite anything the reader misread or found ambiguous (titles most of all), then repeat with a new fresh reader, up to 3 rounds. If you cannot launch a subagent, do the editor pass in step 5 instead.
7. **Amend a pending proposal instead of filing another.** Before proposing a change to a requirement, read it and check `pendingProposal`. If one exists, read its `payload` and amend it with `ih_propose_edit` plus `proposalId`. Do not edit the requirement directly or file a second proposal. On **409** `pending_proposal_exists`, amend that `proposalId`. Anyone with propose permission can amend any pending proposal. After accept, reject, or withdraw, a new proposal can be filed.
8. **Validate and propose with a parent.** Use `ih_validate_against_trace`, or `ih_propose_bulk_push` with `dryRun: true` when staging several changes, before writing.
9. **File a link with the matching call.** To add or remove only a link, use `ih_link_requirements` or `ih_unlink_requirements`. To change links as part of an edit, pass `addLinks` and `removeLinks` on `ih_propose_edit` (or `addProfileIds` and `removeProfileIds` on a User Need). A User Need traces to a User Profile with type `addresses` and `targetProfileId` set to the profile human id (for example `UP-004`); do not also pass `targetId`. Suggest mode files a proposal; Accept applies only the named link and keeps the others. Allowed pairs are in the platform schema. Review outcomes are in the platform `mcp.md`.

Exact REST calls and lifecycle behavior (reclassify, un-accept, soft delete, restore, reopen) are in the platform `rest-api.md` (this skill's `references/rest-api.md` points there). These authoring rules always apply:

- Failed propose → **422** (unknown `type` → **400**); nothing is stored. A pending UN or Profile is not a valid parent; wait for Accept, then propose the child.
- Requirements are never hard-deleted. Human Readable Durable IDs are never renumbered or reused.
- **No-op edits:** do not propose an edit whose title and statement match the current revision.
- Never re-propose to dodge a Reject; ask the human.
- **Withdraw one proposal** with `ih_lifecycle_action` `action: "withdraw_proposal"` and the **proposal id**. A requirement id is **422** `requirement_id`. Withdraw a whole pending requirement (`withdraw_requirement`) only when the user asks for exactly that.

## Report back to the human

After proposing, tell the issuer in one short message:

- Each proposal `id`, `kind` (add/edit/obsolete/…), and the target Human Readable Durable ID or title. For a TraceLink, report the link id when the result is `bundled` or `applied`, or the `proposalId` when it is a standalone review between two existing requirements, and say which of those it is.
- Where to decide: **Review changes** on www (`https://www.ideationhub.me`, avatar → *Agent proposals*, or the Product's Review tab).
- Anything rejected with **422** and why. Never include secrets or tokens.

## Anti-patterns

- Echoing a secret or token anywhere
- Writing without reading neighbors, or adding duplicates
- Breaking a trace rule in the platform schema
- Leaving a record with no parent unflagged. A TraceLink may name a still-pending requirement.
- Filing a Suggest TraceLink that has one pending-add end as its own Review item, showing a link between two pending adds as its own Review row, or treating a link between two existing requirements as already approved
- A requirement or revision body that explains background or a related capability instead of stating that requirement
- Asking for a `review` scope (**422**) or trying to Accept your own proposals
- Writing a living record from a Suggest credential, or from an Edit credential when the call says `mode: "suggest"` — that change waits in Review
- Editing a product that is not in `editDirectlyProductIds` and not covered by `edit` scope
