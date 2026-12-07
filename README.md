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

## Frameworks

Compliance tools read programs built from NixGuard's control templates: SOC 2, ISO/IEC 27001:2022, ISO/IEC 42001:2023, HIPAA, NIST SP 800-53 Rev. 5, NIST CSF 2.0, FedRAMP Rev. 5, GovRAMP readiness, TX-RAMP readiness, GDPR, PCI DSS v4.0, CMMC 2.0 Level 2, CPCSC Level 1 self-assessment and post-quantum (PQC) readiness. Each is a control template, not the full standard. The readiness templates do not give a product a GovRAMP or TX-RAMP status. List: https://nixguard.com/frameworks

## Tools

| Area | Tools |
|---|---|
| Overview | `get_security_overview`, `get_workspace`, `search`, `fetch` |
| Alerts and vulnerabilities | `search_alerts`, `list_vulnerabilities` |
| Endpoints and people | `list_endpoints`, `get_endpoint`, `list_devices`, `list_team_members` |
| Compliance | `list_compliance_programs`, `list_controls`, `get_program_control`, `list_evidence`, `list_policies`, `get_policy` |
| Risk and vendors | `list_risks`, `list_vendors` |
| Training | `list_training`, `list_training_completions` |
| Remediation | `list_remediation_tasks`, `list_remediation_decisions`, `get_remediation_plan` |
| Proposals (wait for approval in NixGuard) | `propose_fix_plan`, `propose_jira_ticket`, `propose_slack_message`, `propose_control_note`, `propose_evidence_collection` |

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
