# 04. Give every state its own verdict before you name a cause

**Rule.** Most things you watch have more than two outcomes: success, deferred, blocked by something else, truly failed. A check with two answers collapses the other two into a wrong one.

## What happened

- A deploy watcher told the owner a deploy 'did not finish clean'. It had deferred, with the continuation already armed.
- A desktop automation mapped an operating-system update dialog to 'app signed out', and a public endpoint's HTTP 412 to 'needs a human'. The session was healthy both times.
- A gate read 'service down' as 'no access' and routed a user to an old dashboard for two days.

## The check

- List the terminal states of the thing before writing the check.
- Give each its own message. Report an unknown state as unknown, with the raw response or a screenshot.
- Never route on 'not success'.

## Red flags in your own words

- "it didn't succeed, so it failed"
- an error code reused for a different meaning
