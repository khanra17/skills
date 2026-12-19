# Issue tracker: Local Markdown

Issues and specs for this repo live as markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`
- The spec is `.scratch/<feature-slug>/spec.md`
- Implementation issues are one file per ticket at `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`, never a single combined tickets file
- An issue's category is a `Type:` line near the top of each issue file: `bug`, `enhancement`, or a wayfinder type (see Wayfinding operations)
- Triage state is recorded as a `Status:` line near the top of each issue file. No `Status:` line means it needs triage (specs and wayfinder files aside); otherwise it holds `question`, `ready-for-implementation`, `done` (built, or closed as completed), `not planned` (rejected), or `duplicate of <path>`
- Blocking is a `Blocked by:` line listing ticket numbers. A ticket is closed when its status is `done`, `not planned`, or `duplicate of <path>`, and startable when it is open and every ticket it lists is closed
- Comments and conversation history append to the bottom of the file under a `## Comments` heading
- A spec or ticket states the current truth, whatever its status. When a decision or the built result changes it, rewrite the affected sentences where they stand

## When a skill says "publish to the issue tracker"

Create a new file under `.scratch/<feature-slug>/` (creating the directory if needed).

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path. The user will normally pass the path or the issue number directly.

## When a skill says "finish the ticket"

In the same commit as the work, edit the ticket in place: tick each acceptance criterion you verified, rewrite any text the build turned out different from, and set its `Status:` to `done`. When that leaves every ticket under the feature closed, set `Status: done` in `spec.md` too.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a file with one **child** file per ticket.

- **Map**: `.scratch/<effort>/map.md` (the Notes / Decisions-so-far / Fog body).
- **Child ticket**: `.scratch/<effort>/issues/NN-<slug>.md`, numbered from `01`, with the question in the body. A `Type:` line records the ticket type (`research`/`prototype`/`grilling`/`task`); a `Status:` line records `claimed`/`resolved`.
- **Blocking**: a `Blocked by: NN, NN` line near the top. A ticket is unblocked when every file it lists is `resolved`.
- **Frontier**: scan `.scratch/<effort>/issues/` for files that are open, unblocked, and unclaimed; first by number wins.
- **Claim**: set `Status: claimed` and save before any work.
- **Resolve**: append the answer under an `## Answer` heading, set `Status: resolved`, then add a context pointer (gist + link) under the `## Decisions so far` heading in `map.md`.
