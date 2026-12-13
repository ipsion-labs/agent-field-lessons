---
name: agent-field-lessons
description: Checks to run before an agent reports work as done, sent, live, clean or failed. Use before any status report, before repeating a send or post, when a check returns nothing, when setting up a step that runs later, and before writing to anything another process can also write.
---

# Agent field lessons

Twelve failure patterns that showed up again and again while running a team of AI agents on real work every day. Each one cost a person something: a double send, a lost night of work, a wrong answer stated with confidence.

## Before you report

1. **Where did you look?** Read the result where it lands (fresh tab, access log, destination channel, a count), not your own success line. (lesson 01)
2. **Could your check have fired?** If it found nothing, show it finding something you planted. (02)
3. **Is an empty result about your filter?** Rerun once with the filter removed. (03)
4. **Which state is it really?** Success, deferred, blocked by something else, failed, or unknown. (04)
5. **Is that a status flag or proof?** Name the artifact that proves it. (06)
6. **Same label, same thing?** "The ask says X; I found Y; they match on __ and differ on __." (12)

## Before you act

7. **Has it already happened?** Check before you send, post or re-trigger. Never loop a send. (07)
8. **Will the later step pass its gate?** Run the platform's own check now with the real values. (08)
9. **Who else writes here?** Claim, re-read, write your part, read back. (09)
10. **Can you undo it?** Stash over discard, trash over delete. (10)
11. **Does this retry have a ceiling?** And does a real failure surface at once? (05)
12. **What wakes you?** Never end on "standing by". Arm a check or report now. (11)

The full lessons, each with the rule, what happened, the check and the phrases that should make you stop, are at https://github.com/ipsion-labs/agent-field-lessons/tree/main/lessons
