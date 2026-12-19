# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`, with a `--label` for each label from **Labels** below. Use a heredoc or `--body-file` for multi-line bodies. If it fails, check whether the issue was created before retrying.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters. To list issues that need triage, add `--search "-label:question,ready-for-implementation,spec,wayfinder:map,wayfinder:research,wayfinder:prototype,wayfinder:grilling,wayfinder:task"`.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Add several children one call per child, in ticket order: a comma-separated list loses the order the frontier reads. Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>` (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable). `gh issue view <n> --json blockedBy` also lists closed blockers, so filter it: `--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`. Create a label the repo lacks with `gh label create`.
- **Finish a ticket**: before the work reaches the default branch, edit the ticket in place: tick each acceptance criterion you verified and rewrite any text the build turned out different from. When the acceptance criteria live in an `## Agent Brief` comment rather than the issue body (triaged issues), edit that comment instead (`gh api --method PATCH repos/<owner>/<repo>/issues/comments/<comment-id> -f body=...`) so the reporter's original body stays intact. Then put `Closes #<number>` in the footer of the commit that completes it. GitHub closes the issue when that commit reaches the default branch. If the ticket is the last open sub-issue of its parent (`gh api repos/<owner>/<repo>/issues/<parent> --jq .sub_issues_summary` shows `total` one more than `completed`), add a second footer line `Closes #<parent>`.
- **Close**: post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>` with the reason that fits: `--reason completed` for finished work that landed without a closing footer, `--reason "not planned"` for rejected or cancelled work, or `--duplicate-of <original>` for a duplicate. On an already-closed issue, `gh issue close --comment` drops the comment and still exits 0.

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

File issues only into the user's own repo. Never file into the repos these skills come from (`khanra17/skills`, or upstream `mattpocock/skills`) unless the user owns it. In a fork, `gh` can default to the upstream parent, so before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner` and confirm it with the user if it is not their repo.

## Labels

Every issue carries exactly one category label, which stays for good, and at most one state label, while it is open.

| Category label | Meaning |
| --- | --- |
| `bug` | Something is broken |
| `enhancement` | New feature or improvement |
| `spec` | A settled plan, built through its tickets |
| `wayfinder:<type>` | A wayfinder map or ticket (see **Wayfinding operations**) |

| State label | Meaning |
| --- | --- |
| no state label | Maintainer needs to evaluate this issue |
| `question` | Waiting on reporter for more information |
| `ready-for-implementation` | Fully specified, ready for an agent or a human to build |

A `spec` or `wayfinder:` issue never gets a state label. How an issue ended is its close reason (see **Close**), and the `clear-state-labels.yml` workflow, if this repo has it, removes the state label when it closes.

Names this repo uses in place of the labels above are noted here (for example, "`awaiting-reply` in place of `question`"). Apply the noted name.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above. An issue with open sub-issues is a container: the work is in its sub-issues. A ticket is startable when it is open and has no open blockers (see **Count open blockers**).

## When a skill says "finish the ticket"

Follow **Finish a ticket** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: list the map's open sub-issues with no assignee and no open blocker, in map order; the first wins. `gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`. Without sub-issues, read the children from the map's task list instead, and drop any with an assignee or an open issue in its `Blocked by` line.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then add a context pointer (gist + link) under the map's `## Decisions so far` heading.
