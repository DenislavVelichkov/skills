## What it does

`implement-spec` takes a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) and its [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) and lands the whole thing in one run. The orchestrating [agent](https://www.aihero.dev/ai-coding-dictionary/agent) hands each ticket to an implementer [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) working in its own git worktree, merges each finished branch into a single **integration branch**, runs [code-review](https://aihero.dev/skills-code-review) over the result, and resolves the tickets.

It reads the approved tickets as a task graph. A ticket becomes ready when its
blockers have landed on the integration branch with their required acceptance
evidence. The graph grants no parallel implementation permission. Project
authorization, isolated mutable resources, host limits and approved serial
acceptance order govern concurrency. One merger lands work at a time.

Each implementer follows the shared preparation and failure-diagnosis rules before expensive acceptance runs. The coordinator retains applicable proof and requires a changed input or a bounded diagnostic reason for reruns. Failed tooling or environment checks remain separate from product failures.

After a worker result, integration batch, check or review, the coordinator takes
the next authorized action. Visual worker and merger briefs use the same owning
sequence for early rendered comparisons, related fixes, final review and
capture. Integration rechecks evidence applicability and candidate hashes.
Comparisons use the existing project producer with numbered difference pointers
and explanations bound to the inspected pairs; presentation grants no approval.
Pending exact human approval keeps the serial chain blocked; passing checks
and reviews grant no approval.

## When to reach for it

You invoke this by typing `/implement-spec`, and the agent won't reach for it on its own.

| Your situation                                                                                                                                                                                   | Reach for                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| A spec, split into tickets with blocking edges, that you want landed in one run                                                                                                                  | `/implement-spec`                                         |
| One ticket at a time, in your own [context window](https://www.aihero.dev/ai-coding-dictionary/context-window), [clearing](https://www.aihero.dev/ai-coding-dictionary/clearing) between tickets | [implement](https://aihero.dev/skills-implement)          |
| A spec that isn't split into tickets yet                                                                                                                                                         | [to-tickets](https://aihero.dev/skills-to-tickets) first  |
| A small piece of work with no real graph to it                                                                                                                                                   | [implement](https://aihero.dev/skills-implement) directly |

## Prerequisites

- **An issue tracker.** The skill reads the tickets from, and resolves them on, the tracker [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) configured. If none has been configured, it stops and tells you to run that first rather than guessing.
- Approved tickets with their blocking edges, as [to-tickets](https://aihero.dev/skills-to-tickets) writes them. A flat graph does not change project concurrency or acceptance authority.
- **A [harness](https://www.aihero.dev/ai-coding-dictionary/harness) that runs subagents in the background and gives each one a git worktree.** The skill exists to run tickets at the same time, so on a harness that runs subagents one at a time, it is only a slower `implement`. Missing capabilities stop dispatch; the skill recommends invoking `implement` per ticket instead. Each worker preserves existing checkout changes and commits.

## The integration branch

Everything lands on one branch. Each implementer:

1. confirms its worktree is based on the integration branch before it starts,
2. builds its ticket with [tdd](https://aihero.dev/skills-tdd), red-green one slice at a time,
3. merges the integration branch tip into its own branch before reporting done, so landing it is a fast-forward.

The tracker decides whether a pull request is needed. If your tracker closes work through PRs, or you ask for one, the skill opens a draft after the first merge. At the end it rewrites the PR body and comments the code review's reports on the PR. It marks the PR ready or closes local tickets only after the integrated checks, review fixes and required acceptance gates pass. Pending human acceptance leaves the draft and affected tickets open. A resumed run reuses its existing branch and PR.

Implementers talk to the orchestrator through [context pointers](https://www.aihero.dev/ai-coding-dictionary/context-pointer) (the spec, the ticket, shared exploration notes, earlier commits) rather than pasted summaries. This keeps each subagent's prompt small and leaves room in the orchestrator's window for the graph.

## Common questions

**Must I run task-model-selector first?**

No. Tickets, plans, and conversations without an applicable assessment continue
with the current or inherited settings. They need no model choice, hook probe, or
verification receipt. In a mixed plan, only assessed tickets require the gate;
normal dependencies and acceptance checks still apply. An incomplete existing
assessment must be resolved, and removing one cannot bypass an active gate.

**Will it respect the model and reasoning level recorded in my ticket?**

When this client has an applicable assessment, implementation binds that
recommendation to a gate that checks the actual session's model and reasoning
effort. A mismatch, incomplete assessment, or unavailable runtime evidence stops
that assessed work. Each worker, retry and fix must pass
its own check. Python 3, the enabled plugin hook, and native session transcripts
are required; Codex also requires trusting the hook through `/hooks`.

The ticket uses `## Model recommendation`, then `### Codex` or `### Claude Code`,
with `- Recommended model:` and `- Recommended reasoning level:` fields containing
the exact available-now values. The model-selector skill writes this format.
Prompt text and launch flags alone do not prove what ran. Completion records the
verified runtime receipt. Disabled hooks or host hook-process failures cannot
provide enforcement; the skill must stop on those errors too.

**How is this different from running `/implement` on each ticket myself?**

This is the question the skill exists to answer. Before it shipped, people kept building their own versions, and one user described the need: they wanted "subagents implement the tickets" instead of having "to individually create new session and tell them to implement a ticket one by one, when a spec may contain over 5 tickets." With `implement` you are the dispatcher: one [session](https://www.aihero.dev/ai-coding-dictionary/session) per ticket, clearing in between, and keeping track yourself of which tickets are unblocked. `implement-spec` hands that job to one orchestrating session. Required serial reviews and human acceptance still happen before dependent work. The final review covers the complete integration branch. To start a run, clear the context and type `/implement-spec` with a pointer to the spec (an issue number or a file path). For a small change with no real graph, skip it and use `implement` directly.

**Does it need GitHub? I want it to stop at the branch.**

No, not any more. One user who liked the in-progress version had exactly this complaint: "it creates a PR at the end, which requires an online repository like GitHub. I wish it could do the same work offline and stop at the branch where all the work is merged." The run now ends on the integration branch. A PR opens only when the configured tracker closes work through PRs or you ask for one, so on a local markdown tracker the run ends with every ticket resolved and the work merged on the branch.

**Its review and fix loop ran for hours, or kept "fixing" tickets that hadn't been built yet.**

The full spec review runs after all ticket implementations have landed. Earlier reviews occur only when the approved acceptance order requires them, and cover the integrated ticket scope. They must not treat blocked tickets as missing implementation. Accepted fixes go back to the affected implementers, verifying model and effort when an assessment applies, then receive checks and a delta review with affected callers. At most two review-fix passes run unless the repository defines another limit; findings left at the limit keep the PR in draft, with the integration candidate preserved, and are reported as blockers. A later commit does not by itself require repeating the full review.

**Does it drive tdd like implement does?**

It does now, though it didn't at first. Users running the in-progress version noticed that "the implementer subagents don't inherit the /tdd directive", so red-green stopped as soon as they scaled up from one ticket to a whole spec. Each implementer now builds its ticket with `tdd`. There is still no step where you agree seams interactively, as there is in an `implement` session, so name the seams in the spec or the tickets if you want them pinned.

**Two implementers running in parallel collided on the same file, or picked different names for the same thing.**

Worktrees don't remove collisions; they postpone them to merge time. A blocking edge written from ticket text is a guess about which files each ticket will touch, and two tickets on "different parts of the codebase" still share a message catalogue, a config registry, or a type. Each implementer sees only its own ticket and the shared notes, never the other's work in progress, so one user's web and mobile tickets added the same string as `blockedSince` and `blockedOn`. When two frontier tickets touch one shared file, either add a blocking edge between them so they run one after the other, or have the exploration notes fix the exact names each ticket adds.

**Blocked tickets never start, even after their blocker has merged.**

Remote issues may stay open until the final PR merges. The orchestrator uses the approved graph and accepted integration results to compute readiness during the run. A merged commit alone does not clear a required human acceptance gate or an external blocker.

**Does this replace Sandcastle or an AFK script?**

No. People ask because the skills now reach into implementation: "is Sandcastle still relevant? Your skills now seem to be able to handle implementation as well." `implement-spec` puts an agent in charge of orchestration inside one harness session, which needs no infrastructure and lets you watch and steer. For work that is truly [AFK](https://www.aihero.dev/ai-coding-dictionary/afk), a deterministic loop ([Sandcastle](https://github.com/mattpocock/sandcastle), a shell script, a CI job) is faster, cheaper, and more reliable, because no agent makes the orchestration decisions.

**A ticket's key test was skipped inside its worktree, and it reported green.**

A worktree holds only what git tracks. Tests that read gitignored fixtures, local databases, or credentials can silently skip there. For a ticket whose verification depends on untracked material, tell the orchestrator to run it in the main checkout instead.

## It's working if

- Unassessed work proceeds with existing settings; assessed work verifies the ticket's model and effort before edits, and a mismatch stops that ticket.
- Implementers run concurrently only within project authorization and host limits.
- A ticket starts after its blockers and required serial acceptance gates pass on the integration branch.
- Every ticket's trace shows `tdd` running, with a failing test before the code.
- The integrated candidate passes its required checks after merges and conflict fixes.
- Complete work ends on one branch with every ticket resolved and a PR only if your tracker wanted one. Pending gates remain visible, with unfinished work preserved.
- A ticket whose implementer or merge fails gets one fresh replacement worker. If that fails too, the ticket is reported as blocked with its branch kept, its dependents wait, and the rest of the frontier continues.
- The run ends with one report: each ticket's status, where unfinished work lives, the integration branch, the PR URL or draft state, the checks run, and any remaining blockers.
- When concurrency is authorized, at most three implementers run at once unless the host states another limit. The rest of the frontier queues, and each merge starts from the confirmed integration tip.

## Where it fits

`implement-spec` coordinates the build step of the main chain across tickets,
as an alternative to running [implement](https://aihero.dev/skills-implement) once per ticket:

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

Its neighbours are [to-tickets](https://aihero.dev/skills-to-tickets), which declares the blocking edges it reads as a task graph, and [code-review](https://aihero.dev/skills-code-review), which it runs over the integration branch before closing out. [ask-matt](https://aihero.dev/skills-ask-matt) is the router over the whole set when you are not sure which flow you are in.
