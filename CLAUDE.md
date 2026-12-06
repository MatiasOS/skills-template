# Project

<!-- Replace with one paragraph: what this project is, who it is for, and its stack. -->

## Workflow

Three systems, one owner per stage. Detailed rules: [docs/workflow.md](docs/workflow.md). Diagram, commands and limitations: [README.md](README.md).

- **Discovery and specification: Matt Pocock skills** (`mattpocock-skills:*`). An idea that fits one session starts with `grill-with-docs`; a large or greenfield one starts with `wayfinder`. Both end in `to-spec` (the spec issue) and `to-tickets` (the implementation issues). These entry skills, `triage` and `setup-matt-pocock-skills` are invoked by the user: the human types `/mattpocock-skills:<name>`, so they are absent from the model's skill list by design.
- **Implementation: Superpowers** (`superpowers:*`), the only orchestrator. Every implementation issue enters through `superpowers:using-superpowers`, which picks the skills that follow.
- **Review and merge: `/review-fix-merge`** (project skill, invoked by the user). It takes the open PRs an implementation session left, reviews them, fixes the real findings, verifies, and merges the ones that pass its gate. The human types it, alone or under `/loop`.
- **Engineering principles: Pstack**, through the `engineering-principles` skill. Principles inform the other two stages and never run a stage.

## Rules

- An **implementation issue** is a `to-tickets` ticket (it has a Parent and Acceptance criteria) or a triaged bug brief labelled `ready-for-agent`. Spec issues and `wayfinder:*` decision tickets feed discovery; they are never implemented directly.
- Discovery sessions use Matt Pocock skills. Brainstorming belongs to implementation, for design gaps the spec and ADRs leave open.
- The spec issue, ADRs and `GLOSSARY.md` are settled context. When they settle a ticket's design, everything that matters is in the request: go straight to `superpowers:writing-plans`. Reopen a decision only on new evidence, as a question on the spec issue or a new ADR.
- **ADRs govern tickets.** A new or amended ADR is done only when a sweep of the spec issue and the open tickets leaves none contradicting it. A ticket that disagrees with an ADR is fixed before it is implemented. Procedure: [docs/workflow.md](docs/workflow.md#adrs-govern-tickets).
- A **trivial change** (one task, no design choice, no new interface) skips brainstorming and writing-plans; test-driven-development and verification-before-completion still apply.
- A plan's `**Spec:**` line names the ticket and its spec issue (read with `gh issue view <n>`), plus the design doc when brainstorming ran. `## Global Constraints` carries the binding ADR constraints and the principles chosen with `engineering-principles`. Each acceptance criterion maps to a task's test.
- TDD, debugging and code review run through Superpowers. Matt Pocock's `tdd`, `diagnosing-bugs` and `code-review` still show in the skill list but the model's calls to them are denied here, as are `implement`, `implement-spec` and `ask-matt`.
- Pstack's `/poteto-mode`, playbooks and agents are not installed; they run only when the user asks for them by name.
- Bugs: a report on the tracker goes through `mattpocock-skills:triage` first; a bug found during a session goes to `superpowers:systematic-debugging`. When `triage` posts, leave out its AI disclaimer line (the one quoting its own authorship): the global hook against attribution blocks it.

## Working rules

These hold in every session, whatever the stage.

- **Secrets by name only.** Work with a secret through its variable name: add the name to `.env.example` and ask the human to set the value. Never read, print, write or commit a value, and never create a `.env` file that holds one.
- **Hosted environments are the human's.** Deploy, migrate or change data in production, or in any environment other people share, only when asked for that environment by name. Everything else runs locally.
- **Local processes.** Before starting a server, a database or any other process that keeps running, check whether it is already up. One that is may be the human's: use it or ask, and leave it running. Stop the ones you started when the work is done.
- **Hooks run the gates.** Commit or push and let the hook run the gate, then fix what it reports. `--no-verify` is for a commit that changes docs only, never for code and never to push to the default branch. A gate a hook skipped is reported as skipped, never as passed. How gates and hooks are built, and the rest: [docs/workflow.md](docs/workflow.md#gates-and-hooks).
- **Generated files change at their source.** A generated or vendored file changes only through its generator: change the source, run the command again and commit the result. A hand edit is lost at the next run. The Pstack principles are vendored: update them as `.claude/skills/engineering-principles/PSTACK-PROVENANCE.md` says.

## Writing

These rules cover code comments and the docs in this repo. The first also covers commit messages, PRs and issues.

- **Words, not emoji.** Write the word (`yes`, `pending`, `blocked`, `Warning:`), and use `- [x]` for a checklist. A check mark, a cross or a coloured circle standing in for a word counts as emoji. Typographic and mathematical symbols such as `·`, `≤` and `…` are fine.
- **No hyphen joins words.** A compound adjective is written without one (`server side`, `end to end`). Where that reads badly (`non zero`), rewrite the phrase (`is not zero`). Identifiers and names keep theirs (`pre-commit`, `ready-for-agent`, `sub-issue`, dates), and so does every term `GLOSSARY.md` defines.
- **No em dash.** Use a period, a colon or a comma. A table cell with no value reads `n/a`.
- **A quantity carries its unit, in one wording.** Write an amount with its unit or scale, and in the same words everywhere: `at the 1e18 scale`, never also `18 decimals`. When the unit is a domain term, `GLOSSARY.md` fixes the wording.
- **Comments cite ADRs, and ADRs cite sources.** A code comment states the property it protects or cites an ADR, never the source behind it. The ADR is where a reader traces a decision, so the spec issue, a research note or an outside document is cited there and in the guides. Tickets, plans, sprints and spec stories stay out of code: they close and move, and the code stays.
- **An ADR states its current state.** An amendment rewrites the sections it touches, in the ADR's own structure and voice, and leaves no trace: no "amended" stamp, no date, no log of changes. An argument that still matters becomes an alternative the ADR rejects. Citations of its sources stay.
- **Text says what is true now.** Text written while the work was in flight is updated when the work lands: an item marked open that an ADR settled cites that ADR, and an obligation on finished work is stated as a property of the code.
- **Quotations stay verbatim,** hyphens and em dashes included. So do vendored text and text a tool writes.
- **Existing text is brought in line when its file is next edited,** not in one pass over the repo.

## Superpowers preferences

- Design docs go to `docs/superpowers/specs/`, plans to `docs/superpowers/plans/`. Both are gitignored working files; never `git add -f` them. A decision worth keeping goes to `docs/adr/` or a comment on the issue.
- Worktrees: always one per implementation issue, at `.worktrees/issue-<n>-<slug>` on branch `issue-<n>-<slug>`, without asking.
- Finishing: always push and open a PR whose body has `Closes #<n>`; never merge locally. The work ends at the open PR; merging belongs to `/review-fix-merge` or a human.

## Sources of truth

| Artifact | Lives in |
| --- | --- |
| Domain terms | `GLOSSARY.md` at the root, created by `domain-modeling` when the first term is resolved |
| Architectural decisions | `docs/adr/NNNN-<slug>.md` |
| What to build and why (spec, PRD) | the spec issue on the tracker |
| Implementation work | ticket issues: sub-issues of the spec, each linked to its blockers |
| Execution plan | `docs/superpowers/plans/` (local) |
| Engineering principles | `.claude/skills/principle-*/` (vendored Pstack) |

## Agent skills

### Issue tracker

GitHub Issues on this repository's `origin`, through `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` at the repo root (created lazily by domain-modeling); ADRs in `docs/adr/`. See `docs/agents/domain.md`.
