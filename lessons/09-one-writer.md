# 09. A shared target has one writer at a time

**Rule.** Claim the owner (a lease, a row status, a receipt) and re-read live state in the same step as the write. A retry or parallel branch that skips the claim is a second writer.

## What happened

- Two agents overwrote the same knowledge-base entry; one commit shipped the other's text.
- Two agents sent the same reviews under different correlation ids. Deduplicating messages is not owning the work.
- A second scout session launched without checking for the first.

## The check

- Back up, re-read for conflict, write only the part you own, read it back and assert it matches.
- Ownership is something you can point to, not 'I was told to'.

## Red flags in your own words

- "the earlier run probably died"
- "different ids, different jobs"
- "nobody else is running now"
