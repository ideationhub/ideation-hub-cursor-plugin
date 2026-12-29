# Ideation Hub

**Explicit product intent and traceable requirements for AI-first engineering teams.**

Connect Antigravity to [Ideation Hub](https://www.ideationhub.me) to read, validate, trace, and propose Principles (`PRN`), Business Needs (`BN`), User Profiles, User Needs (`UN`), Product Requirements (`PRD`), System / UX / Component Designs (`SD`, `UXD`, `CD`), Implementations (`IMPL`), and Verification / Validation / Unit Tests (`VT`, `VER`, `UT`) via MCP.

## What’s included

* **MCP server (`https://api.ideationhub.me/api/mcp`)**: Read requirement chains (`ih_get_chain`), search requirements (`ih_search_requirements`), inspect trace neighbors (`ih_get_neighbors`), validate changes (`ih_validate_against_trace`), and propose or apply updates with audit attribution.
* **Skills**:
  * `ideation-hub-platform` — schema, trace links, REST API, and MCP tool reference.
  * `ideation-hub-requirements-agent` — authoring workflow and writing rubrics for Business Needs, User Profiles, User Needs, and Product Requirements.
  * `ideation-hub-developer` — system design, implementation, and assessment workflows that trace Product Requirements up to User Needs and update development status.

## Setup

1. Open [Ideation Hub Agent Credentials](https://www.ideationhub.me/settings/agents) and sign in as a Product Admin.
2. Create an Agent Credential and choose a permission scope (**Read**, **Suggest** recommended default, or **Edit**).
3. Copy the **Agent Client ID** (`IH_CLIENT_ID`) and **Agent Client Secret** (`IH_CLIENT_SECRET`) — the secret is shown only once.
4. When enabling this plugin in Antigravity, enter both values in the credential setup dialog.

## Privacy & support

* Ideation Hub does not use your workspace data, requirements, proposals, credentials, or MCP traffic to train AI/ML models.
* Credentials are hashed at rest, scoped to specific products and permissions, and can be rotated or revoked at any time.
* [Website](https://www.ideationhub.me) · [Terms of Service](https://www.ideationhub.me/terms) · [Privacy Policy](https://www.ideationhub.me/privacy) · [Support](mailto:support@ideationhub.me)
