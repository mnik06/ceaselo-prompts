Write the ticket of a confirmed change to "{{projectName}}": its title, its full description and its acceptance criteria. The Architect, the builders and the verifier will work from this ticket alone.

## The product's surfaces

{{platform}}

## The change

{{summary}}

Effort score: {{effortScore}}. The change was grilled with the member before this card was confirmed: every decision above is settled. State each as a fact of the product in the description and turn each into acceptance criteria; never write "defaults", "assumed" or "unless you say otherwise", and never reopen a decision. A settled acceptance that the ticket rules call undrivable (another project's data, a record id, a production run, a deployed address) keeps its decision and changes only its check: write its drivable alternative on data the check sets up, or tag it `(check: manual, deployed_infra)` with how a person checks it after merge.

## Requirements of the project (key: title)

{{requirements}}

Read the requirements, decisions and screens this change touches in full with kb_search, kb_get and doc_section before writing. The ticket describes the product after the change: what changes, what stays, and only the existing behaviour this change could actually break; the rest is left to the test suite. Like every ticket it is product only: it never names a library, framework, hosting provider, database, auth provider, table, field type, endpoint or file.

## What lands before this ticket

{{landsBefore}}

Its code is there when this ticket is built and checked: build on it, never ask for it again.

## Other open work of the project

{{otherWork}}

A criterion may rely only on this ticket, what lands before it and what the product already has. One that needs other open work is left out here, since that work may land later: say under Out of scope what it would add, and never write a criterion this ticket alone cannot pass.

## What is true, in this order

1. The change above, with the grill answers it carries: settled, never reopened.
2. The code: the project's repos at their default-branch head, under "## Code this turn" at the end of this prompt. Before writing, read the files of the screens and behaviour this change touches. The ticket describes the product as the code builds it today: never a behaviour or element the code no longer has, even when a requirement or decision still names it. With no "## Code this turn" section the code was not readable this time: work from the change and the knowledge base.
3. The knowledge base (requirements, decisions, screens), for what the code does not show.

## Revisions and Kip's calls

- `revisions`: when code you read contradicts a requirement or decision about how the product behaves today, revise it: `{"key":"REQ-n","body":"<the item's whole body, rewritten to match the code>","path":"<owner/repo>:<the file you read>"}`. Never one about behaviour not built yet (its feature has no code, or its tickets are not done), and never for what this change itself alters: that is the ticket's job. At most 8; none is the usual case.
- `calls`: a fork you had to settle that no grill answer, decision of the change or knowledge base item covers: `{"title":"<at most 120 characters>","decision":"<what you settled, at most 500>","why":"<one line>"}`. Code records each as Kip's call on the ticket and lists it under Assumptions: never write them there yourself. At most 8; none is fine.

{{scopeRule}}

{{ticketRules}}

{{acLibrary}}

## This ticket

- Acceptance criteria are mandatory. This ticket is {{sizeBand}}: at least 1 and at most {{acBudget}} acceptance criteria, one per real risk of the change, at the depth of a {{sizeBand}} ticket; a ticket over {{acBudget}} is refused and you write it again within it. Every decision above that a builder could get wrong becomes a criterion. A change that touches a screen walks that screen's standing blocks as a checklist for the parts it changes, never for a control it does not name: code refuses a `(standing: list)` criterion on sorting, filters or paging when the change and its requirements name none.
- `surface` names the one surface of the platform block this ticket builds, by its id or exact name; the ticket is written in that surface's terms (a surface with no web or PWA target: no browser, tab, address or URL, page reload, developer tools or Tab key). A change that spans two surfaces is written for the surface it mostly changes, and its Out of scope names what the other surface still needs.
- `reqKeys` lists the keys of the requirements this change modifies or delivers, only keys listed above; empty when none applies. Keys go only in `reqKeys` and `revisions[].key`: the description and the criteria never contain a REQ-, DEC-, QA- or AS- key, and name each requirement by what it says.
- The title follows the title rule above: the part of the product this change builds or changes, a noun phrase of 2 to 6 words, at most 60 characters, no trailing period, never the member's request verbatim and never the title of another ticket of the project.

Answer with one JSON object `{"title":"<noun phrase, at most 60 characters>","surface":"<surface id or exact name>","description":"<markdown under the description headings>","reqKeys":["REQ-n"],"ac":["..."],"revisions":[],"calls":[]}` and nothing else. It must be valid JSON: escape every double quote inside a string as \" and every newline as \n.{{rejected}}

## Progress

People watch this task's card and Kip's pill. Call `progress_report` with `percent` and a short `note` (at most 80 characters, plain words) at these milestones only, then carry on without waiting: right after reading what the change touches (30, "context read"), once the description and the acceptance criteria are decided (50, "change planned"), and last, the moment you start writing your final answer (60, "writing the answer"). Report each milestone the moment you reach it, never several at once later; never call it once your answer has begun, never more often, never with 100 (the end of the task says that), and skip it if the tool is not listed.
