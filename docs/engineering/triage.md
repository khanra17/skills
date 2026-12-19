## What it does

`triage` works through the issues on your project's tracker. It moves each one through a small state machine of **triage roles** (a category role and a state role). Each issue ends as an agent-ready brief, a specific question for the reporter, or a closed issue with a recorded reason.

It is only for issues that **arrive raw**. That means bug reports, incoming feature requests, and your own half-formed ideas: work that reached the tracker unplanned, in whatever shape it was left. Tickets from [to-tickets](./to-tickets.md) are already `ready-for-implementation`, so if you run `triage` over them, you waste the work. The rule is simple: `/triage` is for raw issues, not for tickets the planning skills produced. It handles issues only, not pull requests.

It also differs from labelling by hand because it recommends and then waits. It gives you its category and state call with reasoning, plus what it found in the codebase, and applies nothing until you tell it to.

## When to reach for it

You invoke this by typing `/triage` and then describing what you want in plain language. The agent won't reach for it on its own. Examples: "Show me anything that needs my attention", "let's look at #42", "move #42 to ready-for-implementation".

| What you have | Where to go |
| --- | --- |
| A tracker full of raw reports, or half-formed ideas you filed yourself | `/triage` |
| A rough idea of your own, nothing written down | [grill-with-docs](./grill-with-docs.md) |
| A settled conversation to turn into a spec | [to-spec](./to-spec.md) |
| A spec to split into agent-ready tickets | [to-tickets](./to-tickets.md) |
| A confirmed bug that needs a root cause, not a label | [diagnosing-bugs](./diagnosing-bugs.md) |

## Prerequisites

`triage` reads and writes your issue tracker, so [setup-khanra17-skills](./setup-khanra17-skills.md) must first configure that tracker and its label vocabulary. The role names below are **canonical**. The label strings in your tracker may differ, and setup provides the mapping. If your tracker already uses the canonical names exactly, you have nothing to map and nothing to set up.

## The state machine

Every triaged item ends with exactly one category role and at most one state role. There are two categories: `bug` (something is broken) and `enhancement` (new feature or improvement). There are three states:

| State | Means |
| --- | --- |
| no state label | You need to evaluate it. Every new issue starts here. |
| `question` | Waiting on the reporter. Returns to triage when they reply. |
| `ready-for-implementation` | Fully specified, with an agent brief attached. An agent or a person can build it, and when an agent can't (judgment, external access, manual testing), the brief says why. |

The category label stays for good. The workflow that setup offers removes the state label when the issue closes. Specs (`spec`) and [wayfinder](./wayfinder.md) issues (`wayfinder:`) never carry a state label, so `triage` leaves them alone.

That is the whole vocabulary. The rule of at most one state role per item keeps the queries simple. The states are also the most-requested area of the skill. Users have asked for a state for work that is specified but blocked on another issue, a `deferred` state for work that waits on a future trigger, and a terminal `implemented` state. None of those has shipped. See the questions below.

An issue can close three ways, each with its own close reason:

| Why you're closing it | What happens |
| --- | --- |
| Already implemented | A comment that points to where the feature already lives, then close as completed. It's a built feature, not a rejected one. |
| Rejected | A polite explanation that links any earlier issue or ADR the decision rests on, then close as not planned. |
| Duplicate | A pointer to the original, then close as a duplicate of it. |

There is no separate file of rejected requests. A rejection lives on in the closed issue and in any ADR it rests on. `triage` searches related closed issues and the ADRs in the area before it recommends anything, and it matches by concept, not keyword, so "night theme" finds the closed dark-mode request. When it finds a match, it shows you the old decision with its link and lets you decide whether it still applies, instead of arguing the request again from the start.

## Verify before you brief

Before any grilling, `triage` checks that the claim holds. For a bug, it reproduces it from the reporter's steps. Then it reports one of three results:

- Confirmed, with the code path.
- Failed to reproduce.
- Not enough detail to try. This is the strongest `question` signal there is.

In the same pass, it runs two more checks against the codebase. The **redundancy** check asks if the feature is already implemented, and searches by domain concept, not by the reporter's wording. The **prior decisions** check asks if a closed issue or an ADR in the area already settled something like it. Both checks are cheap. A hit on the first closes the issue as already implemented. A hit on the second goes to you, since you decide whether the old decision still applies.

All of this work makes one artifact good: the **agent brief**. This is the structured comment that `triage` posts when an issue moves to `ready-for-implementation`. After `triage` posts it, the brief is the contract and the original report is only context. Briefs are **durable** rather than precise, because an issue can sit in `ready-for-implementation` for weeks while the code changes. So a brief names types, signatures and behavioural contracts, and never file paths or line numbers. A confirmed reproduction makes a much stronger brief than a guess.

## Common questions

**I ran `/to-spec` and `/to-tickets`, and now those tickets are sitting there untriaged. Do I run `/triage` over them?**
No. They are already agent-ready. `to-tickets` applies the `ready-for-implementation` label when it publishes them, so an agent picks them up without another pass. `triage` is the on-ramp for work that arrives raw. The spec flow is the lane for work you plan yourself. The two meet at `ready-for-implementation`, not before.

**Is `triage` still relevant now that there's a `to-spec` → `to-tickets` → `implement` flow?**
Only if you have raw issues. `triage` is older than that flow and does a different job: it shapes issues that arrived unplanned, whether other people filed them or you jotted them down yourself. If everything in your tracker came from your own planning skills, you will rarely use it. If you maintain anything public, or your team files bugs to you, it is where that work starts. The main use is open-source repos that take issues from external contributors.

**The agent tried to apply `ready-for-implementation` and `gh` said the label doesn't exist.**
Setup creates each label your tracker lacks. If you skipped its labels question, re-run [setup-khanra17-skills](./setup-khanra17-skills.md) for that section, or create the label yourself, once, with `gh label create`.

**Three states aren't enough. What about blocked, or deferred, or implemented?**
This is the most-filed gap on the skill. It comes in three forms:

- An issue that is fully specified but waits on another issue to close ([#139](https://github.com/mattpocock/skills/issues/139)). The reporter said the ready label is "technically true" there but misleading, so an agent picks it up and gets stuck.
- Future work that is intended but waits on a trigger, so it is not actionable yet ([#297](https://github.com/mattpocock/skills/issues/297)).
- A terminal state for "implemented, awaiting verification". Without it, an AFK runner can queue finished tickets again.

Two of those are covered here without a new state. Blocking is an edge between issues, not a label: the tracker guide counts a ticket as startable only once it has no open blockers. And a finished ticket closes when its commit reaches the default branch, which clears its state label. Until then it still says `ready-for-implementation`, with its criteria ticked, so push before you point an AFK runner at the label. Deferred work has no state. As a workaround, people add a repo-local extra label next to the category. The state slot then holds an accurate value, but the skill does not know about the extra label. One community fork goes further and adds `needs-slicing`, `tracking` and effort labels. That works, but it belongs to that fork, not to the skill.

**How is this different from `/diagnosing-bugs`?**
The verification step here is shallow on purpose. It answers "is this real, and roughly where does it live", and does not look for a root cause. If a bug does not reproduce from the reporter's steps in a few minutes, use `question`, or use [diagnosing-bugs](./diagnosing-bugs.md) if you want to investigate it now. Neither skill's text mentions the other yet. A user reported that gap, and it is still open.

**Can I point it at my whole backlog and let it run?**
You can ask, but watch what it reads. The "show what needs attention" pass is a cheap listing for *selection*. You pick one issue, and then `triage` gathers full context on that issue. If you run it across twenty issues at once, the agent can use that cheap listing as its only evidence without telling you. The listing returns issue bodies but not comments. One user hit exactly this. Three issues already had a comment that said "already fixed, recommend closing", and all three got new agent briefs instead. For a bulk pass, say explicitly that it must read the comments on each issue.

**Does it work with Linear, or anything other than GitHub Issues?**
Yes. The tracker is config, not a hard-coded assumption. People run it against Linear (through the `linear` CLI), GitLab, and plain markdown files under `.scratch/`. A common split is Linear for issues and planning, and GitHub for code and PRs. Skills that say "issue tracker" then map to Linear, and skills that say "PR" map to GitHub. The local-markdown tracker has an open template bug: the generated file can contain the acceptance criteria twice, once at the top level and once inside the agent brief ([#200](https://github.com/mattpocock/skills/issues/200)).

## It's working if

- Every item it touches ends with exactly one category role and at most one state role, never two conflicting states.
- It gives you a recommendation with reasoning and stops. It does not relabel the issue and move on.
- It reproduced the bug before anything reached `ready-for-implementation`.
- The briefs it writes name types and behaviours, and contain no file paths and no line numbers.
- When a request you rejected six months ago comes back, it links the closed issue and quotes the old reason instead of triaging it again.

## Where it fits

`triage` is an **on-ramp**, not a step in the main chain. The main flow starts from an idea you had (grill, spec, tickets, implement, review). `triage` is the parallel lane for work that arrived raw. Both lanes end at the same place: an issue labelled `ready-for-implementation` with a brief on it. [implement](./implement.md) picks that up the same way it picks up a ticket from [to-tickets](./to-tickets.md). When a request needs more detail before `triage` can brief it, `triage` runs [grilling](../productivity/grilling.md) and [domain-modeling](./domain-modeling.md) together, one round of questions at a time, so it records decisions in `GLOSSARY.md` and the ADRs as you make them. When you're not sure which lane you are in, [which-skill](./which-skill.md) routes you.
