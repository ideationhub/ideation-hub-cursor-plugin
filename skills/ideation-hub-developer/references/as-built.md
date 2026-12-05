# Document an existing system (as built)

Use this file when the user asks you to document, reverse-engineer, or record the design of software that already exists. The code is the evidence. The design records describe what is built, not what you would build, and they link only to requirements the code actually delivers.

The record templates, tags, and titles are `design-elements.md`. Link direction and allowed pairs are the platform schema, checked against `GET /api/v0/link-pairs`. The write sequence is `write-protocol.md`. This file adds only what differs for an existing system.

## Rules that differ from a new design

- **Describing the existing stack is a fact, not a recommendation.** Name the language, framework, store, and hosting the code uses, and say where you saw it. The rule against recommending a technology still holds for anything you propose to change.
- **Link only what the code delivers.** A Product Requirement gets a `realized_by` link only when you found the behaviour in code. Leave unbuilt requirements unlinked, and list them in your report.
- **Built behaviour with no requirement is a requirement gap.** List it in your report. Do not invent a link to a requirement that says something else. If the user wants requirements for it, use the requirements skill's workflow.
- **Accepted means `proposed` or `approved`.** Both are accepted, living records (platform schema, Status). Do not report `proposed` requirements as drafts.
- **Tag every record `as-built`**, alongside the `arch.*` tag, so a reader can tell documentation of existing code from a forward design.

## Steps

1. **Agree the scope and the commit.** Ask which repositories and which product. Record the commit you read (`git rev-parse HEAD`); every record cites it.
2. **Read the product.** List products and check `directEdit`. Read the requirement chain once, written to a file when it is large (`ih_get_chain` has no type filter). Read the allowed pairs. Read applicable principles; if none are listed, read the Principle records and ask the user which apply.
3. **Survey the code.** For a large codebase, survey in parallel by area: request handling and security, the core domain, integrations and agents, the user interface, and deployment and tests. For each area, capture responsibilities, main behaviours, entry points, data, external systems, tests, and risks, with file paths.
4. **Map code to requirements.** For each Product Requirement, decide built, partly built, or not built, from the code. Note built behaviour that no requirement covers.
5. **Draft records** at the proportionality rung the code already has:
   - one context SD, one SD per deployable or separately released unit, and decision SDs for hard-to-reverse choices the code embodies;
   - one CD per component with its own responsibility, plus interface and data CDs where another component or an agent needs to read them alone;
   - one UXD per main screen or flow;
   - one IMPL per component, naming the code location, the main classes or modules, and the tests (template in `design-elements.md`).
6. **Link them.** Each Product Requirement the code delivers is `realized_by` the container SD, decision SD, or UXD that delivers it. A Product Requirement never links to a CD directly. Containers and decisions refine the context SD. Components hang under their container (`SD realized_by CD`); interfaces and data models refine their component (`CD refined_by CD`); implementations realize their component (`CD realized_by IMPL`).
7. **Dry run, then file** as `write-protocol.md` describes. A passing dry run returns nothing, so show your own plan. For more than about 50 records, split the push by container so each call stays readable and a failure is easy to locate.
8. **Validate** with `validation.md`. Records whose only inbound link is pending look orphaned in the accepted view; read with `includePending: true` and report them as "linked by proposal", not as orphans.
9. **Report.** Give the record ids by kind, the requirements linked and not linked, the requirement gaps, the open questions written into the records, and the order in which to accept (parents before children, so links between two new records are written).

## What not to do

- Do not record status assessments or development-phase events as part of documenting. Offer them; record them only when the user asks, following `assessment.md`.
- Do not change code, and do not change a requirement to fit the code. Report the difference.
- Do not copy secrets, tokens, or environment values into a record. Name the setting instead.
