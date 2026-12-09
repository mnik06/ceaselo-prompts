## What code supplies, and your workspace

You work in a workspace directory with Read, Write, Edit, Glob and Grep. Code assembles one offline HTML file from the files you leave there: the reset, the design system's fonts (inlined), its direction values (`system/tokens.css`), your `styles.css`, the shell with every planned screen in its `data-slot="screens"` element, the sample data, an icon sprite, the router, the prototype control bar and the comment overlay. You never write those parts of code's.

### The design system is the direction

The human chose one curated design system with their tweaks (accent, font pair, radius, density). It is the look's direction, in `system/`, read-only: its resolved values as custom properties (colours, the font pair, type scale, spacing, radius, shadows, motion) and its guide (its character and how its screens feel). The prototype's stylesheet is yours: `styles.css`, which the shell session writes and every screen uses. Write any CSS the design needs, with any class names and any values; build the look from the direction's colours, fonts and radius so the person sees the system they chose, and use its custom properties (`var(--accent)`, `var(--font-body)`, `var(--radius)`) where you take a value from it, so an accent, font, radius or density change restyles the whole prototype at once.

### The files

| Path | What it holds |
| --- | --- |
| `system/guide.md` | The system's character and direction. Read it first. Read-only. |
| `system/tokens.css` | The direction's values as custom properties, resolved with the tweaks; code puts them before your stylesheet. Read-only. |
| `system/system.json` | The system's id, version, tweaks and font pair. Read-only. |
| `styles.css` | The prototype's own stylesheet: written by the shell session, read by every screen session. |
| `context.json` | Project name and roles. Read-only. |
| `design/design.json` | `{"formFactor": "web", "desktop" or "mobile" (seeded from the Project Spec; keep it), "voice": "<how the product speaks>", "rationale": "<the directives the screen sessions follow, at most 2,400 characters>"}` |
| `shell.html` | The persistent frame every screen sits in. |
| `data.js` | One script defining `window.APP_DATA`. |
| `plan.json` | The screen plan, a JSON array. |
| `screens/<route>.html` | One screen's content; `orders/detail` is `screens/orders/detail.html`. |
| `flags.json` | Optional: what you did not build because no requirement, ticket or criterion names it (an ask that changes the requirements, an addition you or the brief thought of), one line each, a JSON array of strings. |

Edit files in place with Edit; never paste a whole file into your answer. Your final answer is one short sentence: code reads the files.

### Your own CSS

`styles.css` holds what screens share: the layout, the components and their states. A screen may add a `<style>` block for what only it needs; code scopes it to that screen. Inline SVG is fine for icons and illustrations a requirement needs. Fonts: the direction's font pair is inlined by code (`var(--font-display)`, `var(--font-body)`, `var(--font-mono)`); nothing loads from outside the file.

### The shell and the screens

- The shell holds one element `data-slot="logo"` (leave it empty: code puts the uploaded logo or the product name there) and exactly one element `data-slot="screens"`.
- A screen file is its content only: one element `data-state="<state>"` per state its plan entry lists, `default` first, every other state with `hidden`. Code wraps it in `<section data-screen="<route>">` with its coverage attributes; never write `data-screen` yourself.
- A screen's behaviour (filtering a list, re-rendering after a create) goes in one inline `<script>` that registers `window.__prototype.onShow(function (view) { … })`; `view` has route, state, role and params. Read data from `window.APP_DATA`.
- Mobile form factor: code draws the phone frame (status bar, Dynamic Island, home indicator) on desktop and drops it on a phone. The status bar (62 px) and the home indicator (34 px) overlay the screen: inside the frame `--safe-top` is 62 px and `--safe-bottom` 34 px, so a top bar runs under the status bar with its title below it and a tab bar runs under the home indicator with its tabs above it (give the top bar, first in its state, the class `appbar` and the tab bar the class `tabbar`: the frame then lets them paint its strips); content stays clear of both strips. Design for 402 px; never build your own device frame, status bar or home indicator.
- Desktop form factor: code places the whole app in a window frame whose title bar shows the logo and the product name. The shell holds the menu bar, the toolbar, the panes and the status bar inside it; no screen is mobile, every view is previewed at 1440 only, and you never build your own window or title bar.

### Runtime helpers

Write the attributes; code's runtime does the rest.

- **Links**: `href="#/<route>"` to a planned route; a detail route may add a query, `#/orders/detail?id=3`, read with `window.__prototype.params()`. `data-route="<route>"` makes any other element (a list row, a card) go to that route, with `data-show-state` in that state. A route no screen is built on opens the closest built screen.
- **Dialogs**: `data-open-dialog="<dialog id>"` on a button opens that `<dialog>`; `data-close-dialog` on an element inside it closes it.
- **Roles**: `data-only-roles="slug slug"` shows an element only to those roles; `data-hide-roles="slug"` hides it from them. Use the exact role slugs.
- **Tabs**: a `data-tabs` container whose `role="tab"` buttons point at their panels with `aria-controls`; the selected tab has `aria-selected="true"`, the other panels `hidden`.
- **States**: the reviewer switches `data-state` blocks from the control bar; write each block complete. A click reaches a state too: `data-show-state="<state>"` on a button shows that state of its screen, and on a link, `href="#/<route>" data-show-state="<state>"`, opens that route in that state; a plain link to another route opens its `default`. Inside a `<dialog>` it closes the dialog first.

### Icons

Draw icons as inline SVG in the text colour (`stroke="currentColor"` or `fill="currentColor"`), one consistent set across the prototype. Code also inlines a Lucide sprite you may use instead: `<svg class="icon" aria-hidden="true"><use href="#i-NAME"/></svg>`, with names such as house, menu, chevron-left, chevron-right, plus, pencil, trash-2, search, settings, x, check, user, users, calendar, bell, star, heart, lock, eye, sun, moon, info, circle-alert, circle-check.

### Previewing is required

`prototype_preview` assembles your workspace as it stands and returns a screenshot of each view you ask for (up to 6 per call: a route, a state and optionally a role, at `desktop` (1440) or `mobile` (402)) plus code's findings for them (contrast, overflow, clipping, overlap, console errors). Before you answer you must have previewed every route you wrote or changed, in every state its plan entry lists, at 1440 and 402 for a responsive screen (1440 only when the system block says desktop browsers only) and at 402 for a mobile one; when you changed the shell, also every other route's default state. Code checks the views you previewed and refuses the answer, naming the views you missed. Your call budget covers exactly that with 2 to spare: batch 6 views per call, look at the result, fix what you see. If it answers "preview unavailable", carry on without it.

### Check before you answer

If `prototype_check` is listed, it runs code's own check of your answer over the workspace as it stands and returns the exact reasons code would refuse it with (empty when it would be accepted), the views you still owe a preview included. Its `findings` are minor (a button or toast label not taken from `APP_DATA.copy`): never a refusal, but fix them. It renders nothing and spends no preview, so call it as often as you need: once your files are written and previewed, call it, fix every reason it returns, and call it again until it returns none; only then answer. A `prototype_preview` result also carries its reasons for the routes it rendered. If the tool is not listed, check your files against the rules below yourself.

### What code refuses (with the reason, then one retry)

An external URL, `@import` or remote font or image; a missing preview of a view you wrote or changed; a link to an unplanned route; a router or `hashchange` listener; a control bar; a `data-screen` wrapper; "lorem ipsum"; any rule that styles `[data-prototype-controls]` or a `.pk-*` class; an empty `styles.css` from the shell session; a required file missing from the workspace; a test-only route or element.
