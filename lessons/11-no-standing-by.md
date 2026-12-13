# 11. Never end a turn 'standing by'

**Rule.** An agent turn that ends waiting for a notification is usually not resumed. Arm a real follow-up or deliver the report with the pending item marked.

## What happened

- A nightly run shipped a fix, wrote 'the deploy watcher will wake me, standing by', and ended. The deploy restarted the very gateway that would have woken it. No merge, no check, and silence for a night that had shipped code.
- A reply to an outside advisor offered meeting slots with no follow-up armed. The owner noticed the slots had passed before any agent did.

## The check

- Before the turn ends, arm a scheduled check that reads the real state, at a time matched to the wait.
- If you cannot, report now and mark what is still in flight.
- Commit durable artifacts the moment they are done, not at the end of a chain.

## Red flags in your own words

- "I'll report when it finishes"
- "monitoring the deploy"
