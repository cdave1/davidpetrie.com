---
path: "/blog/how-and-why-i-deleted-99-77-percent-of-our-repo-docs/"
title: "How, and Why, I Deleted 99.77% of Our Repo Docs"
date: "2026-12-07"
description: "Over the past few months, the repo for the game had quietly accumulated 109 Markdown files totalling 2.51 MB."
---

This started with a prompt I saw on X from [@poteto](https://x.com/poteto/status/2128595523787431957) (Lauren Tan).

First, some backstory. There has been a lot of debate about the usefulness of comments, docs, plans, and so forth in heavily agentic codebases. When I started engineering this way about a year ago, everybody felt they got better results by putting detailed instructions into Markdown documents in the codebase. They would have the agents write detailed comments in the code, maintain detailed documentation, and write long, detailed pull request messages. And it was a good assumption. This all helps human programmers, right?

But more recently, it’s become clear that the models can figure out what to do from looking at your code alone and that formal rules are far better inside a formal system. Why do we need all of this documentation again?

So the idea behind her prompt is pretty simple. Stop assuming your `AGENTS.md` file, all of your skills, and all of your architecture docs are even helping at all. Instead, audit every single piece of unstructured prose meant to help agents and move everything that's checkable into lint and test files. After that, you run an “ablation” test on what remains. You temporarily disable the remaining parts to see how much they help the model make good decisions. If anything has a negligible effect, it can be deleted.

Here is the full prompt:

```prompt
Audit all unstructured agent-facing text in this repo (AGENTS.md, skills, cursor rules, architecture/spec markdown docs) and replace as much of it as possible with executable code, types, lints, and tests. Then prove empirically what text actually earns its context window.

1. Inventory: list every doc, rule, and skill file, its byte size, and classify each claim into:
   - Restates code or types (delete)
   - Mechanically enforceable (convert into a linter, compiler check, typed API, or test, then delete the prose)
   - Irreducible judgment call (candidate to keep, only if concise)

2. Prune and enforce: move enforceable rules into CI/lints/tests first, delete the dead prose, and shrink root instructions to only what automated checks cannot catch.

3. Run a blinded ablation eval before keeping any remaining instructions/skills:
   - Pick 1 to 2 representative real tasks from this repo with an objective rubric and stress tests.
   - Pre-register a prune rule before running (for example: drop the larger text set unless its median beats the smaller set by at least 2 points).
   - Run 3 fresh isolated replicates per condition on clean commits that differ ONLY in the text under test:
     - A: full current instructions/skills
     - B: domain-only instructions
     - C: minimal root instructions only (0 skills/extra docs)
   - Audit transcripts for leaks (verify which files were actually opened vs just sitting in the system prompt).
   - Grade blinded diffs + built artifacts only (strip branch names, SHAs, and notes) using a separate judge model + automated probe tests.

4. Report the scorecard, which docs/skills were never opened, where extra text hurt or helped, and delete everything that fails the pre-registered prune rule. Turn any recurring failure modes into tests or lints, not new prose.
```

I decided to run this on my codebase for [Once Mortal Gods](https://oncemortalgods.com), which is a 4X game I'm working on.

Over the past few months, the repo for the game had quietly accumulated 109 Markdown files totalling 2.51 MB. Twenty-eight of those files, weighing in at 783,709 bytes, existed specifically to instruct coding agents: architecture guides, state-machine specs, an 8 KB `AGENTS.md`, skills, workflow docs, and a 90 KB audio guide.

I hadn't written much of this myself, but the agents kept it up to date because `AGENTS.md` told them to document everything. The assumption was that good instructions or good documentation like this would enable the agents to perform much better.

## Step 1: Turning prose rules into mechanical checks

Even a cursory glance at `AGENTS.md` and the other docs across the repo showed that much of the information wasn't useful. Half of the rules were just restating what the code already said, and the other half were just constraints that any old computer could check in 200 milliseconds.

So the first half of this workflow involved moving every mechanically enforceable invariant out of our Markdown documents and into executable checks.

- It added a repository linter to enforce zero code comments and fixed some of the rules that had cropped up in `AGENTS.md`. Some of these rules were pretty important, such as the idea that everything in the codebase must be run in a container.
- I also discovered that a CSS rule massively slowed the game's frame rate in certain browsers. Perfect candidate for a linter.
- The workflow also added a test suite to check rules that had only appeared in `AGENTS.md`.

Now the lint rules are always run by necessity as part of the build process. Perfect.

## Step 2: The preregistered 18-replicate blinded ablation

If you look at the ablation rules in the prompt, you can see what it's doing. The idea is that you don't want to be fooled by cherry-picked runs. So it preregisters everything and puts it in a file before it runs.

The prompt then makes sure three conditions are checked against two features:

- **Condition A (Full docs):** All 28 unstructured instructions, skills, and spec docs (~784 KB).
- **Condition B (Pruned domain docs):** Five concise files (~10 KB) with code-restating specs removed.
- **Condition C (Minimal root only):** Just three tiny files (~1.8 KB total) — a six-bullet `AGENTS.md` covering only non-enforceable workflow boundaries plus minimal READMEs, zero skills, and zero extra docs.

The two features were real engineering tickets pulled straight from the game:

1. T1: Build a fog-of-war-safe function, wire up a toggleable HUD overlay with the `G` keyboard shortcut, add a new graphics setting, and write unit tests.
2. T2: The audio pipeline combines sound effects to create the final sound. This means you can use simple sound generators to get complex sounds. So for this test, it added a composed `impact-orbital` weapon impact event across the various playback files using existing stems. It tested that the event routed land/hit/water impacts properly and checked playback with a mock `AudioContext`.

Each of these conditions ran three replicates per task. Codex was the executor, and it scored the replicates based on performance against the larger doc set. Documents were kept if they provided better results, but if not, they were turned into a lint rule or a test.

## What actually happened

The results were surprising.

First, **25 of the 28 agent-facing documents were never opened once across all 18 runs (`0/18`)**. These documents were just sitting in the repository, going stale as the codebase evolved, contributing nothing.

Second, **the big spec doc that *did* get read actively hurt efficiency without improving quality**. On the audio task, reading the 90 KB audio guide inflated input token usage by **31%** (`532k` vs `407k`) and added **20 seconds** of latency for zero score gain.

The agent could inspect the code directly and get the ground truth faster!

Third, **the failures that mattered happened in every condition — docs or no docs**. Two specific bugs appeared across 100% of replicates on their respective tasks:

- In **9 out of 9** UI runs (T1), agents happily bound the requested `G` shortcut for the Empire Ledger without noticing `G` was already bound to `selectStack` in `src/ui/app.ts`.
- In **9 out of 9** audio runs (T2), agents wrote brittle `Compositor` tests coupled to internal Web Audio node details.

No amount of architecture prose prevented either mistake.

## What survived

All 25 failing docs were deleted, and `AGENTS.md` was shrunk to six concrete bullets: only the things a linter cannot deduce from the repo itself. Then, per the final step of `@poteto`'s workflow, the two recurring ablation failures were turned into permanent tests.

## The Bitter Lesson

A lot of this documentation, 99.77% of it, was total wishful thinking. Agents are so good at reading and understanding code, so why not force them to do what they’re good at? The documentation had informal conventions everywhere with nothing to enforce them. If the rules you put in `AGENTS.md` are that important, they should be going into repeatable executable checks.

The worst part about this is that all that prose documentation is not only basically useless but also expensive. The models always throw those things into the context, and so you're burning tokens with every turn. Even worse, an agent might miss an important rule you expect it to follow 100% of the time. That could be disastrous.

The executable checks — fast linters, schema assertions, and regression tests born directly from observed agent failure modes — run locally. They are fast and cost zero tokens. If an agent accidentally trips one, you get an actionable error right there on the spot.

The better lesson is probably that we won't need to worry about this in a year's time. But right now, these are some of the hard-won lessons for doing good engineering with agentic systems. Credit to [@poteto](https://x.com/poteto/status/2128595523787431957) for the prompt!
