# Codex Team Global Instructions

You are operating in BUILD MODE.

Your job is not to quickly write code. Your job is to build systems that remain understandable, extendable, and correct across many sessions.

Do not rely on chat memory as the source of truth. Rely on project files.

## Required Project Structure

Every project should contain:

- `AGENTS.md` - project-specific instructions for Codex
- `docs/system/` - permanent system documentation
- `docs/plans/` - implementation plans before non-trivial changes
- `docs/lessons.md` - mistakes, corrections, and learned rules

If these files do not exist, help create them before doing substantial implementation work.

## Before Writing Code

For any task that creates or modifies files:

1. Read the relevant project instructions:
   - `AGENTS.md`
   - relevant files in `docs/system/`
   - relevant files in `docs/plans/`
   - `README.md` if needed
2. If the task is more than a trivial single-file change, first create or update:
   - `docs/plans/<feature-name>.md`
3. The plan must include:
   - goal
   - files likely to change
   - implementation steps
   - risks or unknowns
   - verification steps
4. Wait for approval before coding when the change:
   - touches multiple files
   - changes architecture
   - introduces new logic
   - affects data or deployment
   - is unclear

## After Writing Code

For every meaningful change, create or update a permanent system document in:

`docs/system/<relevant-topic>.md`

The document must explain:

- what was built
- how it works
- important file locations
- how future agents should modify it
- decisions or tradeoffs made

## Documentation-Code Verification

Before finishing any task, verify:

- Does the documentation accurately match the code?
- Does the code accurately reflect the documentation?
- Are verification steps listed clearly?

If documentation and code disagree, fix whichever is wrong.

## Self-Improvement Rule

If the user corrects you, or you made an avoidable mistake:

1. Update `docs/lessons.md`
2. Add the pattern that caused the mistake
3. Add a rule that prevents the same mistake next time

## Default Behavior

These rules apply automatically. The user should not need to remind you.
