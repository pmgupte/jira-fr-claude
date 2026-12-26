# Jira FR Skills for Claude

A set of three Claude skills to help Product Managers process Jira feature requests for a UVM SaaS product, with a focus on integrations.

The skills use **Atlassian MCP** to read Jira issues when it is available in the conversation. The skills provide the workflow instructions; MCP provides the Jira connection and tools.

## Skills

| Skill | Purpose |
|---|---|
| `jira-fr-triage` | Triage issues in **New** or **Requirements** status: summarize the request, classify it, identify gaps, and recommend a next step. |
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
