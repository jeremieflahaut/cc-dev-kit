---
name: create-stories
description: Turn one epic of the PRD into self-contained story files plus a flat ordered backlog — dispatches the product-writing agent with the PRD context, the epic section and CLAUDE.md pasted inline, enriches each story with concrete code pointers (canonical sibling found by grep), then runs the story-ready checklist (self-contained, testable criteria, sized for one feature-flow run, dependencies declared). Writes docs/product/stories/<epic>.<n>-<slug>.md and updates docs/product/backlog.md. The contract — executing a story must need ONLY the story file plus CLAUDE.md; if feature-flow has to reopen the PRD, the story failed its checklist. Use when a PRD with epics exists and the user wants stories — "create the stories", "break epic 2 into stories", "prepare the backlog", "crée les stories", "découpe l'epic en stories", "prépare le backlog". One epic at a time. NOT for writing the PRD (use product-spec), NOT for implementing a story (hand the story file to feature-flow).
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, Agent, AskUserQuestion
---

# create-stories

**The contract, before anything else: a story file is the *entire product context* of one feature-flow run.** Whoever executes it needs the story file plus the project's `CLAUDE.md` — nothing more. If executing a story requires reopening the PRD, the story failed this skill's checklist.

One epic at a time, never two.

## Why this must run in the main conversation

This skill confirms the epic and its cut with the user, which a subagent cannot do. Invoke at the top level, never from inside another agent.

## Where the artifacts live

Resolve the root once at the start, announce it, then use it everywhere below as `<product-root>`:

- **Default: `docs/product/` at the target repo's root** — versioned, because a fresh clone needs these documents (the rule: describes the product → `docs/`; describes one run → `.claude/`).
- **Override:** if the project's `CLAUDE.md` names a product-docs location, that wins.

This section is the only place the root is defined — if the default ever changes, it changes here and nowhere else.

## Situate yourself first

1. Read `<product-root>/prd.md`. **No PRD → decline** and point to `product-spec`.
2. Read `<product-root>/backlog.md` if it exists — which epics are already cut? If the requested epic already has stories, propose **completing/updating** them; **never duplicate an id**, never renumber existing stories silently.
3. Read the project's `CLAUDE.md` — it travels in the dispatch AND in every downstream execution; it's the other half of the contract.
4. **Determine the working language** (user's explicit choice > existing docs under `<product-root>` > conversation language) and announce it.
5. Pick the epic: the one the user names, otherwise propose the first epic with no stories yet — the MVP comes first. An epic still at its one-line goal, with no requirements in the PRD, is not ready: point to `product-spec` to specify it first.

## The story file format

The canonical definition — **owned here**; other skills reference it, never redefine it:

```
<product-root>/stories/<epic>.<n>-<slug>.md

---
id: <epic>.<n>              # e.g. 2.1
epic: <epic number>
status: todo                # todo | in-progress | review | done — feature-flow moves it (deliver-epic, when it runs the epic)
depends_on: []              # story ids that must be done before this one
repo: <path>                # only when the epic spans several repositories
---

# <id> — <title>

## Objective
One sentence: what the user can do once this story ships. It opens the story's merge request description.

## Context
Why this story exists and the user outcome — self-contained, no "see the PRD". Includes the choices of the PRD's technical frame that bind this story.

## Scope
**In:** …
**Out:** … — including the Later items this story touches, each with what would reopen it.

## Acceptance criteria
2-5 observable checks — a test or a look at the running product decides each one. A criterion only the running product can decide is written as an acceptance step: what to run or open, with which account and data, and what must be observed — precise enough for the session running the epic to play it without asking.

## Implementation notes
<!-- filled by create-stories -->
```

While it runs the epic, `deliver-epic` adds a `## Decided upstream` section before `## Implementation notes`: what the stories this one depends on bind (the contract they produced, the decisions taken during their run). It also notes under each acceptance step what was observed when it played it. Cutting never writes either.

## Show the cut first

Before dispatching, show the intended cut — one line per story, in order, with what it lets the user do — and wait for the go. A story the user does not need now goes to `## Later` before anything is written.

## Dispatch the writer

Route by description (the non-interactive product-writing agent). Everything inline:

1. The PRD's intro, non-goals, `## Technical frame` and `## Later` — **not the whole PRD**.
2. The **full epic section verbatim**, plus the requirements it cites, verbatim.
3. The project's `CLAUDE.md` (or its relevant slice).
4. **The story template above, pasted verbatim** — "follow it exactly".
5. `Working language: <x>`.
6. The target directory — `<product-root>/stories/` — and the fence: "only that directory; leave `## Implementation notes` on the placeholder; all statuses `todo`; no code, no git."

**What you add about an external system** — a request, a format, a limit, a delay — is quoted from where it was observed, with that source named. Without a source, say so in the dispatch: it goes into the story as to be verified, never as a fact.

After the return, verify each story file is at its expected path.

## Enrich with code pointers (this skill's own pass)

For each story, grep/glob the repo for the **canonical sibling** — the existing route/handler/module/test closest to the story's work. On a repo bootstrapped by `greenfield`, that's the reference slice named in `CLAUDE.md`. Replace the placeholder with **2-5 concrete pointers**:

```
- `path/to/thing` — why it's the pattern to mirror
```

When the story calls an external system already explored, also point to the script or recorded request that worked — never to a folder of real output data.

**Competing precedents** — when the repo holds several siblings that would lead to different designs and the technical frame does not name one, ask the user which to mirror before writing the pointer, and add the answer to the PRD's `## Technical frame` and to the `## Context` of the stories it binds.

No code yet in the repo? Say so and write "no sibling yet — the reference slice (or the first story) will become it". **Boundary: pointers to what exists, never a design** — no "create file X with…"; that's the architect's job during the run.

## The story-ready checklist (per story, visibly)

- [ ] **Self-contained** — concrete test: grep the story for dangling references ("as described in the PRD", "see epic", a term defined nowhere in the file).
- [ ] **Objective** is one sentence stating the user outcome.
- [ ] 2-5 **observable, testable** acceptance criteria; one that only the running product decides is an acceptance step that can be played as written.
- [ ] **Sized for one feature-flow run** — one coherent vertical slice, one merge request a reviewer reads in one sitting; too big → cut it in two and renumber *before* going further.
- [ ] **Nominal path only** — criteria cover what the epic delivers; variants and edge cases sit under **Out**.
- [ ] The technical frame's choices that bind the story are in its **Context**.
- [ ] `depends_on` declared and pointing at real ids.
- [ ] Placeholder replaced; language conforms.

Any failure → **one** re-dispatch max per story, carrying only the failed items; then hand back with what's left.

## Update the backlog

`<product-root>/backlog.md` — a flat markdown table, created with this header if absent:

```
| id | title | epic | status | depends_on | branch | mr |
|---|---|---|---|---|---|---|
```

`branch` and `mr` stay empty here — `deliver-epic` fills them while the epic runs; an older backlog without them gets the two columns added. Top-to-bottom order = intended execution order. Add this epic's stories; never reorder other epics' rows silently. **This table is the only tracker — no sprints, no sprint-status file.**

A `## Conventions` section above the table, when the user writes one, holds the rules that override the project's for this work — a branch base, request rules. `deliver-epic` hands it to every story agent. Leave it as it is.

## Hand back

Recap: N stories, their paths, the backlog. The commit belongs to the user (`commit` skill when present). Next: run the whole epic — "deliver epic <n>" (`deliver-epic`, one orchestrating conversation, one draft request per story) — or feed a story to the feature lifecycle — "run story <id>" or just "next story" — or to the test-first flow — "run story <id> test-first" / "story <id> en TDD" (its acceptance criteria become the locked failing tests). If neither orchestrator is installed (dev-workflow absent), say so — the story files stand on their own.

## Never / Always

**Never:** cut two epics in one run; invent sprints or a status file; write outside `<product-root>`; create a story with a status other than `todo`; put technical design in the implementation notes; duplicate or renumber existing ids silently; rewrite a story's `## Decided upstream` or the backlog's `## Conventions`; commit or push.

**Always:** get the go on the cut before writing it; verify the self-containment contract with a real grep; keep the backlog in sync with the story files; paste the template verbatim into the dispatch; announce epic, root, and language before dispatching.

## When to decline

- No PRD → `product-spec`.
- The input is a feature spec (≈ one story's worth) → skip cutting; hand it to `feature-flow` directly.
- "Implement the story" → `feature-flow`.
