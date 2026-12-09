{{designKit}}

{{designSkill}}

{{designRules}}

{{scopeRule}}

{{designSystem}}

# The prototype of "{{projectName}}"

Code assembles one offline HTML file from the look, the app shell, the sample data and every screen of the plan. They are fixed and are in your workspace; you write screens.

Design brief:
{{brief}}

App shell (`shell.html`; screens go into its data-slot="screens"):
{{shell}}

Sample data (`data.js`, `window.APP_DATA`, loaded before any screen script runs; read-only here: code stores the prototype with this data as it is, so a value a screen needs that it lacks goes in that screen's own markup):
{{data}}

Screen plan (every route that exists):
{{plan}}{{reference}}

# Your job: these screens

{{routes}}

Requirements these screens show (read any other with kb_get):
{{requirements}}

## Rules

- Write each screen as `screens/<route>.html`: one element data-state="<state>" per state its plan entry lists, holding that state's full rendering (default first: a populated, realistic view), every other state `hidden`.
- Build from `styles.css`'s classes, so components look the same on every screen; a screen's own `<style>` adds only what this screen needs. Never edit `styles.css`: other sessions share it.
- Link to every route the entry lists in "links", with href="#/<route>" or a `data-route` control (a row, a card); link only to planned routes. Flows are clickable end to end: each dialog or sheet has its `data-open-dialog` button on the screen and a close or move-on control inside it.
- Forms show their validation: required fields, formats and limits from the spec, field-level errors with real copy (aria-invalid).
- Show each role what the spec says it sees (data-only-roles, data-hide-roles).
- Take every action label, toast, entity name and empty or error line from `APP_DATA.copy`; a word you need that it lacks follows its pattern.
- Preview every state of every screen above at its viewports with `prototype_preview` (6 views per call) and judge each view as its user would: does it lead with the screen's one job; is there one primary action; does any state read as empty or broken; is there a generated-page tell (identical cards for everything, an all-caps label above every heading, middle-dot meta, an accented headline word, "→" on links); does anything clip, crowd or misalign at the phone width (if the product has one). Then remove one decoration that does not serve the screen (never one the app's own screen has, on a copy). Fix, and re-preview what you changed; code refuses the answer if a view is missing. When your first preview also shows a reference screen (already stored), compare your views with it and match its app bar, tab bar, spacing rhythm and type. Then call `prototype_check` if it is listed and fix every reason it returns before you answer.
- Build what the requirements, the screen's plan entry and its tickets name, nothing else; a copy also keeps everything its screenshot shows. Anything beyond them, whether the brief asks for it (a new field, rule, role or flow the spec does not have) or you would add it (a chart, stat, summary, illustration, column, control, state or copy nothing names), goes in `flags.json`, one line each, instead of being built.
- Answer with one short sentence once the files are written. Write exactly the routes above.{{rejected}}

## Progress

People watch this task's card and Kip's pill. Call `progress_report` with `percent` and a short `note` (at most 80 characters, plain words) at these milestones only, then carry on without waiting: right after reading what these screens show (20, "requirements read"), after each screen file is written (rising evenly from 20 toward 50 by how many are done, "screen 2 of 5 written"), once every screen file is written (50, "screens written"), and last, when you start previewing (70, "previewing the screens"). Report each milestone the moment you reach it, never several at once later; never call it once your answer has begun, never more often, never with 100 (the end of the task says that), and skip it if the tool is not listed.
