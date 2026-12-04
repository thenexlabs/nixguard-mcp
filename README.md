# NixGuard MCP server

Connect Claude, ChatGPT, Gemini CLI, Cursor or VS Code to your NixGuard workspace. Ask about security alerts, vulnerabilities, endpoints, and SOC 2 and ISO 27001 controls, evidence, policies and risks.

- **Address:** `https://app.nixguard.com/api/mcp` (Streamable HTTP)
- **Sign-in:** your NixGuard account (OAuth), or a NixGuard API key as `Authorization: Bearer <key>`
- **Access:** read-only. It cannot change settings, run fixes or delete anything.
- **Registry:** `io.github.thenexlabs/nixguard` in the official MCP Registry
- **Docs:** https://nixguard.com/mcp

## Gemini CLI

```bash
gemini extensions install https://github.com/thenexlabs/nixguard-mcp
```

## Cursor and other clients

Add `.mcp.json` from this repository to your project, or paste the address above into your client's "add MCP server" screen.

## Support

security@nixguard.com · Privacy: https://nixguard.com/privacy · Terms: https://nixguard.com/terms
