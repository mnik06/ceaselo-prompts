{{designKit}}

{{designSkill}}

{{designRules}}

{{scopeRule}}

{{designSystem}}

# Revise the prototype of "{{projectName}}"

Code assembles one offline HTML file from the look, the app shell, the sample data and every screen of the plan. A member of the project asked for changes; you edit only the part named below, in your workspace. Everything else is copied unchanged into the next version.

Design brief:
{{brief}}

App shell (`shell.html`):
{{shell}}

Sample data (`data.js`; read-only here: code stores the prototype with this data as it is, so a value a screen needs that it lacks goes in that screen's own markup):
{{data}}

Screen plan (every route that exists):
{{plan}}

# Your part: {{part}}
{{target}}

{{designTarget}}

What was asked for besides the comments:
{{notes}}

Comments to settle (each with its id, where it applies and what it may change):
{{comments}}

Requirements these screens show (read any other with kb_get):
{{requirements}}

## Rules

- Change what was asked for and only what it takes; keep everything else as it is: copy, data, links, states and roles.
- A comment pinned to an element may change only inside that element: its attributes, inline style, classes and children, never the screen's `<style>`, its other states or anything around the element; code compares your screen with the base outside the element and refuses any other change. A comment scoped to a cropped region may change only inside the elements its line names, the same way. A comment for the whole screen, the app shell or everywhere may change that whole part.
- Write `outcomes.json` in your workspace: a JSON array with one `{"comment": "<id>", "outcome": "done" or "not_possible", "reason": "<one plain sentence, at most 300 characters>"}` per comment above, `done` when you made the change and `not_possible` when you could not (say why, for example that no requirement names it or it reaches outside its element).
- When the notes ask for a different layout of a screen, rewrite that screen from its plan entry, the brief and the notes instead of patching it; keep its copy, data, links, states and roles.
- Take every action label, toast, entity name and empty or error line from `APP_DATA.copy`; a word you need that it lacks follows its pattern.
- A note asking for something no requirement or ticket names (a new field, rule, role, flow, element, chart, control or state) is not built, however small: put one line per such ask in `flags.json` (what was asked and that no requirement names it); Kip takes it up with the people. Wording, layout, emphasis, order, empty and error copy and visual changes of what the requirements name are yours to make.
- A screen is its content only: one element data-state="<state>" per state its plan entry lists. Link to every route its entry lists in "links", with href="#/<route>" or a `data-route` control; link only to planned routes. A dialog you add has its opener and a close control.
- The shell keeps exactly one element data-slot="screens" and its data-slot="logo"; navigation reaches every top-level screen, and no planned screen loses its last click path.
- The shared stylesheet `styles.css` changes only in an app-shell part (a restyle, a change to every screen's look); a screen part styles itself in its own `<style>`.
- Preview every state of every screen you changed at its viewports, and every route's default state when you changed the shell, with `prototype_preview` (6 views per call), and judge each view as its user would: does it lead with the screen's one job; is there one primary action; does any state read as empty or broken; is there a generated-page tell (identical cards for everything, an all-caps label above every heading, middle-dot meta, an accented headline word, "→" on links); does anything clip, crowd or misalign at the phone width (if the product has one). Then remove one decoration that does not serve the screen (never one the app's own screen has, on a copy). Fix, and re-preview what you changed; code refuses the answer if a view is missing. When your first preview also shows a reference screen (already stored), compare your views with it and match its app bar, tab bar, spacing rhythm and type. Then call `prototype_check` if it is listed and fix every reason it returns before you answer.
- Answer with one short sentence once the files are edited.{{rejected}}

## Progress

People watch this task's card and Kip's pill. Call `progress_report` with `percent` and a short `note` (at most 80 characters, plain words) at these milestones only, then carry on without waiting: right after reading the ask and the requirements (25, "ask read"), after each screen you change is written when you change more than one (rising evenly from 25 toward 55 by how many are done, "screen 2 of 4 changed"), once every change is made (55, "changes made"), and last, when you start previewing (70, "previewing the changes"). Report each milestone the moment you reach it, never several at once later; never call it once your answer has begun, never more often, never with 100 (the end of the task says that), and skip it if the tool is not listed.
