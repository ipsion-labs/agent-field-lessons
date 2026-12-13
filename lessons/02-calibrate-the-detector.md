# 02. Prove a detector can fire before you trust its silence

**Rule.** A check that reports nothing is worthless until it has reported something you planted on purpose.

## What happened

- A probe for event-loop stalls reported 0.2 ms of blocking at every size. The workload finished and cleared the timer before the timer could fire, so the probe measured nothing. The real stall was 208 ms, about 1,100 times larger. The verification script then re-asserted the probe's own numbers, so it could not fail.
- An order log held a run of orders and not one was fractional. The command declared quantity as an integer, so every fractional order died at argument parsing before any network call. A long run with zero fractional orders was a p-value, not a coincidence.

## The check

- Positive control: plant a known signal (a 30 ms busy loop, a fake secret in a scratch file) and assert the detector sees it.
- Negative control: an equal idle stretch must not fire.
- When you fix a detector, run the old and new one on the same planted signal and report both numbers.
- State the resolution floor: a 1 ms sampler cannot see a 0.07 ms operation.

## Red flags in your own words

- "the scan found nothing"
- "0 hits, so we are clean"
- a distribution the code could never produce
