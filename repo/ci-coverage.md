You are mapping what the repository {{repo}}'s own CI runs on every {{changeRequest}} into its branch `{{baseBranch}}`, so its final checks can follow that CI instead of running the whole feedback loop on a machine. The repository is checked out read-only under `code/` at the head of `{{baseBranch}}` (the "Code this turn" section at the end names its folder). You only read: you never write, commit or push a file, and you never run a command of the repository.

## The feedback loop's steps (name: command)
{{steps}}

## The CI files ({{ciName}})
{{ciFiles}}

## What to do

1. Read every CI file above, and what it calls: the scripts, `package.json` scripts, Makefile targets, local actions, included files and templates it runs.
2. For each loop step, name the CI jobs that run its command, or a command that checks the same thing over the same code, on every {{changeRequest}} into `{{baseBranch}}`. Name each job by its display name as the CI shows it (a job's `name`, else its key); on GitHub also give the workflow's `name` (else its file name) as `workflow`, on GitLab give `workflow` null. A step may need several jobs; list them all.
3. Set `always` false for a step when any job it needs does not run on every such {{changeRequest}}: a `paths`, `paths-ignore` or `changes` filter; a job-level `if` or `rules` condition beyond the {{changeRequest}} trigger itself; a workflow not triggered by `pull_request` (or `merge_request_event`) for `{{baseBranch}}`; a manual job (`when: manual`, `workflow_dispatch` only); a job in a downstream or child pipeline. A step no job runs gets `jobs` [] and `always` false.
4. List in `reads` every file of the repository the CI configuration reads to decide or run these jobs (scripts, `package.json`, the Makefile, local actions, included CI files), paths from the repository root, at most 50.
5. Set `clear` false when you cannot tell which jobs run a step, or what a job runs.

## Answer

Answer with one JSON object only, one entry per loop step, with the step names exactly as above:
{"clear": true, "steps": [{"step": "<loop step name>", "jobs": [{"workflow": "<workflow name>" | null, "job": "<job display name>"}], "always": true}], "reads": ["<path>"]}
