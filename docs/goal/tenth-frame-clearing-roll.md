# 10th frame: the clearing roll

Moved off the Intent Map on 2026-11-15, at the user's request: "the free clearing roll and 10th frame details have nothing to do with this part of the intent map". These were the map's two "ways to do it" (#5) and its comparison (#6), all made on 2026-11-03. They are a detail of the chosen way (the lane tablet keeps score), and belong with the use case and the Goal document. The use case already covers it as extension 3a (`docs/goal/use-case-play-a-game-cut4.md`).

## The situation

In some 10th-frame endings (strike, strike, then a non-strike; or a spare, then a non-strike bonus ball), the game is over but the pinsetter still waits for its 2nd roll.

## Free clearing roll (chosen for now)

- **What:** The scoring app asks the bowler to throw one extra ball when the pinsetter would be left mid-frame in the 10th frame. The pinsetter stays dumb: it only reports each roll's pins and the reset. The scoring app owns all the rules.
- **Trade-offs:** Least new work on the pinsetter (no inbound messages). Cost: a ball that scores nothing, which bowlers may find odd, so the app must explain why they are throwing it. User's choice for now.

## Clear-now command (deferred feature)

- **What:** The scoring app sends the pinsetter only a "clear the lane now" command after the last roll, with no rules sent, so no extra ball is thrown. A real alternative the user chose not to build for now.
- **Trade-offs:** No wasted ball and the pinsetter stays free of rules. Costs more than the free clearing roll because the pinsetter would have to receive a command, which it cannot do today.

## Comparison: free clearing roll beats rules in the pinsetter

- **Ranked criteria:** 1. The pinsetter stays free of rules (user). 2. Least new work on the pinsetter. Dropped by the user: the extra ball outside the sport's rules is not a cost.
- **Must-haves:** Any option that puts rules in the pinsetter is out (user). A stuck lane (bowlers do not throw the clearing ball) is not a must-have failure: it is an event outside both apps, neither of which has a concept of time (user).
- **Why the free clearing roll:** The scoring app owns all rules; the pinsetter only reports roll number and pins down so far after each roll, and clears after its own 2nd roll. Rules in the pinsetter are out (user). The clear-now command gives the same result for more pinsetter work, so it is kept as a deferred feature.
- **Biggest risk and cheapest test** (still on the map's comparison, since they concern the whole idea): the pinsetter app can be changed cheaply to send roll number and pins down after every roll. Test: show "1st roll, 3" then "2nd roll, 6" arriving on another device before any scoring is built.
