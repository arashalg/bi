# Give This To Codex

Use this file when starting a new project.

## What To Do

1. Open the new project folder in Codex.
2. Give Codex this setup folder.
3. Paste this prompt:

```text
Set up this project using the Codex team workflow.

Use the provided setup folder as the source of truth.

Create these files in the root of this project if they do not already exist:

- AGENTS.md
- docs/system/overview.md
- docs/plans/.gitkeep
- docs/lessons.md

Use the template files from codex-project-template.

Then inspect the project and update AGENTS.md and docs/system/overview.md with:

- project purpose
- stack
- important folders
- install, dev, test, lint, build, and deploy commands if discoverable
- architecture notes
- safe workflow rules for future Codex sessions

Do not make feature changes yet.
Do not add private credentials or secrets to the docs.
If something is unknown, write "Unknown - confirm with user" instead of guessing.
```

## What Codex Should Create

After setup, the project should contain:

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

## After Setup

Before asking Codex to build features, tell it:

```text
Read AGENTS.md and docs/system/overview.md.
Follow the global build-mode workflow.
For non-trivial changes, create a plan in docs/plans/ and wait for approval.
```
