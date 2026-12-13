# 08. When you set up a step that runs later, run its gate now with real values

**Rule.** A reminder, a timed post or a reply you ask someone to type passes through a check you do not own when it runs. Prove it passes while you are still here.

## What happened

- A reminder pointed at a script that did not exist.
- A social platform's scheduler read the time in a different time zone, 14 hours in the past, so the post went live at once.
- Three booked phone calls were refused at dial time: the numbers were never added to the allowlist.
- A report told the owner to reply with a slash command. The chat gateway's own command parser ate it, twice.

## The check

- Does the script exist? What time zone does the platform read? Does the dial path accept this number? Does the exact reply string reach the agent?
- Run that one check in the same step as the booking, so a refusal shows now, not on the day.

## Red flags in your own words

- "it will be fine when it fires"
- a reply word you never sent through the real parser
