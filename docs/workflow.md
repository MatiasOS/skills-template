# Workflow rules

The operating rules behind [CLAUDE.md](../CLAUDE.md). The diagram, the command for each stage and the known limitations live in [README.md](../README.md).

Matt Pocock's skills define **what** to build and **why**. Superpowers orchestrates **how** it gets built. Pstack's principles guide how well it is built.

## Vocabulary

These are workflow terms, not domain terms; the project's own domain language lives in `GLOSSARY.md`.

- **Spec issue**: the tracker issue `to-spec` publishes. It says what the software must do and why (problem, user stories, implementation and testing decisions, out of scope). It is the PRD. _Avoid_: spec document, requirements file.
- **Ticket**: a sub-issue of a spec issue, created by `to-tickets`, with What to build, Acceptance criteria and Blocked by. One ticket is one independently deliverable unit of work.
- **Bug brief**: an issue `triage` has labelled `ready-for-agent` with an Agent Brief comment.
- **Implementation issue**: a ticket or a bug brief. The only thing Superpowers picks up.
- **Map** and **decision ticket**: `wayfinder`'s artifacts. The map (`wayfinder:map`) tracks a large effort. Its decision tickets (`wayfinder:research|prototype|grilling|task`) each resolve one open question. They produce decisions, not code.
- **ADR**: `docs/adr/NNNN-<slug>.md`, a decision that is hard to reverse, surprising without context, and the result of weighing real alternatives. Discussions that fail any of the three stay out.
- **Design doc**: what `superpowers:brainstorming` writes to `docs/superpowers/specs/` when a ticket leaves design open. Local, gitignored, scoped to one ticket.
- **Plan**: what `superpowers:writing-plans` writes to `docs/superpowers/plans/`. Local, gitignored, scoped to one implementation issue.
- **Principle**: one of the vendored Pstack `principle-*` skills, selected through `engineering-principles`.

## Discovery: ready for implementation

Pick the entry by size. `grill-with-docs` sharpens an idea one session can hold, updating `GLOSSARY.md` and ADRs as terms and decisions resolve. `wayfinder` maps an idea one session cannot hold (a large feature, a greenfield project) as decision tickets and resolves them one at a time.

Work is **ready** when all of these hold:

- The spec issue exists and its open questions are answered. For a wayfinder effort, the map's Not yet specified section holds nothing the spec depends on.
- `to-tickets` has split the spec into tickets with acceptance criteria and links to their blockers. A small spec still gets its one ticket.
- The terms the tickets use are in `GLOSSARY.md`, and the decisions they rely on are ADRs.

When a discovery decision touches the domain model, the architecture or product scope, invoke `engineering-principles` and bring the matching principle's question into the grilling.

Each artifact has one home: the glossary holds definitions and nothing about implementation, ADRs hold decisions, the spec issue holds behaviour, tickets hold units of work. Point at an artifact; don't copy it.

## ADRs govern tickets

An ADR, the spec issue and the tickets say the same thing. Two moments keep it so.

- **After a new or amended ADR, sweep.** Read the spec issue and every open ticket for what the ADR contradicts or settles: names, acceptance criteria, test cases, and any choice a ticket left open that the ADR now makes. Edit each one in the same session, with a comment naming the ADR. The ADR is done when the sweep finds nothing left to change.
- **Before starting a ticket, check it against the ADRs.** When they disagree and the ADR governs, fix the ticket first. When the conflict is genuinely open, raise it as a question on the spec issue and leave the ticket until the answer is in.

## Implementation: one issue at a time

1. **Enter** through `superpowers:using-superpowers` with one implementation issue whose blockers are closed.
2. **Read the context**: the issue (`gh issue view <n>`), its spec issue, the ADRs that touch the area, and `GLOSSARY.md`. Answers already in them are settled: take them as given. Where the issue and an ADR disagree, settle it first ([ADRs govern tickets](#adrs-govern-tickets)).
3. **Design.** If the spec and ADRs settle the design, go to the plan. If a real design choice is still open, run `superpowers:brainstorming` for that gap and get the design doc approved. A trivial change (one task, no design choice, no new interface) goes straight to test-driven-development.
4. **Plan** with `superpowers:writing-plans`. Before writing it, invoke `engineering-principles`. The plan must have:
   - `**Spec:**` naming the issue, its spec issue, and the design doc if one exists.
   - `## Global Constraints` with each binding ADR constraint and each chosen principle (`Principle <name>: <what it requires here> (.claude/skills/principle-<name>/SKILL.md)`), one line each.
   - Tasks whose tests cover every acceptance criterion, at the seams named in the spec issue's Testing Decisions.
   - `## Review Focus` as Superpowers defines it.
5. **Execute** with `superpowers:subagent-driven-development` (the default) or `superpowers:executing-plans`, in a worktree at `.worktrees/issue-<n>-<slug>`, test first.
6. **Review** with `superpowers:requesting-code-review`, and handle findings with `superpowers:receiving-code-review`. The reviewer checks the acceptance criteria and the plan's principle lines.
7. **Verify** with `superpowers:verification-before-completion`: fresh evidence that each acceptance criterion holds in the running software.
8. **Finish** with `superpowers:finishing-a-development-branch`: push, and open a PR with `Closes #<n>`. The work ends at the open PR.

When implementation exposes a gap or a contradiction in the spec, stop and raise it on the spec issue, or record a new ADR. Settle it in discovery terms before continuing. A new ADR gets its sweep before the work resumes.

## Review and merge: after the open PR

`/review-fix-merge [n]` (`.claude/skills/review-fix-merge/`) is the stage that merges. Only the human starts it, by typing it or by typing a `/loop` on it (`/loop 15m /review-fix-merge`); outside a loop the human started, the model never invokes it.

- **Scope.** With no argument it takes your own open PRs and lists the others as not taken; with a number it takes that PR, whoever opened it. Drafts, fork PRs and PRs opened in the last two minutes are skipped. A stacked PR waits for its base PR, then is retargeted to the default branch.
- **Each PR** gets a review against its issue's acceptance criteria and CLAUDE.md's rules (`superpowers:requesting-code-review`); one round of fixes for the Critical and Important findings, test first, pushed to the PR branch (`superpowers:receiving-code-review`), with one review of that fix diff; and the project's verification commands run fresh on the final head (`superpowers:verification-before-completion`). When the review of the fixes finds more, the PR is blocked with a question on its issue.
- **The merge gate.** A PR merges only when no Critical or Important finding is left, verification passed on the head being merged together with the current default branch, no person blocks it (changes requested, or a required review missing), the checks are green (or there are none), GitHub reports it mergeable, its base is the default branch, and its body follows CLAUDE.md's PR rules. Evidence that CLAUDE.md requires is the author's: when it is missing the PR is blocked with the list of what to add, and the skill refreshes only what its own fix made stale. A finding that needs a design decision goes to the issue as a question, and the PR stays open.
- **Blocked is a normal outcome.** The skill posts one comment saying what blocks it, and a later `/loop` tick skips that PR until its head, the PR itself (its body, a comment, a review) or the question it links to changes. Naming the PR (`/review-fix-merge <n>`) takes it again regardless, with a new round of fixes.
- **Merging** uses `gh pr merge --merge --match-head-commit <sha>`, so a push after verification cancels the merge and sends the new commits back to review. Branches are kept: stacked PRs and worktrees still use them. The comment goes up after the merge, with the real outcome.

## Gates and hooks

A gate is a check a change must pass: lint, typecheck, format check, tests. A project that adds gates builds them this way, and its agents treat them this way.

- **One script per gate.** Each gate is a script in the project's manifest. The hooks and CI call that script, so a gate has one definition.
- **Split by cost.** The fast gates run on every commit (`pre-commit`) and the slow ones on every push (`pre-push`). CI runs them all again, one job per gate, so a red gate shows as its own check on the PR.
- **Hooks install themselves** with the project's install step. A clone needs no setup.
- **Hooks only verify.** A hook never writes, formats or stages a file, so it never changes a staged diff. The format gate only checks: when it fails, run the formatter and stage the result.
- **The commit message is a gate.** `commit-msg` refuses a subject that isn't a Conventional Commit and a message that credits an AI tool. Merge, revert, `fixup!`, `squash!` and release subjects are exempt. When it fires, fix the message.
- **No push reaches the default branch.** Before any gate, `pre-push` refuses a push that updates the default branch on any remote, whether a fast forward, a force push or a deletion. Every change lands through a PR. The hook guards against mistakes and is no server control.
- **A gate may be optional locally.** When its tool isn't installed, the hook says so and lets the operation through, because CI runs the gate either way. Report that gate as skipped, never as passed.
- **A gate may compare against a committed baseline:** a snapshot, a generated file. When the gate fails because the baseline moved, regenerate it with its command over the full run, commit it with the change and say in the PR why it moved. Never edit a baseline by hand, and never regenerate it from a partial or filtered run.
- **CI is the ground truth.** The hooks are a fast local echo of the gates. They can be bypassed; CI gates the merge.
- **Let the hooks run the gates.** Commit or push, and fix what a hook reports. A run by hand just before repeats it. Run a gate by hand to fix its failure, or to check it ahead of the hook.
- **Bypassing.** `--no-verify` is acceptable on a commit that changes docs only, where CI still covers the code. Never use it to land code that fails a gate, and never to push to the default branch.
- **A long `pre-push` needs SSH keepalives.** While the slow gates run, git holds its SSH session open with nothing to send, and the push can hang. Set `ServerAliveInterval 15` for the host in `~/.ssh/config`, or push with `GIT_SSH_COMMAND="ssh -o ServerAliveInterval=15" git push`.

## Bugs

- **Reported on the tracker**: `mattpocock-skills:triage` turns the report into a bug brief (`ready-for-agent`) or asks for more information. Leave out its AI disclaimer line (the one quoting its own authorship); the global hook against attribution rejects it.
- **Found during a session, or a bug brief picked up**: `superpowers:systematic-debugging`. Reproduce it, find the root cause, write the failing regression test, make the smallest fix that turns it green, then verify, review and finish as above. Invoke `engineering-principles` for fix-root-causes and, after repeated failed fixes, attack-the-premise.

## Subagent context

- `general-purpose` and custom subagents load `CLAUDE.md`, so the project rules reach them. Claude Code's own Explore and Plan agents do not; brief them with paths.
- Superpowers' implementers read only their task brief plus the plan's Global Constraints. A principle, ADR constraint or glossary rule that is missing from the plan never reaches them.
- Hand over context as file paths and issue numbers, never pasted text.

## Blocked and turned off skills

| Skill | Status here | Use instead | Why |
| --- | --- | --- | --- |
| `mattpocock-skills:implement`, `:implement-spec` | blocked | `superpowers:subagent-driven-development` | a second implementation orchestrator |
| `mattpocock-skills:tdd` | blocked | `superpowers:test-driven-development` | competing TDD loop |
| `mattpocock-skills:diagnosing-bugs` | blocked | `superpowers:systematic-debugging` | competing debugging loop |
| `mattpocock-skills:code-review` | blocked | `superpowers:requesting-code-review` | competing review loop |
| `mattpocock-skills:ask-matt` | blocked | this file | routes to `/implement` |
| copies of Matt Pocock's skills at the user level (from skills.sh) | turned off | the `mattpocock-skills:*` plugin copies | the same skill listed twice |
| `to-prd`, `to-issues`, `decision-mapping`, `review`, `ubiquitous-language` | turned off | `to-spec`, `to-tickets`, `wayfinder`, `superpowers:requesting-code-review`, `domain-modeling` | legacy versions |

"Blocked" is a `permissions.deny` rule: the model's call is denied, though the skill may still appear in its list, and a human who types `/mattpocock-skills:<name>` still runs it. "Turned off" is a `skillOverrides` entry: the skill disappears for both. Both live in `.claude/settings.json`; remove the entry to bring a skill back.
