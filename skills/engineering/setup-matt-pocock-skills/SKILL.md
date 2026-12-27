---
name: setup-matt-pocock-skills
description: "Configures repository issue tracking, triage labels, domain docs, visual-acceptance support, review guidance and local commit checks. Run before the engineering workflow, or to update an existing setup."
disable-model-invocation: true
---

# Setup Matt Pocock's Skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: where issues live (GitHub by default; local markdown is also supported out of the box)
- **Triage labels**: the strings used for two category roles and five state roles
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them
- **Visual acceptance**: the fail-closed creation and approval rules used
  only for a visual parity action
- **Local verification**: repository-owned lint and link checks, review criteria,
  and proportionate evidence and progress recording

Explore the repository and reuse choices already supplied by the user or
recorded in its configuration. Ask about unresolved choices, then show the user
one concrete draft before writing. Do not request the same approval again for
the same scope.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the repo root, and the legacy `CONTEXT.md` / `CONTEXT-MAP.md`. If a legacy file exists and is a glossary of domain terms (not, say, the agent context file `CLAUDE.md` links to), offer to `git mv` it to its `GLOSSARY` name and rewrite those names in `docs/agents/domain.md`.
- Glossaries and ADR directories at configured paths and within the discovered
  application/package roots, including layouts outside `src/`
- `docs/agents/`: does this skill's prior output already exist?
- `.scratch/`: a sign that a local-markdown issue tracker convention is already in use
- `docs/visual-acceptance/`: does this repo already carry a visual contract?
- Existing lint, format, type and test commands; link validators; Git hooks and
  `core.hooksPath`; `CODING_STANDARDS.md`; native/evidence runners; current
  progress records and their history. Read their configuration before proposing
  another tool or duplicating guidance.
- Is the `triage` skill installed? (a `triage` skill folder alongside this one, or `triage` in your available skills.) This decides whether Section B runs at all.
- Repository structure: inspect workspace declarations and application/package
  roots at any depth, including sibling frontend/backend directories with their
  own manifests, source trees or build/deployment configuration. Exclude vendored,
  generated and example projects. Multiple applications do not require workspace
  tooling or a `packages/` directory. Inspect existing domain docs for distinct
  [bounded contexts](https://martinfowler.com/bliki/BoundedContext.html) even within one application; package boundaries alone do not establish
  separate domain vocabularies.

### 2. Present findings and ask

Summarise what's present and what's missing. Resolve each section from existing
answers and repository conventions first. Ask one question at a time only for
choices that remain unresolved, and continue independent preparation.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip what exploration already settled:

- No `triage` installed: skip all of Section B.

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

For GitHub, resolve the configured repository from existing tracker policy and
actual remotes, then verify `gh repo view OWNER/REPO --json nameWithOwner` against
that destination. Record the explicit repository in the draft and commands;
do not let a fork's upstream default redirect writes. Keep category and state
role mappings, alternate guidance paths and PR policy already configured.
Read [the GitHub tracker seed](issue-tracker-github.md) and
[publication and recovery](../to-tickets/PUBLICATION.md) when preparing or
reconciling GitHub guidance; reading this reference does not invoke `to-tickets`.
Carry its general ownership, grouping and triage conventions into the local
tracker without copying the complete publication procedure into each skill.

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up before going further: `git init` if needed, then add the remote. Check `git remote -v` first. If `origin` already points at another host, add the new remote under an unused name (for example the host name) or get the user's explicit decision before changing `origin`, and pass that remote or repo explicitly to `gh`/`glab`. These commands are part of the step 3 draft. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section B: Triage label vocabulary.** Skip this section entirely if the `triage` skill isn't installed (exploration told you), since an uninstalled skill needs no labels.

If it is installed, reuse an existing label vocabulary or the user's prior
choice. Otherwise ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults map category roles `bug` and `enhancement`, and state roles `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`, each to its own name. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section C: Domain docs.** Reuse the configured layout and paths unless the
user asks to change them. A previously generated default that the user disputes
is an unresolved choice.

When exploration finds multiple application/package roots or distinct domain
contexts and the layout is unresolved, ask which layout the user wants.
Recommend **multi-context**: a root `GLOSSARY-MAP.md` pointing to the proposed
per-context `GLOSSARY.md` files. Offer **single-context** as the alternative when
the applications share one vocabulary. Show the exact repo-relative paths in the
question, including the root map and glossary/ADR locations, so the user can
correct the proposed grouping and paths. Use the actual application directories;
do not assume every context lives under `src/`.

For one application with no distinct contexts or contrary user preference,
propose one root `GLOSSARY.md` and shared `docs/adr/` in the draft without a
separate layout question. Missing workspace tooling is never enough to skip the
multi-context choice.

Record the resolved layout and every glossary, map and ADR path in
`docs/agents/domain.md`. Keep `GLOSSARY-MAP.md` at the root as the consumers'
entry point for a mapped layout. Setup configures these locations; domain
modeling creates the files when terms or decisions are resolved.

**Section D: Local verification.** Reuse the repository's existing tools and
the user's recorded choices. Recommend fast, offline staged lint and local
documentation link checks that block a commit on failure. Resolve only
unanswered choices about check coverage and blocking behavior. Preserve a
local-only choice without proposing GitHub Actions or another hosted pipeline.
Load [local verification](local-verification.md) to configure and verify the
hook, then record the actual commands and applicable workflow guidance.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, and `docs/agents/triage-labels.md` (the last only when `triage` is installed)
- The resolved domain layout and exact repo-relative glossary, map and ADR paths,
  distinguishing configured locations from files this setup will create or move
- The conditional visual-acceptance pointer, `docs/agents/visual-acceptance.md`,
  `docs/agents/visual-acceptance.template.json` and
  `./scripts/validate-visual-acceptance.mjs` (target repository root)
- When Section B ran on GitHub or GitLab, the labels to create on the remote
  tracker
- Every other repository or tracker command setup will run: `git init`,
  `git remote add`, and `git mv` of legacy glossary files
- The local hook and check commands, `docs/agents/local-verification.md`, and
  updates to existing review, native, evidence and progress guidance where
  applicable

Apply any corrections the user already supplied. Show this draft once and let
the user edit it; on a rerun, the draft shows the in-place updates to existing
files. Write nothing, run none of the listed commands, and create no labels,
until the user accepts the draft.
An acceptance covers only the scope shown; show any added file or label again.

Plugin refresh does not migrate repository-local tracker or protocol copies.
For an existing setup, compare the configured copies with the bundled seeds,
then show bounded in-place hunks in the combined draft. Preserve local policy,
repository and role mappings, PR policy, pinning, filters, historical evidence
and pending approvals. Include the early rendered comparison, shared fixes
before final proof and numbered HTML review instructions where missing.
List each proposed file and tracker command before applying the approved draft;
new scope needs its own draft approval. Do not perform a live hierarchy repair
or issue relabeling as an implied setup action.

### 4. Write

**Pick the file to edit:**

- In Codex, edit `AGENTS.md` when it exists.
- In Claude Code, edit `CLAUDE.md` when it exists.
- If the active agent's file is absent but the other file exists, ask whether to update that file or create the active agent's file.
- If neither exists, ask the user which one to create.

When both files exist independently, preserve the other agent's file. If one is a symlink to the other, edit the shared target once.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. For work on an existing issue, follow the progress and closure rules in `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.

### Visual acceptance

Before drafting tickets or editing production code for work that compares, or
selects and freezes, a visual reference for a named production surface, or that
links a visual-acceptance manifest, read `docs/agents/visual-acceptance.md`.

### Local verification

Before committing, follow `docs/agents/local-verification.md`. During review,
read `CODING_STANDARDS.md` when it exists.
```

On GitLab, end the `### Issue tracker` summary with: "Write merge request (MR) descriptions with the `pr` skill."

Include the `### Triage labels` sub-block only when `triage` is installed and Section B ran. Reuse an existing triage-label mapping file and its pointer; otherwise write `docs/agents/triage-labels.md`. When `triage` isn't installed, omit both.

When Section B ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).

Then write the docs files using the seed templates in this skill folder as a starting point. Validate tracker commands against the installed CLI's help before relying on version-specific flags; report a missing required capability. On a rerun, update existing files in place: preserve the project's tracker, labels, PR or MR policy, and other local guidance. Add missing conventions without replacing an equivalent existing section. Ensure the tracker document tells agents how to record implementation progress and when an issue can close.

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- "Other" tracker: write `docs/agents/issue-tracker.md` from scratch using the user's description
- [triage-labels.md](./triage-labels.md): label mapping (only if `triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout

Install the visual-acceptance assets in the target repository:

- [visual-acceptance.md](./visual-acceptance.md) →
  `docs/agents/visual-acceptance.md`
- [visual-acceptance.template.json](./visual-acceptance.template.json) →
  `docs/agents/visual-acceptance.template.json`
- [validate-visual-acceptance.mjs](./validate-visual-acceptance.mjs) →
  `./scripts/validate-visual-acceptance.mjs` (target repository root)

For missing assets, copy the template and validator byte-for-byte from this
runtime's bundled sources. On a rerun, inspect the existing template and validator
before any write. Preserve the local schema and acceptance states, manifest
records, pending requests and accepted evidence. Leave identical copies alone;
show customized or incompatible contracts in the draft and report any separate
migration decision required. Do not overwrite them or substitute the other
runtime's contract. Reconcile protocol prose only through the approved draft.
Installing dormant assets creates no initiative manifest or visual approval.
When installing the label seed for GitHub, resolve its tracker link to the
configured repository-local tracker path rather than retaining a bundled-resource
path. For other trackers, omit that GitHub-specific paragraph.

Use [local verification](local-verification.md) as the seed for
`docs/agents/local-verification.md`; replace tooling placeholders with verified
repository commands and omit inapplicable native/evidence branches. Keep the
root instruction file as a short navigation index. Mechanical restrictions
belong in automated checks; `CODING_STANDARDS.md` holds review judgements.
Preserve equivalent existing guidance instead of copying it into another file.

Validate the installed local checks with isolated staged examples: a valid
commit candidate passes, a lint failure and a broken local link each block,
and an unstaged repair cannot hide either staged failure. Verify renamed or
deleted link targets, run from a subdirectory, and confirm index/worktree bytes
and unrelated hooks remain unchanged. Use the project's temporary directory
and remove only these owned examples. A blocked case must exit non-zero and a
passing case zero; record the actual commands used and their exit statuses.
If a case fails, make one focused fix, rerun the cases once, and report any
remaining failures as blockers without claiming the hook is active. Report hook
activation separately from source files or a successful manual check.

### 5. Done

Tell the user which engineering skills read the setup, which local checks are
active, how they were verified, and any work still open. They can edit
`docs/agents/*.md` directly or rerun setup to adopt missing conventions while
preserving current choices. A passing hook does not complete acceptance or
authenticate human visual approval.
