# AloZen Remote MCP — Examples & Client Setup
[![mcptry](https://mcptry.com/badge/io.github.alozen1/alozen)](https://mcptry.com/servers/io.github.alozen1/alozen)

Official integration examples, client configurations, and MCP Registry manifest (`server.json`) for the **AloZen Remote MCP Server** (`https://dashboard.alozen.de/mcp`).

## What is AloZen?

[AloZen](https://alozen.de/) is a cross-industry B2B digital office employee for small and medium-sized businesses (SMEs / KMU). It handles customer service across **Phone**, **WhatsApp Business** (official Meta Cloud API), **Email**, **Webchat**, and **Social Media**, and executes internal office tasks in the software a business already uses.

Through the **AloZen Remote MCP Server**, authorized business owners and team members can delegate tasks to their AloZen digital office employee and check live task status directly from **Claude**, **Google Gemini CLI**, or any MCP-compatible client supporting **Streamable HTTP + OAuth 2.1**.

---

## Remote MCP Endpoint

| Property | Value |
|---|---|
| **Endpoint URL** | `https://dashboard.alozen.de/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 + PKCE (`S256`), Dynamic Client Registration (RFC 7591), Protected Resource Metadata (RFC 9728) |
| **Consent Screen** | `https://dashboard.alozen.de/oauth/consent` |
| **MCP Registry Name** | `io.github.alozen1/alozen` (see [`server.json`](./server.json)) |

### Exposed MCP Tools

| Tool | Mode | Description |
|---|---|---|
| `auftrag_geben` | Write / Action | Delegates an operational office task to your AloZen digital office employee within your business's rules and approval gates. Returns a UUID `auftrag_id`. |
| `auftrag_ansehen` | Read-only | Reads live status, result, and open questions for an existing `auftrag_id`. |

---

## Quick Start by Platform

### 1. Anthropic Claude (Live in Claude Connectors Directory)

AloZen is live in the **Anthropic Claude Connectors Directory**. Search for **AloZen** in **Settings → Connectors** and authorize via OAuth 2.1.

See [examples/claude.md](./examples/claude.md) for full instructions and prompt examples.

### 2. Google Gemini CLI (Public Extension `v1.0.0`)

Install the official extension in one command:

```bash
gemini extensions install https://github.com/alozen1/alozen-gemini-extension
```

Then authenticate inside Gemini CLI with `/mcp auth alozen`.

See [examples/gemini-cli.md](./examples/gemini-cli.md) for details.

### 3. Generic MCP Clients (Streamable HTTP + OAuth 2.1)

For any MCP client that supports Streamable HTTP and OAuth 2.1 discovery (RFC 9728 / RFC 7591), add the server configuration from [examples/mcp-client-config.json](./examples/mcp-client-config.json):

```json
{
  "mcpServers": {
    "alozen": {
      "type": "streamable-http",
      "url": "https://dashboard.alozen.de/mcp"
    }
  }
}
```

No static API keys or tokens are stored in the configuration file — the client discovers the OAuth 2.1 authorization server automatically and completes PKCE consent in your browser.

### 4. OpenAI ChatGPT

The AloZen ChatGPT App / Plugin integration is currently **in review**.

---

## Security Model & Tenant Isolation

- **OAuth 2.1 + PKCE (S256):** Standards-based authorization with RFC 9728 Protected Resource Metadata and RFC 7591 Dynamic Client Registration.
- **Strict Server-Side Tenant Isolation:** OAuth tokens carry a least-privilege scope bound exclusively to the authenticated business tenant and `https://dashboard.alozen.de/mcp`, with zero direct database access.
- **Unified Business Rules & Approvals:** Tasks delegated via MCP execute under the exact same business rules, role permissions, financial limits, and approval gates configured in the AloZen Dashboard and used by WhatsApp.
- **GDPR (DSGVO) Compliance:** Configurable data retention periods and explicit consent before call recording. Details at [https://alozen.de/sicherheit-daten/](https://alozen.de/sicherheit-daten/).

---

## Pricing & 14-Day Free Trial (EUR Net)

All features are included in every plan. Plans differ only by monthly usage quotas:

| Plan | Monthly (net) | Annual (net) | Included Monthly Quotas |
|---|---:|---:|---|
| **AloZen S** | 199 € | 1,990 € | 200 cases · 500 phone min · 5 Deep Research · 50 SMS · 1 user |
| **AloZen M** | 499 € | 4,990 € | 600 cases · 1,500 phone min · 15 Deep Research · 150 SMS · 3 users |
| **AloZen L** | 1,199 € | 11,990 € | 1,600 cases · 4,000 phone min · 40 Deep Research · 400 SMS · 10 users |

- **14-day free trial:** No credit card required, no contract lock-in, no automatic paid renewal ([start free trial](https://alozen.de/14-tage-test/)).
- Full plan and overage details: [https://alozen.de/preise/](https://alozen.de/preise/).

---

## Links

- Website: [https://alozen.de/](https://alozen.de/)
- Pricing: [https://alozen.de/preise/](https://alozen.de/preise/)
- Integrations: [https://alozen.de/integrationen/](https://alozen.de/integrationen/)
- Gemini CLI Extension: [https://github.com/alozen1/alozen-gemini-extension](https://github.com/alozen1/alozen-gemini-extension)
- Help & Documentation: [https://alozen.de/hilfe/](https://alozen.de/hilfe/)
- Privacy Policy: [https://alozen.de/datenschutz/](https://alozen.de/datenschutz/)
- Terms of Service: [https://alozen.de/agb/](https://alozen.de/agb/)
- Imprint: [https://alozen.de/impressum/](https://alozen.de/impressum/)
- Support: [https://alozen.de/kontakt/](https://alozen.de/kontakt/) (`support@alozen.de`)

## License

MIT License — see [LICENSE](./LICENSE).
