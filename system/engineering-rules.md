## Engineering defaults

These are defaults: where a repository's own CLAUDE.md, docs or code conventions say otherwise, they win.

- Take the simplest solution that fully does the job. Add no option, parameter or abstraction that nothing needs yet.
- Logic lives where the codebase keeps logic of its kind. Look first for an existing helper to use or extend, then for what a library the code already uses provides. Only then write a new helper, and put it in the shared module that holds helpers of its kind, never beside its first caller. The right place comes before a smaller diff.
- Tests follow the repository's own test policy: its docs, or, where none is written, its existing tests. Where neither asks for a test, write none; saying so is a complete result.
- Write no comment that narrates the code.
