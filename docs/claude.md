# Raiven for Claude

Connect **Claude Cowork**, **claude.ai**, **Claude Desktop**, and **Claude mobile** to [Raiven](https://www.raiven.com) through Raiven's hosted MCP server at `https://mcp.raiven.com/mcp`.

A custom remote connector is saved on your Claude account, so once you add and connect Raiven, it is available across Claude Cowork, claude.ai, Claude Desktop, and Claude mobile.

## Prerequisites

- A Raiven account. There is no separate sign-up; you sign in with your usual Raiven email one-time code.
- A Claude plan that supports custom connectors. Claude Cowork requires a paid plan (Pro, Max, Ultra, Team, or Enterprise; on Enterprise, an admin may also need to enable Cowork).

This guide covers hosted Claude apps (Claude Cowork, claude.ai, Claude Desktop, and Claude mobile). The OAuth client ID below does not apply to Claude Code.

## Connection details

Use these values when adding the Raiven custom connector in Claude:

| Field | Value |
| --- | --- |
| **Server URL** | `https://mcp.raiven.com/mcp` |
| **Connector name** | `Raiven` |
| **Sign-in method** | **OAuth** → **Your own OAuth client** |
| **Client ID** | `LgCROOUjSeGFmhmnpagwQgDc5ufuJgTP` |
| **Client Secret** | *(leave blank)* |
| **Sign in when needed** | Off |

- The Client ID identifies Raiven's public PKCE (`S256`) OAuth client for Claude. It is public, and there is no client secret.
- Choose **Your own OAuth client**. Do not select Claude's OAuth client (CIMD) or automatic registration.
- This client is authorized for `raiven:read`, `raiven:write`, `raiven:send`, `raiven:mail`, and `offline_access`. Claude requests these permissions automatically during sign-in; you do not need to enter scopes manually.

## Pro, Max, and Ultra

1. In Claude, open **Customize → Connectors** and select **Add custom connector**.
2. Enter `https://mcp.raiven.com/mcp` as the server URL and continue.
3. Name the connector **Raiven**.
4. Choose **OAuth**, then select **Your own OAuth client** (not CIMD / Claude's OAuth client or automatic registration).
5. Paste the Client ID: `LgCROOUjSeGFmhmnpagwQgDc5ufuJgTP`.
6. Leave **Client Secret** blank.
7. Leave **Sign in when needed** off.
8. Select **Add**.
9. Select **Connect**, enter your Raiven email address and the one-time code Raiven emails you, and approve the consent screen.
10. Enable **Raiven** in your Cowork task or chat.

## Team and Enterprise

On Team and Enterprise plans, an Organization Owner adds the custom connector once for the organization, and each member connects with their own Raiven account.

### 1. Add the connector (Organization Owner)

1. Open **Organization settings → Connectors** and select **Add → Custom → Web**.
2. Enter `https://mcp.raiven.com/mcp` as the server URL and name the connector **Raiven**.
3. Choose **OAuth**, then select **Your own OAuth client** (not CIMD / Claude's OAuth client or automatic registration).
4. Paste the Client ID: `LgCROOUjSeGFmhmnpagwQgDc5ufuJgTP`.
5. Leave **Client Secret** blank and leave **Sign in when needed** off.
6. Add the connector for the organization.

On Enterprise plans, an Organization Owner, Primary Owner, or a custom role with Manage access to Libraries can add organization connectors.

### 2. Connect your account (each member)

1. Open **Customize → Connectors**, find **Raiven**, and select **Connect**.
2. Enter your Raiven email address and the one-time code Raiven emails you, then approve the consent screen.
3. Enable **Raiven** in your Cowork task or chat.

Each member signs in as their own Raiven user and only has access to their own organization and active branch in Raiven.

## Using Raiven in Claude Cowork and chats

- Enable **Raiven** in the Cowork task or chat where you want Claude to use your Raiven tools.
- Read-only tools can run without per-call approval prompts, while write and send tools ask for your approval before running. On Team and Enterprise plans, organization admins can configure connector tool approval policies.
- See the [repository README](../README.md#signing-in) for the full list of permissions, available tools, data handling, and what Raiven MCP can't do.

## Changing settings or disconnecting

- **Changing auth settings:** Claude custom connector auth settings cannot be edited in place later. If you need to change the URL, OAuth option, or Client ID, remove the **Raiven** connector and add it again.
- **Disconnecting:** Open **Customize → Connectors**, select **Raiven**, and disconnect it. On Pro, Max, or Ultra, you can also remove the connector there. On Team or Enterprise, an Organization Owner removes the organization-wide connector under **Organization settings → Connectors**.

## Troubleshooting

- **Sign-in fails immediately or registration fails:** Make sure you chose **Your own OAuth client** rather than CIMD / Claude's OAuth client or automatic registration, entered `https://mcp.raiven.com/mcp` as the URL, pasted `LgCROOUjSeGFmhmnpagwQgDc5ufuJgTP` as the Client ID, and left **Client Secret** blank. Because auth settings can't be edited in place, remove the connector and add it again if you picked a different option.
- **Tools prompt for sign-in or fail to connect:** Confirm **Sign in when needed** was left off when adding the connector, then reconnect from **Customize → Connectors**.
- **Account, sign-in, or data problems:** Email [support@raiven.com](mailto:support@raiven.com). Never include access tokens in an email or issue.
