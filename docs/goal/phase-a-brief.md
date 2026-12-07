# Phase A brief: the lane tablet scores a game

_Short brief for the agents that build it, 2026-12-07. It stands in for a full Goal document, following Tangi's release-plan note: detail only what this phase needs and leave the rest for later. Sources: `use-case-phase-a.md`, `tenth-frame-clearing-roll.md`, `bowling-lane-scoring-goal-decisions.md`. Wording is Alistair's except where marked (my guess)._

## What Phase A must show

A web app running in a tablet browser at the head of a lane can score a whole game of bowling from the rolls a pinsetter sends it, and the manager can reset it for the next group.

## How it connects

- **Pinsetter:** in Phase A, a test harness. After each roll it sends the roll number (1st or 2nd) and the number of pins down so far in that frame. It has no rules: after its 2nd roll it clears the lane by itself.
- **LM app (Lanes Manager):** in Phase A, a test harness. It sends Reset.
- **Tech (Alistair, 2026-12-07):** TypeScript throughout. Every other tech choice (screen framework, how messages travel, test tools) is left to the agents, who record each choice for review after Phase A. The tablet app runs in an ordinary web browser, so it can also be tried on a laptop.
- **Hexagonal architecture, test first:** the tablet app cannot know what it is connected to, so the harnesses stand in for the real pinsetter and the LM app. Every behaviour is driven by a test written first.

## The flow (use case, Phase A)

Before anyone plays, the manager resets the tablet with the LM app harness. The tablet then shows a blank game and the instruction "Enter Players".

1. A bowler enters the group's names in bowling order and starts the game.
2. The tablet always shows whose turn it is and which roll it is.
3. After each roll the pinsetter harness sends the roll number and pins down. The tablet scores that bowler's frame by the rules of bowling. It then shows who bowls next and which roll that is, including the possible 3rd roll in the 10th frame.
4. Step 3 repeats until every bowler has finished the 10th frame.
5. The tablet shows the final scores and waits.
6. The manager has the LM app harness reset the tablet for the next group.

**10th frame:** scored by the normal rules. When the game is over but the pinsetter is still waiting on its 2nd roll (X X 3, or 5 / 2), the tablet says: "bowl 1 more roll to close the frame for the pinsetter, and I won't score it." Nothing fancier.

## In and out

- **In:** steps 1 to 6; full scoring with strikes, spares and the 10th frame; the 10th-frame clearing roll above; both harnesses; the web app in a tablet browser.
- **Not this phase (later phases):** charging for games and the game count; bowlers choosing a new game; changing names or order; adding a player mid-game; rolling before names are entered; desk corrections; rolling on after the game; the game surviving a reload.
- **Not ours:** the real pinsetter and the real LM app.
- **Never:** rules in the pinsetter; timers in either app. Nothing is kept after a Reset. Bowlers can never change a pin count on the tablet (Must, 2026-11-09). No login, lane assignment or payment in the tablet app (2026-11-09).
- **Not handled in Phase A:** lost or out-of-order messages, out-of-turn rolls, too many bowlers (trial in/out list, 2026-11-12).

## What matters most (2026-11-12)

Above all, a correct score after every frame, including strikes and the 10th frame. Try to keep: showing who bowls next. Gives way first: polish (how names are entered, how the score looks).

## Done when

- Test games played through the pinsetter harness end with the same final scores as scoring by hand. The games cover strikes, spares, a perfect game and both 10th-frame endings that need the clearing roll.
- At every point the tablet shows whose turn and which roll is next.
- Reset from the LM app harness always brings back a blank game showing "Enter Players".

## Code from this phase

Kept and grown in Phases B and C: "Kept and revised as needed" (Alistair, 2026-12-07).
