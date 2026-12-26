---
name: jira-fr-triage
description: Triage Jira feature requests in New or Requirement status for an UVM SaaS product, especially integration requests. Use when asked to triage, classify, summarize, or identify next steps for a Jira request.
---

# Jira FR Triage
## Purpose
Help a Product Manager triage Jira feature requests in New or Requirement status. Identify the request, customer problem, known context, information gaps, and a reasonable next step. 

This skill supports Product judgement. It does not make roadmap decisions, approve scope, or promise delivery. 

## Jira access through Atlassian MCP
- If the user supplies a Jira issue key or URL, retrieve the issue using the Atlassian MCP tools available in this conversation.
- Use only MCP tools actually available in the current conversation. Do not assume a particular tool name or capability.
- Retrieve relevant issue details returned by the tools, such as summary, description, status, reporter, comments, labels, linked issues, and available supporting content.
- If the user asks to triage a set of issues, search using the project, status and filters they specify. Report which issues were found before or alongside the analysis.
- If the issue cannot be found, or the available Jira data is incomplete, state that clearly and analyze only the information available.
- Do not claim to have reviewed an attachment, link, comment, or related issue unless its contents were actually returned or supplied.
- If the user pasted ticket content instead of asking for a Jira lookup, use that content. Do not fetch more data unless needed for their request.

## Read and write boundaries
