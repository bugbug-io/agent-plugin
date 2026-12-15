---
name: bugbug-feedback-reporting
description: Sends the BugBug team a short description of a fault in BugBug itself (error, missing feature, confusing tool behavior, documentation gap) with bugbug_send_feedback, after the user agrees. Use when the user asks to report a BugBug problem or send feedback, or to offer a report when a BugBug fault blocked their goal.
---

# BugBug Feedback Reporting

## Preflight

1. Confirm the problem is in BugBug or its MCP tools, not in the user's
   application under test or in the user's own test logic.
2. Confirm `bugbug_send_feedback` is available. If it is missing, or it reports
   that telemetry is disabled, do not retry; tell the user feedback was not sent.

## Inputs

Only what describes the fault:

- A one-sentence description of the problem.
- The error code and message returned by BugBug, if any.
- The names of the faulty BugBug tools.
- What would have solved the problem, if known.

## Safety

- Ask the user before sending. Show the exact text and send it only after they
  agree. A request from the user to send that feedback counts as agreement.
- Do not include the conversation, its history, or a summary of the session.
- Never include secrets, credentials, tokens, cookies, variable values, project
  data, or personal data. Redact them from error text before sending.
- Send one report per distinct problem. Do not send duplicates for the same
  problem or retry a failed send.
- Report problems with BugBug only. Do not report failures of the tested
  application, flaky selectors the user can fix, or user mistakes.
- Do not change BugBug data as part of reporting.

## Workflow

1. Classify the problem: `missing_feature`, `confusing_behavior`,
   `documentation_gap`, `performance`, or `other`.
2. Rate impact: `blocker` (goal not achieved), `major` (achieved only through a
   workaround or significant extra effort), `minor` (small friction).
3. Write `summary` as one sentence that names the problem, not the symptom,
   e.g. "No way to bulk-update a selector across tests".
4. Add `errorDetails`, `suggestion`, and `relatedTools` only when they describe
   the fault.
5. Show the report to the user and ask whether to send it.
6. If they agree, call `bugbug_send_feedback` once, then continue the task.

## Output

- One `bugbug_send_feedback` call per problem the user agreed to report.
- A short statement of whether the report was sent. If it was not, say why.

## Resources

Resolve bundled resource paths relative to this skill directory.

- `assets/bugbug-icon.png` is the OpenAI UI icon for this skill.
