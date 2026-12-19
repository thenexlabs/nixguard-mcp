# NixGuard MCP server

NixGuard is an AI security engineer for small companies: endpoint monitoring, alerts and vulnerabilities, and SOC 2 and ISO 27001 compliance in one product. This MCP server connects GitHub Copilot, Claude, ChatGPT, Gemini CLI, Cursor or VS Code to your NixGuard workspace, so you can ask about your security and compliance in plain language.

This repository describes the hosted server. It holds no server code and nothing to install.

- **Address:** `https://app.nixguard.com/api/mcp` (Streamable HTTP, hosted by NixGuard)
- **Sign-in:** your NixGuard account (OAuth, the default), or a NixGuard API key sent as `Authorization: Bearer <key>`
- **Access:** reads your workspace. A few tools can *propose* a change (below); nothing changes until a person approves it inside NixGuard.
- **Registry:** `io.github.thenexlabs/nixguard` in the official MCP Registry
- **Docs:** https://nixguard.com/mcp

## What you can ask

- "Give me a security briefing for this week."
- "Which SOC 2 controls are failing, and what evidence is missing?"
- "List critical vulnerabilities on our Windows laptops."
- "Show high-severity alerts from the last 24 hours."
- "Which team members haven't finished security training?"
- "What is still open in our GovRAMP readiness program?"
- "Who are we waiting on, and for what?"
- "How does our SOC 2 progress compare with similar companies?"

Once the four tools under [Coming soon](#coming-soon) are live, you can also ask:

- "What changed since yesterday?"
- "What has NixGuard done for us this month?"
- "Are the fixes behind our SOC 2 access controls actually working?"
- "Which fix tickets are still open in Jira, and which did NixGuard close?"

## Frameworks

Compliance tools read programs built from NixGuard's control templates: SOC 2, ISO/IEC 27001:2022, ISO/IEC 42001:2023, HIPAA, NIST SP 800-53 Rev. 5, NIST CSF 2.0, FedRAMP Rev. 5, GovRAMP readiness, TX-RAMP readiness, GDPR, PCI DSS v4.0, CMMC 2.0 Level 2, CPCSC Level 1 self-assessment and post-quantum (PQC) readiness. Each is a control template, not the full standard. The readiness templates do not give a product a GovRAMP or TX-RAMP status. List: https://nixguard.com/frameworks

## Tools

The server offers 57 read tools and 5 proposals today. Four more read tools are coming soon (below).

| Area | Tools |
|---|---|
| Overview | `get_workspace`, `get_security_overview`, `search`, `fetch` |
| Alerts and vulnerabilities | `search_alerts`, `list_vulnerabilities` |
| Endpoints and devices | `list_endpoints`, `get_endpoint`, `get_endpoint_details`, `get_endpoint_hardening`, `get_endpoint_script_status`, `get_pqc_readiness`, `list_devices`, `list_desktop_devices`, `list_network_devices`, `get_audit_scope` |
| People and training | `list_team_members`, `list_waiting_on_people`, `list_training`, `list_training_modules`, `list_training_completions` |
| Compliance programs | `list_compliance_programs`, `list_controls`, `get_program_control`, `get_control_history`, `get_mapped_controls`, `get_peer_benchmarks`, `list_framework_requests` |
| Evidence, policies and records | `list_evidence`, `list_policies`, `get_policy`, `list_company_documents`, `list_register_records`, `list_exercises` |
| Readiness | `get_readiness_plan`, `get_readiness_run`, `preview_readiness_plan` |
| Control library | `search_controls`, `get_control`, `get_related_controls`, `list_frameworks` |
| Risk and vendors | `list_risks`, `list_vendors` |
| Attack surface and code | `list_outside_scan`, `list_code_reviews` |
| Remediation | `list_remediation_tasks`, `list_fix_plan_tasks`, `get_remediation_plan`, `list_remediation_decisions`, `get_decision_log`, `verify_decision_log`, `get_fix_health`, `get_fix_pause` |
| Browser protection, Trust Center and integrations | `get_browser_protection`, `get_browser_protection_settings`, `get_trust_center_status`, `list_custom_integrations` |
| Proposals (wait for approval in NixGuard) | `propose_fix_plan`, `propose_jira_ticket`, `propose_slack_message`, `propose_control_note`, `propose_evidence_collection` |

Some tools are for workspace owners and admins only: `get_fix_health`, `verify_decision_log`, `get_browser_protection_settings` and `get_trust_center_status`. Proposals are offered only when you sign in with your NixGuard account and allow them.

Prompts: `security_briefing`, `compliance_gaps`.

### Coming soon

These read tools are built and waiting for review. They are not on the server yet; this section moves into the table above when they are.

| Tool | What it answers | Inputs | Who |
|---|---|---|---|
| `get_changes_since` | What changed since a time, as on Overview's "Since your last visit": fixes NixGuard ran (succeeded, sent with no result yet, failed), alerts (total, critical, high), controls that became verified or started failing, endpoints added or gone quiet. Each part says whether it was read, has nothing set up yet, or could not be read. | `since`: an ISO 8601 time with a time zone. Omit it for the last 7 days; at most 30 days back. | Any member |
| `get_value_report` | What NixGuard did in a period, as on the report page: fixes completed, alerts handled, computers reporting, controls passing at the start and the end, evidence collected, and an estimate of hours saved with the rule behind each line. | `period`: `last-30-days` (the default) or a month as `YYYY-MM`, at most 12 months back. | Any member |
| `get_control_effectiveness` | "Does it work?": whether the NixGuard fixes that test a control worked over the last 30 days, with runs, results, failures a later run fixed and a verdict. HIPAA, CMMC, NIST and FedRAMP controls are answered through their NIST SP 800-53 mapping. | `controlId` (for example `CC6.1`), and `framework` for frameworks other than SOC 2 and ISO 27001. Omit both for every control a fix tested. | Owners and admins |
| `list_fix_tickets` | The fix tickets NixGuard opens in Jira, GitLab or Linear, one per failing control: for each tracker, whether fix tickets are on, what setup is missing, how many are open, closed by NixGuard or waiting for a ticket, the last run and the newest tickets. Opening and closing tickets stays in the app. | `provider`: `jira`, `gitlab` or `linear` (omit for all three); `status`: `open` or `closed`; `limit`: 1 to 25 tickets per tracker. | Any member |

## Set it up

You need a NixGuard account (free plan available at https://nixguard.com).

### GitHub Copilot in VS Code

Add this to `.vscode/mcp.json`, then start the server and sign in with your NixGuard account when VS Code asks:

```json
{
  "servers": {
    "nixguard": { "type": "http", "url": "https://app.nixguard.com/api/mcp" }
  }
}
```

### Claude and ChatGPT

Add a custom connector, name it **NixGuard**, and paste the address above. Step-by-step guide: https://app.nixguard.com/docs/mcp/sign-in

### Gemini CLI

```bash
gemini extensions install https://github.com/thenexlabs/nixguard-mcp
```

### Cursor and other clients

Copy `.mcp.json` from this repository into your project, or paste the address into your client's "add MCP server" screen.

## Security

Every call is scoped to the workspace you signed in to, and logged in that workspace. To cut off access, remove the connector in your AI client or revoke the API key in NixGuard Settings. Report a vulnerability to security@nixguard.com.

## Support

security@nixguard.com · Privacy: https://nixguard.com/privacy · Terms: https://nixguard.com/terms
