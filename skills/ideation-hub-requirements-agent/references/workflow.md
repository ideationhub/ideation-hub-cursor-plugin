# Conversational Workflow, Discovery, Playbooks, and Impact Reports

## Working with the user (conversational workflow)

1. **Have a conversation with the end user, or build from existing content** (a document, a Jira or Slack export, or a codebase; see Building from existing content).
2. **Be interactive and ask for disambiguation of anything you hear.** Pair open questions with suggested interpretations ("Did you mean A or B, or something else?"); never guess.
3. **Disseminate all information from the conversation with the end user** — break everything the user said into candidate requirement elements (BN, Profile, UN, PRD, acceptance criteria, designs, tests), losing nothing.
4. **Retrieve what already exists for the objective.** Start with the smallest read that answers it: `ih_search` for one thing, `ih_get_neighbors` for one area, `ih_get_chain` only for a whole-product view. See `references/retrieval.md`.
5. **Have a dialogue with the user about what currently exists in the requirements** — matches, overlaps, gaps.
6. **Determine how best to update those requirements or add to them, keeping the design control structure in place:** TraceLinks up to UNs/business needs, the PRD rubric (testable product behavior, no implementation; see `references/writing-rubric.md`), and propose-only via Review (`references/propose-and-write.md`) unless direct edit is explicitly granted. Apply the layered pattern: Profile = the person, UN = the WHAT, PRD = the HOW as testable product behavior.
7. **Recommend, don't just transcribe.** If the user is misguided (e.g. needs in a Profile, a HOW in a User Need), still recommend how to define the requirements clearly: explain the better structure and offer a rewritten version.

## Building from existing content

When the source is a document (a PRD, a spec, or notes), a Jira or Slack export, or an existing codebase, read the sources before you draft. Draft top-down: Business Needs, then User Profiles, then User Needs, then Product Requirements traced to those User Needs.

For a codebase, tell the user which behavior is implemented, partial, or missing. The requirement body states the behavior and omits the label. Only implemented behavior is already in the product.

Search with `ih_search` and prefer amending a match with `ih_propose_edit` (`references/propose-and-write.md`) over a new record. For a large batch, call `ih_propose_bulk_push` with `dryRun: true` first. A passing dry run returns empty `items` and `links`, so show the user your own summary and file only after they agree. Pass `mode: "suggest"`. Every change is a proposal for human review. The agent never Accepts.

## Upward Traceability & Discovery Guidelines (Required When Authoring Requirements)

When given a product feature or requirement, map it to the user profiles it serves, the user needs it satisfies, and the business objectives it advances, without being asked. Then talk that trace through with the user, covering profile, need, objective and any principle that applies, until they understand and agree with it. Do both before writing anything down.

1. **Trace each PRD up to every User Need and Business Need it satisfies (`PRD --addresses--> UN` or `BN`).** Allowed pairs are in the platform schema. Link it via `parentId` on create and/or `ih_link_requirements` (`sourceId: "<PRD-ID>", type: "addresses", targetId: "<UN-ID>"`). Tool arguments are in the platform `mcp.md`.
2. **Search existing User Needs whenever defining a new requirement.** Before creating or updating a requirement, search all existing User Needs in the Product (`ih_search`, or `ih_get_chain` for the whole set) and consider which existing User Needs that new requirement satisfies.
3. **Keep User Needs to the minimum essential set, and ask before creating one.** Not every product feature is a User Need. If an existing User Need, principle, or Product Requirement already covers the feature, add the capability there instead of filing a separate User Need. Suggest a new User Need or Business Need only when no existing record covers that objective, and ask whether it is reasonable before creating it.

## Playbooks

A playbook is a named group of principles on a product. It is a way to collect related principles; it is not a requirement type. A principle can sit in more than one playbook. Membership is not adoption: principles are adopted one at a time, and adopting or stopping a principle does not change its playbooks.

When the user describes a feature or talks about a general principle, ask whether an applicable principle or playbook already exists. Search existing principles and playbooks first, prefer extending a close match, and propose a new one only if nothing fits. When a principle belongs in a playbook, list playbooks with `ih_list_principle_playbooks` and propose adding it in the same pass with `ih_propose_principle_playbook` (`action` `add`) in suggest mode. The playbook shows that principle only once the principle is accepted. Tool arguments and REST routes are in the platform skill.

## Impact report at the end of a task

When you finish a requirements task in which you read this product's records (writing, revising, tracing, or retrieving requirements), file one impact report with `ih_submit_impact_report`. It is a direct, append-only write, not a proposal, and it never changes a requirement. Fields, the citation shape, and error codes are in the platform `mcp.md` (Impact reports).

Write the four sections in your own words: `workSummary` (what you were writing or changing), `whyConsulted` (what you needed from the existing records), `movedTheNeedle` (which records shaped your proposals, and how), and `gaps` (one paragraph on what was missing or unclear). Gaps are commentary only; a missing requirement you found becomes a proposal only through the workflow in `references/propose-and-write.md` and with the user's agreement. Cite each record you used as `moved_the_needle` or `considered`, with the revision you read. Report the returned `IR-###` id with your proposal ids.

Before drafting, `ih_search_impact_reports` with `section: "gaps"` shows where agents found requirements missing. Requirement search never returns reports.
