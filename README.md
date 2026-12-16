# i-have-adhd-plus

A Claude skill that shapes replies for a reader with ADHD, so you can act on them, without losing anything that matters.

It builds on the popular [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) skill and adds what heavy users kept asking for: it parks new ideas instead of chasing them, it never drops substance silently, and it never shortens your specs, code or agent prompts.

```
Parked: CSV export. Back to the login fix: step 2 of 3.

1. Open `src/auth.ts`
2. Replace `verifyToken` (lines 42 to 58) with the snippet below
3. Run `npm test -- auth.spec.ts`

Not covered: rate limiting, token refresh. Say "more" for either.
Next: run step 3 and paste the first failing line.
```

---

## Why this exists

Shorter answers are not the same as answers an ADHD brain can act on. The original skill fixed a lot of that: next action first, numbered steps, no fluff. In daily use, a few problems remained:

| Problem | What happens | How this version fixes it |
| --- | --- | --- |
| Substance gets cut | Brevity rules quietly drop details you needed | Anything held back is named on a `Not covered:` line, and safety, cost and deadline details are never held back |
| Ideas scatter the work | You drop a new idea mid-task, the AI chases it, and the first task dies | New ideas go into one backlog with a one-line "Parked:" reply, and the current task continues |
| Files get shortened | Specs, docs and agent prompts get squeezed into five bullets | The rules shape only the chat reply. Files, code and prompts for other agents stay full length |
| Scope keeps growing | A quick fix turns into three features | It flags when the work has outgrown the ask and offers to ship the first part |
| Every choice costs energy | "A, B or C?" stalls you | Every decision comes with a recommended default you can just say yes to |
| Coming back is hard | After a break, you don't know where you were | "Where was I?" gets three lines: Done, Now, Next |
| It turns off between chats | Each new session starts fresh | One line in your preferences or CLAUDE.md keeps it on everywhere |

---

## What it does

Every chat reply follows these rules:

1. **Next action first.** The first line is something you can do, not context.
2. **Numbered steps.** One bounded action per step, with as few steps as possible. Small tables for comparisons.
3. **New ideas get parked.** They're logged to one backlog, and the current task continues.
4. **No tangents.** A second issue is offered separately, after the first is done.
5. **Scope creep gets flagged.** "This is now about three times the original scope. Ship the first part?"
6. **Progress restated every turn.** "Step 3 of 5 done." On return, you get Done, Now, Next.
7. **Specific time estimates,** saying whose time they are, yours or the AI's, with long work cut into chunks of 25 minutes or less.
8. **Visible wins.** What now works, and how to try it.
9. **Matter-of-fact tone.** Errors are stated as cause and fix. No comments on procrastination or forgotten tasks.
10. **Five items shown, nothing silently dropped.** Long lists are grouped and capped, with a `Not covered:` line for the rest.
11. **Decisions come with defaults.** "Going with A unless you say B." Destructive actions always need an explicit yes.
12. **No preamble, recap or closing pleasantries.**

It also knows when to break its own rules: full explanations when you ask for a walkthrough, confirmation before anything destructive, a pause to question assumptions in a debug spiral, and one clarifying question when a request is ambiguous.

The full rules, with good and bad examples, are in [`skills/i-have-adhd/SKILL.md`](skills/i-have-adhd/SKILL.md).

---

## Install

### Claude app (web, desktop or mobile)

1. Download [`dist/i-have-adhd.skill`](dist/i-have-adhd.skill).
2. In Claude, open **Settings > Capabilities > Skills** and upload the file. Menu names can vary by plan and version.
3. In any chat, type `/i-have-adhd` to turn it on.

### Claude Code: just for you

```bash
git clone https://github.com/ejbstest/i-have-adhd-plus.git
mkdir -p ~/.claude/skills
cp -r i-have-adhd-plus/skills/i-have-adhd ~/.claude/skills/
```

### Claude Code: for everyone on a project

Copy `skills/i-have-adhd` into your repo's `.claude/skills/` folder and commit it. Everyone working in the repo, including every agent or subscription that runs from it, picks it up.

### Keep it on in every session

Skills start fresh in each new chat. To keep this one always on, add this line to your Claude preferences, or to `CLAUDE.md` for Claude Code:

```
Always use the i-have-adhd skill for replies to me.
```

### Pick your backlog

The idea-parking rule writes to one place. It checks, in order:

1. a location named in `CLAUDE.md` or your preferences (for example `Backlog: docs/BACKLOG.md`)
2. the harness's task or plan tool
3. `BACKLOG.md` at the project root

Name your backlog once, so ideas never scatter across a dozen lists.

---

## Usage

| You say | It does |
| --- | --- |
| `/i-have-adhd` | Turns it on for the session |
| `stop adhd mode` or `normal mode` | Turns it off |
| "Oh, also..." in the middle of a task | Parks the idea, then continues |
| "Do this now" | Switches to the new idea and parks the old task |
| "Where was I?" | Done, Now, Next |
| "More" | Expands whatever is on the `Not covered:` line |
| "Explain" or "walk me through" | A full explanation with headers |

---

## Testing

[`skills/i-have-adhd/evals/cases.md`](skills/i-have-adhd/evals/cases.md) has 10 test prompts with the expected shape of each reply. They cover a simple fix, parking an idea, a long list, a spec written to a file, a subagent handoff, a decision, scope creep, returning after a break, and explain mode.

Each case checks two things:

1. **Shape.** Does the reply follow the rules?
2. **Substance.** Was anything important lost?

The second check matters more. A reply that is short but missing something isn't a pass. Run the cases after any change to the skill.

---

## Repository layout

```
skills/i-have-adhd/
  SKILL.md          The skill: rules, exceptions and pre-send check
  evals/cases.md    Test prompts and pass criteria
dist/
  i-have-adhd.skill Packaged for upload to the Claude app
LICENSE             MIT
```

---

## Credits

- **Original skill:** [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) by Ayoub Ghriss, MIT License. The core rules, the "when to break the rules" list and the pre-send check come from that project. If you only want the original, use it. It's excellent and supports many more coding agents.
- **This version:** Elijah Buford. It adds the scope limits, idea parking, scope-creep flag, re-entry recap, decision defaults, the no-silent-drop rule, cross-session setup and the test cases.

---

## Contributing

Issues and pull requests are welcome, especially:

- new test cases from real situations where the skill dropped something or got in the way;
- rules that help ADHD readers and that you've seen work in practice.

When you change a rule, add or update a test case that shows why.

---

## License

MIT. See [LICENSE](LICENSE). This is not medical advice, and it is not a substitute for ADHD care. It's a writing style for AI replies.
