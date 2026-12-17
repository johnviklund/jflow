# jflow · TypeScript prototype

This project explores a question about AI coding assistants. **How can an assistant tell which steps it has permission to take?**

For example, you might approve a plan while you’re still deciding when to start work. The prototype records those decisions separately. It can tell the assistant that implementation is blocked and explain which approval is missing.

**Looking for the jflow skill used by HQ and Conductor?** [Install it from J Skills](https://github.com/johnviklund/j-skills#setup). This repository is a separate experiment.

## What works today

The [status function](src/actions/status.ts) reads the project files and reports which actions are available, which are blocked, and why. It leaves the files untouched. [The tests](src/actions/status.test.ts) show examples for new projects, saved decisions, and invalid records.

## Project structure

- `workflow/jflow.workflow.json` — the single shipped workflow package: the
  action set, per-action roles, delegation limits, Git and code-edit rules,
  prerequisites, and the supported configuration surface.
- `src/workflow/` — workflow package types, loading, and validation.
- `src/config/` — configuration validation, defaults, and Jev API key
  resolution.
- `src/actions/` — workflow-action-contract resolution: workflow state in,
  eligible/blocked decision out. `status` is the first action that runs end
  to end, reading the state from project files.
- `src/project/` — storage for the workflow state in
  `jflow/state.json` (Git presence is observed from `.git`, never recorded).
  The full record store (plans, tickets, progress, lessons) is issue #3.
- `src/testing/` — the project-directory test harness: set up a directory in
  a known workflow state, run an action, assert the resulting files and the
  human-ask events raised. Test scaffolding, not library API.

The other workflow actions, the Jev client, the full project-record store,
Git/commit behaviour, and compound learning are not implemented yet.

## Rules the prototype checks

- Review always requires a role that is independent of the implementer; no
  workflow package or configuration can disable that gate.
- `troubleshoot` and `review` can never edit code.
- `implement` and `review` require a local Git repository; `brainstorm` and
  `plan` do not. jflow never initializes a repository or absorbs pre-existing
  uncommitted changes.
- Plan acceptance and execution authorization are distinct state flags.
- A stage worker model never falls back implicitly — the fallback must name an
  explicit model, otherwise jflow asks.
- The Jev API key is read from `JFLOW_JEV_API_KEY` or host secret storage, and
  is rejected if found in configuration. A missing key produces a question for
  the human, not a silent fallback.
- Raw traces are kept until explicit local cleanup and stay out of version
  control.

## Development

```sh
npm ci
npm test          # vitest run
npm run typecheck # tsc --noEmit
```

See the [specification](SPEC.md), [implementation tasks](TICKETS.md), and [glossary](CONTEXT.md) for the planned workflow.
