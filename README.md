# Jira FR Skills for Claude

A set of four Claude skills to help Product Managers process Jira feature requests for a UVM SaaS product, with a focus on integrations.

The skills use **Atlassian MCP** to read Jira issues when it is available in the conversation. The skills provide the workflow instructions; MCP provides the Jira connection and tools.

## Skills

| Skill | Purpose |
|---|---|
| `jira-fr-triage` | Triage issues in **New** or **Requirements** status: summarize the request, classify it, identify gaps, and recommend a next step. |
| `ticket-readiness` | Check whether a ticket is ready for PM review. Returns **READY** or **NOT READY**, citing the ticket text for each verdict and reporting missing information as gaps. |
| `jira-fr-backlog` | Review issues in **Backlog** for Product requirements readiness and recommend **FINALIZE** or **NEED INFO**. |
| `jira-fr-user-story` | Draft an agile user story and acceptance criteria from confirmed requirements for Engineering to scope. |

Each skill is independently usable. Use the skill that matches the task; a readiness review does not automatically produce a story unless requested.

## Repository structure

```text
jira-fr-claude/
├── README.md
├── CHANGELOG.md
├── .gitignore
├── skills/
│ ├── jira-fr-triage/
│ │ └── SKILL.md
│ ├── ticket-readiness/
│ │ └── SKILL.md
│ ├── jira-fr-backlog/
│ │ └── SKILL.md
│ └── jira-fr-user-story/
│ └── SKILL.md
├── references/
│ ├── integration-requirements-checklist.md
│ └── story-quality-checklist.md
└── tests/
├── README.md
└── cases/
├── triage-incomplete-request.md
├── backlog-ready.md
├── backlog-needs-info.md
└── user-story-source-requirements.md

## Using the skills in a conversation

Describe the task in plain language, and include an issue key, a Jira link, or the pasted issue text. Claude chooses the skill that matches the request.

A typical flow for a new feature request is triage, then readiness, then backlog review, then a user story once the requirements are confirmed. You can start at any step.

### Triage a new request

```text
Triage SEC-1234
```

Claude reads the issue, summarizes the request, classifies it (for example, a new cloud connector or an enhancement to an existing scanner integration), lists the gaps, and recommends a next step.

### Check readiness for PM review

With a Jira link:

```text
Is this ticket ready for PM review? https://your-site.atlassian.net/browse/SEC-1234
```

With pasted text:

```text
Check readiness for this ticket:

Title: Add Qualys connector for asset import
Description: Vulnerability management analysts need Qualys assets in the UVM inventory. Sync nightly using the Qualys API with the service account token.
```

Claude returns **NOT READY** for this example, because the text does not name the Qualys API version, the authentication method and least-privilege scopes, the data mapping, or the failure handling. Each gap is listed with the ticket text it relates to, so you know exactly what to add before the review.

### Review a backlog item

```text
Review SEC-1234 for backlog readiness
```

Claude returns **FINALIZE** if the requirements are complete enough for Engineering to scope, or **NEED INFO** with the specific questions to resolve first.

### Draft a user story

Confirmed requirements can be pasted directly:

```text
Draft a user story from these confirmed requirements:
- Vulnerability management analysts import Qualys assets nightly.
- Each asset is mapped to a UVM asset record using the Qualys asset ID.
- Sync failures are logged and retried up to three times.
```

Claude returns a user story in the "As a… I want… so that…" format with acceptance criteria in Given/When/Then form.
