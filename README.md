# NixGuard MCP server

NixGuard is an AI security engineer for small companies: endpoint monitoring, alerts and vulnerabilities, and SOC 2 and ISO 27001 compliance in one product. This MCP server connects GitHub Copilot, Claude, ChatGPT, Gemini CLI, Cursor or VS Code to your NixGuard workspace, so you can ask about your security and compliance in plain language.

This repository describes the hosted server. It holds no server code and nothing to install.

- **Address:** `https://app.nixguard.com/api/mcp` (Streamable HTTP, hosted by NixGuard)
- **Sign-in:** your NixGuard account (OAuth, the default), or a NixGuard API key sent as `Authorization: Bearer <key>`
- **Access:** read-only. No tool can change a setting, run a fix or delete anything.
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
- "What changed since yesterday?"
- "What has NixGuard done for us this month?"
- "Are the fixes behind our SOC 2 access controls actually working?"
- "Which fix tickets are still open in Jira, and which did NixGuard close?"

## Frameworks

Compliance tools read programs built from NixGuard's control templates: SOC 2, ISO/IEC 27001:2022, ISO/IEC 42001:2023, HIPAA, NIST SP 800-53 Rev. 5, NIST CSF 2.0, FedRAMP Rev. 5, GovRAMP readiness, TX-RAMP readiness, GDPR, PCI DSS v4.0, CMMC 2.0 Level 2, CPCSC Level 1 self-assessment and post-quantum (PQC) readiness. Each is a control template, not the full standard. The readiness templates do not give a product a GovRAMP or TX-RAMP status. List: https://nixguard.com/frameworks

## Tools

The server offers 65 tools. All of them only read.

| Area | Tools |
|---|---|
| Overview | `get_workspace`, `get_security_overview`, `get_changes_since`, `get_value_report`, `search`, `fetch` |
| Alerts and vulnerabilities | `search_alerts`, `list_vulnerabilities` |
| Endpoints and devices | `list_endpoints`, `get_endpoint`, `get_endpoint_details`, `get_endpoint_hardening`, `get_endpoint_script_status`, `get_pqc_readiness`, `list_devices`, `list_desktop_devices`, `list_network_devices`, `get_audit_scope` |
| People and training | `list_team_members`, `list_waiting_on_people`, `list_training`, `list_training_modules`, `list_training_completions`, `get_access_reviews`, `get_leaver_watch` |
| Compliance programs | `list_compliance_programs`, `list_controls`, `get_program_control`, `get_control_history`, `get_control_effectiveness`, `get_mapped_controls`, `list_excluded_controls`, `get_audit_readiness`, `get_peer_benchmarks`, `list_framework_requests` |
| Evidence, policies and records | `list_evidence`, `list_policies`, `get_policy`, `list_company_documents`, `list_register_records`, `list_exercises` |
| Readiness | `get_readiness_plan`, `get_readiness_run`, `preview_readiness_plan` |
| Control library | `search_controls`, `get_control`, `get_related_controls`, `list_frameworks` |
| Risk and vendors | `list_risks`, `list_vendors` |
| Attack surface and code | `list_outside_scan`, `list_code_reviews` |
| Remediation | `list_remediation_tasks`, `list_fix_plan_tasks`, `get_remediation_plan`, `list_remediation_decisions`, `get_decision_log`, `verify_decision_log`, `get_fix_health`, `get_fix_pause`, `list_fix_tickets` |
| Browser protection, Trust Center and integrations | `get_browser_protection`, `get_browser_protection_settings`, `get_trust_center_status`, `list_custom_integrations` |

Some tools answer workspace owners and admins only, for example `get_fix_health`, `get_control_effectiveness`, `verify_decision_log`, `get_browser_protection_settings` and `get_trust_center_status`.

Prompts: `security_briefing`, `compliance_gaps`.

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

Add a custom connector, name it **NixGuard**, and paste the address above. Step-by-step guide: https://nixguard.com/mcp

### Gemini CLI

```bash
gemini extensions install https://github.com/thenexlabs/nixguard-mcp
```

### Cursor and other clients

Copy `.mcp.json` from this repository into your project, or paste the address into your client's "add MCP server" screen.

## Security

Every call reads only the workspace you signed in to, as far as your role allows, and NixGuard keeps a record of it. To cut off access, open NixGuard, then Settings, then Server and keys, and select Remove next to the app. Removing the connector only in your AI client may leave it allowed. Report a vulnerability to security@nixguard.com.

## Support

security@nixguard.com · Privacy: https://nixguard.com/privacy · Terms: https://nixguard.com/terms
