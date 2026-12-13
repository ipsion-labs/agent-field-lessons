![agent-field-lessons: 12 checks your agent runs before it says done](assets/banner.png)

# agent-field-lessons

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE) ![Works with Claude Code, Codex, Cursor](https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor-orange)

**Give your agent 12 checks to run before it says “done” or tries again. Setup takes under a minute.**

For developers who build or run agents and need to know whether the work actually happened.

![Before: "Still a draft. The dashboard shows 0 sent. I'll resend the newsletter." After lesson 06: "The mail provider already delivered it. The dashboard is stale. Not resending."](assets/before-after.png)

This is lesson 06 at work. The agent read a status flag and was about to mail everyone twice, so the check sends it to the mail provider's delivery log first.

## Quick start

Clone the repo, then pick **one** option below. Each uses one file. Nothing to install.

```bash
git clone https://github.com/ipsion-labs/agent-field-lessons
cd agent-field-lessons
```

**Claude Code** · Copy the skill into your skills directory.

```bash
mkdir -p ~/.claude/skills/agent-field-lessons && cp SKILL.md ~/.claude/skills/agent-field-lessons/
```

**Codex or another agent that reads `AGENTS.md`** · Replace `/path/to/your/project` with your project path. This appends the checks to your existing instructions.

```bash
cat AGENTS.md >> /path/to/your/project/AGENTS.md
```

**Cursor** · Set `P` to your project path.

```bash
P=/path/to/your/project
mkdir -p $P/.cursor/rules
cp .cursor/rules/agent-field-lessons.mdc $P/.cursor/rules/
```

For any other agent, paste `AGENTS.md` into its instructions.

> [!TIP]
> These checks come from Ipsion's own agent team, which runs them on real work every day.
> [See it run on ipsion.ai](https://ipsion.ai/?utm_source=github&utm_medium=oss&utm_campaign=field-lessons).

## The twelve checks

Each check came from something that went wrong in production. The pages in `lessons/` describe the incident with identifying details removed, the check that caught the problem, and phrases to watch for in your agent’s reports.

| Lesson | What the agent should check |
|---|---|
| 01 | Read the result where it lands. Open a fresh tab, query the API, or check the destination channel. |
| 02 | Before trusting a silent detector, show that it can find a known example. |
| 03 | If a filtered result is empty, run the query once without the filter. |
| 04 | Distinguish success, deferral, blockage, failure, and unknown state before naming a cause. |
| 05 | Cap retries and surface failures that another attempt cannot fix. |
| 06 | Check the delivery log or run record. A status flag alone cannot tell you what happened. |
| 07 | Before repeating a send, post, or other side effect, check whether it already happened. |
| 08 | If a step runs later, test its gate now with the real values. |
| 09 | Give a shared target one writer at a time. Claim it, read it again, write your part, and read it back. |
| 10 | On shared state, prefer the action you can undo. |
| 11 | Before ending a turn with “standing by,” set up the next check or report what you know now. |
| 12 | When two things share a label, check what else matches before treating them as the same thing. |

## Test a report

`SKILL.md`, `AGENTS.md`, and `.cursor/rules/` contain the same checklist. To test whether your agent or review prompt uses it, start with [`evals/cases.jsonl`](evals/cases.jsonl).

Give it a case’s `situation` and `draft_report`. Ask whether the report should be sent, then compare the answer with `expected` and `why`. For example, a coupon disappearing from the same admin tab where the agent deleted it is too little evidence to report success. The `better_report` cites a fresh tab, the changed count, and the missing coupon.

## Updates

New lessons land once a month. Watch the repo for releases, or run `git pull` and update the copy your agent reads. If you appended the checks to `AGENTS.md`, replace the part between the `agent-field-lessons:start` and `:end` markers rather than appending it twice. See `CHANGELOG.md`.

## Contributing

Send one page about a real incident. Include what the agent said, what was true, and the check that would have caught the mistake. Leave out names.

## License

Apache-2.0. Copyright 2026 Ipsion Labs.

## Use the whole system

These checks are one part of Ipsion, a ready-to-use system of AI agents.
Give Ipsion a goal and context. Its agents work out the steps, research, write, email and follow up, asking you for the calls that matter.
[Try it on ipsion.ai](https://ipsion.ai/?utm_source=github&utm_medium=oss&utm_campaign=field-lessons).

Learn more: [All Ipsion Labs tools](https://ipsion.ai/labs/?utm_source=github&utm_medium=oss&utm_campaign=field-lessons) · [Help center](https://ipsion.ai/help/?utm_source=github&utm_medium=oss&utm_campaign=field-lessons) · [Weekly live build sessions](https://ipsion.ai/weekly/?utm_source=github&utm_medium=oss&utm_campaign=field-lessons) · [Blog](https://ipsion.ai/blog/?utm_source=github&utm_medium=oss&utm_campaign=field-lessons)
