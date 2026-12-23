---
name: feature-flow
description: Orchestrate a feature end-to-end — frame → plan → build → review → fix-loop → acceptance check → hand back — by dispatching the available specialist agents (the plugin-provided architect / feature-builder / senior-developer / code-reviewer, plus any extras in `.claude/agents/` or `~/.claude/agents/`), tracking state in artifacts under `.claude/{plans,reviews,lifecycle}/`. Frames observable acceptance criteria up front (skipped for clear-cut requests) and resolves them before calling the feature done. Matches each step to an agent by its description, not a fixed name. Use when the user wants to implement a feature end-to-end, chain plan + build + review, resume a feature in progress ("continue feature X"), or execute a prepared story file — "run story 2.1", "next story", "implémente la story 2.1" (the story seeds the slug and the acceptance criteria). NOT for a one-shot task one specialist handles (call it directly). NOT for test-first work with locked tests — use the `tdd` skill.
allowed-tools: Read, Edit, Write, Bash, Agent, Skill
---

# feature-flow

Run the feature lifecycle: break the request down, route each stage to the specialist that fits it, carry state between stages in files, and **hand control back to the user before anything irreversible** (commit, push, PR — and tests, unless the project's `CLAUDE.md` says to run them without asking).

This skill coordinates. Planning, building and reviewing go to a specialist agent: each is a sizeable, separable piece of work, and the reviewer has to be someone other than the author. The one piece done here is a small fix round (see "Fix here or dispatch?") — a fresh agent would re-read the plan, the diff and the conventions to make an edit the review report already spells out. The value added is *ordering the specialists, threading their outputs together, and stopping to ask the user when a stage needs a decision.*

## Where this runs

Two capabilities are load-bearing: **`Agent` to dispatch specialists**, and **pausing mid-flow for a decision**. Run directly, invoke it at the top level — a subagent can't wait on the user between stages.

The one exception is **orchestrated mode**: an orchestrator (e.g. `deliver-epic`, product-workflow plugin) dispatches an agent with a story and says so in its brief. That agent runs this skill, dispatching the specialists as nested agents, and the orchestrator stands in for the user — see "Orchestrated mode" below.

## Situate yourself first (project-agnostic)

Assume nothing about the framework. What can be orchestrated depends only on which specialists exist.

1. Run `pwd`; identify the stack from whatever manifest is present (`composer.json`, `package.json`, `Cargo.toml`, `go.mod`, `pyproject.toml`, …). The point is to map stages to specialists, not to hard-code a framework.
2. Read the project root `CLAUDE.md` (or the nearest nested one). Surface what matters — dispatched agents start with no memory and will need it passed to them.
3. Enumerate the available specialists from **three** sources:
   - **Plugin-provided** (`architect`, `feature-builder`, `senior-developer`, `code-reviewer`): these ship with this kit and are callable by name through the `Agent` tool **even though no file for them exists under either agents dir**. They appear in the `Agent` tool's subagent-type list. Never conclude they're missing just because `ls` doesn't show them.
   - `ls .claude/agents/*.md 2>/dev/null` (project-local)
   - `ls ~/.claude/agents/*.md 2>/dev/null` (global)
   - Read each one's `name` + `description`; note its specialty so routing stays deliberate.
4. If no specialist covers the project's stack, say so plainly and let the user choose: create the missing specialist, or proceed in degraded mode (avoid this — it means executing the work yourself, which defeats the skill).

## Story intake (product handoff)

If the request is a prepared story — a path under a `stories/` directory, a story id ("run story 2.1"), or "next story" — the story seeds the flow instead of a free-form request. (The story format is owned by the story-cutting skill — `create-stories`, `product-workflow` plugin.)

1. **Resolve it.** Explicit path or id → read that story file. "Next story" → read the product backlog (`docs/product/backlog.md`, or the product-docs root the project's `CLAUDE.md` names) and take the first `todo` row whose `depends_on` are all `done`. Nothing resolves → say so and run the normal flow.
2. **Seed the flow.** Slug = the story filename without `.md`. The story's acceptance criteria become the lifecycle `acceptance:` list verbatim (all `pending`). Step 0 (Frame) is satisfied by the story — skip it out loud.
3. **Mark it in progress.** Flip the story frontmatter `status:` to `in-progress` and its backlog row to match — a file write, reversible; committing it stays with the user.
4. **The story file is the whole product context.** Paste it into every dispatch brief (with the usual `CLAUDE.md` pointers) — never the PRD. A story that forces you to open the PRD failed its readiness checklist: tell the user and suggest re-running the story-cutting skill on it instead of compensating silently.

At handback (step 6), flip the story and its backlog row to `review` — `done` is the user's call once tests pass and the change is merged.

## Orchestrated mode

When the brief says an orchestrator dispatched this run, the flow is the same chain with four differences. A specialist dispatched from here may run in the background and report later: wait for its report before the next stage, and never end your turn while one is in flight — the orchestrator would read that as your report.

- **What the brief carries besides the story** — conventions that override the project's, context from the orchestrator — goes with the story into every specialist's brief.
- **The go-ahead is in the brief**, the verification gate choice included, and it covers the test runs the acceptance check would otherwise offer. Don't ask for either.
- **A decision you would bring to the user ends your turn as a question** — what is to decide, the options, your recommendation, and whether it touches scope, an acceptance criterion or user-visible behaviour. The orchestrator resumes you with the answer; record it and its reason under `## Notes` of the lifecycle file, then carry on. A fix loop still blocked after round 3 ends the turn with the blockers, the same way.
- **Handback becomes delivery.** Once every acceptance criterion is `verified` or `handed-back`, run the `commit` skill, then the `pr` skill, on the branch and target the brief names, as a **draft**, handing `pr` the story's `## Objective` sentence and each acceptance criterion with its status; the run's go covers them. End with a report: request URL, branch, each acceptance criterion with its status, and what binds the stories after this one — the contract this story produced that later code uses (routes, payloads, names) and the decisions taken during the run with their reasons, or "nothing".

The orchestrator owns the story's `status:` and its backlog row in this mode — leave them untouched.

## Route by description, not by name

Match a stage to an agent on the **semantics of its description** — role *and* the area of the files touched. The plugin names below are only the common case.

| Stage | Look for a description that says… | Typical agent |
|---|---|---|
| Plan a multi-file / cross-component change | "returns an implementation plan", "does NOT write code" | `architect` |
| Implement, following existing patterns | "writes the actual code following conventions" | `feature-builder` |
| Investigate / judgment refactor / gnarly bug | "explains tradeoffs", "surfaces latent bugs" | `senior-developer` |
| Review pending changes, read-only | "returns a prioritized list of findings" | `code-reviewer` |
| Domain-specific work (frontend, infra, data…) | check its description | varies |

Prefer a domain specialist over the generic builder when the files fall in that domain. If a stage's role has no matching agent, **skip it out loud** — tell the user, don't quietly absorb the responsibility.

## The default chain

```
0. Frame        → this skill + user     (skip for clear-cut requests — the default; frame when the request is vague or cross-component)
1. Plan         → architect            (skip if single-file / obvious shape, or user says "no plan")
2. Build        → feature-builder (pattern work) OR senior-developer (needs judgment)
2bis. Prove     → this skill            (the new tests fail when what they verify breaks; skip out loud if the build touched no test)
3. Review       → code-reviewer         (skip only if user says "no review")
4. Fix          → the builder/senior with the review report as input, or this skill when the fix is small
5. Re-review    → code-reviewer, on what the fix changed (loop 3↔4 until Blockers is empty; hard cap 3 rounds)
5bis. Verify    → built-in `code-review` skill, once, on the final diff — by default when the change touches real data or a third-party system, otherwise only if the user took it at the go-ahead
5ter. Accept    → this skill            (resolve the `acceptance:` criteria; skip out loud if none were framed)
6. Hand back    → user                  (commit, push, PR — never automated, never skipped; tests too, unless the project has you run them)
```

Routing calls to make as you go:
- **Frame or skip?** A crisp request whose expected result is self-evident (a fix, a small feature with an obvious shape) → skip out loud. Skipping is the default — don't tax small fixes with ceremony. A vague or cross-component request → ask the user 2-3 questions max, then write 2-5 **observable** acceptance criteria (things a test or a look at the running code can check, e.g. "the endpoint returns 422 on an invalid email") into the lifecycle `acceptance:` field.
- **Product-scale request?** "Build me an app", a multi-epic scope, several distinct user-facing capabilities in one ask → don't one-shot it. Say so and point to the product-planning skills (brief → spec/PRD → stories — the `product-workflow` plugin) so the work comes back here one story at a time. If they aren't installed, say that too and offer to frame the single thinnest slice instead.
- **Plan or skip?** One file with an obvious shape → skip. Multiple files or cross-component → architect required.
- **Builder or senior?** Template-shaped work (a CRUD endpoint mirroring a sibling) → builder. Anything needing judgment (perf, tricky bug, transversal refactor, ambiguous design) → senior.
- **Fix here or dispatch?** Apply the fix here when every open Blocker is an edit of a few lines that the review report already describes. Dispatch the builder/senior when a fix needs investigation, touches files the diff did not, or changes the design. Either way the round gets its ledger row, and a round of the review loop still counts toward the cap and is re-reviewed.
- **Re-review scope:** a re-review (step 5) covers the fix round, not the whole diff again. Its brief carries the previous review report and names what the fix changed; the reviewer confirms each finding the fix addressed, then reviews the new and modified code with what that code affects. The rest of the diff has already been reviewed, and the code a fix adds is where later rounds find defects.
- **Fix-loop budget:** cap at 3 rounds. If round 3 still has a Blocker, set the lifecycle to `blocked` and escalate to the user with the open blockers — don't loop silently.
- **Verification gate (5bis):** settled at the go-ahead. **Taken by default when the change touches real data or a third-party system** — an import or a migration, file writes, a call to an external service, a loop over a remote API: that is where it caught what the conventions review missed (an unguarded pagination looping against production, concurrent writes, an encoding failure after the write). Offered otherwise. The user can turn it either way at the go-ahead. Once the fix-loop has converged, invoke the built-in `code-review` skill (Skill tool) one time on the final diff. It hunts correctness bugs with independent multi-agent verification — it complements the conventions reviewer, never replaces step 3. A confirmed finding triggers one more fix round (step 4) and nothing after it — **no re-review, never a second `code-review` pass**; if the fixer can't resolve a finding, go `blocked` as usual. If the skill isn't available, say so and move to handback.
- **Test runs:** when the project's `CLAUDE.md` says to run the tests without asking and says how (the command, the container), run them yourself after the build and after each fix round, before the review, the way it says; the result goes into the reviewer's brief and a failure opens a fix round. The project vouches for its test environment that way. Without such a rule, run nothing: tests stay at the acceptance check, offered, and at the handback. A command found only in the manifest scripts is never run unprompted. Specialists never run tests, whatever the project.
- **Test-strength check (2bis):** when the build wrote or changed tests, prove before the review that they fail when the behaviour they name breaks — with the check the project's test conventions define, otherwise by breaking that behaviour by hand, one test at a time, and restoring it. The rule on test runs decides whether you run it or offer it. Close the real gaps before the review, here or by dispatch as for any fix: they are logged in the ledger but do not count toward the fix-loop cap. A change no observable behaviour can reveal is not a gap. No test written or changed → skip it out loud; logic changed without any test is named in the reviewer's brief.
- **Acceptance check (5ter):** once the fix-loop and the verification gate are done, reread the lifecycle `acceptance:` list (skip out loud if it's empty). For criteria the project's test suite can verify, use the last test run when the project has you run them; otherwise **offer** to run the test command (discovered from `CLAUDE.md` or the manifest scripts) — never run it unprompted, and the default remains that tests belong to the handback. A failed criterion triggers one more fix round through the normal mechanics (step 4 + a ledger row). Criteria that can't be automated are listed explicitly at handback. Mark each criterion `verified` (checked, passes) or `handed-back` (left to the user, named at handback) — `done` requires that no criterion is still `pending`.
- **Every fix round is a correction:** log each one in the correction ledger (see State artifacts) before re-dispatching or applying it. This includes fix rounds opened by the verification gate — a confirmed gate finding on a specialist's diff is a ledger row (its cause follows the ledger order below — a gate finding is often `effort` or `capability`, not `rule-missing`).

## State artifacts

Create under `$PWD/.claude/` (make the tree if absent). `<slug>` is kebab-case from the request (a story-seeded run uses the story filename instead, dots included) — confirm it with the user if ambiguous, so a later "continue feature X" resolves.

```
.claude/
├── plans/<slug>.md          # the planning agent's own output
├── reviews/<slug>.md        # latest review (overwritten each round)
├── reviews/<slug>-r<N>.md   # prior rounds, archived only if the loop iterated
├── lifecycle/<slug>.md      # the state machine — this skill owns it
├── lifecycle/<slug>.briefs.md  # verbatim dispatch prompts, one section per dispatch (see The dispatch contract)
└── agent-feedback.md        # correction ledger, shared across features (see below)
```

For the **plan** and **review** files, have the specialist write **its own standard output format** — don't impose a competing template. Only the **lifecycle file is owned here**; write it before the first dispatch and update it after every agent returns:

```yaml
---
feature: <slug>
description: <user request, one line>
current_step: planned|building|reviewing|fixing|done|blocked
                         # done means the review loop converged AND every acceptance
                         # criterion is verified or handed-back — never "review passed" alone
acceptance: []           # from Frame (empty if skipped); each item:
                         # - { criterion: <observable check>, status: pending|verified|handed-back }
steps_done: []
steps_skipped: []        # each with its reason
agents_invoked:
  - { agent: <name>, invoked_by: feature-flow, step: <step>, at: <ISO>, artefact: <path>, brief: <heading in the briefs file> }
blockers: []             # populated when current_step = blocked
---
## Notes
<what was observed, what the user changed mid-flow>
```

`invoked_by` records each dispatch's parent (`feature-flow` for direct dispatches; a specialist's name if it sub-dispatched), so the whole dispatch graph is reconstructible from this file alone.

### The correction ledger (`.claude/agent-feedback.md`)

Every time a specialist's output has to be corrected — the reviewer raises a Blocker on the builder's diff, a fix round is dispatched, or you adjust an agent's artifact yourself before continuing (writing to its path an artifact the agent returned in full is not a correction) — append **one row** to `.claude/agent-feedback.md` (create it with the header if absent):

```markdown
| date | agent | symptom | correction | cause |
|---|---|---|---|---|
| <ISO> | <agent name> | <what was wrong, one clause> | <what fixed it, one clause> | routing \| rule-ignored \| rule-missing \| effort \| capability |
```

`cause` routing — the first that applies, in this order: **routing** — wrong specialist for the task (the durable fix is a `description` tweak); **rule-ignored** — a specific rule covered the case, in the agent's instructions or the project's conventions, and it broke it (the durable fix is emphasis/wording); **rule-missing** — a specific rule worth writing down (a project pattern or convention) would have prevented it, or the brief left out context the agent needed (the durable fix is documenting it); **effort** — no specific rule in play, but ordinary diligence would have caught it: rereading the change, reading the file it touches, covering the changed path with a test, checking a claim against the code (the durable fix is that agent's `effort`); **capability** — neither a rule nor ordinary diligence would have caught it: the subtle bug that takes knowing the failure mode (the durable fix is that agent's `model`, or keeping a review gate on that kind of change). A generic diligence instruction ("verify your claims", "write tests") is not a specific rule — missing it is `effort`. Only `effort` and `capability` tell whether an agent's effort or model is at stake. A reviewer that tags findings `[rule-violated — <source>]` / `[rule-missing]` / `[effort]` / `[capability]` hands you the cause directly. One row per correction, no prose — this ledger is the raw material offline retros turn into durable prompt/`CLAUDE.md` fixes.

## The dispatch contract

A specialist has no memory of this conversation. Every `Agent` prompt must carry:

1. **Self-contained context** — paste the relevant slice of the user's request plus the upstream artifact (plan, review report) verbatim.
2. **The artifact path** — the agent writes it there when its tools allow; otherwise it returns the artifact in full in its final message and you write it. E.g. "Write your plan to `.claude/plans/<slug>.md` in your standard format."
3. **The scope fence** — "Only these files. Don't run tests. Don't commit." Align it with the agent's own limits (architect doesn't code; reviewer doesn't fix).
4. **Where upstream context lives** — point to the project `CLAUDE.md`, the plan file, the review file, as relevant.

A brief carries what is decided — the request or story, the user's decisions, the plan — and prescribes nothing beyond it. A component, a fallback, an error code or a comment the decisions do not name is the specialist's call, made against the project's conventions; check the brief against the story before sending it. A choice that would change what the user approved goes back to the user as a question, never into a brief.

**Persist every brief.** Before each dispatch, append the exact prompt you are sending to `.claude/lifecycle/<slug>.briefs.md` — one section per dispatch, headed `## <step> — <agent> — <ISO timestamp>` — and record that heading in the matching `agents_invoked` entry (`brief:`). The lifecycle file says *where* the flow was; the briefs file says *exactly what the agent in flight was told*. A session that dies mid-build resumes from the verbatim brief, not from a coarse step name.

After each return, **verify the artifact is at the expected path**. If the agent wrote it elsewhere or only in chat, move it into place before continuing.

## Interaction rhythm

- **Before the first dispatch**, show the chain (including whether Frame was applied or skipped) and get a go-ahead: "I'll run architect → builder → reviewer, then the acceptance check. The `code-review` verification gate runs on the final diff (this change touches real data) / Add the `code-review` verification gate on the final diff? Confirm or redirect."
- **After each stage**, say briefly what came back and what's next, then dispatch or hand back.
- **At the end**, point to the trace and the acceptance status: "Full lifecycle in `.claude/lifecycle/<slug>.md`. Acceptance: 3 verified, 1 handed back (manual UI check). Tests, commit, and PR are yours."

## Resuming a feature

On "continue feature X" or a slug already under `.claude/lifecycle/`:

1. Read the lifecycle file.
2. Restate the current step, what's done, and where the `acceptance:` criteria stand.
3. Propose the next step from `current_step` (if `blocked`, list the blockers first). If the interrupted step had an agent in flight (last `agents_invoked` entry has no artifact on disk), read its section in `.claude/lifecycle/<slug>.briefs.md` and offer to re-dispatch from that exact brief.
4. Wait for confirmation before dispatching.

## Never / Always

**Never:** design a plan, review code, or write application code yourself beyond a small fix round; leave in place a line broken to prove a test; run `git commit` / `git push` / `git checkout -b` / `gh pr create` or any git/remote mutation outside orchestrated mode's delivery; run the test suite without offering first, unless the project's `CLAUDE.md` says to run it without asking and how; run a test command found only in the manifest scripts unprompted; skip the handback (step 6); dispatch without first writing/updating the lifecycle file and persisting the brief; pretend a missing specialist is present; loop the fix-cycle past 3 rounds without escalating; mark a feature `done` while an acceptance criterion is still `pending`; quietly reopen the PRD during a story-seeded run (report the story as not self-contained instead).

**Always:** hand back to the user before any irreversible action (in orchestrated mode, the run's go covers the draft request and nothing past it); keep the lifecycle file current; route by description match; resolve every framed acceptance criterion (`verified` or `handed-back`) before closing; keep a seeded story's `status:` and its backlog row in sync with the lifecycle.

## When to decline

- No specialist exists at all (nothing in the `Agent` subagent types, nor either agents dir) — there's nothing to dispatch.
- No specialist covers the stack and the user rejects degraded mode — suggest creating the specialist.
- The request is a one-shot a single specialist handles — tell the user to call that specialist directly; orchestration would only add latency.
