# Ironclad for Google Antigravity

Search your Ironclad contract repository in plain language and manage contract obligations from Antigravity. Every result respects the permissions of the Ironclad user who signs in.

## Requirements

- An Ironclad account. Your admin must have the Ironclad MCP server enabled for your company.
- Obligation tools require the Ironclad Obligations add-on.

## Setup

1. Install the **Ironclad** plugin from the Antigravity Marketplace.
2. When prompted, enter your **Ironclad region**:

   | Region | Value | Sign-in domain |
   | --- | --- | --- |
   | North America | `na1` | `na1.ironcladapp.com` |
   | Europe | `eu1` | `eu1.ironcladapp.com` |
   | Demo / sandbox | `demo` | `demo.ironcladapp.com` |

   Enter only the lowercase value, for example `na1`. Do not enter `NA1` or the full domain.

3. Turn the plugin on. Antigravity opens a browser window to sign in to Ironclad. Sign in and approve access.

Antigravity stores the token locally and refreshes it automatically. To switch accounts, sign out of the Ironclad server under **Customizations > MCP**.

## Limitations

- FedRAMP (NA2) is not supported.
- Antigravity Remote Agents are not supported yet. Use the plugin in the Antigravity desktop app, CLI, or IDE.

## Tools

| Tool | What it does |
| --- | --- |
| `conversational_search` | Natural-language contract search, for example "NDAs governed by California law that expire in the next 12 months". Read-only. |
| `list_obligations`, `get_obligation`, `list_obligation_types` | Read contractual obligations tied to Ironclad records. |
| `create_obligation`, `update_obligation` | Create or update obligations (type, name, description, status, owner). |

The plugin includes a rule that asks the agent to show you the change and get your confirmation before it creates or updates an obligation.

## Example prompts

- Find all active NDAs expiring in the next 90 days
- Do we have an active agreement with Acme, and what kind is it?
- List all contracts with a total contract value greater than $1,000,000

## Authentication and data

The plugin connects to Ironclad's hosted MCP server over HTTPS with OAuth 2.0 (PKCE). Antigravity never sees your Ironclad password, and Ironclad enforces the same user and group permissions as the Ironclad app.

## Support

- [Ironclad MCP Server overview](https://support.ironcladapp.com/hc/en-us/articles/39887091143319-Ironclad-MCP-Server)
- [Connect an MCP client to Ironclad](https://support.ironcladapp.com/hc/en-us/articles/39887632957463-Connect-an-MCP-Client-to-Ironclad-MCP-Server)
- Contact Ironclad Support through the Help Center.
