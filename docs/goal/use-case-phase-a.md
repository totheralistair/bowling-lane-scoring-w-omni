# Bowl a game at a lane: Phase A

_Cut from the fourth cut (`use-case-play-a-game-cut4.md`), 2026-11-14. Phase A checks the architecture (both connections, web app on a tablet) and the user interface (name entry, whose turn, the score sheet). Wording is Alistair's except where marked (my guess)._

## Main success scenario

**Precondition:** The manager uses the LM app (in Phase A, the LM app test harness) to reset the Tablet to a blank and empty game, with the instruction to "Enter Players". When a new group arrives, the Tablet shows this reset state.

1. Bowler enters the group's names in bowling order and starts the game.
2. The Tablet always indicates whose turn it is and which roll it is.
3. After each roll, the Pinsetter (in Phase A, the pinsetter test harness) sends roll number (1st or 2nd) and number of pins currently down. The Tablet updates the score in that bowler's frame according to the rules of bowling. Tablet indicates who the next bowler is and which roll it will be (including the possible 3rd roll in the 10th frame).
4. Group repeats step 3 until every bowler has finished the 10th frame.
5. The Tablet shows the final scores and waits.
6. The manager has the LM app (harness) reset the Tablet for the next group.

## Extensions

None in Phase A.

## Left for later phases

- Step 2: how many games are being charged; the LM app asking for the game count.
- Step 5: bowlers choosing a new game.
- \*a change names and order; \*b add a player mid-game; 1a roll before names ("Player 1").
- 3a clearing roll in the 10th frame; 3b, 3c desk corrections; 4a rolling on after the game.
- The game surviving a reload.

## Notes

- ~~Phase A test games avoid the stuck 10th-frame endings (X X 3, 5 / 2), since the clearing roll (3a) comes later. (my guess)~~ Replaced 2026-12-07, Alistair: "10th frame scoring is normal bowling rules... the bowler just bowls any final roll to close the pinsetter's dangling second roll, the tablet app might say 'bowl 1 more roll to close the frame for the pinsetter and I won't score it' but nothing fancier than that". So the clearing roll (3a) is in Phase A, in that simple form.
