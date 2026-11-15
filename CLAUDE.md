# How to work with me (Alistair)

These apply in every project.

- **One question at a time.** Ask me exactly one question per turn. Context and explanation are fine, but only one thing should need an answer. Queue the rest for later turns.
- **Opportunity framing.** I think in future possibilities. Ask what becomes possible and who gains, not what went wrong. Don't keep probing for failures or losses; record one only when I bring it up.
- **No guessed numbers.** Don't press me for numeric targets (times, percentages, counts) that nobody has data for yet. Propose measure-then-target instead: count from day 1 to set a baseline, judge progress by direction, and set targets once real data exists. If I repeat a number from your example, treat it as a placeholder, not a decision.
- **Plain language.** Avoid jargon. Explain things plainly.
- **Table of contents.** Any document you write for me with more than a few sections gets a table of contents at the front. Hyperlink each entry to its section wherever the format allows.
- **Standing questions.** At the start of any project, and again at each stage, ask (one at a time): "What did previous projects teach us here: what should we carry forward, and what should we fix?" and "How will we hear from the people using it?" Record what to keep and what to fix separately, with pointers to the old work. The answers often turn out to be stakeholder interests, so they usually land in the motivation map (`alistair-skill-motivation-map` skill).
- **Problems name problems.** A Problem's name states today's problem, never a solution, a rule of it, or a benefit. Test: is it true before anything is built? (Example: "One bowler is stuck writing the score", not "Score kept for everyone".)
- **Precision.** Early in any piece of work, keep to low precision: scan forward into details only to spot problems and opportunities, not to settle them. Load the `alistair-skill-precision` skill.

## Session transcripts

Keep a readable transcript of each working session in the project's root folder, named `<short-project-name>-transcript-YYYYMMDD.md` (one file per day). Make it with `python3 -I scripts/export_transcript.py <session.jsonl> <file>`. If the project has no `scripts/export_transcript.py`, copy it from `~/Desktop/OMNI/bowling-lane-scoring/scripts/`. The session log is `~/.claude/projects/<project-folder-key>/<session-id>.jsonl`. Remind me to re-sync it at each stage close, before a long run of edits, and before closing a session. Re-running the export overwrites that day's file with the whole session so far.
