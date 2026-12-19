## What it does

`setup-khanra17-skills` configures one repo for the engineering skills. It answers where issues live, what the triage labels are called, and where the domain docs sit. When the matching skills are installed, it also settles how commits are written. It records the answers as markdown files under `docs/agents/`, points at them from an `## Agent skills` block in `AGENTS.md`, and can draft the rest of a stack-aware `AGENTS.md`.

Those files are the only thing that varies between repos. The skills themselves are identical everywhere. They read `docs/agents/issue-tracker.md` at run time and do what it says. That is why the set is not tied to GitHub, and why you never edit a skill file to point it at another tracker. Invoking it with "link the skills to a custom issue tracker" works with anything you can connect to programmatically, with no changes to the skills.

It is a prompt-driven skill, not a deterministic script. It reads your `git remote`, `AGENTS.md`, `GLOSSARY.md`, recent commits and, on GitHub, your labels. It proposes what it found and waits for you to confirm before it writes a file or changes anything on the remote.

## When to reach for it

You invoke this by typing `/setup-khanra17-skills`; the agent won't reach for it on its own. Its metadata marks it non-invokable on purpose, so no other skill can fire it for you.

Reach for it once per repo, before the first use of any other engineering skill. If [triage](./triage.md), [to-spec](./to-spec.md), [to-tickets](./to-tickets.md) or [wayfinder](./wayfinder.md) start guessing where your issues go, or apply labels your tracker doesn't have, this repo has not been set up yet. You can run it in a repo halfway through a project. The skill reads what is already there, so no earlier work is lost. To change one part later, name it ("just the commit conventions") and only that section runs.

## Prerequisites

It writes into the repo you run it in:

| It writes | Where |
| --- | --- |
| `issue-tracker.md` | `docs/agents/` |
| `domain.md` | `docs/agents/` |
| `git-commit.md` | `docs/agents/`, only when the `git-commit` skill is installed |
| `clear-state-labels.yml` | `.github/workflows/`, only on GitHub and only if you accept it |
| An `## Agent skills` block, plus project guidance when that section runs | `AGENTS.md`, created if it doesn't exist |

You commit all of it as markdown. There is no user-level or global mode. The config lives in the repo, so every repo gets its own copy.

On GitHub it can also change the remote, each change only after you approve it. It creates the `spec` and `ready-for-implementation` labels and moves issues off an earlier setup's labels. With no repository yet, it can create a private one.

## The decisions

It takes the sections one at a time, starts each with the recommended answer, and skips any question its exploration already answered.

| Section | What it proposes | When it asks |
| --- | --- | --- |
| **Issue tracker** | the one matching your `git remote` | always, because this is the one real choice |
| **Labels** | keep the default names (`bug`, `enhancement`, `question`, `spec`, `ready-for-implementation`), and add a workflow that clears the state label when an issue closes | only when the tracker is GitHub |
| **Domain docs** | single-context: one `GLOSSARY.md` plus `docs/adr/` at the root | only if it finds several bounded contexts, and then it offers a multi-context `GLOSSARY-MAP.md` |
| **Commit conventions** | Gitmoji plus Conventional Commits, the [git-commit](./git-commit.md) default | only when `git-commit` is installed |
| **Project agent instructions** | an `AGENTS.md` drafted from what it can verify about the stack | in a full run, or when you ask for it alone |

The tracker options:

| Option | Where issues live | Needs |
| --- | --- | --- |
| **GitHub** | the repo's GitHub Issues | the `gh` CLI |
| **Local markdown** | files under `.scratch/<feature>/` in this repo | nothing, not even a remote |
| **Other** | wherever you say | one paragraph from you describing the workflow |

The first two ship as templates in the skill and work out of the box. Local markdown is a full option, not a fallback. The skill supports a solo project with no remote. One caveat: don't use local markdown if you use GitHub. They are alternatives, so pick one.

"Other" is a full option too. It is how GitLab, Jira, Linear, Azure DevOps and Beads all work. You describe the workflow, the skill records your prose in `docs/agents/issue-tracker.md`, covering every operation the templates cover, and the downstream skills follow the prose. Users have already built this: a Jira-over-MCP variant, a Gitea CLI shaped like `gh`, a hand-built local dashboard.

## Common questions

**Do I have to use GitHub?**

No. GitHub and local markdown under `.scratch/` ship as ready-made templates, and anything else, GitLab included, works through the "other" path. This is the most-repeated question, in roughly these words: *"hard locked to github"*, *"can I use GitLab / Jira"*, *"what about Azure DevOps"*. The answer is always the same: setup chooses the tracker, not the skill.

**Do I need to re-run it after updating the skills?**

Sometimes. The seed templates change between versions, so a `docs/agents/issue-tracker.md` from an older release can go out of date against the skills that now read it. If a downstream skill does something different from what the docs describe, re-run setup, or only the section that drifted. It is cheap. A rerun also removes what an earlier setup left behind: a `docs/agents/triage-labels.md` and its `### Triage labels` block, since the tracker guide now holds the labels.

**Which labels do the skills use?**

Every issue gets one category label, which stays for good: `bug`, `enhancement`, `spec`, or a `wayfinder:` label. While it is open it has at most one state label: none while it needs triage, then `question` or `ready-for-implementation`. GitHub puts `bug`, `enhancement` and `question` in every new repo, so `spec` and `ready-for-implementation` are the only two setup creates, unless the repo deleted a default. `/wayfinder` creates its own labels the first time it needs them. If the repo already marks these with other labels (say, `awaiting-reply` for `question`), answer no to the labels question and setup records your names in the tracker guide instead.

**Why doesn't it use GitHub's issue types?**

Issue types and issue fields belong to the account or organization that owns the repo, not to the repo. A type added for these skills would show up in every repo you own, including the ones that never use them. Labels stay in the one repo, and using only labels means an issue's category is never recorded twice.

**What does the label workflow do?**

When an issue closes, it removes `question` or `ready-for-implementation`, so a closed issue keeps only its category. It runs on GitHub Actions and starts working once it is on the default branch. In a private repo each run counts against your Actions minutes, and it runs only when the closing issue has a state label. Without it everything still works; closed issues just keep their last state label.

**What happens to my existing labels?**

They stay. The tracker guide records your issue-form requirements and extra label conventions. Issues still labelled by an earlier setup (`needs-triage`, `needs-info`, `suspended`) get a proposal to move each one to the matching label or close reason and then delete the emptied custom labels. You approve it before anything changes.

**What does the generated `AGENTS.md` look like?**

A project introduction, then Constraints, Working safely, Verification, Task guidance and Agent skills. A section with nothing verified to say is left out. An existing `AGENTS.md` is edited in place, and a restructure is proposed separately. The [authoring reference](../../skills/engineering/setup-khanra17-skills/agent-instructions.md) defines what belongs in each section.

**My harness reads `CLAUDE.md`, not `AGENTS.md`.**

Setup writes `AGENTS.md` only. Point the file your harness reads at it, with a symlink or a one-line import, so the two never drift apart. When `AGENTS.md` is itself a symlink, setup edits the file it points to.

**Can I configure the other skills' behaviour here (grilling cadence, question format, tone)?**

No. It configures the tracker, its labels, the doc layout and commit conventions. Users have asked to make it the place for per-user preferences. The answer is that skills stay opinionated and take no per-user config. Preferences belong in your `AGENTS.md` as plain instructions, which every skill already reads.

**Can I keep the config in `~/.claude` instead of committing it to every repo?**

Not today. A user who runs the skills across many repos has an open request for this, but no user-level mode exists. Every repo carries its own `docs/agents/`.

**Isn't it strange to have a skill that configures the other skills?**

One long-standing complaint says yes, in these words: *"having a skill to set up the other skill does not feel right to me: that means the LLM is configuring its own skills."* The trade-off is real. Without a setup step, every skill that touches issues would need its own copy of the tracker instructions. The output is markdown you can read and edit, and that limits the risk. You can read every file it wrote and change it by hand. Make day-to-day changes that way, not with another run.

## It's working if

- `docs/agents/issue-tracker.md` and `docs/agents/domain.md` exist, plus `git-commit.md` if `git-commit` is installed.
- `AGENTS.md` has an `## Agent skills` section with a one-line summary pointing at each of those files, and every pointer resolves.
- The tracker it proposed matches the remote you use. On GitHub, the `spec` and `ready-for-implementation` labels exist, and closing a ticket removes its state label.
- Afterwards, `/to-tickets` publishes without asking you where issues live, and `/triage` applies labels rather than inventing them.
- When it drafted project guidance, the commands in its Verification section run as written.
- Nothing in the skill files themselves changed. If setup edited a `SKILL.md`, something went wrong.

## Where it fits

`setup-khanra17-skills` is the **run-once setup** for the engineering flow, the precondition everything else assumes rather than a step in the chain. Its neighbours are its readers: [triage](./triage.md), which applies the labels written here; [to-spec](./to-spec.md) and [to-tickets](./to-tickets.md), which publish into the tracker named here; [implement](./implement.md), which finishes tickets the way the same file describes; [wayfinder](./wayfinder.md), which reads its "Wayfinding operations" section to learn how to store maps and child tickets; and [git-commit](./git-commit.md), which reads its own file. [domain-modeling](./domain-modeling.md) later fills in the domain-doc layout that setup records. It creates `GLOSSARY.md` and ADRs only when you resolve a term or decision, so a repo with no domain docs after setup is normal. For which skill to reach for next, [which-skill](./which-skill.md) routes the whole set.
