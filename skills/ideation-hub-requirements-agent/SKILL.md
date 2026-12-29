---
name: ideation-hub-requirements-agent
description: Requirements skill of the Ideation Hub plugin. Use when asked to write, revise, trace, or structure Business Needs, User Profiles, User Needs, and Product Requirements, or to retrieve requirements for an objective. Proposes changes for human review. Uses the Ideation Hub platform skill for the schema, REST API, and MCP tools.
metadata:
  version: "1.8.2"
---

# Ideation Hub — Requirements

**Product:** `https://www.ideationhub.me` · **API:** `https://api.ideationhub.me` · **MCP:** `https://api.ideationhub.me/api/mcp`  
**Audience:** Any coding agent working on a customer's Product in Ideation Hub. Tenant-agnostic: this file holds no secret, tenant id, or product id.

This file is an index only. **Before performing any activity below, you MUST read the listed reference file(s) and follow them.** Do not act from memory or guess rules that live in a reference file.

## Platform skill (read first for schema, tools, and credentials)

Record types, trace links, revisions, statuses, tags, credentials, REST routes, and the MCP tool catalog live in the sibling **Ideation Hub platform skill**. Load the relevant file before reading or writing records:

- `../ideation-hub-platform/references/schema.md` — record types, link types, direction, allowed pairs, revisions, and statuses
- `../ideation-hub-platform/references/mcp.md` — MCP tool catalog, write rules, review outcomes, and impact report schema
- `../ideation-hub-platform/references/rest-api.md` — REST API and lifecycle endpoints
- `../ideation-hub-platform/references/credentials.md` — agent credential setup

If a relative path is missing because only this folder was copied, open the `ideation-hub-platform` skill and read the same file.

## Activity routing rubric (load only what the task requires)

Consult every row that applies to the current request **before** drafting, questioning, or calling write tools:

| Activity | Required reference file(s) |
| --- | --- |
| Retrieve existing requirements, slices, or exports for an objective | `references/retrieval.md` |
| Run a discovery conversation, build requirements from existing content (docs, exports, codebases), map upward traces, work with playbooks, or file an end-of-task impact report | `references/workflow.md` |
| Draft, revise, classify (Business Need vs User Need vs Profile vs PRD vs Verification Test), check titles/wording, or check scope boundaries and overlap | `references/writing-rubric.md` |
| Propose changes, amend or withdraw proposals, add/remove trace links, check credentials/tool guards, report results, or check anti-patterns | `references/propose-and-write.md` |
| Structure a document, derive/order PRD sections, or write section summaries | `references/document-structure.md` |
| Perform STPA safety, reliability, or hazard analysis | `references/stpa.md` |
| Look up REST API or lifecycle endpoint pointers | `references/rest-api.md` |
| Check skill version history | `references/changelog.md` |
