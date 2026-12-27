---
name: handoff
description: Compacts the current conversation into a handoff document for another agent.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to a unique file (name prefix `handoff-`) in the user's OS temporary directory, using the platform's temporary-file API or configured temp directory. Report the absolute saved path. If the next session may run elsewhere or after a restart, say this path is ephemeral and offer a durable location the user chooses.

Start the document with the date and time you wrote it, and tell the next agent that every claim was true then but may have moved on: check any state (branches, PRs, issues) before acting on it.

Then use these headings in this order: Objective, Authorization, Decisions (with
reasons), Done, State, Remaining, Blockers, Next action, Suggested skills.
Record each authorization with its exact scope and source (who gave it, and
where). It covers only that scope; anything outside it, and any external write
whose outcome is uncertain, needs user confirmation. For repository work, record
the checkout, branch, relevant commits, and uncommitted changes. Preserve pending
approvals and external writes whose outcomes are uncertain so continuation can
check them before retrying.

Under Suggested skills, name available model-invoked skills the next agent
should call the Skill tool for. Mark user-invoked skills as choices for the
user to invoke; reading the handoff does not invoke them.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.

Before finishing, check that the file exists, its artifact references identify
the correct work, and the next agent can see what is done and what remains.
If the check finds an omission, fix the file once and check again. Report
inaccessible or temporary dependencies, and any omission still present,
explicitly.
