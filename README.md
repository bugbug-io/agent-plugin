![BugBug logo](https://bugbug.io/favicon-96x96.png)

# BugBug Agent Plugin

Official BugBug MCP server and agent plugin. Listed in the MCP Registry as
`io.bugbug/mcp`.

Install BugBug's skills and hosted MCP connection into your AI client with the
BugBug CLI:

```sh
npx @bugbug-io/cli plugin --agent=<agent>
```

Choose exactly one supported client: `cursor`, `claude`, `vscode`, `codex`, or
`copilot`. Use `--dry-run` to preview the installation.

The installer does not accept `--token`. The AI client you select completes its
own MCP OAuth sign-in after installation. The plugin connects to the production
endpoint at `https://mcp.bugbug.io/mcp`.

## Features

- **Ready in one command** — Set up Claude Code, Codex, Cursor, GitHub Copilot,
  or VS Code with the BugBug CLI; the selected client completes OAuth sign-in.
- **Turn requirements into coverage** — Use BugBug's workflow guidance and live
  project context to plan coverage, then create tests from an approved plan.
- **Build with live BugBug context** — Combine **80 MCP tools** and **8 workflow
  prompts** with **11 skills** so your agent can inspect the tests, suites,
  profiles, and project details it needs.
- **Debug from evidence** — Investigate failed runs with run details, failure
  diagnostics, screenshots, and DOM snapshots, guided by a safe debugging
  workflow.
- **Keep suites reliable as they grow** — Review selectors, tests, reusable
  components, and suites with BugBug-specific guidance before making targeted
  improvements.
- **Turn run history into decisions** — Summarize project and run health for
  actionable QA and product insights, using live data instead of guesswork.

Skills provide safe workflow guidance; MCP supplies the live BugBug data and
actions. Changes to BugBug resources require the user's explicit authorization.

## What you get

Skills are available on all BugBug plans. MCP access requires Pro or higher.

### Bundled skills

| Skill                        | Capability                                                               |
| ---------------------------- | ------------------------------------------------------------------------ |
| `bugbug-context-discovering` | Discover the BugBug project, repository, and tested-application context. |
| `bugbug-feedback-reporting`  | Report a BugBug fault to the BugBug team, after you agree.              |
| `bugbug-project-reporting`   | Create read-only project health reports for PM and QA audiences.         |
| `bugbug-selectors-authoring` | Author, review, repair, and optimize element selectors.                  |
| `bugbug-steps-authoring`     | Choose step types and create or update step payloads.                    |
| `bugbug-test-run-debugging`  | Investigate test runs and classify failures.                             |
| `bugbug-tests-authoring`     | Create and maintain tests from an approved plan.                         |
| `bugbug-tests-planning`      | Plan end-to-end and UI test coverage.                                    |
| `bugbug-tests-refactoring`   | Analyze and refactor tests, groups, components, and suites.              |
| `bugbug-use-bugbug-scripting`          | Run JavaScript against the BugBug SDK with `bugbug_run_code_in_sandbox`.          |
| `bugbug-yaml-authoring`      | Create, validate, repair, and explain BugBug YAML.                       |

## What the MCP server can do

The plugin connects to BugBug's hosted MCP server, which acts in your BugBug
account with the access you grant at sign-in. Besides reading data, its tools can:

- **Delete** tests, steps, groups and components, suites, folders (including
  everything inside them), tags, schedules, files, test inbox emails, and visual
  regression reference screenshots.
- **Change** existing tests, steps, suites, variables, tags, schedules, and
  project settings, and accept new visual regression baselines.
- **Run** tests, suites, and schedules, and stop runs. A run drives a real
  browser against your application, so its steps can submit forms, send
  messages, make purchases, or delete data there. A schedule keeps running until
  you disable or delete it.
- **Send** data to BugBug: files you upload, questions asked to the BugBug docs
  assistant, usage events, and fault reports. A fault report is sent only after
  you agree and holds a short description of the problem, not your conversation.

The server has no tools that publish content, make payments to BugBug, or change
who has access to your account.

## When to use it

Use the plugin when you want an AI coding client to work with BugBug tests and
test results. Use its skills for workflow guidance and its MCP connection for
live BugBug data, runs, exports, diagnostics, and explicit mutations.

For the complete MCP registry, see the [MCP server docs](https://docs.bugbug.io/ai-testing/mcp/mcp-tools).
