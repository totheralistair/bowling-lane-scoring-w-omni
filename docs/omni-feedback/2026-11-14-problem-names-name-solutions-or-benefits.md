# OMNI feedback: Intent Map "Problem" entries named a rule or a benefit, not the problem

**Date found:** 2026-11-14
**Tool:** Intent Map coaching (`intent-map` skill), step "Problems"
**From:** Alistair, while reviewing the finished Bowling Lane Scoring map

## What happened

The two Problem entries were given these short names:

| Short name given | What it actually names | What the problem is (Alistair's renaming) |
|---|---|---|
| "The score settles the rules" | a rule of the solution | "Bowlers argue over confusing scoring rules" |
| "Score kept for everyone" | a benefit of solving it | "One bowler is stuck writing the score" |

The long text of each Problem (blocker, job to be done, done state) was right. Only the short name drifted from the problem to the solution or its benefit. The person reading the map later could not make sense of the short names.

## What Alistair expects

A Problem's name should state the problem: what gets in the way today, in the bowlers' words. It should not state the solution, a rule of the solution, or the benefit of solving it.

Alistair's words: "I think that the model should write a Problem for 'Problem', and not a solution, rule of the solution or a benefit."

## Suggested check

Before saving a Problem, test its name: does it describe today's situation (true before anything is built)? If it would only be true after the solution exists, it is a solution or benefit, not a problem.

## Where it was fixed

Both Problem titles renamed on the map on 2026-11-14 (project `9734b3f5-3e03-4ca6-8601-d315526caaf0`); long statements unchanged.

## Second point: "Signal" is shown to the person as "sign it's working"

OMNI's plain-words list translates the Intent Map's Signal as "sign it's working". The method itself defines a Signal as the evidence someone needs in order to act: what must be known, where it exists today, how reliable it is. "Sign it's working" is what the goal's key results do, so the label pointed Alistair at the wrong idea, and when the agent later called it "what the tablet gets told" it read as design work.

Alistair asked: "what are you really after in this 4th item, in this stage of the project?" A plainer label would be something like "what someone needs to know, and where that knowledge lives today".

Alistair's wording for the step's question (2026-11-14): "what needs to be known? where does that knowledge live today, and can it be trusted?" He found "someone" confusing, and noted the stored Signal text read as solution-focused and technical.

Alistair chose the label "What needs to be known" for this step (2026-11-14), and pointed out that "sign that it's working" means the same as the goal.
