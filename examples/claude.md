# Connect AloZen to Anthropic Claude

AloZen is available as a live connector in the **Anthropic Claude Connectors Directory**, and can also be connected as a Remote MCP server using Streamable HTTP + OAuth 2.1.

## Prerequisites

- An active [AloZen](https://alozen.de/) business account ([14-day free trial](https://alozen.de/14-tage-test/), no credit card required)
- An Anthropic Claude account with Connectors / Remote MCP support

## Option 1: Install from the Claude Connectors Directory (Recommended)

1. Open **Claude** and navigate to **Settings → Connectors** (or browse the **Connectors Directory**).
2. Search for **AloZen** and click **Connect**.
3. Complete the **OAuth 2.1 + PKCE** authorization flow at `https://dashboard.alozen.de/oauth/consent` with your authorized AloZen business account.
4. Once connected, you can delegate tasks to your AloZen digital office employee directly from any Claude conversation.

## Option 2: Connect via Custom Remote MCP URL

If your Claude workspace uses custom Remote MCP connectors:

- **Name:** `AloZen`
- **Remote MCP Server URL:** `https://dashboard.alozen.de/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 + PKCE (auto-discovered via RFC 9728 / RFC 7591 — no static API keys required)

## Example Prompts

- *"Delegate a task to my AloZen digital office employee to summarize all open customer inquiries from today."*
- *"Ask AloZen to check the status of open customer follow-ups and list any items waiting for my approval."*
- *"Check the current status of AloZen task `<auftrag_id>`."*

*(German prompts work natively as well, e.g., „Beauftrage meinen AloZen-Mitarbeiter, den Stand aller offenen Kundenanliegen von heute zusammenzufassen.“)*

## Available Tools

| Tool | Mode | Purpose |
|---|---|---|
| `auftrag_geben` | Write / Action | Delegates an operational task to your AloZen digital office employee within your business's rules and approval gates. Returns a UUID `auftrag_id`. |
| `auftrag_ansehen` | Read-only | Retrieves live status, results, and open questions for an existing `auftrag_id`. |
