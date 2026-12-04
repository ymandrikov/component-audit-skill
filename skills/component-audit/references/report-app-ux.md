# Interactive Report App UX

Reference for building the offline single-file HTML report viewer.

## Stack & Packaging

- **UI kit:** React + Tailwind CSS + shadcn/ui (Sidebar, Table, Tabs, Command/Dialog, Switch, Badge, Tooltip).
- **Bundling:** Vite + `vite-plugin-singlefile` so the output is a single HTML file that opens via double-click (`file://`) with zero external assets or network requests.
- **Data loading:** parse `#report-data` once at startup; support a local dev fixture so the UI can be iterated with Vite HMR before running `npm run build`.

## Navigation & Pages

Use a collapsible left sidebar with section counts (and a subtle note on Overview/About that sections overlap and counts cannot be summed):

1. **Overview**
   - **Component map (treemap):** every component sized by line count and colored by a user-selectable metric (share of repeated lines, similarity to other components, unused status). Measure container width via `ResizeObserver` on first render so the map never paints at `0×0`.
   - **Package summary table:** rows per package/folder, columns per audit section; clicking any non-zero cell navigates to that section pre-filtered to the package.
2. **Repeated markup** (master-detail: scrollable list on left, detail pane on right)
   - Tabs: **All places** (default first tab, with match-span highlighting), **Compare** (two selected places diffed line-by-line with unchanged runs collapsed and an explicit red/green legend), **Draft** (extracted template + parameter table), **Shared logic** (when present).
   - Render nested subgroups inline or selectable beneath their parent group.
3. **Similar components** (master-detail)
   - Pair selector when a set has `> 2` components, line-by-line diff with collapsed identical lines, and **Shared logic** tab.
4. **Possible reuse** (master-detail)
   - Component's own code with highlighted matched outer spans alongside each resembling place in other files.
5. **Native elements**
   - Filterable by tag (`<button>`, `<table>`, `<input>`) and package, with inline code snippet and link to the owning component.
6. **Unused components**
   - Grouped separately by usage status (`none` vs `demos` vs `unused-code`), showing importers when any exist.
7. **All components**
   - Sortable, filterable table of all components with size metrics, `aboveLimit` badges (top 10%), repeated lines, and usage status.
8. **Component detail page** (`#/components/<id>?lines=a-b`)
   - Metadata (size metrics, package, importers), all findings referencing this component, and full syntax-highlighted source with all repeated spans overlaid.
   - Clicking line numbers or following a finding link marks the selected range at the gutter and scrolls it into view.
9. **About / Settings**
   - Prints `report.settings`, `sizeLimits`, `unparsedFiles`, and explicit reading caveats.

## Code Viewing & Global Highlight Toggle

- **Token + span overlay:** syntax-highlight each line into tokens, then split tokens at any `Span` mark boundary (`[start, end]`) so matched tags, classes, attributes, and text receive a soft highlight background while differing parts stay unhighlighted.
- **Global persisted toggle:** place a highlight switch above every code view that supports match spans (Repeated markup → All places, Possible reuse, Component page).
  - Default: enabled (`true`).
  - Persist in `localStorage` under a stable key, wrapped in `try/catch` so strict `file://` storage policies gracefully fall back to in-memory state for the session.
- **Copy path & deep links:** every code block header links to `#/components/<id>?lines=<start>-<end>` and provides a one-click copy of `file:line`.

## Ergonomics & State

- **URL hash routing:** encode section, selected item ID, active filters, and line range in `location.hash` so browser Back/Forward restores state and links stay valid under `file://`.
- **Keyboard shortcuts:** `⌘K` / `Ctrl+K` opens command-palette search across components and findings; `J` and `K` step through items in master-detail lists (ignoring keystrokes inside inputs).
- **Responsive + themes:** mobile header with sidebar drawer trigger that closes on route change; support both light and dark themes with accessible contrast for diff and match-highlight backgrounds.

## Browser Verification Checklist

Before delivering the report, serve it locally and check in a real browser:
- [ ] Desktop (~1440px) and mobile (~390px) layouts have no horizontal overflow or clipped panes.
- [ ] Light and dark themes both keep code, diff colors, and match highlights legible.
- [ ] Overview treemap renders immediately on initial load with readable tooltips.
- [ ] `⌘K` search finds components and groups; `J`/`K` moves selection and scrolls the active item into view.
- [ ] Hash navigation works with browser Back/Forward.
- [ ] Toggling match highlighting updates all views and survives page reload.
- [ ] Browser console has zero errors or failed network requests.
