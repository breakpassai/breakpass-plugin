# BreakPass: WhatsApp, SMS and Call Alerts for AI Agents

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-breakpassai-breakpass-plugin-3c04e628/badge.svg)](https://www.tensorblock.co/mcp/servers/github-breakpassai-breakpass-plugin-3c04e628)
[![AllMCPs Verified](https://allmcps.com/api/badge/breakpass)](https://allmcps.com/mcp/breakpass?verify=811490e8-160a-45a9-afb1-32f0ec53bed2)

Get a WhatsApp from your AI agent when something needs you. BreakPass lets your AI agents send you alerts by WhatsApp, SMS and call, and keeps trying until you acknowledge. BreakPass is a product of X Labs L.L.C-FZ ([breakpass.ai](https://breakpass.ai)).

This repository holds the plugin and extension files only: manifests, a skill and the Grok Bot template. The BreakPass server is not in this repository. It is a remote MCP server at `https://mcp.breakpass.ai/mcp` (Streamable HTTP, OAuth 2.1 with PKCE).

**Requires a BreakPass account** ([breakpass.ai](https://breakpass.ai)). A paid plan is needed to send alerts; see [pricing](https://breakpass.ai/pricing/). Sign-in happens in your browser when your agent connects; this repository contains no keys or tokens.

Listed on: [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=breakpass) (`ai.breakpass/whatsapp-sms-call-alerts`) and [Glama](https://glama.ai/mcp/connectors/ai.breakpass/whatsapp-sms-call-alerts).

## Example prompts

Tell your agent in plain words how to reach you:

- "Send me a WhatsApp when my flight check-in opens."
- "Call me if the client hasn't replied by 5pm."
- "WhatsApp me when the new orders are packed."
- "If the report is ready, send me an SMS, and call me if I don't answer."

## Install

Each client needs the same server address: `https://mcp.breakpass.ai/mcp` (Streamable HTTP, sign-in with OAuth).

| Client | Steps |
|---|---|
| **Cursor** | [Add to Cursor](https://cursor.com/install-mcp?name=breakpass&config=eyJ1cmwiOiJodHRwczovL21jcC5icmVha3Bhc3MuYWkvbWNwIn0=). Cursor asks you to confirm, then opens BreakPass sign-in. |
| **Claude** (claude.ai, Desktop) | Settings, Connectors, Add custom connector. Paste the address and sign in. |
| **Claude Code** | `claude mcp add --transport http breakpass https://mcp.breakpass.ai/mcp`, then run `/mcp` and sign in. |
| **ChatGPT** | Open Settings › Plugins › Browse directory › Add › Add custom MCP server, enter the name BreakPass and the address, and sign in. |
| **Grok** | grok.com, Connectors, Custom connector: paste the address and sign in. |
| **Gemini CLI** | `gemini extensions install https://github.com/breakpassai/breakpass-plugin` |
| **Any MCP client** | Add a remote server with the address above. See [llms-install.md](llms-install.md). |

## Tools

| Tool | What it does |
|---|---|
| `get_setup_status` | Shows which channels work and what is left to set up. |
| `list_workflows` | Lists Inform, Acknowledge and Escalate with their steps. |
| `send_whatsapp` | Sends one WhatsApp message to your verified number. |
| `send_sms` | Sends one SMS to your verified number. |
| `make_call` | Calls you and reads the message aloud. |
| `start_workflow` | Starts a workflow: Inform (one message), Acknowledge (up to three messages until you confirm) or Escalate (a message, then calls until acknowledged or the workflow ends). |
| `get_alert_status` | Says whether an alert was delivered, answered and acknowledged. |
| `cancel_alert` | Stops an alert that is no longer needed. |

The skill in `skills/get-started/SKILL.md` tells the agent when and how to alert you, and that an acknowledgement is not approval to act.

## What it does not do

BreakPass is **not designed or guaranteed for emergency or life-safety use**; delivery can fail, and it can't contact emergency services. An acknowledgement means you saw the alert; it is not a go-ahead for your agent. Your phone number never appears in a tool result.

## Files

- `plugin.json`, `mcp.json`, `skills/`: Agent Plugins layout (OpenAI, Codex).
- `.cursor-plugin/plugin.json`: Cursor. `.claude-plugin/plugin.json`, `.mcp.json`: Claude.
- `gemini-extension.json`, `GEMINI.md`: Gemini CLI.
- `server.json`: the official MCP Registry (`ai.breakpass/whatsapp-sms-call-alerts`).
- `clawhub/breakpass/SKILL.md`: the ClawHub skill (MIT-0).
- `grok-template/`: Ring Ring, the Grok Bot template (the full template is published from Grok Bot; this file is its short form).
- `assets/`: logos.

## For technical teams

Already use PagerDuty, Opsgenie or Pushover? Keep them for your servers and your on-call team. PagerDuty and Opsgenie are full incident management tools that engineers set up with monitors, schedules and rotas. Atlassian says Opsgenie will be shut down on 15 December 2027, and customers have until then to move to Jira Service Management ([Atlassian](https://www.atlassian.com/software/opsgenie/migration)). BreakPass is the small, simple piece for AI agents: any agent that supports MCP can start an alert by itself, with nothing else to wire up. If you only get push notifications today, from Pushover or ntfy for example, BreakPass adds WhatsApp messages and real phone calls that keep going until you acknowledge. For a solo builder or a small team, it may be all the alerting you need.

## Licence

MIT, except `clawhub/breakpass/`, which is MIT-0. See [LICENSE](LICENSE).

Website: [breakpass.ai](https://breakpass.ai). Pricing: [breakpass.ai/pricing](https://breakpass.ai/pricing/). Docs: [breakpass.ai/docs/mcp](https://breakpass.ai/docs/mcp/).
Contact: [hello@breakpass.ai](mailto:hello@breakpass.ai) or [breakpass.ai/support](https://breakpass.ai/support/). Privacy: [breakpass.ai/privacy](https://breakpass.ai/privacy/). Terms: [breakpass.ai/terms](https://breakpass.ai/terms/).
