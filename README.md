# handoff: a better end of context for Claude Code

When a long Claude Code session fills its context, Claude Code replaces the conversation with a
generic summary. Details get lost: which decisions were made, what was verified, what the next step
was.

**handoff** changes who writes that summary. Before the context is full, the agent that did the work
writes a **handoff** file from everything it knows. The context is then cleared to that file, and
the agent **takes off** from it.

| | Normal compaction | With handoff |
|---|---|---|
| Who writes the summary | a generic summariser | the agent that did the work |
| When | after the context is full | at 90% of the compaction point, while the agent still has everything |
| Shape | free text | a fixed template: goal, decisions, done, in progress, next step |
| Kept on disk | no | yes, one Markdown file per handoff |
| Continue in a new session | no | yes, with `/takeoff` |

## Install

In Claude Code (2.1.275 or later):

```
/plugin install handoff --marketplace salmanzafar949/claude-code-handoff
```

Or by hand:

1. Copy the `handoff/` folder of this repository to `~/.claude/skills/handoff/`.
2. Start Claude Code again.
3. Run `claude plugin list`. It shows `handoff@skills-dir`.

To remove it, uninstall the plugin or delete that folder.

## Use

You do not need to do anything. It works by itself in every session.

Two commands are there when you want them:

| Command | What it does |
|---|---|
| `/handoff` | Write a handoff now, and clear the context to it. |
| `/takeoff` | Continue from this project's newest handoff. Works in a new session too. |

## How it works

1. **It watches the context.** After each turn it compares the context size with Claude Code's own
   auto-compaction point.
2. **At 90% it asks once.** The agent gets one message: finish the step you are on, then write a
   handoff to an exact path, with the template below.
3. **The agent writes the file** with its normal Write tool, and ends its turn.
4. **The context is cleared to that file.** The new context holds one message: "Takeoff", the
   handoff, and the path of the full transcript on disk.
5. **The agent continues** from the handoff's "Next step".

The ask is never queued behind a running turn. It is sent when the turn ends, and a compaction that
comes first cancels it.

### If the agent did not write one in time

A single very long turn can reach the compaction point before the ask is answered. Then:

1. The same model writes the handoff over the same conversation (a fork, served from the prompt
   cache, so it is cheap).
2. If a fork is not possible, the model writes it from the messages that are being compacted.
3. If that fails too, Claude Code's normal compaction runs.

So the worst case is what you have today. The context is never left empty.

## The handoff file

Handoffs are plain Markdown files on your own computer:

```
~/.claude/handoffs/<project>/<time>.md        written by the agent
~/.claude/handoffs/<project>/<time>-auto.md   written by the fallback
```

Each one follows this template:

```markdown
# Handoff
## Goal                 What the person wants, in their own words where they gave them.
## Rules and decisions  Every decision made and every rule set for this work, with the reason.
## Done                 What is finished: commits, files changed, tests run and their results.
## In progress          What was being done at this moment, exactly where it stopped.
## Next step            The single next action, concrete enough to start without asking.
## Open items           Everything else still to do, waiting on the person, or not decided. Risks.
## How to run things    Commands, ports, paths, accounts used, and what must not be done.
## Key files            Paths that matter, one line each on why.
```

Two limits keep a takeoff small:

- The template asks for at most about 1,500 words: state, not history.
- A takeoff loads at most 24,000 characters of a handoff (about 6,000 tokens). The rest stays in
  the file, and the full transcript stays on disk for exact detail.

## Setting

One number, at the top of [`handoff/hooks/register.ts`](handoff/hooks/register.ts):

```ts
const TRIGGER = 0.9   // ask for the handoff at 90% of the auto-compaction point
```

Lower it to hand off earlier. Raise it (up to about 0.97) to use more of the context first; the
higher it is, the more often a long turn reaches compaction before the agent has written its
handoff, and the fallback writes it. Start Claude Code again after a change.

## What it does not do

- **Subagents** are not touched. They compact as before.
- **Nothing leaves your computer.** Handoff files are local, and the hook calls no outside service.
  The fallback uses the model your session already uses.
- **It does not replace memory.** A handoff carries one session's state across a clear. Facts that
  must last across sessions still belong in your memory files; the ask tells the agent to save those
  first.

## Good to know

- **Early access interface.** This uses Claude Code's hooks module interface for plugins, which can
  change between Claude Code releases. If a release breaks it, normal compaction still runs.
- **The trigger is checked when a turn ends.** A single huge turn can pass the compaction point
  first; the fallback covers that case.
- **Version 0.1.** It has unit tests and has been run end to end on a real session, but treat it
  as a trial and tell me what breaks.

## Develop

```bash
cd handoff
claude plugin validate .    # checks the manifest, the hooks and the types
claude plugin test .        # 10 tests
```

Layout:

| Path | What it holds |
|---|---|
| `handoff/.claude-plugin/plugin.json` | the plugin's manifest |
| `handoff/hooks/hooks.json` | names the hooks module |
| `handoff/hooks/register.ts` | all of the behaviour, about 230 lines |
| `handoff/types/index.d.ts` | the shape of the state it keeps |
| `handoff/tests/handoff.test.ts` | the tests |
| `.claude-plugin/marketplace.json` | lets `/plugin install` find the plugin in this repository |

Issues and pull requests are welcome.

## Licence

MIT. See [LICENSE](LICENSE).
