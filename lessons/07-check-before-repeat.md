# 07. Before you repeat a side effect, check it has not already happened

**Rule.** A duplicate send is worse than a late one. Read the already-done signal first.

## What happened

- A send script retried on an unclear error and mailed the same person three times.
- A recovery send started while a batch still showed status 'sending', so two sends raced.
- A watchdog re-triggered a scheduled job it judged overdue by eyeballing large timestamps. The next-run time was in the future, so the job had already run.

## The check

- Before a send, post, publish or re-trigger: read the sent log, the destination, and today's notes.
- Compare times numerically against a real current clock.
- Never put a send inside a retry loop. Retry the check, not the send.

## Red flags in your own words

- "the first one probably failed"
- "it's idempotent"
- "overdue" judged by eye
