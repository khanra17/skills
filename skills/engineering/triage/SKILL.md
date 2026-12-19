---
name: triage
description: Move issues through a state machine of triage roles, categorise, verify, grill if needed, and write agent-ready briefs.
disable-model-invocation: true
---

# Triage

Move issues on the project issue tracker through a small state machine of triage roles.

## Reference docs

- [AGENT-BRIEF.md](AGENT-BRIEF.md): how to write durable agent briefs

## Roles

Two **category** roles:

- `bug`: something is broken
- `enhancement`: new feature or improvement

Three **state** roles:

- no state label: maintainer needs to evaluate
- `question`: waiting on reporter for more information
- `ready-for-implementation`: fully specified, ready for an agent or a human to build

An issue that will not be actioned is closed, and the close reason says why.

Every triaged issue should carry exactly one category role and at most one state role. If state roles conflict, flag it and ask the maintainer before doing anything else.

Specs (`spec`) and wayfinder maps and tickets (`wayfinder:`) carry no state label by design, so leave them out of triage.

These are canonical role names. The actual label strings used in the issue tracker may differ. The mapping should have been provided to you. If not, tell the user to run `/setup-khanra17-skills`.

State transitions: an issue with no state label needs triage; from there it moves to `question` or `ready-for-implementation`, or is closed. `question` returns to triage once the reporter replies. The maintainer can override at any time; flag transitions that look unusual and ask before proceeding.

## Invocation

The maintainer invokes `/triage` and describes what they want in natural language. Interpret the request and act. Examples:

- "Show me anything that needs my attention"
- "Let's look at #42"
- "Move #42 to ready-for-implementation"
- "What's ready for agents to pick up?"

## Show what needs attention

Query the issue tracker and present two buckets, oldest first:

1. **No state label**: never triaged, or evaluation in progress.
2. **`question` with reporter activity since the last triage notes**: needs re-evaluation.

Show counts and a one-line summary per item. Let the maintainer pick.

## Triage a specific issue

1. **Gather context.** Read the full issue (body, comments, labels, author, dates). Parse any prior triage notes so you don't re-ask resolved questions. Explore the codebase using the project's domain glossary, respecting ADRs in the area. Run two checks against the codebase: (a) **redundancy**: search for an existing implementation of the requested behavior by domain concept (not just the request's wording), and report where you looked. If found, it's already implemented (step 5). (b) **prior decisions**: search related closed issues and the ADRs in the area for an earlier rejection or trade-off that resembles this request, and surface it with its link; the maintainer decides whether it still applies.

2. **Recommend.** Tell the maintainer your category and state recommendation with reasoning, plus a brief codebase summary relevant to the request (including whether it's already implemented or a duplicate). Wait for direction.

3. **Verify the claim.** Before any grilling, check that the claim holds up. For a bug, reproduce it from the reporter's steps. Report what happened: confirmed (with code path), failed, or insufficient detail (a strong `question` signal). A confirmed verification makes a much stronger agent brief.

4. **Grill (if needed).** If the request needs fleshing out, call the Skill tool twice, for "grilling" and "domain-modeling", and grill it into shape a round of questions at a time, sharpening domain terms and updating `GLOSSARY.md`/ADRs inline as decisions land.

5. **Apply the outcome.** Set the agreed category label, remove any old state label, then:
   - `ready-for-implementation`: post an agent brief comment ([AGENT-BRIEF.md](AGENT-BRIEF.md)). When the work can't be delegated to an agent (judgment calls, external access, design decisions, manual testing), the brief says why.
   - `question`: post triage notes (template below).
   - **Rejected**: give a polite explanation, linking any earlier issue or ADR the decision rests on, then close the issue as not planned.
   - **Already implemented**: point to where it lives, then close the issue as completed.
   - **Duplicate**: point to the original, then close the issue as a duplicate of it.
   - **Evaluation unfinished**: leave it with no state label. Optional comment if there's partial progress.

## Quick state override

If the maintainer says "move #42 to ready-for-implementation", trust them and apply the role directly. Confirm what you're about to do (role changes, comment, close), then act. Skip grilling. If moving to `ready-for-implementation` without a grilling session, ask whether they want to write an agent brief.

## Question template

```markdown
## Triage Notes

**What we've established so far:**

- point 1
- point 2

**What we still need from you (@reporter):**

- question 1
- question 2
```

Capture everything resolved during grilling under "established so far" so the work isn't lost. Questions must be specific and actionable, not "please provide more info".

## Resuming a previous session

If prior triage notes exist on the issue, read them, check whether the reporter has answered any outstanding questions, and present an updated picture before continuing. Don't re-ask resolved questions.
