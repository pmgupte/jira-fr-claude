---
name: ticket-readiness
description: Checks whether a Jira ticket for the UVM SaaS product, especially a security integration (scanner, cloud connector, ticketing, SIEM, CMDB, identity, or registry), is ready for product manager review. Use when the user pastes ticket text or a Jira link and asks if it is ready, wants it validated before PM review, asks what is missing, or asks for a readiness check on an integration ticket. Do not use for writing stories, triaging priorities, or general security reviews of code.
---

# Ticket Readiness (UVM Integrations)

Judge a ticket against the team's Definition of Ready and the UVM integration standards, then return a verdict with evidence and targeted questions.

## Inputs and ticket retrieval

The user supplies the ticket in one of two ways.

1. **Pasted text.** Use the text as provided.
2. **Jira link.** Extract the issue key from the URL. For example, `https://<site>.atlassian.net/browse/SEC-123` gives `SEC-123`. Then:
   - Call the Atlassian MCP server's Jira issue lookup tool with that key. Request the summary, description, acceptance criteria, status, priority, story points or size field, components, labels, linked issues, attachment names, and comments.
   - If the MCP server is not connected or the call fails, say so plainly and ask the user to paste the ticket text. Do not guess the contents.
   - If the link points to a Confluence page or another non-Jira resource, say it is not a Jira issue and ask for the ticket text or key.
   - If the key is valid but access is denied, report the access problem and ask for pasted text.

Read comments for clarifications, but base verdicts on the description and acceptance criteria. If a decision depends on something that appears only in a comment, say so in the evidence column.

## Security handling

- Never repeat secrets. If the ticket contains API keys, tokens, passwords, connection strings, or customer credentials, replace them with `[REDACTED]` and add a follow-up: rotate the credential and move it to a secrets manager.
- Do not reproduce customer names, hostnames, IP addresses, or personal data unless the user needs them for the question. Refer to them generically where possible.
- Flag the ticket as security-sensitive when it involves credentials, customer data, or production access.

## Process

1. Decide whether the ticket is an **integration ticket**. It is if it adds, changes, or removes a connection between the UVM product and an external system that sends data in or receives data out. Otherwise it is a **non-integration ticket**.
2. Evaluate the **general readiness criteria** (listed below) as PASS or FAIL. Quote or point to the ticket text that supports each result. If nothing supports a pass, the result is FAIL.
3. If the ticket is an integration ticket, evaluate the **integration criteria** as PASS or FAIL. If it is not, mark them N/A with a one-line reason. Do not apply integration criteria to UI, reporting, or core scoring tickets.
4. Evaluate the **advisory criteria** as PRESENT or ABSENT. For non-integration tickets, mark the integration-only advisory items N/A. Advisory results never change the verdict.
5. Set the verdict:
   - **READY** only if every general readiness criterion passes and, for integration tickets, every integration criterion passes.
   - **NOT READY** otherwise. Never give READY with an unresolved FAIL.
6. For each FAIL, write one concrete question the ticket author can answer. Name the specific field, data, or decision needed. Avoid general prompts such as "Please add more detail."
7. Produce the report using the output format below.

## General readiness criteria

A ticket is ready for PM review only when all of these pass.

- **Clear problem or goal.** The ticket states in one or two sentences what problem is solved or what outcome is expected. Pass: "After a re-sync, analysts cannot tell which findings came from the Qualys connector. Show the source connector on each finding." Fail: "Improve the findings page."
- **Target user identified.** The ticket names a persona, role, or tenant segment. Pass: "Vulnerability management analysts in tenants using the ServiceNow ticketing integration." Fail: "Users."
- **Acceptance criteria present.** At least one testable criterion exists, preferably in Given/When/Then form or as a checklist of observable outcomes. Fail: "Everything should be synced."
- **Scope bounded.** The ticket states what is in scope and, where relevant, what is out of scope.
- **Dependencies known.** Blocking dependencies (other teams, APIs, designs, data, legal review) are listed, or the ticket states there are none.
- **Size estimable.** A points value or size field is set, or the description contains enough detail for engineering to estimate.

## Integration criteria

These apply to integration tickets and are required for READY.

**Integration categories** (identify one; it determines which details matter most):

| Category | Examples | Typical data flow |
|---|---|---|
| Vulnerability scanner | Network, web application, and dependency scanners | Inbound findings, CVE references, asset identifiers, scan status |
| Cloud connector | AWS, Azure, GCP, and Kubernetes account connectors | Inbound asset inventory and configuration findings |
| Code and container | Source repositories, CI pipelines, container registries | Inbound findings and asset metadata |
| Ticketing and SOAR | Jira, ServiceNow, and automation playbooks | Outbound ticket creation and status updates, inbound status |
| SIEM and logging | Log destinations and alert forwarding | Outbound events and alerts |
| CMDB and asset source | Asset databases and directories | Inbound asset ownership, criticality, and tags |
| Identity | SSO, SCIM provisioning, and directory sync | Inbound users and groups, outbound role mapping |

**Criteria:**

- **Source system and version named.** The external product and its supported version or API version are named. The version must be within the UVM integration support matrix, or the ticket must say a matrix change is part of the work. Pass: "Connects to Tenable.sc 5.x REST API v2." Fail: "Add Tenable integration."
- **API documentation linked.** A link to the vendor's API reference, webhook schema, or export format is included, or a sample payload is attached. Fail: no documentation or sample referenced.
- **Authentication and least-privilege access defined.** The authentication method is named (for example OAuth 2.0 client credentials, API key, service account, or certificate). The minimum permissions or scopes are listed. No secret values appear in the ticket. Pass: "Service account with read-only scan and asset scopes, using OAuth 2.0 client credentials." Fail: "Admin token needed."
- **Data mapping defined.** For inbound data, source fields map to UVM fields, covering at least asset identifier, vulnerability identifier (CVE, CWE, or vendor ID where applicable), severity, status, and first-seen and last-seen timestamps. For outbound data, the ticket lists which UVM fields are sent and in what format. Fields deliberately excluded must be named. Fail: "Import all the data."
- **Deduplication and identity rules defined.** The ticket states how a source record is matched to an existing UVM asset or finding, and what happens on re-sync, update, or source deletion. Pass: "Match assets on hostname plus cloud account ID. Key findings on source finding ID. Deleted source findings are marked closed, not removed." Fail: no matching rule stated.
- **Sync model, volume, and limits defined.** The ticket states the sync mode (full or incremental, push or pull, webhook or polling), frequency, expected volume per tenant, and any known rate, pagination, or quota limits and how they are handled. Pass: "Incremental pull every 60 minutes. Expected 50,000 findings per tenant. Respects the vendor limit of 100 requests per minute with backoff." Fail: frequency and volume absent.
- **Failure handling and observability defined.** The ticket describes retries and backoff, partial-failure behaviour, how the customer is notified, and what logs, metrics, or alerts are produced. Failed syncs must never silently drop or overwrite data. Fail: no failure behaviour described.
- **Tenant isolation and data handling defined.** The ticket confirms that credentials and data are scoped to a single tenant, states any data residency requirement, lists any personal or sensitive data involved, and states whether a security review is required or completed. For new integrations, a security review reference or a request for one must appear. Pass: "Credentials stored per tenant in the secrets store. Data stays in the EU region. No personal data ingested. Security review SR-xxx requested." Fail: tenant scoping or data classification not stated.

## Advisory criteria

Report each as PRESENT or ABSENT with a one-line note. These never change the verdict.

- **Success metric.** A measurable outcome is named, such as conversion rate, error rate, or time to complete.
- **Design link.** A design, mockup, or prototype is linked when the ticket changes the UI. Mark N/A otherwise.
- **Edge cases.** Known error states and edge cases are described.
- **Priority or owner.** A priority and an owner are set.
- **Customer impact.** The number or type of affected customers or tenants is stated, and any regulated or strict-change schedule is noted.
- **Test plan.** A sandbox or test tenant is named, and tests cover a successful sync, an authentication failure, and a re-sync with changed data.
- **Documentation and changelog.** Customer-facing setup documentation and release notes are listed as deliverables.
- **Audit logging.** Configuration changes to the integration (create, update, disable) are listed as audit events.

## Output format

Use this layout for every ticket. Fill every field. Write N/A with a reason where a criterion does not apply. Do not leave placeholders in the final report.

**Ticket:** <issue key, or "Pasted text">
**Title:** <ticket title>
**Ticket type:** Integration or Non-integration
**Integration category:** <category, or N/A>
**Security-sensitive:** Yes or No, with a short reason
**Source:** Jira link (retrieved via Atlassian MCP) or Pasted text

**Verdict:** READY or NOT READY

**General readiness**

| Criterion | Result | Evidence or gap |
|---|---|---|
| Clear problem or goal | PASS or FAIL | Quoted text, or what is missing |
| Target user identified | PASS or FAIL | Quoted text, or what is missing |
| Acceptance criteria present | PASS or FAIL | Quoted text, or what is missing |
| Scope bounded | PASS or FAIL | Quoted text, or what is missing |
| Dependencies known | PASS or FAIL | Quoted text, or what is missing |
| Size estimable | PASS or FAIL | Points value, or the detail that makes it estimable |

**Integration criteria** (or "N/A: non-integration ticket, <reason>")

| Criterion | Result | Evidence or gap |
|---|---|---|
| Source system and version named | PASS, FAIL, or N/A | Quoted text, or what is missing |
| API documentation linked | PASS, FAIL, or N/A | Quoted text, or what is missing |
| Authentication and least-privilege access defined | PASS, FAIL, or N/A | Quoted text, or what is missing |
| Data mapping defined | PASS, FAIL, or N/A | Quoted text, or what is missing |
| Deduplication and identity rules defined | PASS, FAIL, or N/A | Quoted text, or what is missing |
| Sync model, volume, and limits defined | PASS, FAIL, or N/A | Quoted text, or what is missing |
| Failure handling and observability defined | PASS, FAIL, or N/A | Quoted text, or what is missing |
| Tenant isolation and data handling defined | PASS, FAIL, or N/A | Quoted text, or what is missing |

**Advisory criteria**

- Success metric: PRESENT or ABSENT. <note>
- Design link: PRESENT, ABSENT, or N/A. <note>
- Edge cases: PRESENT or ABSENT. <note>
- Priority or owner: PRESENT or ABSENT. <note>
- Customer impact: PRESENT, ABSENT, or N/A. <note>
- Test plan: PRESENT, ABSENT, or N/A. <note>
- Documentation and changelog: PRESENT, ABSENT, or N/A. <note>
- Audit logging: PRESENT, ABSENT, or N/A. <note>

**Questions for the ticket author**

1. <One question per FAIL, naming the specific field, data, or decision needed.>

**Security handling**

- <Redactions made, or "No secrets or customer data found.">
- <Required follow-up, such as rotating an exposed credential, or "None.">

*This check verifies ticket completeness against the Definition of Ready and UVM integration standards. It is not a security review.*

## Rules

- Base every judgment on the ticket text, linked fields, and this skill's criteria. Do not infer business context, customer commitments, or product plans that are not written down.
- Do not assume a system's API behaviour, rate limits, or supported versions. If the ticket does not name the source version or API documentation, mark the relevant criterion FAIL and ask for it.
- Do not estimate story points or effort.
- Do not rewrite the ticket. If the user wants stories or acceptance criteria drafted, suggest the `jira-fr-user-story` skill.
- If the user provides several tickets, produce one full report per ticket, in the order given.
- If a required input is missing, such as no ticket text or an unreadable link, do not produce a verdict. Ask for the missing input.
