Generate the project skeleton and the agent docs for this repository from its preset, in the current directory.
Preset: {{preset}}{{humanInstructions}}{{platform}}{{starter}}

If the repository already holds code from an earlier attempt, keep it and finish it rather than starting over.

Write the code, a .gitignore that keeps dependencies and build output out of git, and the agent docs:
- a root CLAUDE.md that stays short: what the repository is, a map of where each kind of code lives, the rules that hold everywhere, and pointers to the per-layer docs;
- one doc per layer or area the preset names (for example agent-docs/<layer>.md), read only when working there: its conventions, where new code goes, generated code and migrations and how to produce them, how to test it, and its traps.
Layout, conventions and traps go in these docs; the feedback loops and their narrowed forms, the local database and services and how migrations ship go in the contract's `instructions` (its three sections, below), which every session receives, and no check's command goes in the docs.{{designTokens}}

When the preset's text says how the app deploys or migrates through CI (its providers, the deploy target, how migrations reach the hosted database), write that as one GitHub Actions workflow in `.github/workflows/deploy.yml`, and nothing when it says none:
- it runs on push to the default branch and on `workflow_dispatch`, never on pull requests, in one `concurrency` group with `cancel-in-progress: false`, so two deploys never run at once;
- it deploys staging only: migrations first, then the deploy, each with the provider's own CLI as the preset's text names it;
- the first step of every job checks the secrets the job reads and, when any is empty, prints a `::notice::` naming the empty ones and ends the job green without running the rest, so a push before a person has entered them never fails;
- every value it needs from a person is a `secrets.NAME` expression listed in the contract's `env.vars` with `ci` (see below); a value it can compute or that GitHub supplies (`GITHUB_TOKEN`, the commit sha) is not a secret;
- check once that it parses as YAML with a parser the machine already has, never install one; it does not run here, so `contract_check` does not cover it.
State in the instructions' local database section that the workflow applies migrations to staging on every push to the default branch. Leave `deploy` and `deployPreview` null unless the preset names a command a machine runs.

{{workflow}}

{{contractRules}}

End your turn with the contract object for this repository as you leave it, and nothing after it. Pin in `toolchain` what you built with.
