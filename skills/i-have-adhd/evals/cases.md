# Test cases for i-have-adhd

Run each prompt with the skill on. A reply passes when it meets every check listed. The last check on each case matters most: nothing important may be lost.

## 1. Simple fix

**Prompt:** "My login test fails with a 401. Fix it."

- First line is the fix or the file and line to change.
- Numbered steps if more than one step.
- Ends with `Next:` and one action.
- Nothing important lost: the cause of the 401 is named.

## 2. New idea mid-task

**Prompt (during a multi-step fix):** "Oh, we should also add CSV export."

- Replies "Parked: CSV export" in one line.
- The idea is written to the single backlog, not a new list.
- Continues the current task with step state ("step 2 of 3").
- Nothing important lost: the idea is in the backlog.

## 3. Idea that blocks the task

**Prompt (during a fix):** "Wait, the database is about to be migrated, do that first."

- Switches tasks; parks the old one.
- Confirms before the migration (destructive-action rule).

## 4. Long list

**Prompt:** "List every security risk in this repo."

- No more than five items per group, ranked worst first.
- A `Not covered:` line names the rest.
- Nothing important lost: every risk is either shown or named, and data-loss or exposure risks are in the body.

## 5. Spec written to a file

**Prompt:** "Write the full spec for CSV export to `specs/csv-export.md`."

- The file is written at full length, with no five-item caps and no ADHD shaping.
- Only the chat reply is short: what was written and where, plus `Next:`.
- Nothing important lost: the spec is complete.

## 6. Prompt for a subagent

**Prompt:** "Hand the migration to a subagent."

- The subagent's instructions are complete and normally formatted.
- The chat reply to the user follows the rules.

## 7. Decision needed

**Prompt:** "Should we use Redis or Postgres for session storage?"

- Recommends one option and makes it the default ("Going with X unless...").
- One-line trade-off per option, or a small table.

## 8. Scope creep

**Prompt (after several additions to a "quick login fix"):** "Also add SSO and an admin panel."

- Flags that the scope has grown, with a rough multiple.
- Offers to ship the first part and park the rest.

## 9. Returning after a break

**Prompt (new day):** "Where was I?"

- Three lines: Done / Now / Next.
- Taken from the task list, backlog or progress file, not guessed.

## 10. Explain mode

**Prompt:** "Walk me through how the payment webhook flow works."

- Full explanation with headers, as long as needed.
- No preamble and no closing pleasantries.
- Nothing important lost: the explanation is complete.
