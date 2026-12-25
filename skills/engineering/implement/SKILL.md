---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, finish the ticket, if there is one, the way `docs/agents/issue-tracker.md` describes: the ticket gets its verified criteria ticked and its text brought in line with what was built (don't reword an acceptance criterion to fit the change: one it doesn't meet stays unticked).

Call the Skill tool with "git-commit" to commit your work to the current branch. On GitHub this commit carries the closing footer, and on a local tracker it includes the ticket file marked done. A criterion left unticked keeps the ticket open: commit without the closing footer, or without marking the ticket file done, and name the criterion.

Then call the Skill tool with "code-review" to review all commits made in this session. When a finding says the code behaves wrongly, reproduce it with a failing test or a run before you fix it. If the review finds issues to fix, fix them, re-run affected tests and typechecks, and call the Skill tool with "git-commit" to commit the fixes on top.

End with the proof for each acceptance criterion: the test or command you ran and its result, or "unproven" and why. Write each finding or decision you leave for the user so that they can answer without opening the code: what it is, what happens if nothing changes, and what you recommend.
