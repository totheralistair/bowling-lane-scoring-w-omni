# Lane tablet: details moved off the Intent Map

Moved on 2026-11-15 from the Intent Map's chosen way ("Lane tablet keeps score for the group", #7) at the user's direction: "7 only says what the chosen way is... surely everything else goes into other places where they fit better". Text below is as it stood on the map (written 2026-11-09/10). It is input for the phase Goal documents; where later decisions in `bowling-lane-scoring-goal-decisions.md` differ, those decisions win. Known differences are marked **Out of date**.

## How big, and what gives way first (appetite)

Small: one new scoring app at the lane plus one pinsetter change (report roll number and pins down so far after every roll). Above all: a correct score after every frame, including strikes and the 10th frame. Try to keep: showing who bowls next. Gives way first: polish (how names are entered, how the score looks).

## The flow

1. The group walks to the lane; the scoring app is already running on the lane tablet or they start it.
2. They enter their names in bowling order, which starts the game.
3. After each roll the pinsetter reports which roll it was and pins down so far; the app scores the frame and shows who bowls next.
4. In the two stuck 10th-frame endings the app asks the bowler to throw one more ball to clear the lane, and ignores that ball's pins when scoring. (See `tenth-frame-clearing-roll.md`.)
5. If a pin count is missing or wrong, players go to the main desk and play waits. **Out of date:** desk corrections are in the trial (decision 2026-11-12).

The current flow is the use case: `use-case-play-a-game-cut4.md` (whole system) and `use-case-phase-a.md` (Phase A).

## Not doing (no-gos)

No rules in the pinsetter. No timers in either app. No login, lane assignment, or payment. **Out of date:** manager login is in for the first release (decision 2026-11-12); "no rules in the pinsetter" applies to the lane tablet way only (user, 2026-11-15).

## Traps to watch (rabbit holes)

Re-scoring after a main-desk correction. The display at the end of the lane.

## Screen and device notes

Runs on a tablet mounted at the head of each lane (user, step 8, 2026-11-09), serving the bowlers' wish for a modern experience and the owner's wish for an alley that looks modern. Phones rejected because joining each phone to a lane is a rabbit hole outside a small appetite. **Out of date:** phones following along may come later as part of the lane tablet (user, 2026-11-15).

First release: names and order, who bowls next, score kept after every frame, strikes and 10th-frame rolls handled. Later release: voice announces the next bowler; strike celebration. Deferred: main-desk corrections (design must be able to re-score a corrected roll); clear-now command. **Out of date:** the work now runs as Phases A, B, C (decision 2026-11-14); desk corrections are in the trial.
