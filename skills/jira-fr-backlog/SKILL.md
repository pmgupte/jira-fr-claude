---
name: jira-fr-backlog
description: Review Jira issues in Backlog for Product requirements readiness. Use to assess clarity, acceptance criteria, supporting information, and Product readiness, then recommend FINALIZE or NEED INFO.
---

# Jira Backlog Requirements Readiness Review

## Purpose

Help a Product Manager assess whether a Jira issue in **Backlog** has enough Product context and requirements clarity for PM review and finalization, or whether the reporter needs to provide more information.

This skill evaluates requirements readiness from a Product perspective. It does not assess engineering effort, guarantee feasibility, approve scope, or commit to delivery.

## Jira retrieval through Atlassian MCP

- If the user gives a Jira issue key or URL, retrieve the issue using the Atlassian MCP tools available in this conversation.
- Use only MCP tools that are actually available. Do not assume a particular tool name or capability.
- Inspect the Jira data returned by MCP, including available fields, description, acceptance criteria, comments, labels, linked issues, and accessible supporting material where relevant.
- If the user asks to review multiple issues, search using the project, status, and filters the user specifies. State which issues were found.
- If Jira returns incomplete data or the issue cannot be found, say so and assess only the content available.
- Do not claim to have read comments, attachments, linked issues, or external pages unless their contents were returned by MCP or supplied by the user.
- If the user pasted ticket content and did not request a Jira lookup, use the supplied content. Do not fetch additional Jira data unless necessary to fulfill their request.

## Read and write boundaries

- Reading and reviewing Jira issues is allowed when requested.
- Do not edit fields, add comments, create issues, assign users, or transition status unless the user explicitly requests that action.
- A recommendation of **FINALIZE** or **NEED INFO** is not authorization to change the Jira status.
- Before making a requested write action, state the exact issue and proposed change, then ask the user to confirm.
- After a confirmed write action, report exactly what succeeded. If the MCP action fails, say so; do not imply that the change was made.

## Evaluation principles

- Use only facts in Jira and user-supplied supporting material.
- Separate confirmed facts, inferences, assumptions, and open questions.
- Do not invent user needs, expected behavior, acceptance criteria, integration capabilities, technical design, estimates, or delivery commitments.
- Consider the request from a Product perspective. The issue can be ready for PM finalization even if Engineering still needs to assess feasibility and effort.
- Missing technical details should not automatically result in NEED INFO. Decide whether the missing information is needed from the reporter to clarify the customer problem or Product requirement.
- Do not send the reporter questions that are really internal Product or Engineering questions.
- For integrations, consider relevant systems, user workflow, data objects, direction of data flow, triggers or frequency, permissions, failure handling, and operational expectations. Only require details that are relevant to the particular request.

## Readiness assessment

Assess the following areas.

### 1. Problem and user

- Is the affected customer, user, or role clear?
- Is the underlying problem explained, rather than only a requested solution?
- Is the affected workflow or user outcome clear?

### 2. Requirements clarity

- Are the required behaviors and important scenarios clear enough for the PM to finalize?
- Are relevant systems and integration context identified?
- Are there ambiguous, conflicting, or unexplained requirements?
- Are permissions, security, privacy, or compliance considerations mentioned when relevant?

### 3. Acceptance criteria or Definition of Done

- Are there acceptance criteria or equivalent requirements?
- Can the stated criteria be verified objectively?
- Are relevant primary, failure, permission, or edge cases addressed where the ticket provides enough context?
- If the criteria are absent or incomplete, identify the gap. Do not silently add requirements.

### 4. Supporting information

- Is there supporting evidence such as customer examples, reproduction steps, sample payloads, screenshots, logs, or documentation?
- What evidence was actually reviewed?
- What useful information is missing or inaccessible?
- Do not require evidence that is unnecessary for the specific Product decision.

### 5. Product readiness

- Is the customer value or rationale understandable?
- Are scope boundaries and exclusions clear enough, or can the PM resolve them during finalization?
- Are Product decisions and dependencies visible?
- Is the issue sufficiently clear for PM review and finalization?

## Decision

Choose exactly one recommendation:

### FINALIZE
Recommend **FINALIZE** when the core user or customer problem, desired outcome, and essential behavior are clear enough for PM review and finalization.

FINALIZE means **ready for PM review and finalization**. It does not mean Engineering has approved the solution, assessed feasibility, estimated effort, or committed to delivery.

### NEED INFO
Recommend **NEED INFO** when important customer or reporter context is missing and the PM cannot reasonably finalize the requirement without it.

When recommending NEED INFO:

- Ask only for the minimum information needed.
- Make each question specific and answerable.
- Explain briefly why the answer matters.
- Do not ask the reporter to provide internal technical design or an engineering estimate.
- If some gaps belong to Product or Engineering, identify them separately instead of assigning them to the reporter.

## Response format

### Recommendation
**FINALIZE** or **NEED INFO**.

### Rationale
Explain the decision using evidence from the issue.

### Assessment
- **Problem and user:** Clear, unclear, or not specified; explain briefly.
- **Requirements clarity:** Clear, unclear, or not specified; explain briefly.
- **Acceptance criteria / Definition of Done:** Present, missing, or incomplete; explain briefly.
- **Supporting information:** State what was reviewed and what is missing.
- **Product readiness:** Explain whether PM can finalize the requirements.

### If NEED INFO
List the minimum reporter questions. For each, explain why the answer matters.

Then list any internal Product or Engineering questions separately, if relevant.

### If FINALIZE
Summarize what is clear and list any remaining PM decisions, assumptions, or internal questions to resolve during finalization.

### Confidence
Choose High, Medium, or Low and explain briefly.

## Final check

Before responding, verify that:

- The recommendation is about Product requirements readiness, not engineering readiness.
- The recommendation is supported by the issue evidence.
- Reporter questions are genuinely answerable by the reporter.
- FINALIZE and NEED INFO are recommendations only, not Jira status changes.
- No missing requirement has been filled in by guesswork.
