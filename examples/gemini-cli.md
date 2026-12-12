# Connect AloZen to Google Gemini CLI

AloZen publishes an official public extension for **Google Gemini CLI**: [alozen1/alozen-gemini-extension](https://github.com/alozen1/alozen-gemini-extension) (`v1.0.0`).

## Prerequisites

- An active [AloZen](https://alozen.de/) business account ([14-day free trial](https://alozen.de/14-tage-test/), no credit card required)
- [Google Gemini CLI](https://geminicli.com) installed (`npm install -g @google/gemini-cli`)

## 1. Install the Extension

```bash
gemini extensions install https://github.com/alozen1/alozen-gemini-extension
```

## 2. Authenticate via OAuth 2.1

Start Gemini CLI and authorize your AloZen account:

```text
/mcp auth alozen
```

Your browser opens the AloZen OAuth 2.1 consent screen (`https://dashboard.alozen.de/oauth/consent`). Sign in with your authorized AloZen account and approve least-privilege access.

## 3. Delegate Tasks from the Terminal

Once authenticated, Gemini CLI has access to `auftrag_geben` and `auftrag_ansehen`:

- *"Beauftrage meinen AloZen-Mitarbeiter, den Status aller offenen Kundenanliegen von heute zusammenzufassen."*
- *"Prüfe den aktuellen Stand meines AloZen-Auftrags `<auftrag_id>`."*

Every task runs under the exact same tenant isolation, role permissions, and business approval rules as WhatsApp and the AloZen Dashboard.
