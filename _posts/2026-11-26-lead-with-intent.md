---
layout: post
title: "Lead with Intent: Why I Stopped Writing Detailed Instructions for AI"
date: 2026-11-26 09:00:00 -0800
---

*What I learned from building software outside my expertise, from my team's move from SOPs to skills to intent, and from a small meta-instruction skill that changed how I lead AI.*

---

## How I started

When I first used large language models to build software, I treated them the way the early models deserved to be treated. They lost track of long requests, filled gaps with confident guesses, and drifted away from what I asked for. The safe strategy was to be prescriptive. If I spelled out every step, the model had less room to go wrong, and I would get at least the result I had in mind.

That habit stayed with me as the models improved. It felt responsible. A detailed prompt looked like a well-written spec, and a well-written spec is supposed to produce good software.

## The UI that kept coming back

The habit broke down on a project where I had to build a user interface. I am not a UI designer. I don't have a trained eye for layout, spacing, typography, or interaction design. But I still wrote instructions as if I did:

> Put the filter panel on the left, 240px wide. Use a card for each item with the title in bold and the status as a colored badge on the top right. Add a search bar above the list.

The agent did exactly what I asked. Then I looked at the screen and saw that it didn't work. The filter panel crowded the content. The badges competed with the titles. The search bar sat in a spot nobody would look. So I wrote another round of instructions: move this, shrink that, change this color. Then another round after that.

Each turn fixed the thing I had pointed at and exposed the next problem. I was steering pixel by pixel, and the bottleneck was my own design knowledge. The agent was capable of much more, and I was using it as a typist for my second-rate design decisions.

## Saying what I actually wanted

At some point, out of frustration, I stopped listing changes and wrote something closer to how I felt:

> This UI doesn't look good and it's awkward to use. How can we improve the visual design and the user experience?

The result was better than anything I had reached through rounds of detailed instructions. The agent reorganized the information hierarchy, fixed the spacing system as a whole instead of one element at a time, and changed interactions I hadn't thought to question. The number of back-and-forth turns dropped sharply, because the agent was no longer waiting for me to discover each problem and describe the fix.

What changed was not the model. It was what I handed over. My detailed instructions were my *solution* to a problem I hadn't stated. When the solution was weak, the agent faithfully executed a weak solution. When I gave it the *intent*, "make this look good and feel easy to use", it could apply its own knowledge, which in this domain was far better than mine.

## Instructions hide intent

The lesson generalizes beyond UI. Every prescriptive instruction is a compressed form of some intent, and compression loses information:

- "Add a retry with three attempts" may really mean "this call fails intermittently and I don't want users to see errors." Maybe the right answer is a circuit breaker, a cache, or fixing the upstream timeout.
- "Split this function into three helpers" may really mean "I find this code hard to review." Maybe the right answer is better naming, or a test that documents the behavior.
- "Put the button on the right" may really mean "users keep missing this action."

When I give only the instruction, the agent optimizes for the instruction. When I give the intent, the agent can optimize for the outcome, and it can tell me when my proposed instruction is not the best way to get there.

The weaker my expertise in a domain, the more this matters. In areas I know well, my instructions tend to encode good solutions. In areas I don't, they encode my guesses, and the agent ends up limited by my guesses.

## What I saw in the team's AI transformation

When I joined my team's AI transformation, I saw the same pattern play out at team scale, in three stages.

**Stage 1: SOPs.** We started by writing standard operating procedures for our teams: step-by-step documents for oncall triage, deployments, code reviews, and other recurring work. An SOP captures how an experienced engineer does a task, so that anyone, human or agent, can follow it.

**Stage 2: Skills.** Next we turned those SOPs into parameterized skills and user skills that agents could run directly. This was real progress. A procedure that once lived in a wiki became something an agent could execute on demand, with inputs for the team, package, or pipeline it applied to.

**Stage 3: Intent.** Then we noticed a problem. The skills were over-prescriptive. They encoded every step of the procedure, and with the latest models those steps were often getting in the way. The model could reach a better result on its own, but the skill forced it down the path we had written for an older generation. So we started removing content, a lot of it. We kept what had to be true (the goal, the hard constraints, the definition of done) and cut most of the how.

That led us to reorganize our work by intent instead of by procedure. We grouped our teams around the outcome each kind of work is trying to achieve, and began experimenting with a simple approach: provide the intent, and put our effort into making the intent more precise. A precise intent turned out to be more useful than a detailed procedure. It tells the agent what success looks like and leaves it room to find the best way there.

That doesn't mean constraints go away. Hard requirements such as an API contract, a security rule, or a compliance boundary still need to be stated precisely. The point is to separate what must be true from how we happen to imagine getting there.

## Making it a habit: a meta-instruction skill

Knowing this didn't stop me from slipping back into prescriptive prompts. Old habits come back when I'm in a hurry or when I think I already know the answer. So instead of relying on discipline, I wrote a skill: a meta-instruction that tells the agent how to treat my instructions.

The core of it looks like this:

```markdown
---
name: lead-with-intent
description: When the user gives prescriptive, step-by-step instructions,
  infer the underlying intent before executing, and propose alternatives
  that may serve that intent better.
---

# Lead with intent

When my request is prescriptive (specific layout, specific implementation,
specific steps), do not execute it right away. First:

1. **State the intent.** In one or two sentences, describe what you believe
   I am actually trying to achieve and why. Name the user or system outcome,
   not the mechanism.
2. **Separate constraints from suggestions.** List which parts of my request
   look like hard requirements (contracts, security, compliance, explicit
   "must") and which look like my guess at a solution.
3. **Propose options.** Offer two or three approaches aligned with that
   intent, including my original instruction if it is a reasonable choice.
   For each, give the trade-off in a line.
4. **Recommend one.** Say which you would pick and why.
5. **Proceed.** If my original instruction is clearly the best fit, or the
   task is trivial, say so briefly and execute it without the ceremony.

If you are unsure of my intent, ask one focused question rather than guessing.
```

Two details matter in practice. First, the skill keeps my original instruction as one of the options. Sometimes I do know the right answer, and the skill shouldn't argue with me for the sake of it. Second, the skill skips the ceremony for trivial requests. A one-line rename doesn't need three alternatives.

## What changed

With the skill in place, my overly prescriptive requests became a starting point instead of a final spec. Typical results:

- The agent restates my intent, and I often realize it is different from what my instruction implied. That alone catches mistakes before any code is written.
- The alternatives regularly include an approach I hadn't considered, especially in domains where I lack depth.
- When my instruction was right, I lose only a few seconds reading a short confirmation.

The outcome is better whenever my initial instructions are too prescriptive and hide the real intent behind them, which, honestly, is more often than I expected.

## A mental model: leading AI with commander's intent

Looking back, both my personal story and the team's journey come down to one idea: working with AI is a leadership problem, and the right leadership style depends on who you are leading.

Think about how you would lead people at different levels. A junior engineer needs clear steps, close review, and narrow tasks. A senior engineer needs context and a goal, and does their best work when you stay out of the how. A strong autonomous team needs only the mission and the boundaries. If you manage a senior engineer like a junior one, you waste their ability and cap the result at your own.

Military organizations solved a version of this problem long ago with **commander's intent**. Orders don't only say what to do; they state the purpose of the mission and the end state that counts as success. Plans break on contact with reality, and when they do, people who understand the intent can adapt without waiting for new orders. The less a leader can see from where they stand, the more the intent matters and the less the detailed plan does.

That is exactly the situation with a capable model. It often sees more of the solution space than I do, especially outside my expertise. A detailed plan from me breaks the moment it meets the problem. A clear intent survives.

AI is moving through those levels quickly. The way we led a junior AI, an earlier model that needed every step spelled out, is the wrong way to lead a senior AI. Leading an agent that plans and acts over many steps is different again, and leading whatever comes after, up to systems that are more capable than us across most domains, will be different once more. Each generation asks us to **unlearn** the habits that worked for the last one and **learn** a new way to lead.

The hard part is that unlearning by hand doesn't scale. I can't count on myself to notice, in every prompt, that I'm leading a capable model like a junior one. My team can't rewrite every skill each time a new model ships. That is why I think the answer is an uber-instruction: steering files and meta-skills, like the one above, that help us:

- **Unlearn**, by catching prescriptive habits as they happen and turning them back into intent.
- **Admit our limitations**, by making it normal for the agent to say "here is a better way" when our instruction reflects our gaps more than the problem.
- **Learn from AI**, by asking for options and reasoning instead of execution only, so each interaction teaches us something.

The underlying stance is to treat AI as very capable engineers and very capable colleagues. You don't scale a team of strong engineers by writing longer procedures for them. You scale it by giving them clear intent, firm boundaries, and room to work. Leadership that relies on prescribing every step is bounded by how much one person can prescribe. Leadership that hands over intent scales with the capability of whoever, or whatever, receives it, and that capability keeps growing.

## Takeaways

1. **Prescriptive prompting is a habit from weaker models.** Revisit it. Current models can do more with a clear goal than with a list of steps.
2. **Your instructions are only as good as your expertise.** In areas you don't know well, hand over the intent and let the agent bring its knowledge.
3. **Separate constraints from solutions.** State hard requirements precisely; offer everything else as a suggestion, or leave it out.
4. **Prune your skills as models improve.** SOPs and skills written for earlier models often over-prescribe. Cut the how, keep the goal and the boundaries, and make the intent more precise.
5. **Lead AI for the level it is at.** Leading a senior AI like a junior one wastes it. Expect to unlearn your style with every model generation.
6. **Encode the unlearning, don't rely on willpower.** Uber-instructions and steering files that make the agent reverse-engineer your intent catch the times you forget.
7. **Your job moves from writing steps to judging outcomes.** Spend your effort describing what good looks like and reviewing whether you got it.

Leading with intent sounds like a small change: tell the agent *why* and *what good looks like*, not *how*. In my experience, it changed the quality of the results more than any prompt template I've written.
