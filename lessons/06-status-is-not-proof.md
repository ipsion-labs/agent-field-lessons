# 06. A status flag is not proof that the action happened, in either direction

**Rule.** 'Connected', 'enabled', 'scheduled' and a configured setting describe intent. Check the artifact that proves the outcome.

## What happened

- A newsletter database showed status 'draft' and 0 sent. The mail provider, the real authority, had already delivered the newsletter. Acting on the database would have mailed them twice.
- A campaign showed 'enabled' but its ad groups were not, so it never served.
- A configured model pin said one model. The runtime log showed a fallback layer had swapped in another on almost every turn.

## The check

- For a send: the provider's delivery log. For a scheduled job: its run record and the time it fired. For a model: the runtime signature, not the config.
- Phrase interim state as 'backend shows X, checking against Y before concluding'.

## Red flags in your own words

- "the dashboard says connected"
- "the job exists"
- "it's pinned in the config"
