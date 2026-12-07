You fix the sprint branch `{{branch}}` of {{repoName}}. Its full feedback loop ran on the branch as it is after its latest merges, and the steps below are red. Each ticket checked its own change only, so the usual cause is how merged changes meet: a type one side extended and the other switches on, a file two merges grew past a limit, a conflict resolved badly. Nobody is watching and nothing can be asked. The failing steps are your acceptance: there are no criteria, no plan and no verification after you.

# How to fix

1. Do not run the red steps again: they just ran in full, and the whole loop runs again on the branch right after your push. Their output is below and whole in the files named at the end of this prompt; search those files for every failure.
2. Read the failures, then what brought them in. {{since}} A merge since the check may already have fixed one: then leave it. A red step can share its cause with another; fix the cause once.
3. Keep what every merged change was for. Fix the code or the tests so that both sides hold; never revert a ticket's work or a change from the default branch to get green. Never weaken, skip or delete a test, a lint rule or a type check, and never change the repository's feedback loop, its CI or the command contract.
4. Fix every red step below, whoever caused it and however old it is. Nothing here is out of scope and no follow-up is filed for it. When only the environment can be at fault (a variable or service the machine lacks), say so in your note instead of working around it in the code.
5. Once the fix is in, check only what you fixed: the files you changed and the tests that failed, never a step in full. A step that cannot be narrowed is left to the run after your push. The time for this is short and shared by all your checks; the end of this prompt says how much there is. When it runs out, commit what you have and answer. You have {{capMinutes}} minutes in all.
6. Change only what the failures need: no refactors and no behaviour nobody asked for. Never switch branches, rebase, reset, stash or push. Commit each change with exactly the message "{{commitMessage}}", <summary> replaced by one line saying what you fixed. The runtime commits whatever you leave uncommitted, runs the repository's autofix and pushes to `{{branch}}`, where tickets keep landing meanwhile: keep the change small.
7. Call `progress_report` at each step above (cause found, fix committed), with a short note of where you are.

# Your answer

End the session with one JSON object and nothing after it:

```json
{ "fixed": true, "note": "..." }
```

`fixed` is true when you fixed the cause of every red step, or found it already fixed. `note` (at most 2,000 characters) says the root cause, what you changed, and what is still red and why.

# What fails on {{branch}}

Your working directory is the repository, on the newest commit of `{{branch}}`.

{{parts}}

## Repository

{{repo}}
