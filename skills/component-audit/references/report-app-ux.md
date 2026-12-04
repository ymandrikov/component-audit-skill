# Interactive Report App UX

Reference for building the offline single-file HTML report viewer.

## Stack & Packaging

- **UI kit:** React + Tailwind CSS + shadcn/ui (Sidebar, Table, Tabs, Command/Dialog, Switch, Badge, Tooltip).
- **Bundling:** Vite + `vite-plugin-singlefile` so the output is a single HTML file that opens via double-click (`file://`) with zero external assets or network requests.
- **Data loading:** parse `#report-data` once at startup; support a local dev fixture so the UI can be iterated with Vite HMR before running `npm run build`.

## Visual Style

Keep this look in every report, whatever the audited project uses. The interface is neutral. Apart from syntax highlighting, **color always carries data**:

| Color | Meaning |
|---|---|
| Blue | Amount on the component map, and repeated code |
| Red and green | Differences between two pieces of code |
| Yellow | Largest 10% in the size table, and the selected line numbers |

**Base:** shadcn/ui, style `radix-nova`, base color `neutral`, lucide icons. Geist for text and Geist Mono for code, tags, and paths, both embedded in the file. The theme follows the system, so point shadcn's `dark` variant at `prefers-color-scheme`. Separate areas with thin borders and space; cards and shadows stay out.

**Layout:** a 16rem sidebar, a 22rem list, and the detail pane take the full window height and scroll separately. Below 1024px the list and the detail pane show one at a time. Content is at most 80rem wide, with 1.5rem of padding.

**Type:** 24px semibold for the overview title, 20px for a detail title, 18px for a section title, 14px for text, 12px in gray for secondary details. Code is 13px with a 20px line height. Numbers are tabular.

**List items:** component names in medium weight on the first line, with the count or percentage in gray on the right. The second line is small and gray: the tag and the type of match.

**Code blocks:** a rounded border and a light header with the path, an optional note, and a copy button. Line numbers are gray. Long lines wrap, and the snippet drops the indentation it had in its file.

**Component map:** one box per component, grouped under package names, with 2px gaps. Labels use `--on-low` on scale steps 0–3 and `--on-high` on steps 4–5. The legend is below, and a segmented switch above it chooses what the color shows.

**Wording:** short and plain. Name the types of match by what they mean: "Same markup", "Same kinds of classes", "Same structure", "Same wrapper", "Same wrapper and children".

Add these colors to the shadcn theme:

```css
:root {
  color-scheme: light dark;

  /* Share of something, from none to all. */
  --scale-0: light-dark(#eceef1, #2a2d32);
  --scale-1: light-dark(#cce3fd, #0e3d7e);
  --scale-2: light-dark(#9dc8f7, #1757ac);
  --scale-3: light-dark(#6aabf1, #2370cd);
  --scale-4: light-dark(#2370cd, #6aabf1);
  --scale-5: light-dark(#0f4a96, #b6d5f8);
  --on-low: light-dark(#14181d, #fff);
  --on-high: light-dark(#fff, #0b1626);

  --removed: light-dark(#fdeceb, #3a1d1c);
  --removed-strong: light-dark(#f8c4c0, #7a2f2b);
  --added: light-dark(#e7f6ea, #16311d);
  --added-strong: light-dark(#b0e3bb, #25653a);
  --repeated: light-dark(#d3e6fd, #173a6b);
  --marked: light-dark(#fff3cf, #43360f);
}

.code .comment { color: light-dark(#6a737d, #8b949e); }
.code .string, .code .attr-value { color: light-dark(#0a6b3d, #8ddb9c); }
.code .keyword, .code .boolean, .code .number { color: light-dark(#a3268c, #f0a3dc); }
.code .tag, .code .class-name { color: light-dark(#1b5fb8, #8cc2ff); }
.code .attr-name, .code .function { color: light-dark(#8a4b08, #f2bd7c); }
.code .attr-value .punctuation, .code .punctuation, .code .operator { color: light-dark(#59636e, #a3adb8); }
```

## Navigation & Pages

Use a collapsible left sidebar with section counts (and a subtle note on Overview/About that sections overlap and counts cannot be summed):

1. **Overview**
   - **Component map (treemap):** every component sized by line count and colored by a user-selectable metric (share of repeated lines, similarity to other components, unused status). Measure the container synchronously before the first paint, then follow its size with `ResizeObserver`. The observer alone fires late in a background tab and leaves the map empty.
   - **Package summary table:** rows per package/folder, columns per audit section; clicking any non-zero cell navigates to that section pre-filtered to the package.
2. **Repeated markup** (master-detail: scrollable list on left, detail pane on right)
   - Tabs: **All places** (default first tab, with match-span highlighting), **Compare** (two selected places diffed line-by-line with unchanged runs collapsed and an explicit red/green legend), **Common template** (with a table of its parameters), **Shared logic**, **Smaller matches** (nested groups, when present). The chosen tab stays open while moving through the list.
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
