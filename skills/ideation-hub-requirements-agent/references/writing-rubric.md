# Writing Rules, Scope Boundary, and Classification Rubrics

## Schema and trace authoring constraints

Read `schema.md` in the platform skill before you create or link a record. It defines the types, the link types, stored direction, allowed pairs, revision pins, status words, and durable IDs. A Product Requirement never links directly to a User Profile. Flag a record with no upward trace. Do not treat that gap as a defect by itself.

**Profile capability rule (authoring):** a proposed Profile that is really one capability (for example "issues scoped agent credentials") is not a Profile. Propose that capability as a Product Requirement that traces to a User Need of an existing Profile, not to the Profile itself. A one-to-one trace needs an explicit stated reason.

## Writing rules (PRD rubric)

- **Limit each body to that requirement's purpose.** On a new requirement or a revision, include only the detail that states that requirement. Omit background and explanatory subject detail that is not needed to state it. A separate capability belongs in its own traced requirement.
  - Example of this rule, not a change to a living record: a requirement whose purpose is an optional per-project STPA layer states that per-project on/off capability. It does not enumerate what the STPA layer contains or explain STPA.
- **Plain, unambiguous sentences (every type).** A newcomer should understand each title and body on first read. Name a clear subject that exists in the product, with an accurate verb (a permission declares; it does not decide). No jargon, coined phrases, or internal shorthand (e.g. "no silent living writes"). Do not use words with more than one meaning. When drafting or revising, reread the text, check that nothing can be read more than one way, and rewrite any ambiguous term so it has the one intended meaning. Keep sentences short and state the point first; put any list after it instead of packing many items into one sentence. Run the editor pass in `references/propose-and-write.md` (step 5). Stay concise.

- **Avoid needing a relative pronoun; keep it when needed (all requirement text).** This applies to every title, body, and description, on every requirement type and on verification tests. When possible, structure each sentence so that no relative pronoun ("that", "which", "who") is necessary. When one is needed, always include it, even where casual American English would leave it out. Either way, the reader can see where each clause starts, so the sentence parses on first read. This is a choice for clarity, not a grammar correction.
  - Avoid: "Record each development phase a Product Requirement enters"
  - Prefer: "Track the development phases of Product Requirements"

- **Choose "of" or "for" by the relationship (all requirement text).** This applies to every title, body, and description, on every requirement type and on verification tests. Use "of" when one thing belongs to, is part of, or makes up the other. Use "for" when one thing exists to serve or benefit the other.
  - "of": "Track the development phases of Product Requirements" (the phases belong to each requirement); "Show the revision history of a requirement".
  - "for": "Create agent credentials for a Product" (the credentials exist to serve the Product); "Send notifications for pending reviews".

### Titles

Above all, a title must be intuitive, understandable, and high-level.

- Aim for about eight words; try to stay under ten, but there is no hard maximum.
- Do not specify details in the title; include those in the body instead.
- **Titles never name a User Profile or role** (for example "Agents …", "Product Owner can …", "Developers …"). The trace from the Product Requirement up to its User Need, and from there to the Profile, already carries who it is for. Write the title as the capability itself.
- **Titles state what the Product does**, starting with an action verb ("Show …", "Record …", "Search …"). Do not use a bare noun phrase naming a concept or metric, where words like "lead time" could read as a noun or a verb.
  - Avoid: "Lead time and its trend for each Product Requirement"
  - Prefer: "Show lead time and its trend for each Product Requirement"

### Body, Verification Tests, User Needs, and Profiles

- A PRD states only **WHAT the product must do**, concisely. A checker can pass/fail it without the linked UN.
- No who / why / role / purpose / outcome — the TraceLinks up to the UN carry that.
- No component counts, UI surfaces (pages, dialogs, controls), implementation shape, or design/engineering decisions.
- No acceptance criteria in a PRD body. Write them as functional verification test specifications linked to the PRD.
- **One verification test per definition.** Each verification test definition (VER-xxx) contains exactly one verification test, never several. If a Product Requirement needs more than one test, split them into separate definitions and trace each to the same requirement.
- **Verify only implemented, related behavior.** Tests only assert what has actually been implemented — never reference non-existent features or UI elements (for example, do not write "no duplicate preview pane" when none was built). Tests only verify relevant relationships between related requirements — never couple unrelated behaviors in a single test.
- When a verification test has more than one step, write the steps as a numbered list when they are chronological; use a bulleted list only when order does not matter, which should be rare.
- **Refer to another requirement with a Markdown link whose text is the target's human ID.** This is the one allowed form of an ID in a body. Write `[PRD-123](/products/<product uuid>/docs/<type slug>/<requirement uuid>)`. Do not use a bare ID, the target's title as the link text, or "extends PRD-…" prose. The type slug is `prd`, `user-needs`, `business-objectives`, `system-design`, `ux-design`, `component-design`, `implementation`, `validation-test`, `verification-test` or `unit-test`. Use the uuid in the address, not the human id, so the link survives renames and revisions. A web address is `[text](https://…)`. A link only lets the reader click through. The relationship itself is still recorded as a TraceLink.
- **State only what should be built (no negative requirements).** For every requirement type, state what the product should do — never define it as a negative statement about what should not be built (for example, avoid "do not show X"). User Needs open with the objective as a verb phrase ("Understand …", "Write …"), never "Ability to …", and state only one objective: what the user needs to accomplish (WHAT), not HOW it is delivered, not an action that enables it, and not what the user does not want or should not have to do. A Product Requirement that covers an enabling action traces to the User Need it serves; do not add a clause for that action in this need.
  - *Example:* Avoid: "Ability to request implementation of a requirement and understand the state of delivery of my product's features." Prefer: "Understand the state of delivery of my product's features."
- **No user-story form in User Needs.** Never write "As a <role>, I need …" or otherwise restate who the user is; the User Profile trace already carries the role, so it is redundant. State only the objective, simply, without mechanisms such as credentials, permission models, CRUD lists, or approval workflow (those belong in the PRDs beneath).
  - *Example (UN-097, 2026-11-09):* Bad: "As a Product Owner enabling agents, I need an agent with Product-scoped credentials and RBAC to Create, Read, Update, and Delete requirements on that Product via MCP, with Create/Update/Delete as proposals only." Good: "Create an account for agents to read and propose requirement changes to a product I own."
- A User Profile declares only the person (who, role, context), never their needs or one capability; see the Profile capability rule. Link each User Need to every Profile it serves. Reject a Profile proposal that fails this, and give the reason.
- **Layered pattern — apply on every create or update:** User Profiles declare only the person; User Needs declare only the WHAT (the user's objectives); Product Requirements declare the HOW, each tracing up to the User Needs it satisfies (platform schema). The PRD's "how" is the product capability that satisfies the need, stated as testable product behavior, never implementation or design.

**Bad:** "MCP server at /api/mcp with existing agent surface plus three tools." (count + implementation)  
**Good:** "Search requirement titles and bodies within one Product." (one behavior a test can check, no implementation)

## Scope boundary and overlap (rubric)

Apply before every add or edit. Breadth is fine; overlapping another same-type requirement is not.

- **Boundary.** One line: this owns [capability] under [conditions]; it does not own [adjacent]. If you cannot name the outside, ask.
- **One coherent feature.** Fields and conditions under that feature are fine. Two separately testable features are not. One owner per obligation; do not copy it into another body — trace instead.
- **Overlap.** Same-type records both claiming the same obligation. Not overlap: parent vs child, a TraceLink, or the same words for a different actor or scope.
- **Fix.** Extend before you add (`references/propose-and-write.md`, step 2): fold into the existing owner and propose the absorbed one obsolete. Otherwise narrow, split, or move the shared behavior to one owner and trace. Children of a parent partition its scope (flag gaps). A parent may be broader than any one child.
- **Ask** when overlap is partial, more than one fix is reasonable, the boundary is unclear, or traces look wrong. Never silently merge, broaden, or withdraw.

## Business Need vs User Need (rubric)

- A **Business Need** is what the business that owns the product must accomplish for itself: revenue, cost, compliance, strategy, or operations. It is not for the sake of the customer.
- Anything meant to help a customer or user is a **User Need**, linked to the relevant customer User Profiles.

Pass/fail checks when filing or reviewing:

1. **Who benefits directly?** The owning business → Business Need. A customer or user → User Need.
2. **Can you name the customer Profile it serves?** If yes, it is a User Need.
3. A Business Need statement contains no customer benefit or outcome.
4. Reviewers flag any misfiled item and re-propose it as the right type; never delete it.

Examples:

- BN-002 "Delivery speed is visible and measurable" is misfiled. As a User Need (Profile: Product Owner): "See how long my products take to build."
- BN-038 "Agent-navigable requirements via MCP and companion skill" is a User Need: external agents, and the people who run them, navigating and safely changing requirements are customers being served.
