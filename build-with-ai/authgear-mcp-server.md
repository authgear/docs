---
description: >-
  Connect AI agents such as Claude Code and Codex to the Authgear MCP
  server, so they can read and change your projects' settings.
---

# Authgear MCP Server

The Authgear MCP server lets an AI agent manage your Authgear projects on your behalf. Once connected, you can ask your agent things like "turn on passkeys for my project" or "why can't my users sign up with a phone number?", and it reads and updates the project's configuration for you.

The agent can:

| Tool | What it does |
| --- | --- |
| `list_projects` | List the projects you collaborate on |
| `get_project_config` | Read a project's configuration (`authgear.yaml`) |
| `update_project_config` | Replace a project's configuration |

It cannot change secrets, such as an OAuth provider's client secret, or your project's templates, translations, collaborators, domains or billing. Set those in the portal. A change the portal would reject, or one your plan doesn't allow, is rejected through MCP too, and the agent is told what to fix.

## How it works

The MCP server is part of the Authgear portal, at:

```
<portal origin>/api/mcp
```

For Authgear Cloud, that is `https://portal.authgear.com/api/mcp`.

When you connect an agent, it opens your browser so you can sign in to the portal with your usual account. A consent screen names the agent and asks you to allow it to:

* **View your Authgear projects and their configuration** (`projects:read`)
* **Change the configuration of your Authgear projects** (`projects:write`)

The agent then acts as you. It can reach every project you are an owner or editor of. Each change is recorded in the project's audit log under your name, together with the agent that made it.

{% hint style="warning" %}
`update_project_config` replaces the whole configuration file. Review the changes your agent proposes before you approve them, especially in a production project.
{% endhint %}

## Authgear Cloud

Install the **Authgear plugin**. It bundles the MCP server with the [Authgear Skills](ai-coding-tools/README.md), so your agent can both change your project settings and add Authgear to your app.

{% tabs %}
{% tab title="Claude Code" %}
1. Add the marketplace and install the plugin:

   ```
   /plugin marketplace add authgear/authgear-skills
   /plugin install authgear@authgear-skills
   ```
2. Run `/mcp`, choose **plugin:authgear:authgear-portal**, and sign in to Authgear in your browser.
{% endtab %}

{% tab title="Codex" %}
1. Add the marketplace and install the plugin:

   ```shellscript
   codex plugin marketplace add authgear/authgear-skills
   codex plugin add authgear@authgear-skills
   ```
2. Sign in to Authgear in your browser:

   ```shellscript
   codex mcp login authgear-portal
   ```
{% endtab %}
{% endtabs %}

### Other agents

For an agent the plugin doesn't support, add the MCP server by hand as a remote (Streamable HTTP) server:

```
https://portal.authgear.com/api/mcp
```

Then sign in to Authgear in your browser when the agent asks you to. The agent must support OAuth sign-in with [Client ID Metadata Document (CIMD)](../get-started/auth-for-mcp/client-id-metadata-document.md). To add the skills too, see [Skills for AI Agent](ai-coding-tools/README.md).

## Other deployments

The plugin always connects to Authgear Cloud. If you run Authgear yourself, use the plugin (or `npx skills`) for the skills only, and add the MCP server of your own portal by hand. Replace `https://portal.example.com` below with your portal's origin.

{% tabs %}
{% tab title="Claude Code" %}
1. Install the plugin for the skills, as for [Authgear Cloud](#authgear-cloud). Its MCP server will fail to connect, since it points to Authgear Cloud; you can disable it in `/mcp`.
2. Add your portal's MCP server:

   ```shellscript
   claude mcp add --transport http --scope user authgear https://portal.example.com/api/mcp
   ```

   `--scope user` makes it available in all your projects. Leave it out to add it to the current project only.
3. Run `/mcp`, choose **authgear**, and sign in.
{% endtab %}

{% tab title="Codex" %}
1. Install the plugin for the skills, as for [Authgear Cloud](#authgear-cloud). Skip `codex mcp login authgear-portal`, since that server points to Authgear Cloud.
2. Add your portal's MCP server and sign in:

   ```shellscript
   codex mcp add authgear --url https://portal.example.com/api/mcp
   codex mcp login authgear
   ```
{% endtab %}
{% endtabs %}

### Enable the MCP server on your deployment

Run this once, with the same environment as your portal, so agents can sign in to the MCP server:

```shellscript
authgear-portal internal mcp setup --app-id <portal's project ID> --portal-origin https://portal.example.com
```

The portal's project ID is usually `accounts`.

## Disconnect an agent

To stop an agent from accessing your projects, remove it from your account's **Authorized apps** in the portal's account settings, then remove the MCP server from the agent.
