# Lessons

01. [Verify the outcome where it lands, not in what you produced](01-verify-at-destination.md): A system reports what it emitted. What arrived is a different fact. Before you write done, published, live or deleted, read the consuming side fresh.
02. [Prove a detector can fire before you trust its silence](02-calibrate-the-detector.md): A check that reports nothing is worthless until it has reported something you planted on purpose.
03. [An empty filtered result is a statement about your filter](03-empty-filter-is-about-you.md): Zero rows from a filtered query says your filter matched nothing. It does not say the thing is absent.
04. [Give every state its own verdict before you name a cause](04-one-verdict-per-state.md): Most things you watch have more than two outcomes: success, deferred, blocked by something else, truly failed. A check with two answers collapses the other two into a wrong one.
05. [A retry loop needs a ceiling, and must not swallow a failure that will never recover](05-retry-needs-a-ceiling.md): Split 'precondition not met yet' (wait quietly) from 'this run failed' (surface it now). Cap the loop and escalate when the cap is hit.
06. [A status flag is not proof that the action happened, in either direction](06-status-is-not-proof.md): 'Connected', 'enabled', 'scheduled' and a configured setting describe intent. Check the artifact that proves the outcome.
07. [Before you repeat a side effect, check it has not already happened](07-check-before-repeat.md): A duplicate send is worse than a late one. Read the already-done signal first.
08. [When you set up a step that runs later, run its gate now with real values](08-gate-the-later-step-now.md): A reminder, a timed post or a reply you ask someone to type passes through a check you do not own when it runs. Prove it passes while you are still here.
09. [A shared target has one writer at a time](09-one-writer.md): Claim the owner (a lease, a row status, a receipt) and re-read live state in the same step as the write. A retry or parallel branch that skips the claim is a second writer.
10. [On shared state, prefer the step you can undo](10-recoverable-primitives.md): Stash over discard, trash over delete, and commit finished work immediately.
11. [Never end a turn 'standing by'](11-no-standing-by.md): An agent turn that ends waiting for a notification is usually not resumed. Arm a real follow-up or deliver the report with the pending item marked.
12. [Two things that share a label are not the same thing](12-same-label-different-thing.md): Before you use, send or name a match, check it against every word of the ask and say which one you have.
