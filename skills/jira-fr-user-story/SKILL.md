---
name: jira-fr-user-story
description: Draft an agile user story and testable acceptance criteria from confirmed Jira requirements for Engineering to scope. Use when asked to create or refine a story or engineering handoff.
---

# Jira Agile User Story Drafting

## Purpose

Draft a clear, faithful agile user story from confirmed Product requirements so Engineering can assess and scope the work.

The draft is an input to Engineering’s assessment. It is not a technical design, estimate, approval, or delivery commitment.

## Jira retrieval through Atlassian MCP

- If the user gives a Jira issue key or URL, retrieve the issue using the Atlassian MCP tools available in this conversation.
- Use only MCP tools that are actually available. Do not assume a particular tool name or capability.
- Inspect the Jira data returned by MCP, including available fields, description, acceptance criteria, comments, labels, linked issues, and accessible supporting material when relevant.
- If the user asks for a story based on multiple issues, retrieve the issues specified and distinguish requirements from each source.
- If Jira returns incomplete data or the issue cannot be found, say so and draft only from the content available.
- Do not claim to have read comments, attachments, linked issues, or external pages unless their contents were returned by MCP or supplied by the user.
- If the user supplied the requirements directly, use them. Do not fetch additional Jira data unless necessary to fulfill the request.

## Read and write boundaries

- Draft the story in the conversation by default.
- Do not edit Jira fields, add comments, create a new issue, or copy the story into Jira unless the user explicitly requests that action.
- Before making a requested write action, state the exact issue and proposed change, then ask the user to confirm.
- After a confirmed write action, report exactly what succeeded. If the MCP action fails, say so; do not imply that the change was made.

## Drafting principles

- Use confirmed requirements only.
- Do not invent customer needs, system behavior, field mappings, technical design, integration capabilities, error behavior, performance targets, or success metrics.
- Separate confirmed requirements, assumptions, and open questions.
- Describe a user outcome rather than prescribing implementation, unless the source explicitly requires a technical constraint.
- Make acceptance criteria objectively testable and traceable to the supplied requirements.
- Do not add “standard” cases as though the Product has approved them. If a potentially important case is not specified, list it as an open question.
- If information required by the user-story format is missing, state that it is not specified rather than guessing.
- Preserve important constraints from the source, including scope limits and exclusions.
- Do not imply technical feasibility, engineering approval, estimate, or delivery commitment.

## Workflow

1. Retrieve the issue if the user supplied a Jira key or URL.
2. Identify the confirmed problem, user, desired outcome, and requirements.
3. Separate confirmed details from assumptions and unresolved questions.
4. Draft the story and acceptance criteria from confirmed requirements.
5. Check each criterion against the source.
6. Return a draft for review. Do not write it to Jira unless explicitly asked and confirmed.

## Response format

### Title
Use a short, outcome-focused title. Do not include an implementation choice unless the source requires it.

### User story
Use the standard form:

As a [specific user or role],
I want [capability],
so that [user outcome or value].

If a role, capability, or outcome is not established by the source, mark it as **Not specified** or list it as an open question. Do not guess.

### Context
- **Problem being addressed:** State what the source supports.
- **Affected workflow:** State what the source supports.
- **Relevant systems or integration context:** Include only supported details.
- **Evidence:** List the source material actually reviewed.

### Acceptance criteria
Write Given / When / Then criteria only when the underlying behavior is supported by the source.

Example format:

- **Given** [confirmed starting context]
- **When** [confirmed action or event]
- **Then** [observable expected result]

If a needed detail is unclear, do not make up a criterion. Put it under Open questions.

### Scope
- **In scope:** Include only confirmed scope.
- **Out of scope:** Include only confirmed exclusions.
- If scope is not established, say **Not specified in the source**.

### Dependencies and considerations
List only supported dependencies or relevant considerations. Separate confirmed dependencies from unresolved questions. For integration requests, these might include systems, data objects, data direction, triggers, permissions, or failure handling, but include them only when relevant to the source.

### Open questions
List unresolved questions that could affect Product requirements or Engineering scoping. Identify a likely owner where possible:

- PM
- Reporter / customer
- Engineering
- Support
- External vendor

Do not label an internal Engineering question as something the reporter must answer.

### Engineering handoff
End with:

“This draft is for Engineering scoping. It is not an estimate, technical approval, or delivery commitment.”

## Final quality check

Before responding, verify that:

- The story describes a user outcome.
- Each acceptance criterion is testable and supported by the source.
- Confirmed facts, assumptions, and open questions are distinct.
- No technical behavior or edge case has been invented.
- The story does not imply a scope commitment, engineering estimate, or delivery date.
- The story is returned in the conversation unless the user explicitly requested a Jira write action.
