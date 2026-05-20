# Codex Team Setup

Use this kit to give each team member the same workflow for new projects.

For the simplest workflow, give team members `GIVE_THIS_TO_CODEX.md` and this full setup folder. They can paste the prompt from that file into Codex, and Codex will set up the project files for them.

## 1. Global Instructions

Copy the contents of:

`CODEX_TEAM_GLOBAL_INSTRUCTIONS.md`

Into Codex global/custom instructions for the shared account or each team member account.

These rules apply across projects.

## 2. New Project Setup

For every new repo, copy the contents of:

`codex-project-template/`

Into the root of the repo.

The resulting project should look like:

```text
my-project/
  AGENTS.md
  docs/
    system/
      overview.md
    plans/
      .gitkeep
    lessons.md
```

## 3. First Codex Prompt In A New Project

Use this prompt after opening a new project:

```text
Read AGENTS.md and docs/system/overview.md.
Follow the global build-mode workflow.
Before making non-trivial changes, create a plan in docs/plans/ and wait for approval.
After meaningful code changes, update docs/system/.
```

## 4. Team Rule

No substantial implementation work should happen in a project until `AGENTS.md` and `docs/system/overview.md` exist.
