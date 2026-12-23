# product-workflow

Upstream product workflow for Claude Code — the half of the lifecycle that happens *before* any code. Inspired by BMAD-METHOD (self-contained story files, one-question-at-a-time elicitation) and AIDD, trimmed to solo-dev scale: no sprints, no named personas, one product agent.

```
idea → product-brief → product-spec → create-stories → deliver-epic → (dev-workflow) feature-flow, one agent per story
```

| Component | Type | Role |
|---|---|---|
| `product-manager` | agent | Non-interactive product writing engine: turns a complete inline brief into a brief / feature spec / PRD / stories. Never interviews — skills gather, it writes. States explicit assumptions instead of guessing silently. |
| `product-brief` | skill | Socratic framing interview in the main conversation — one question per turn, always with a proposed answer to push against. Ends on the technical choices that bind several stories, taken from the code's precedents. Condensed into a right-sized brief. Optional step. |
| `product-spec` | skill | Requirements document, right-sized and announced: feature spec (no epics) or product PRD (ordered epic list). Fills only the gaps the brief leaves, validates with an inline checklist. |
| `create-stories` | skill | Cuts ONE epic into self-contained story files + a flat ordered backlog. Enriches each story with concrete code pointers, then runs the story-ready checklist. |
| `deliver-epic` | skill | Orchestrates ONE epic from the main conversation: dispatches a background agent per story (dev-workflow's feature-flow in orchestrated mode, ending on a draft request whose description is the story's objective + its acceptance criteria), stacks the requests of one repository in backlog order, runs repositories in parallel, plays each story's acceptance steps on the running product before stacking the next one (a failure goes back to the story agent), settles technical arbitrations with the reviewer tool and brings only business decisions and request validation to the user. Owns story statuses and the backlog's `branch` / `mr` columns during the run, hands each story agent the backlog's optional `## Conventions` section, and writes what a story binds into the `## Decided upstream` section of the stories that depend on it. Ends with an epic review per repository — the cumulative diff, for what no story review can see (duplication and inconsistencies across stories). |

## Artifacts (in the target repo, versioned)

```
docs/product/
├── brief.md              # product-brief
├── prd.md                # product-spec (product scale)
├── specs/<slug>.md       # product-spec (feature scale)
├── stories/<epic>.<n>-<slug>.md   # create-stories
└── backlog.md            # create-stories, filled by deliver-epic — the only tracker (no sprints)
```

The project's `CLAUDE.md` can name a different product-docs root; generated documents follow the **project's working language**, not the kit's English.

## MVP first

Every document scopes the MVP — the thinnest nominal path that proves the value — and only that. The skills ask only what shapes that path; a variant, an edge case or an error path goes to a `## Later` list (out of the MVP, not built, with what would reopen it) instead of becoming a decision to make up front, and a case enters a document only with evidence it happens. In a PRD, epic 1 is the MVP and the only one specified; the next epic is specified once the MVP is in use. At PRD scale the MVP epic is still cut into stories, so each merge request stays small enough to review.

## The story contract

> **A story file is the entire product context of one feature-flow run.** Executing it must need only the story file plus the project's `CLAUDE.md`. If the executor has to reopen the PRD, the story failed its readiness checklist.

That's what makes stories resumable in a fresh session — and what keeps the PRD out of every downstream context window.

## Standalone by design

The plugin works without dev-workflow — the story files stand on their own. When dev-workflow is installed, its `feature-flow` executes stories directly ("run story 2.1", "next story") and keeps story + backlog statuses in sync; `deliver-epic` needs it and declines without it. Cross-plugin references are by description and degrade out loud, never fail hard.
