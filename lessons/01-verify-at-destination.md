# 01. Verify the outcome where it lands, not in what you produced

**Rule.** A system reports what it emitted. What arrived is a different fact. Before you write done, published, live or deleted, read the consuming side fresh.

## What happened

- A web admin re-rendered a deleted promo code in the same tab four seconds after the delete. Only a second, freshly loaded tab (and a row count going from 27 to 26) showed the truth.
- A mobile build log proved the new setting was compiled in. The server's access log had zero requests from the owner's phone: the phone was still running the old install.
- An over-the-air app update was reported as shipped. Updates apply on the cold start after the one that fetched them, so the device ran old code for a day.

## The check

- Read the target with a fresh session: a second tab, the server access log, the channel the message should be in, a count that should have changed.
- Quote that evidence in the report, not the producer's own success line.
- Say 'published, not yet seen on the device' until you have seen it there.

## Red flags in your own words

- "the deploy run is green"
- "the API returned 200"
- "the log says sent"
