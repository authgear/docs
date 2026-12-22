---
description: >-
  Install Authgear Skills to help AI coding agents such as Claude Code, Cursor,
  Codex and Gemini CLI add Authgear login to your projects correctly.
---

# Skills for AI Agent

[Authgear Skills](https://github.com/authgear/authgear-skills) are installable skills for AI coding agents (Claude Code, Codex, Cursor, OpenCode, Gemini CLI, and similar) to integrate Authgear into your projects.

### Install

**Claude Code and Codex:** install the Authgear plugin. It includes these skills and the [Authgear MCP server](../authgear-mcp-server.md), which also lets your agent change your projects' settings. See [Authgear MCP Server](../authgear-mcp-server.md) for the steps.

**Other agents:** in your project, run:

```shellscript
npx skills add authgear/authgear-skills
```

To install a single skill, add `--skill <name>`, for example `--skill authgear-integration`.

Or clone [the repo](https://github.com/authgear/authgear-skills) and point the skills path of your coding agent to the `skills` folder.

### Available skills

| Skill | When to use |
| --- | --- |
| **authgear-integration** | Integrate Authgear authentication into web, mobile and backend apps: SDK setup, login and logout, protected routes, and JWT validation in your backend |
| **authgear-build-custom-ui** | Build a [Custom UI](../../customization/ui-customization/custom-ui/README.md) for login, signup and forgot password on the [Authentication Flow API](../../customization/ui-customization/custom-ui/authentication-flow-api.md), pick its look, deploy it, and update it when your authentication flow changes |

### Example prompts

You can try these example prompts in your project:

* "Add Authgear authentication to my React app with login/logout buttons and a protected dashboard page"
* "Integrate Authgear into my React Native app with login flow and user setting screen"
* "Protect my Express.js API endpoints with JWT token validation using Authgear"
* "Create a user profile page that displays email and phone number from Authgear"
* "Build a custom UI for my Authgear authentication flow"
