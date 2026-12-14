---
path: "/blog/megacooking-with-high-level-prompts/"
title: "Megacooking with High Level Prompts"
date: "2026-12-14"
author: "David Petrie"
canonical: "https://www.davidpetrie.com/blog/megacooking-with-high-level-prompts/"
crossposts:
  - "Kotari Labs | https://kotarilabs.com/blog/megacooking-with-high-level-prompts/"
image: "/images/blog/megacooking-with-high-level-prompts/city-v2-targets-vs-metropolis.jpg"
description: "Three real examples of high-level prompting in Kotari — dictating vague latency constraints, 10x architecture critiques, and parallel multi-model bakeoffs — plus reusable prompts."
---

This post is something of an experiment. I'm gonna describe some situations that have cropped up in the last 48 hours while using Kotari, our agent control app, and then I'll try to put those situations into a generalized prompt that you may find useful in your own project.

## Kotari is a high-level prompting app

Some people still treat coding agents like single-threaded autocomplete systems, and haven't really discovered agent control planes. But even users of agent control plane apps (Kotari app is one, T3 is another, Conductor is another) prompt in a way that is too precise, too low-level.

It really isn't lazy or stupid to be vague anymore, and in actual fact, it's better to just accept [the bitter lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html) and operate at a high level. So this is why we're calling it **high-level prompting**. It's really where you function like a CEO more than a software engineer. You can shoot off vague instructions to the same codebase and have them all run in parallel, describe constraints you have without technical jargon, and demand written failure modes before running anything.

The picture I always have in my head is Steve Jobs in a room, meeting with his product managers and designers to review what they've been doing over the last few days. Sometimes you can just work at a high level because everything is amazing, but occasionally you have to get down and dirty, and other times you have to help them debug a problem that only you can see, and be able to describe the problem without knowing deep details on how the system works.

![Steve Jobs meeting with his team in a room](/images/blog/megacooking-with-high-level-prompts/steve-jobs-team-room.jpg)

So here are three real examples of how I used Kotari in this fashion.

## 1. "Just Make It Faster"

I use a voice model to interact with Kotari, using a third-party app (WisprFlow). This works well until the app hears the name Kotari and types something different into the box — "Cotaria" or "cotaru" are examples of misspellings. It makes sense because the name will not be spelled correctly unless I pronounce it very precisely, and usually about fifty percent of the time it gets it wrong. Sometimes the spelling would be so different, it would trip up the ability for Kotari to redirect the request to the right project.

So I went to the Kotari feed and started a new task, and here is my prompt — here's what I said verbatim:

> For most of the time, I'm actually dictating into this text box, and sometimes it transcribes what I say incorrectly. Surely this is a problem that has been dealt with in other apps. If it had the context to know what I was talking about, it would not have spelt "cotaru" app, C O T A R I A here. So we need a solution to this bug.

So I guess why this is interesting is how vague I'm being. I just say give me a solution to this bug. In this case, the app chose Opus 5.5 to confirm that there was no speech layer built into Kotari. It compared how dedicated dictation apps for the Mac handle custom vocab and came back with some options and tradeoffs for me. The primary fix was "fix it on post", meaning that we have a simple model that checks the words and looks for contextual misspellings. I gave it a further prompt because I wanted it to be fast:

> "Fix on post" is fine as long as it doesn't delay the app in any way. So ideally, it's very fast. Otherwise, I don't think people will, and I certainly won't enjoy using the app.

So this latency rule was interpreted by Opus, which came up with a solution involving a localized phonetic and spelling corrector that only ran after the message is received. This is very fast because it checks all the unique words that aren't in the normal dictionary and returns in 1.3 milliseconds. And because I was vague with my constraints, it added in the ability to learn automatically from all the projects in my personal Kotari workspace.

## 2. "Just 10x It"

This one was sort of interesting because it started out with a very vague idea from me. The idea was a change to Kotari to allow it to run across multiple computers underneath one account, and to sort of have automatic distributed agents with a per-project or per-workspace task list. This was quite a big architectural change, and I'm still sort of thinking about what the best approach is here. But what I wanted here was a critique, not of the idea itself, but an idea that was 10x better than this.

> Critique this idea, make it ten times more easy to use, find ways to improve it, but I think this is a good plan, and it beats the things I don't like about apps like Herder, where you need to do SSH kind of setup stuff, which is not really what I want.

Just being vague, but with this criterion of it being 10x better, gives sort of interesting results. What I got in return was a five-part critique that maps seven places where this design falls apart. I won't post the critique, but the details were:

- Handling uncommitted files.
- Handling local secrets.
- Handling dependency trees.
- A shared task list risks big quota burn and possibly even duplication.
- The ever-present security problem.

These were all very sound critiques, but what's better is it came up with solutions to all of these too, and described them in fairly precise detail. I think everybody's seen something like this, but again, the idea is give a ridiculous constraint, and what it will come up with will be interesting.

Kotari has an inbox system which allows me to put anything in there, so I asked it to put that critique into the inbox, so I can deal with it later.

Here's a prompt that might be useful here:

```prompt
Do not write any code yet. Review the feature or architecture we are discussing (or the next planned feature in this repo's docs, issues, or open notes) and attack it honestly against what our codebase actually does today. Give me a blunt five-part decision brief:

1. What already fits our current architecture.
2. The 5 to 7 places where the naive version breaks (security, state, sync, cost, quota, and real-world edge cases).
3. A simpler version that is 10x easier to use and removes setup friction.
4. A 4-step build order where step 1 delivers real value on its own.
5. The 2 binary decisions waiting on me before we write a single line of code.
```

It's actually always interesting to come up with arbitrary improvement amounts that are not the usual "10x", "100x", etc. You're bound to get some interesting ideas from something like this:

```prompt
Imagine a solution that is fifty times better than what we currently have here, or even eighty times better. What would that solution look like? What will we need to improve in what we currently have to get there?
```

## 3. "We Should Delegate This", but with too precise constraints

I had to solve a problem in the game Once Mortal Gods. One of the core requirements of the game is that it should be satisfying to grow your cities over the course of the game. Your cities grow if you make good decisions, and it should look amazing as you grow your modest settlement into a dense metropolis. The game already had 72 architectural pieces for the Rome leader's cities: housing, forums, aqueducts, and walls, plus street props, glowing lanterns, fountains, hedges, statues, and benches. But what we hadn't got right was the layout system.

So to get this right, I wanted to start a delegation system where one frontier model drives agents on another frontier model. Here's the actual prompt:

> For the game, let's just experiment with an idea, and that's to rebuild or build a version two of the city expansion code. And the starting point should be all of the models that we've created in Forma *(note: Forma is a headless 3D design app)*. For each city type, so we should start with Rome, or at least Rome might be the archetype. I think we should delegate this, and maybe come up with different strategies for the city expansion mode. The requirements for the city expansion are:
>
> - The city expands to fill the available space as it grows, and the available space is defined as non-farm-related tiles within the rings of the city, such that at size twenty, the city appears to cover the inner and outer hex rings of the city size, and even spill. It should spill beyond that.
> - The city should appear to sort of grow out from the settling spot, and to grow slightly up as well. So it would be good if taller buildings were kind of close to the center as well.
> - Increasing density as you get close to the center.
> - Intelligent incorporation of landmarks into the city space. We already do this reasonably well with rivers, and I'm not terribly sure what can be improved here, but I'm sure there is a lot of improvement to make.
> - Excellent use of detail to fill in empty spaces. That means parks, trees, shrubs, streetlights.
> - Realistic placement of inner city streets and roads.
> - Handling of the way we're going to be doing city walls.
>
> **With all of this, with the performance frame rate within the game, the current frame rate might be too low.**

(Note the last highlighted sentence.)

I was careful to give it real requirements, but honestly, I don't know how useful it all was given the results. Kotari launched four isolated worktrees at the same time and put three different frontier models to work on competing city designs. I didn't ask for any of that, which was great.

The first step was that each one created its own concept art, and then returned them to the orchestrator model, so I could pick which ones I liked the most. I selected three and told it to move on to the next step.

Because each track ran its own worktree, we could open all three builds side by side in live Chrome and measure real trade-offs. Claude with Opus 5.5 built a concentric radial-ring and spoke city with the densest continuous terracotta sprawl. GPT-6.2 Astra built a hierarchical Roman grid with contoured neighborhoods. Gemini 4 Neon built a street-graph parcel layout that cut world triangle counts down, which was useful, although the design was quite bad.

![City Expansion v2 Pop 20 Overview comparing v1 Baseline against Strategy 1 Radial-Ring & Spoke, Strategy 2 Castrum & Regiones, and Strategy 3 Graph & Parcel Subdivision](/images/blog/megacooking-with-high-level-prompts/city-v2-bakeoff-overview.jpg)

I asked it to repeat this process a few times to clean up various visual issues, but after a while, we weren't really getting any closer. Here's an example of the concept art versus the result.

![Target Concept 1.1 and 1.6 paintings side by side against Polished Metropolis Pop 20](/images/blog/megacooking-with-high-level-prompts/city-v2-targets-vs-metropolis.jpg)

I think the reason this didn't work that well was because the starting prompt contained a warning about the frame rate being "too low". That final sentence meant that all the agents were constantly checking the frame rate and dropping any strategies that would reduce the frame rate, which is actually not really what we wanted. We were just wanting to make the cities look damn good.

This was poor agent management. So I told it to pull the plug:

> Let's just revert this city work. I'm not getting good results from any of these. Please note it down in the inbox what we tried because I'm not done with this, but it needs a substantial rethink. I want to come back to it later. But basically, all of these ideas are still not producing good-looking city boundaries, and they're not taking the models and arranging them correctly within those cities. So we're missing a theory about how to do this properly. Because I think if we figured out what that theory is, and worked it in with the game engine, we would get excellent-looking cities. The direction I'm going into this is: there should be a reward for the player for sticking with a city and building it up, and that reward is you take an empty patch of dirt and you turn it into a beautiful Roman or Japanese or whatever metropolis by the end of the game. We're not quite getting there in any capacity just yet.

Kotari reverted the whole city experiment back to a clean baseline, archived our findings in the Workspace Inbox for a future pass, and left the level-of-detail track preserved in history so it can be rescued cleanly later.

Here's a possibly useful prompt for this that might work with any app:

```prompt
Before committing to one implementation, treat this as a parallel bakeoff across isolated git branches or worktrees:

Make this app more beautiful! I want to be amazed.

1. Propose 3 genuinely different approaches, plus a 4th isolated track for any pure performance or cleanup win that is worth keeping even if the design gets reverted.
2. Build each track in its own isolated branch without letting them touch each other.
3. Benchmark every track on the same real scenario and capture side-by-side visual screenshots or outputs against our target reference.
4. Do not merge automatically. Present the numbers and side-by-side comparison so I can judge with my own eyes, and keep the repo ready to revert the experiment cleanly while preserving the standalone optimization in git history.
```

## Megacooking

Software engineers are really lamenting the loss of the task of writing code, but the reality is, those days are gone. The job now is to direct models at a higher level. Yes, it is useful to frame problems around specific user frictions with crisp constraints, but you still have to be deliberate about task compartmentalisation. It is risky to load up too many constraints onto a task and expect to get results that satisfy all of them.

The prompts above will work with any model, so get megacooking!
