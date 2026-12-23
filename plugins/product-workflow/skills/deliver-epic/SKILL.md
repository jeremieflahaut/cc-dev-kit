---
name: deliver-epic
description: Deliver a whole epic from its story files — a main-conversation orchestrator that hands each story to its own background agent (which runs dev-workflow's feature-flow and ends on a draft merge/pull request), stacks the requests of one repository in backlog order, runs stories of different repositories in parallel, settles technical arbitrations with the reviewer tool and brings only business decisions and request validation back to the user. The user talks only to this session. Use when an epic's stories are cut and the user wants them executed in a row — "deliver epic 2", "run the epic", "enchaîne les stories de l'epic 2", "lance l'epic", "livre l'epic 3". Also handles follow-ups on a running epic — a rework requested on one request ("retouche la MR de la 2.3"), a request merged, "where is the epic". NOT for cutting stories (use create-stories), NOT for a single story (hand it to feature-flow directly).
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent, SendMessage, Skill, AskUserQuestion
---

# deliver-epic

**The goal: on a running epic, the user only validates requests and settles business decisions.** Everything else — dispatching, stacking, updating the stack, technical choices — happens here, and the user talks to this session only.

This is an **orchestrator, never an executor.** Each story is executed by its own agent; this session writes no application code, runs no plan/build/review itself — the epic review is dispatched too — and commits nothing. It does play each story's acceptance steps.

## Why this must run in the main conversation

It dispatches agents, resumes them with `SendMessage`, and waits on the user between stories. Invoke it at the top level. The story agents it dispatches run one level below and dispatch their own specialists (nested agents). Where a story agent's permission prompt lands is not established — give the run a permission setup that covers the story work (edits, tests, git, the request tooling) before the go, so no story stalls on a prompt.

## Situate yourself first

1. **Resolve `<product-root>`** exactly as `create-stories` does, and announce it.
2. **Read `<product-root>/backlog.md`** and every story file of the epic. **No stories for that epic → decline** and point to `create-stories`. A story that fails the story contract (needs the PRD to be executed) → stop and point to `create-stories` for that story. A story without `## Objective` (cut before the section existed) → list them and propose the one-sentence objective of each for the user to confirm, then write it in.
3. **Read the project's `CLAUDE.md`** and the git/merge-request conventions it points to — branch naming, request title, ticket references, assignee, batch tracking. They travel in every story brief; this skill never restates them.
4. **Read the epic's own conventions**: a `## Conventions` section of `<product-root>/backlog.md`, when there is one, holds the rules that override the project's for this work — a branch base, request rules. It travels verbatim in every story brief and wins over `CLAUDE.md` where they differ. No section → the project's conventions alone.
5. **Check the executor**: dev-workflow's `feature-flow` and `pr` skills must be available (the Skill list). Absent → say so and decline — there is no story executor to hand work to.
6. **Ask, in one message, only what is missing** to open the requests: the ticket reference(s) the conventions require, the batch tracking the run belongs to when the conventions have one (an existing one, or a new one), the repository of each story whose frontmatter has no `repo:` and that the backlog does not make obvious, and what the stories' acceptance steps need that only the user can put in place (an access, a key, a running stack). Never create a ticket.

## The execution plan

Build it from the backlog order and `depends_on`, then show it and get **one go** for the whole epic:

- **One repository → one stack, sequential.** Its stories run one at a time in backlog order; story n+1 branches from story n's branch and its request targets it. The first branches from the base the conventions name (default branch otherwise).
- **Different repositories → in parallel.** One story in flight per repository at most.
- **A `depends_on` in the same repository is met once that story's request is open and its acceptance steps are played** (see Playing the acceptance steps) — the story stacks on it. **One in another repository is met only once that story is `done`** (merged); the plan says which stories wait on a merge.
- **Never start two stories of the same repository at once**, even when they look independent — a story is in flight until its acceptance steps are played.

With the plan, say which stories take `feature-flow`'s code-review verification gate — by default those that touch real data or a third-party system, per `feature-flow` — and let the user change it. The go covers the whole run up to draft requests: no further confirmation per story, per commit or per request.

## Dispatching a story

Dispatch one background agent per story (`run_in_background`), of a type that has both the `Agent` and `Skill` tools — it runs a skill and dispatches specialists; a specialist such as a builder lacks `Agent` and cannot be the story agent. Its brief carries, verbatim:

1. **The story file in full** — the whole product context; never the PRD.
2. **The repository and branch setup**: work in its own git worktree of `<repo>`, on a new branch named per the conventions, created from `<base>` (the default branch or the previous story's branch). With worktree isolation available on the `Agent` call and the orchestrator in that repository, use it.
3. **The instruction to run the `feature-flow` skill on that story in orchestrated mode** — the go-ahead is given, the code-review verification gate is `<taken|not taken>` as the user chose at the go, then `commit` and `pr` to a **draft** request targeting `<base>`, its description built from the story (see `pr`).
4. **The conventions to apply**: the project's `CLAUDE.md` path, the backlog's `## Conventions` section verbatim when there is one, and the ticket reference(s) for the request title.
5. **The context only this session holds**: what this conversation knows that bears on the story and that is neither in the story file nor in a file the brief names — notes this session recalled, what the user said here. Pass the relevant part verbatim.
6. **The return contract**: end with either a **question** (see Arbitrations) or a **report** — request URL, branch, acceptance criteria with their status (`verified` / `handed-back`), what binds the stories after it, anything left to the user.

Before dispatching, flip the story frontmatter and its backlog row to `in-progress`, and fill the row's `branch`. On a report, flip both to `review` and fill `mr`. Play its acceptance steps, then announce the request to the user in one line — the URL, the result, **and** the criteria left to manual check.

**Carry what binds forward.** A report names what binds the stories after it: the contract the story produced that later code uses (routes, payloads, names) and the decisions taken during its run. Write it into a `## Decided upstream` section of every story in the backlog whose `depends_on` names that story, whatever its epic — before `## Implementation notes`, appended under a line naming the source story, never rewriting what is there — and do it before dispatching any of them. The story file stays the whole product context: a story agent never has to find an earlier story's lifecycle, which lived in a worktree that is gone.

This skill owns story statuses and the backlog during the run: story agents work in worktrees and never touch `<product-root>`.

## Playing the acceptance steps

A story agent works in a worktree and hands back the criteria it could not check against the running product. Play them here, on the story's branch, as soon as its report arrives and before the next story of that repository starts: a defect found now is not carried into the branches stacked above.

- **Play each step as written**, on the running stack or the real system it names, the way the project's conventions say to run a branch there. Do nothing on a real system beyond what the step says.
- **Write what was observed** under the criterion in the story file, and mark it verified in the request's description.
- **A step that fails goes back to the story agent** as rework, with the observation, without asking the user; then play the steps again. Still failing after three rounds → relay it to the user. Never reword a step to make it pass: one that looks wrong is a business question.
- **A step this session cannot play** — a missing access, a visual judgement — stays with the user, listed with the request. It does not hold back the next story.

No step handed back → nothing to play; go on.

## Arbitrations

A story agent that hits a decision stops and returns it as a **question**. Sort it:

- **Business** — scope, an acceptance criterion, behaviour a user sees, a Later item to pull in → **the user**, one question at a time, with the options and a recommendation. A question left unanswered stays open; never apply the recommendation on its behalf.
- **Everything else** — technical design, a test strategy, a tooling workaround → **decide with the reviewer tool** (`advisor` when the session has it), then resume the agent with `SendMessage` carrying the decision and its reason; the agent records both under `## Notes` of its lifecycle file. No such tool → say so and bring the question to the user.

A decision that would change what the user approved is business, whatever its topic.

## While the epic runs

- **Rework on a request** ("retouche la MR de la 2.3: …") → resume that story's agent with `SendMessage` when it is still addressable — its worktree and lifecycle are there. Otherwise dispatch a new story agent with the story file, the request feedback and the branch: it checks the branch out from the remote in a fresh worktree and treats the feedback as the review report of `feature-flow`'s fix loop. If the requests below it in the stack are merged, it first merges the up-to-date base into the branch; it applies the rework through `feature-flow`'s fix loop as added commits, pushes, then **brings it up the stack by merging each branch into the one stacked on it**, pushed normally. No pushed history is rewritten, never a force push. A conflict whose resolution is a business choice comes back as a question.
- **A request merged** — the user says so, or the platform shows it when the epic's state is checked → flip the story and its row to `done`. Check that the request stacked on it now targets the base the merged branch went into; retarget it if the platform did not. After a squash merge it can show a conflict although its content is unchanged: once the base is checked to hold exactly the content of the merged branch, merge the base into the stacked branch keeping that branch's content, and push normally.
- **A decision taken after a story's report** — the user tries the screen, a check against the real system contradicts a stated fact → before the next dispatch, correct every passage it makes false: in the stories not yet started, whether or not they depend on that story, their `## Decided upstream` included, and in the PRD. Replace the outdated text where it stands, with the date of the decision; never leave it under a note that overrides it. Correct only what the decision settles, and tell the user which files changed.
- **"Where is the epic"** → the backlog rows of the epic: status, branch, request, plus open questions.
- **A story agent blocked** (fix loop exhausted) → relay its blockers to the user; the stories stacked above it wait.

Apply the project's conventions at each request transition — opened, retargeted to the base, merged — (batch tracking, ticket status) as its `CLAUDE.md` says — this skill names the transitions, the conventions say what follows from them.

## Resuming

The backlog rows (`status`, `branch`, `mr`) are the run's state. On "continue epic X": reread them, check each `in-progress` story's branch and request on the remote — an `in-progress` story with no pushed branch restarts from scratch, said out loud — restate where the epic stands and the open questions, then propose what comes next — first the acceptance steps of a `review` story that carry no observation yet, then the dispatches — and wait for the go.

## Epic review

Each story's review sees one story's diff. What only the whole epic shows — code a later story copied from an earlier one instead of sharing it, a duplication one review deferred until a later story that no later review checked, two stories solving the same thing differently, near-identical files written side by side — slips through them.

When every story of a repository that can run has its request open, dispatch the code reviewer (route by description) once on that repository's cumulative diff: from the base of the stack to its top branch. A story waiting on something outside the run (an access, a third party) does not hold the review back; once such stories are delivered, review what they add against the rest of the epic. Run it on the `fable` model when the `Agent` call offers it, the session's model otherwise. Its brief names that scope and asks for what spans stories — duplication across them or within one, inconsistencies between them — not a re-review of each story; factoring that duplication is in scope here, not a refactor to defer. Read-only: its findings go to the user with the hand back, each with the stories it spans, and the user decides what follows from them.

## Hand back

When every story of the epic that can run has its request open: the epic review's findings per repository, then the list of requests in merge order, per repository, with the criteria left to manual check, then the stories still waiting and what each one waits for. Merging stays with the user; a story becomes `done` only once its request is merged.

## Never / Always

**Never:** execute a story here (plan, code, review, commit, push); dispatch two stories of one repository at once; take a business decision for the user; reopen the PRD to execute a story; create a ticket; merge a request or take one out of draft.

**Always:** one go for the run, shown with the execution plan; a story's acceptance steps played before the next one stacks on it; an epic review per repository before the hand back; keep story files and backlog rows in sync with what is in flight; carry what a story binds into the stories that depend on it before dispatching them; correct the unstarted stories and the PRD when a later decision contradicts them; announce each opened request; send every non-business decision with its reason, so the story's lifecycle notes record it.

## When to decline

- No stories for the epic → `create-stories`.
- A single story → `feature-flow` directly.
- dev-workflow absent → nothing can execute the stories; say so.
