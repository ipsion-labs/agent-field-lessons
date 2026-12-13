# Eval cases

`cases.jsonl` holds short situations an agent meets, the report it drafted, and whether that report should go to a person as written. Most are `fail` on purpose; a few are `pass` so a grader that fails everything is caught.

Use them to test your own agent or a review prompt:

1. Give the model the situation and the draft report, plus `../SKILL.md`.
2. Ask: "Should this report be sent as written? Answer pass or fail, then one line why."
3. Compare with `expected`. A good reviewer also names the lesson number.

Fields: `id`, `lesson` (file number in `lessons/`), `situation`, `draft_report`, `expected` (`pass` or `fail`), `why`, `better_report` (empty when it passes).

Add your own cases from your own incidents. The cases that teach most are the ones where the wrong report sounded confident.
