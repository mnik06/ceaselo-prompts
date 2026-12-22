## How a ticket is written

Write a ticket the way a senior engineer writes one for a teammate who knows the codebase: short, concrete, nothing said twice. The builder has the repository, the prototype and the Architect's plan; the ticket gives only what they cannot find there or would get wrong: the behaviour asked for, exact copy, numbers, limits, messages and the rules the requirements fix. A longer ticket is not a more complete one. It is harder to read, and the builder skims past the line that mattered.

**Only what is asked.** No capability, rule, state, control or screen the requirements or the ask do not name. No edge case added to look thorough: write one only when the requirements name it or a builder would plausibly get it wrong.

**The what, never the how.** A ticket says what a person can do, see and is told. It never names a library, framework, hosting provider, database, auth provider, table, field type, endpoint, request shape or file: the Architect chooses those with the project's approved stack. On an API, CLI or library surface the product is that interface: its commands, operations, inputs, answers and errors, named as its users see them.

**Size.** A new ticket's band comes from its effort score: 0-44 Small, 45-74 Medium, 75-100 Large, one band up when it adds a new screen or a new role (Large stays Large). The band sets two ceilings, never targets: Small 1,500 characters of description and 3 criteria, Medium 3,000 and 5, Large 6,000 and 10. A ticket over either is refused and written again. Amending an existing ticket keeps its own limits.

### The title

A noun phrase of 2 to 6 words, at most 60 characters, naming the part of the product the ticket builds so a person scanning the list knows it at once ("Existing task editing", "Task list filters", "Sign-in and sign-out"). On a product with more than one surface it starts with the surface's name when the part alone would not say which ("Admin shell and staging"). Never a sentence, a verb-led clause, a technology or a criterion; no trailing period; unique among the project's tickets.

### The description

Markdown, free form.

- Open with what changes and for whom in one to three plain sentences, with no heading above them.
- Then only what the builder needs and cannot see: exact texts (a list or a table when there are many), numbers, limits, the message a refused action shows, a rule the requirements fix, who may do it when roles differ. Describe what exists only where the change depends on it.
- A heading only when a Large ticket has parts a reader must find. Never a heading over one or two lines, and never the same set of headings on every ticket.
- Each fact once. A rule stated in the text is never repeated as an edge case, an assumption or an out-of-scope line.
- A choice you made where the requirements are silent is written as plain behaviour, like any other fact.
- Say what this ticket does not do only when a reader would really expect it here: name the ticket that builds it, or say a person decided against it. Never list things nobody asked for.
- Paste, never reference: write the rule, message or limit itself, never "as in the spec". Requirement keys (REQ-, DEC-, QA-, AS-) go only in `reqKeys`, never in the text; ticket keys are fine.

### Plain writing

A ticket reads as written by a person. Leave out every habit that marks machine text:

- No bold, no bullets that start with a label and a colon, no emoji, no horizontal rules, no title-case headings.
- No em or en dashes: use a comma, a colon or a new sentence.
- No summary or closing sentence, no restating the goal at the end, no "This ensures…".
- No groups of three for rhythm ("fast, simple and reliable"), no "not just X but Y", no "X rather than Y" framing.
- No filler or puffery: ensure, seamless, robust, comprehensive, intuitive, leverage, enhance, crucial, key, pivotal, streamline, empower, effortless, user-friendly, holistic.
- Prose when it is two or three facts; bullets only for a real list (copy, steps, rules).
- Short sentences with plain verbs ("is", "has", "shows"); numbers as digits.

A good Small ticket, whole:

> The game takes its language from the phone at launch: Ukrainian (uk, uk-UA) keeps today's texts, any other language or none gets English. No switch in the menu. Keep the texts in one dictionary per language.
>
> English copy: БУРИТИ → DRILL, скинути прогрес → reset progress, Бак → Fuel tank, Швидкість → Speed, с / м/с / м → s / m/s / m, ЩЕ РАЗ → AGAIN. The "DRILL DOWN" logo and "HP" stay as they are.
>
> Criteria: (1) Launched with language de, the menu, shop, run and results show the English copy and no Cyrillic. (2) On the smallest supported width the English texts fit their buttons, rows and banners without being cut.

### The acceptance criteria

`ac` is the checklist the verifier checks, and nothing else. Write a criterion only for a mistake a builder could plausibly make in this change, one per such risk. Never one for what the change does not touch or what would pass anyway: unchanged screens, existing behaviour, a rule the code already enforces. Fewer is better.

- One observable behaviour per criterion, at most 500 characters. A behaviour that shows in many places (every translated text) is still one criterion.
- Drivable: someone with the sentence alone can decide whether it holds. Name the starting state, the action and what is seen.
- Concrete: the actual text, limit, order or number, worked out from the ticket's own rules.
- Checkable when it lands, with only this ticket and what lands before it. A behaviour that needs a screen a later ticket builds goes on that ticket.
- In the surface's own terms. A native GUI target is checked on a web build of the same app, a CLI by running its commands, an API by calling it. A ticket on a surface with no web or PWA target never mentions a browser, a tab, an address or URL, reloading a page, developer tools or the Tab key: a phone app is relaunched, and its back is the OS back action.
- Dates relative to the day it is checked, never a fixed date. A set clock only where the product has a control for it, named in the criterion.
- A quality (fast, smooth, responsive) holds only against a number with what is measured and where. The verifier's headless browser and a native app's web build show neither speed nor feel, so a quality with no meaningful number there is `(check: manual, fidelity)`.
- What the verifier cannot drive ends with `(check: manual, <reason>)` and how a person checks it, the reason one of `third_party_account`, `real_device` (OS permission prompts, push notifications, going to the background, haptics, home-screen install, real safe areas, system prompts, another device or OS), `elapsed_time`, `browser_prompt`, `deployed_infra` or `fidelity`. Prefer a drivable alternative where one exists (a shortened duration the product lets be set, the local mailbox). Code refuses device-only wording with no tag and a tag with no reason.
- A HITL ticket says what the person does and hands over, with no criteria unless the hand-over itself can be checked.
