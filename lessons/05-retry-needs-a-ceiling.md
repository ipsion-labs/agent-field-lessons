# 05. A retry loop needs a ceiling, and must not swallow a failure that will never recover

**Rule.** Split 'precondition not met yet' (wait quietly) from 'this run failed' (surface it now). Cap the loop and escalate when the cap is hit.

## What happened

- A retry job fired 48 times over 24 hours waiting on a cloud permission that never arrived. It never escalated and never stopped. The owner found out from an unrelated log line.
- A sign-in page asked for a passkey, which no automation can answer. The error text did not match the job's 'login|auth' pattern, so it fell into generic retries and burned 50 minutes.

## The check

- Every retry has a run count or wall-clock limit whose breach is an alert, not a quieter retry.
- Treat auth expiry, tool errors and empty results from a signed-in route as failures, never as 'not yet'.
- If the blocker can only be cleared by a person (a passkey, a console grant), escalate on the first sighting.

## Red flags in your own words

- "it will clear up on its own"
- "the retry is harmless"
- a job whose only success signal is its own disappearance
