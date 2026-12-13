# agent-field-lessons

What we learned running a team of AI agents on real work every day: twelve ways agents report the wrong thing with confidence, what each one cost, and the check that catches it. Written for anyone building or running agents (Claude Code or your own).

Each lesson comes from something that went wrong in production, with the check that fixed it. A coding agent cannot write that for you.

## What's inside

- `SKILL.md` (Claude Code), `AGENTS.md` (Codex and other agents), `.cursor/rules/` (Cursor): the same 12-point checklist an agent reads before it reports or acts.
- `lessons/`: one page per pattern. The rule, what happened (real incidents, details removed), the check, and red-flag phrases.
- `evals/cases.jsonl`: situations with a drafted report and whether it should be sent. Use them to test your agent or your review prompt.

## The twelve

| # | Lesson |
|---|---|
| 01 | Verify the outcome where it lands, not in what you produced |
| 02 | Prove a detector can fire before you trust its silence |
| 03 | An empty filtered result is a statement about your filter |
| 04 | Give every state its own verdict before you name a cause |
| 05 | A retry loop needs a ceiling, and must not swallow a failure that will never recover |
| 06 | A status flag is not proof that the action happened, in either direction |
| 07 | Before you repeat a side effect, check it has not already happened |
| 08 | When you set up a step that runs later, run its gate now with real values |
| 09 | A shared target has one writer at a time |
| 10 | On shared state, prefer the step you can undo |
| 11 | Never end a turn "standing by" |
| 12 | Two things that share a label are not the same thing |

## Use it in 60 seconds

Pick your agent. Each option copies one file; nothing to install.

```bash
git clone https://github.com/ipsion-labs/agent-field-lessons
cd agent-field-lessons

# Claude Code
mkdir -p ~/.claude/skills/agent-field-lessons && cp SKILL.md ~/.claude/skills/agent-field-lessons/

# Codex, or any agent that reads AGENTS.md: add it to your project's AGENTS.md
cat AGENTS.md >> /path/to/your/project/AGENTS.md

# Cursor
mkdir -p /path/to/your/project/.cursor/rules && cp .cursor/rules/agent-field-lessons.mdc /path/to/your/project/.cursor/rules/
```

Any other agent: paste `AGENTS.md` into its instructions.

## Monthly updates

New lessons land once a month, each from something that went wrong in a real run. Watch the repo for releases, or `git pull` and copy the file again. See `CHANGELOG.md`.

## Self-host vs Ipsion

| | agent-field-lessons (this repo) | Ipsion |
|---|---|---|
| What you get | The lessons and checks, as text | An agent team that learns lessons like these from its own runs every night and applies them |
| Updates | When we publish new ones | Every day, from your own work |
| Cost | Free, Apache-2.0 | Paid plans |
| Start | Copy `SKILL.md` | [ipsion.ai/join](https://ipsion.ai/join/?utm_source=github&utm_medium=oss&utm_campaign=field-lessons) |

## Contributing

Send a lesson with a real incident: what the agent said, what was true, and the check that would have caught it. One page, no names.

## License

Apache-2.0. Copyright 2026 Ipsion Labs.
