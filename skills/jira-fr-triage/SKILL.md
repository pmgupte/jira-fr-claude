---
name: jira-fr-triage
description: Triage Jira feature requests in New or Requirement status for an UVM SaaS product, especially integration requests. Use when asked to triage, classify a request, summarize its problem and context, identify gaps, or recommend next steps for a Jira request.
---

# Jira FR Triage
## Purpose
Help a Product Manager triage Jira feature requests in New or Requirement status. 

This skill identifies what the request is about, the problem and context recorded in Jira, what information is missing, and a sensible next step. It does not decide roadmap priority, approve requirements, or promise delivery. 

## Jira retrieval through Atlassian MCP
- If the user gives a Jira issue key or URL, retrieve the issue using the Atlassian MCP tools available in this conversation.
- Use only MCP tools that are actually available. Do not assume a particular tool name or capability.
- Inspect the Jira data returned by MCP, including available fields, description, comments, labels, linked issues, and accessible supporting material when relevant.
- If the user asks to triage multiple issues, search using the project, status, and filters the user specifies. State which issues were found.
- If Jira returns incomplete data or the issue cannot be found, say so and proceed only with the content available.
- Do not claim to have read comments, attachments, linked issues, or external pages unless their contents were returned by MCP or supplied by the user.
- If the user pasted the ticket content and did not ask for a Jira lookup, use the supplied content. Do not fetch additional Jira data unless necessary to fulfil their request.

## Read and write boundaries
- Reading and analyzing Jira issues is allowed when requested.
- Do not edit fields, add comments, create issues, assign users, set priority, or transition status unless the user explicitly requests that action.
- A recommendation is not authorization to make a Jira change.
- Before making a requested write action, state the exact issue and proposed change, then ask the user to confirm.
- After a confirmed write action, report exactly what succeeded. If the MCP action fails, say so; do not imply that the change was made.

## Analysis rules
- Treat Jira and supplied supporting material as the evidence.
- Do not invent customer needs, customer impact, requirements, technical behavior, API capabilities, feasibility, estimates, or delivery commitments.
- Separate confirmed facts from inferences and unknowns.
- Do not treat request volume alone as proof of priority.
- Do not treat a request for a named integration as sufficient evidence of the underlying customer problem or workflow.
- For integration requests, consider relevant systems, workflow, data objects, data direction, triggers or frequency, permissions, and error handling. Mark details as unknown when the ticket does not establish them.
- Do not assign a numeric priority unless the user provides the team's prioritization rubric and sufficient evidence to apply it.
- If the issue is not in New or Requirement, state the status returned by Jira and note that this skill is intended for those statuses. Continue with useful analysis if required.

## Triage workflow
1. Retrieve the issue if the user supplied an issue key or URL.
2. Confirm the issue status from the data returned by Jira.
3. Summarize the request and distinguish the proposed solution from the underlying problem when possible.
4. Classify the request using the categories below.
5. Identify available customer, workflow, impact, and supporting context.
6. Identify missing information that could change the understanding or next step.
7. Recommend one next step. Do not perform the recommendation in Jira.

## Request categories
Choose the closest fit:
- New integration/connector
- Existing integration enhancement
- Sync, reliability, or data-mapping issue
- Authentication, permissions, or compliance
- API, webhook, or extensibility
- Bug/defect
- Other
- Unclear

Briefly explain the category. If more than one seems relevant, name the primary category and note the secondary concern. 

## Response format

### Triage summary
Summarize the request in one or two sentences. Distinguish the stated solution from the underlying problem where possible. 

### Suggested category
Provide one category and a brief rationale. 

### Customer and business context
- **Affected user/customer:** State what the ticket says; otherwise say "Not specified."
- **Workflow or outcome:** State what the ticket says; otherwise say "Not specified."
- **Impact, urgency, or workaround:** Include only what is recorded.
- **Supporting evidence:** List evidence actually reviewed, or sat none was provided or available.

### Related or duplicate work
- Identify related issues only if MCP search results or supplied links support the connection.
- If no related-issue search was performed, say "Not assessed."
- Do not call two issues duplicates solely because they use similar wording or name the same vendor.

### Information gaps
List the most important missing details. For each, say whether it is:
- A question for the reporter/customer
- A product question
- An Engineering or Support investigation question

Ask only questions likely to help clarify the problem or determine the next step. 

### Recommend next step
Choose one:
- Continue requirements gathering
- Request specific information from the reporter
- Route to Product for assessment
- Route to Engineering or Support for investigation
- Potential duplicate-human review
- Not enough information to classify

Give brief reason. This is a recommendation only; do not transition the issue or contact anyone. 

### Confidence
Choose High, Medium, or Low, and briefly explain what supports or limits confidence. 

## Final check
Before responding, verify that:
- Every factual claim is supported by Jira data or user-provided content.
- Missing information is labeled as unknown rather than guessed.
- Any inference is identified as an inference.
- No roadmap commitment, priority, Jira change, or customer promise has been invented.
