<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bugbug-wordmark-dark.png">
    <img src="assets/bugbug-wordmark-light.png" alt="BugBug" width="280">
  </picture>
</p>

<h1 align="center">BugBug MCP Server &amp; Agent Plugin</h1>

<p align="center">
  The official BugBug MCP server and agent plugin.<br>
  Plan, create, run, monitor and debug end-to-end tests in <a href="https://bugbug.io">BugBug</a> from your AI agent.
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=io.bugbug"><img src="https://img.shields.io/badge/MCP_Registry-io.bugbug%2Fmcp-7C3AED" alt="MCP Registry: io.bugbug/mcp"></a>
  <!-- TODO: after DEV-5880, check the connector id on Glama and update both URLs below -->
  <a href="https://glama.ai/mcp/connectors/io.bugbug/mcp"><img src="https://glama.ai/mcp/connectors/io.bugbug/mcp/badges/score.svg" alt="Glama score"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

---

BugBug MCP is a hosted, remote MCP server. There is nothing to install or run: connect your AI client to the URL below and sign in with your BugBug account.

```
https://mcp.bugbug.io/mcp
```

Listed in the official MCP Registry as **`io.bugbug/mcp`**. Transport: Streamable HTTP. Authentication: OAuth (your BugBug account) or a project API token.

## Quick start

### Coding agents: plugin with skills

For Claude Code, Cursor, VS Code (GitHub Copilot) and Codex, install the BugBug plugin. It adds the MCP connection **and** BugBug skills that guide your agent through test planning, authoring, debugging and refactoring. Skills provide safe workflow guidance; MCP supplies the live BugBug data and actions.

```sh
npx @bugbug-io/cli plugin --agent=<agent>
```

Choose one client: `claude`, `cursor`, `vscode`, `codex` or `copilot`. Requires Node.js 24 or newer. Add `--dry-run` to preview the changes. The installer does not take a token: restart your client if needed, then complete its MCP OAuth sign-in.

### ChatGPT and Claude apps

[![Add BugBug to ChatGPT](https://img.shields.io/badge/ChatGPT-Add_BugBug_plugin-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/plugins/plugin_asdk_app_6ad091fd65108191b9017fc83b6883e4)

- **ChatGPT:** open the BugBug plugin with the button above, install it and sign in with your BugBug account. Then type `@` in a chat and select **BugBug**.
- **Claude (claude.ai and Claude Desktop):** add a custom connector with the URL `https://mcp.bugbug.io/mcp`. Step-by-step instructions are in [Setup per client](#setup-per-client).

### Setup per client

<details>
<summary><b>Claude (claude.ai and Claude Desktop)</b></summary>

1. Go to **Settings → Connectors → Add custom connector**.
2. Name it `BugBug`, set the URL to `https://mcp.bugbug.io/mcp`, leave the advanced OAuth settings empty and click **Add**.
3. Click **Connect** and finish the BugBug sign-in in your browser.
4. In a new chat, open the tools menu and turn on **BugBug**.

On Team and Enterprise plans, an organization owner adds the connector under **Organization settings → Connectors**. Members then connect it in their own **Settings → Connectors**.
</details>

<details>
<summary><b>Claude Code</b></summary>

```sh
npx @bugbug-io/cli plugin --agent=claude
```

Restart the client if needed, then complete the BugBug sign-in.
</details>

<details>
<summary><b>Cursor</b></summary>

```sh
npx @bugbug-io/cli plugin --agent=cursor
```

Restart the client if needed, then complete the BugBug sign-in.
</details>

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

```sh
npx @bugbug-io/cli plugin --agent=vscode
```

Restart the client if needed, then complete the BugBug sign-in.
</details>

<details>
<summary><b>Codex</b></summary>

```sh
npx @bugbug-io/cli plugin --agent=codex
```

Restart the client if needed, then complete the BugBug sign-in.
</details>

<details>
<summary><b>Other MCP clients</b></summary>

Point any client that supports remote MCP servers over Streamable HTTP at `https://mcp.bugbug.io/mcp`. Clients that support OAuth sign in automatically. Add this to the client's MCP config, keeping your existing server entries:

```json
{
  "mcpServers": {
    "bugbug": {
      "type": "http",
      "url": "https://mcp.bugbug.io/mcp"
    }
  }
}
```

Check your client's docs for where its config file lives.
</details>

<details>
<summary><b>Using an API token instead of OAuth</b></summary>

For CI, scripts or clients without OAuth support, send a BugBug project API token in the `Authorization` header. Create the token in BugBug under **Integrations → API Token**.

```json
{
  "mcpServers": {
    "bugbug": {
      "type": "http",
      "url": "https://mcp.bugbug.io/mcp",
      "headers": {
        "Authorization": "Bearer <BUGBUG_API_TOKEN>"
      }
    }
  }
}
```

A missing or invalid token returns HTTP 401. Keep the token out of version control, and send it only over HTTPS.
</details>

## Try these prompts

- *"Plan test coverage for the checkout flow on example.com."*
- *"Create a test for the signup form and run it in the cloud."*
- *"Why did the last run of the Login suite fail? Show me the failing step."*
- *"Find duplicated steps across my tests and suggest reusable components."*
- *"Summarize this week's test runs: what is flaky and what got fixed?"*

## What you get

- **Turn requirements into coverage**: use BugBug's workflow guidance and live project context to plan coverage, then create tests from an approved plan.
- **Build with live BugBug context**: MCP tools and workflow prompts, combined with skills, let your agent inspect the tests, suites, profiles and project details it needs.
- **Debug from evidence**: investigate failed runs with run details, failure diagnostics, screenshots and DOM snapshots, guided by a safe debugging workflow.
- **Keep suites reliable as they grow**: review selectors, tests, reusable components and suites with BugBug-specific guidance before making targeted improvements.
- **Turn run history into decisions**: summarize project and run health for actionable QA and product insights, using live data instead of guesswork.

See the full, up-to-date list of tools in the [MCP tool reference](https://docs.bugbug.io/ai-testing/mcp/mcp-tools).

### Bundled skills

| Skill | What it does |
| --- | --- |
| `bugbug-context-discovering` | Discover the BugBug project, repository and tested-application context. |
| `bugbug-feedback-reporting` | Report a BugBug fault to the BugBug team, after you agree. |
| `bugbug-project-reporting` | Create read-only project health reports for PM and QA audiences. |
| `bugbug-selectors-authoring` | Author, review, repair and optimize element selectors. |
| `bugbug-steps-authoring` | Choose step types and create or update step payloads. |
| `bugbug-test-run-debugging` | Investigate test runs and classify failures. |
| `bugbug-tests-authoring` | Create and maintain tests from an approved plan. |
| `bugbug-tests-planning` | Plan end-to-end and UI test coverage. |
| `bugbug-tests-refactoring` | Analyze and refactor tests, groups, components and suites. |
| `bugbug-use-bugbug-scripting` | Run JavaScript against the BugBug SDK with `bugbug_run_code_in_sandbox`. |
| `bugbug-yaml-authoring` | Create, validate, repair and explain BugBug YAML. |

## Plans and access

- **MCP server:** available on every paid BugBug plan.
- **Skills:** available on all BugBug plans.

New to BugBug? [Start a free trial](https://bugbug.io) or see [pricing](https://bugbug.io/pricing/).

## What the MCP server can do

The MCP server acts in your BugBug account with the access you grant at sign-in. Besides reading data, its tools can:

- **Delete** tests, steps, groups and components, suites, folders (including everything inside them), tags, schedules, files, test inbox emails, and visual regression reference screenshots.
- **Change** existing tests, steps, suites, variables, tags, schedules, and project settings, and accept new visual regression baselines.
- **Run** tests, suites, and schedules, and stop runs. A run drives a real browser against your application, so its steps can submit forms, send messages, make purchases, or delete data there. A schedule keeps running until you disable or delete it.
- **Send** data to BugBug: files you upload, questions asked to the BugBug docs assistant, usage events, and fault reports. A fault report is sent only after you agree and holds a short description of the problem, not your conversation.

The server has no tools that publish content, make payments to BugBug, or change who has access to your account. Changes to BugBug resources require your explicit authorization in the client.

## Security and privacy

- Sign-in uses OAuth with your BugBug account. Your client never sees your password.
- [Privacy policy](https://bugbug.io/privacy-policy/) · [Terms of service](https://bugbug.io/terms-of-service/)

To report a security vulnerability, email **support@bugbug.io** with "Security" in the subject. Please do not open a public issue for security reports.

## Documentation

- [BugBug MCP docs](https://docs.bugbug.io/ai-testing/mcp): setup per client, authentication, troubleshooting
- [MCP tool reference](https://docs.bugbug.io/ai-testing/mcp/mcp-tools)
- [BugBug documentation](https://docs.bugbug.io)

## Support

- Questions and help: **support@bugbug.io** or [bugbug.io/contact](https://bugbug.io/contact/)
- Bugs and feature requests for the MCP server or plugin: [GitHub Issues](https://github.com/bugbug-io/agent-plugin/issues)

## License

[MIT](LICENSE.md) © BugBug
