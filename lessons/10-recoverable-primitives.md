# 10. On shared state, prefer the step you can undo

**Rule.** Stash over discard, trash over delete, and commit finished work immediately.

## What happened

- A deploy script ran 'git checkout -- .' on a working tree shared by many agent sessions, to drop build files. In one day it destroyed three finished pieces of work, including the patch that fixed it, three minutes after it was written. Nothing was staged, so no git object remained. They were recovered only by replaying edit calls from session transcripts.
- The fix: stash with a label instead of discarding, plus a 30-day prune.

## The check

- Before any broad destructive command on a shared tree, ask what else lives there.
- Judge work-in-progress by whether it is finished (tests pass, no debug leftovers), not by who wrote it. Finished work gets committed.

## Red flags in your own words

- "they're just build artifacts"
- "never touch another agent's changes"
