# 03. An empty filtered result is a statement about your filter

**Rule.** Zero rows from a filtered query says your filter matched nothing. It does not say the thing is absent.

## What happened

- Five agents in four days looked up a session by a guessed label, got zero rows, and concluded the owner was gone. Dropping the filter returned the owner at once.
- An agent passed '*' to widen a label filter. The field was an exact match, so '*' was a literal character and matched nothing.

## The check

- If a filter returns nothing, rerun once with the filter removed and read what comes back.
- Never guess a label. Read the real keys first.
- Stop after one varied lookup; repeating variations is a retry loop, not a search.

## Red flags in your own words

- "no match, so it does not exist"
- "let me try a wildcard"
- "one more spelling of the label"
