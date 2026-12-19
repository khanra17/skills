## What it does

`prototype` writes **throwaway code that answers a question**: does this state model feel right, or what should this screen look like. The question comes first and decides what you build. A prototype that answers the wrong question is wasted, however good it looks.

Throwaway is a constraint on how the code is *written* and how long it lives. No tests, no error handling beyond what makes it run, no abstractions, no persistence, because none of that helps you learn the one thing you're trying to learn. Two things survive, and the prototype is neither. The verdict and its evidence go on the issue or spec the question came from, and the answer goes into the real code.

## When to reach for it

Type `/prototype`, or the agent reaches for it automatically when a task fits.

Reach for it the moment you hit a question you can't settle by talking: a state machine whose edge cases you can't hold in your head, a screen you can't picture until you see three versions side by side. Grilling sessions grow long on these questions. The agent rephrases, you guess, and the scope grows. Stop grilling, build the throwaway version, look at it, then answer in one line. If instead something already built is misbehaving and you want to know why, use [diagnosing-bugs](./diagnosing-bugs.md); prototyping explores what to build, not why the built thing is broken.

You will also arrive here without choosing to. [wayfinder](./wayfinder.md) files `prototype` decision tickets on its map, and you work one with this skill.

## Two branches

The question picks the branch, and the branches produce different artifacts:

- **"Does this logic / state model feel right?"**: a **single shareable HTML file**. One self-contained page, no build and no server, that someone opens by double-clicking. It carries a labelled state panel that re-renders after every click, free-play buttons for poking at the model in any order, and tabbed **guided walkthroughs** (one scenario per tab, each with the ordered buttons to press underneath it). Everything is labelled in domain language, so you can hand it to a designer, a PM or a domain expert and let them try the model themselves. The logic behind the page is a small pure module (a reducer, a machine, a set of functions) with no DOM code in it, and once validated, its model is what the production implementation is written from.
- **"What should this look like?"**: several **radically different** UI variations on one route, switchable from a floating bottom bar and a `?variant=` URL param. Variants must disagree about structure, not colour; three card grids with small tweaks answer nothing. They render inside a real page wherever possible, against real data and real density, because a variant judged on an empty page always looks fine. A mobile or desktop app uses its own screens or preview picker in place of the route.

Both keep state in memory, start with no setup, and show you the full state after every step. The moment you find yourself hardening one (adding a test, wiring the real database, generalising for a case you might want later), you have stopped prototyping.

## Capture the answer, then clean up

A finished prototype leaves two things, and they go to the same place.

You record the **answer** (the question, the verdict, and why) on the issue or spec the question belongs to, or in the conversation when there is none. Next to it goes the **evidence** the answer came from, in the form that fits the question: screenshots for layout or appearance, recordings when interaction or timing matters, the scenarios and a model snippet for logic. Whoever picks the work up next works from that record.

Then the **prototype** goes. Once the evidence is saved, its code and controls are removed, and the chosen direction is built under normal production constraints. Runnable source stays only when you agree it will be run again and say where it should live. There is no prototype branch to keep alive.

## Common questions

**Wait, isn't the prototype supposed to be kept?**
Upstream keeps it, on an unmerged `prototype/<name>` branch. This fork deletes it, but only after the evidence is saved. The strongest objection to deleting was not about speed. It was *who picks up the work next session, and what do they have to work from?* A prose summary of a prototype loses the thing that made it convincing. So the skill keeps the convincing part (screenshots, recordings, the scenarios and a model snippet) on the issue or spec next to the verdict, and removes the code. If you will run the prototype again, say so and say where it should live, and it stays.

**It used to build a terminal app. Where did that go?**
The logic branch now emits a single shareable HTML file instead. A terminal app can only be driven by someone with the repo cloned and a runtime installed, which rules out the people whose opinion the prototype needs: the designer, the PM, the domain expert who knows what the state model is supposed to mean. One self-contained file that opens by double-click and still works after being emailed can be driven by anyone. The pure logic module underneath is unchanged, and its validated model is still what the real code is written from.

**An agent told me to `/prototype` when I should have been implementing.**
This is a known naming problem. An agent that does not know the flow reads `prototype`, a generic and appealing word, as "the obvious next step" once tickets exist. So agents recommend it by name even where the design was settled in conversation. If you already know what to build, the next step is `/implement`, per ticket. Reach for a prototype only when a specific design question is unresolved and talking won't resolve it.

**Should I prototype the whole application before building any of its production features (say, to demo it to prospects)?**
That is a different artifact that happens to share this skill's name. A prototype here is scoped to one question, and "what is the whole app?" isn't one. A full-app prototype has no natural stopping point, so it drifts into being the production app: the cleanup pass never happens, and code written under prototype rules (no tests, no error handling) ends up in front of users. If you need a sales demo, build it as a demo on purpose and be explicit that none of it is production. If you need to settle a design question, cut it down to that question.

**Should it run in its own session?**
Only when it is big. A small prototype is built right in the session that asked the question. One that would generate a lot of context you don't want in that thread runs somewhere else, and you bring back only the answer. Use [handoff](../productivity/handoff.md) to move the work into that session and to bring the answer back.

**Isn't this the fastest possible way to burn tokens?**
It can be, if you prototype questions you could have answered by talking, or let one prototype sprawl across a whole feature. The comparison that matters isn't tokens against zero; it's tokens against building the wrong state model and finding out after it has production callers. Keep the question narrow and the run short, and the spend stays proportionate.

## It's working if

- You can say in one sentence what question the prototype exists to answer, and it's written at the top of the demo, not just in your head.
- Someone who doesn't read code can drive the logic demo. They open the file, press the buttons in a walkthrough tab, and describe what they see in their own words.
- Someone says "wait, that shouldn't be possible" or "huh, I assumed X". That's a bug in the *idea*, which is what the prototype is for.
- The UI variants disagree about layout and information hierarchy, not just colour and copy, and the feedback you get is "the header from B with the sidebar from C".
- It is answered in one sitting. If you're still building it a day later, the question was too big; split it.
- When it's over, the issue or spec holds the verdict, the reason and the evidence, and the codebase holds none of the prototype.

## Where it fits

`prototype` is a **reach-for-it-anytime standalone**: you use it to settle one design question, then go back to your work. Another skill also runs it.

The skill that runs it most is [wayfinder](./wayfinder.md). A wayfinder map is made of **decision tickets**, and `prototype` is one of the four types a ticket can be: the one used when the blocking question is "how should this look" or "how should it behave", which no amount of discussion resolves. When a discussion is vague, wayfinder makes something concrete to react to, and this skill builds that thing. The verdict resolves a prototype ticket, and the resolution links the verdict and its evidence.

The other neighbours are upstream and downstream of that. [grill-me](../productivity/grill-me.md) and [grill-with-docs](./grill-with-docs.md) answer grillable questions; the ungrillable ones come here instead, and the one-line answer goes back into the interview. Downstream, a validated state model or UI direction becomes settled input for [to-spec](./to-spec.md), which can inline the decision-rich snippet the prototype produced rather than describing it in prose. For anything else, [which-skill](./which-skill.md) routes you over the whole set.
