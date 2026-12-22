## Design rules

The prototype is the UI source of truth: it must look like the shipped product, and once approved the tickets are built to it. Design it as the product's own kind of product wants (a business tool, a consumer app, a game): the look, art, motion and interaction are yours to decide.

### Always

- **AA contrast.** Text and controls at least 4.5:1 against what is behind them, large text 3:1.
- **Clickable end to end.** Screens and states are tied together the way the product ties them. Moving between screens, dialogs and planned states uses the kit's attributes: a route (`href="#/<route>"`, or `data-route="<route>"` on an element that is not a link), a dialog or sheet (`data-open-dialog`, closed by `data-close-dialog`), a planned state (`data-show-state`). Everything inside a screen (a game scene on a `<canvas>`, a drag, a counter, a list filter, a purchase that spends coins) is the screen's script, holding its state in memory; no script changes `data.js`. A screen script that throws is refused: code holds you to a latest preview with no console error in the screens you wrote.
- **Code refuses a prototype a person cannot click through.** A navigation item (inside `<nav>`) named after a planned screen needs its `href="#/<route>"` or `data-route`. Every planned screen is reached by clicks from the first planned screen, the one the prototype opens on: through the shell's navigation or a chain of plan `links`, each written in its screen as a link or a `data-route` control. Every `<dialog>` (dialog, sheet, modal) has an id, a `data-open-dialog="<its id>"` control in the same file (the shell or the screen it sits in) and, inside it, a control that closes it: `data-close-dialog`, a `<form method="dialog">`, or a confirm that moves on with `data-route` or `data-show-state` (a plain `href` link leaves the dialog open). A control that does nothing is allowed.
- **Review in rounds, at most 3 per view.** Preview, fix what you see, preview again; a view (a route, state and viewport) is previewed at most 3 times, and code refuses a 4th. After the third look, finish from what you saw.
- **Real domain copy and data.** Labels, help, errors and empty states use the product's own nouns and the brief's voice; sample data looks like the client's real records.
- **Facts the spec does not give** (prices, fees, plan names, limits, policy text) are plausible sample values, never a new rule stated in copy; a rule a screen needs that the spec lacks goes in `flags.json`.
- **One locale**, the client's market from the spec, for numbers, currency, dates and addresses, on every screen and in `data.js`; every state in the brief's app language. Each added language is a `lang-<code>` state code lists on every screen: write it as the default state translated into that language, nothing else changed.

### Never

- An `@import`, an external URL, a web font loaded from outside the file, a remote image or a CDN script: the prototype is one offline file. Art, sprites and sounds are drawn or generated inside it (SVG, canvas, CSS, Web Audio) or are files in `assets/`.
- "Lorem ipsum", "Item 1", "John Doe", "Acme" or other filler.
- The logo in the logo slot: code fills it.
- Names, companies or figures copied from the guide's examples.
- A test-only page or element: a route for tests, debugging, mocks, fixtures, a sandbox or a storybook, or a test harness, debug panel or devtools element.
- Styling the prototype chrome (`[data-prototype-controls]`, any `.pk-*` class).
