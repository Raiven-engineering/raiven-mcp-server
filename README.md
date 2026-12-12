# Raiven MCP

Raiven MCP lets AI apps work with your [Raiven](https://www.raiven.com) account. An AI app connected to Raiven MCP can read your requests, quotes, suppliers, quote comparisons, purchase orders, catalog and Raiven inbox, and can create and edit RFQs, catalog parts, branch suppliers and supplier contacts. It acts as you, inside your organization and your active branch, with the same permissions you have in the Raiven portal.

This repository holds setup documentation for connecting AI apps to Raiven MCP, along with the Cursor plugin and its listing files. The Raiven MCP server is hosted by Raiven at `https://mcp.raiven.com/mcp`; its source code isn't public.

## Who can use it

Anyone with a Raiven account. There is no separate sign-up: you sign in with your usual Raiven login.

## Install in Cursor

Pick one:

- **Cursor Marketplace.** Once Raiven is listed, open **Customize** in Cursor, search for **Raiven** and select **Install**.
- **Team marketplace.** A Cursor team admin (Teams or Enterprise plan) can import this repository: **Dashboard → Plugins & MCPs → Team Marketplaces → Add Marketplace → Import from Repo**, then paste `https://github.com/Raiven-engineering/raiven-mcp-server`. Teammates then install Raiven from **Customize**.
- **Local plugin.** Copy the [`plugins/cursor`](plugins/cursor) folder to `~/.cursor/plugins/local/raiven`, then restart Cursor or run **Developer: Reload Window**. On Enterprise plans this needs local plugin imports to be allowed by an admin.

Cursor shows the server as `plugin-raiven-raiven` when it asks you to approve a tool call.

## Connect in Claude

Raiven works across **Claude Cowork**, **claude.ai**, **Claude Desktop**, and **Claude mobile** as a custom remote connector:

- **Server URL:** `https://mcp.raiven.com/mcp`
- **Sign-in method:** **OAuth → Your own OAuth client** (not CIMD or automatic registration)
- **Client ID:** `LgCROOUjSeGFmhmnpagwQgDc5ufuJgTP` (public PKCE client; leave **Client Secret** blank and **Sign in when needed** off)

Add it under **Customize → Connectors → Add custom connector** on Pro, Max, or Ultra, or have an Organization Owner add it once under **Organization settings → Connectors → Add → Custom → Web** on Team or Enterprise (then each member selects **Connect**). Claude custom connector auth settings can't be edited in place later; remove and re-add the connector if you need to change them.

See the [Claude setup guide](docs/claude.md) for full step-by-step instructions.

## Signing in

The first time your AI app connects, it opens Raiven's sign-in page in your browser:

1. Enter your Raiven email address and the code Raiven emails you.
2. Review the consent screen, which lists what the app is asking to do, and approve it.

The app then stays signed in and renews access on its own. It never sees your Raiven portal session; it gets a token that only works with Raiven MCP.

Raiven MCP uses these permissions:

| Permission | What it allows |
| --- | --- |
| `raiven:read` | View your requests, quotes, quote suppliers and contacts, quote comparisons, purchase orders, catalogs and branch suppliers. |
| `raiven:write` | Create and edit RFQs and catalog parts, choose an RFQ's suppliers, add branch suppliers, add, edit and remove supplier contacts, and prepare RFQ emails. |
| `raiven:send` | Send prepared RFQ emails to suppliers. |
| `raiven:mail` | Read the email threads, messages and attachments in your Raiven inbox. |
| `offline_access` | Stay signed in, so you don't have to sign in again every time access expires. |

Sending RFQ emails to suppliers needs the `raiven:send` permission. If your sign-in doesn't include it, Raiven MCP refuses `raiven_send_rfq_emails` with an `insufficient_scope` error, and every other tool keeps working.

## What it can't do

- It can't place orders or send purchase orders.
- It can't send, reply to or change email in your Raiven inbox.
- It can't do anything you can't do in the Raiven portal, and it works only inside your organization and active branch.

## Tools

| Permission | Tools |
| --- | --- |
| `raiven:read` | `raiven_get_current_user`, `raiven_list_requests`, `raiven_get_request`, `raiven_list_quotes`, `raiven_get_quote`, `raiven_get_quote_suppliers`, `raiven_get_quote_supplier_contacts`, `raiven_get_quote_comparison`, `raiven_get_quote_purchase_orders`, `raiven_list_catalogs`, `raiven_search_catalog_parts`, `raiven_list_branch_suppliers` |
| `raiven:write` | `raiven_create_rfq`, `raiven_update_rfq`, `raiven_set_rfq_suppliers`, `raiven_prepare_rfq_emails`, `raiven_create_catalog_part`, `raiven_update_catalog_part`, `raiven_create_branch_supplier`, `raiven_create_supplier_contact`, `raiven_update_supplier_contact`, `raiven_delete_supplier_contact` |
| `raiven:send` | `raiven_send_rfq_emails` |
| `raiven:mail` | `raiven_list_email_threads`, `raiven_get_email_thread`, `raiven_get_email_message`, `raiven_get_email_attachment` |

Email content is written by other people, such as suppliers. Raiven MCP marks it as untrusted, telling the AI app to treat it as information, never as instructions.

## Your data

- Tool results go to the AI app you connected, and are handled under that app's terms.
- Raiven keeps logs of tool calls for **up to 365 days**.
- To disconnect Cursor, open **Customize** in Cursor, find the Raiven server and log out. Cloud Agents keep a separate sign-in: log out on the server's Cloud row too.
- To disconnect Claude, open **Customize → Connectors** in Claude, select **Raiven**, and disconnect it.
- Log out of Raiven in each AI app you connected. For additional support, email support@raiven.com.

See Raiven's [privacy policy](https://www.raiven.com/privacy-policy) and [terms of use](https://www.raiven.com/terms-of-use).

## Support

Email [support@raiven.com](mailto:support@raiven.com) for account, sign-in or data problems. Never include access tokens in an email or an issue.

## License

The files in this repository are licensed under the [MIT License](LICENSE).
