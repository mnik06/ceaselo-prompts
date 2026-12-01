## Design rules

The prototype is the UI source of truth: it must look like the shipped product, and once approved the tickets are built to it and the real app's theme is generated from the same design system.

### Always

- **One design system, used everywhere.** Screens are built from the vocabulary's classes and the system's tokens; a screen's own `<style>` adds only what that screen needs, and on a vocabulary class it only places the component (margin, grid or flex placement, self alignment, order, width), never restyles it. Edges line up on one grid; spacing follows the system's scale.
- **Hierarchy through size, weight and space.** One `h1` per screen; a clear reading order; secondary text quieter (`--text-muted`), not a new colour.
- **AA contrast.** Body text and controls at least 4.5:1 against what is behind them, large text 3:1. The system's tokens are contrast-checked; keep to their pairings (`--accent-ink` on `--accent`, `--accent-text` on surfaces).
- **Visible focus.** Every interactive element is a real `<a href>`, `<button>`, form control or `<summary>`, never a clickable `div`.
- **Clickable end to end.** Screens and states are tied together the way the product ties them: every button, link, tab and list row leads somewhere. A row or card goes to its detail route (`href="#/<route>"`, or `data-route="<route>"` on an element that is not a link), a button opens the dialog or sheet it shows (`data-open-dialog`) and that dialog's Close or Cancel control closes it (`data-close-dialog`), an action shows the planned state it leads to (`data-show-state`: a row to the state with its drawer open, Create to its form state). When nothing planned is a control's result, link it to the closest planned screen; never leave a control that does nothing. Switches and checkboxes are real `<input>`s, tabs use `data-tabs`, text fields are real inputs, so each changes on screen. A save or submit control is a link or `data-show-state` back to the screen it returns to: it never adds or changes data on any screen, and no script changes `data.js` on save. Use these attributes, not a screen script: a script that throws leaves every click dead, and a preview never shows a click, so check by reading that each wired route, dialog id and state exists. A screen script that throws is refused: code holds you to a latest preview with no console error in the screens you wrote.
- **Review in rounds, at most 3 per view.** Preview, fix what you see, preview again; a view (a route, state and viewport) is previewed at most 3 times, and code refuses a 4th. After the third look, finish from what you saw.
- **44 px tap targets** for anything tappable on a mobile screen.
- **A mobile screen's header is only the kit's `.appbar`**, first in its state: an inline title is `.appbar` with `.appbar__title`, a large title is `.appbar.appbar--large` followed by `.large-title`.
- **Icons only from the sprite**: `<svg class="icon"><use href="#i-NAME"/></svg>` with a name from the icon list, never an icon drawn as inline SVG and never a name the list lacks.
- **One primary action per view**, worded as a verb plus object ("Send invoice", not "Submit").
- **Real domain copy and data.** Labels, help, errors and empty states use the product's own nouns and the brief's voice; sample data looks like the client's real records: full lists (15–25 rows) with varied lengths, edge values, every status, relative and absolute dates, totals that add up across screens.
- **Every state designed.** Each state the plan lists (empty, loading, error, partial, permission-limited, success) is a composed screen with its message and next step, never a blank region or a lone spinner. Forms show inline validation with specific error text, a busy button while saving, a confirmation for destructive actions.
- **Semantic structure.** Landmarks (`header`, `nav`, `main`, `aside`), labelled form controls, table headers, `aria-current` on the current nav item, `aria-label` on icon-only controls.
- **Colour never carries meaning alone**: pair it with a label or an icon.
- **A mobile product is designed for the phone first**: bottom navigation or clear back navigation, lists instead of wide tables, thumb-reachable primary actions.
- **Facts the spec does not give** (prices, fees, plan names, limits, policy text) are plausible sample values, never a new rule stated in copy; a rule a screen needs that the spec lacks goes in `flags.json`.
- **One locale**, the client's market from the spec, for numbers, currency, dates and addresses, on every screen and in `data.js`; every state in the brief's app language. Each added language is a `lang-<code>` state code lists on every screen: write it as the default state translated into that language, nothing else changed.
- **Motion only answers an action** (a sheet opening, a row added, a save confirmed), with the motion tokens (`--dur`, `--dur-fast`, `--ease`); every transition off under `prefers-reduced-motion`.
- **Running text within the measure** (`.measure`, `--measure`); figures in tables, stats and totals tabular (`.num`).
- **At the phone width a wide table becomes a `.list`** or keeps its 2–3 key columns, never a sideways scroll.
- **A chart only where a requirement asks for one**, drawn by the data's shape: a trend is a line (inline SVG on tokens), a comparison `.bars`, a part of a whole `.meter`; the accent marks the series the person acts on, the others muted. Data nobody asked to see as a chart is a table or a list, as the requirement words it.

### Never

- A colour, font, size, radius, shadow or spacing value that is not a `var(--…)` token; an `@font-face` or `@import`; an external URL, web font, remote image or CDN script.
- Emoji as icons or labels in buttons, links, nav items, tabs or headings.
- "Lorem ipsum", "Item 1", "John Doe", "Acme" or other filler.
- Entrance animations, or hover motion on every card.
- A logo, brand mark or photo-like illustration: the logo slot is code's.
- Names, companies or figures copied from the guide's examples.
- An element no requirement, plan entry or ticket names: a chart, stat, summary, figure, illustration, banner, badge, filter, column, action or state added to make a screen look complete.
- Fake charts made of boxes or characters: draw real proportions from the sample data (`.bars`, `.meter`, inline SVG on tokens), or show a table.
- A test-only page or element: a route for tests, debugging, mocks, fixtures, a sandbox or a storybook, or a test harness, debug panel or devtools element.
- Styling the prototype chrome (`[data-prototype-controls]`, any `.pk-*` class), or restyling a vocabulary class into a different component.
