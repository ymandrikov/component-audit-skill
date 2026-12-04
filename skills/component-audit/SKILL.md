---
name: component-audit
description: >-
  Run a deterministic frontend component extraction audit and build an offline
  single-file interactive HTML + JSON report. Use when auditing how well UI
  components are extracted, detecting repeated markup, near-duplicate
  components, bypassed shared components, or unused/oversized components in any
  frontend codebase (React/TSX, Vue, Svelte, ERB, Angular, etc.).
---

# Component Audit

Build an isolated, deterministic static analyzer and a self-contained single-file HTML report that exposes component extraction data across a frontend codebase.

## Core Principles

- **Data-only, evidence-first.** Present counts, code, diffs, shared logic, and explicit thresholds. Omit scores, grades, severity labels, and recommendations — the human reviewer draws conclusions.
- **Deterministic and isolated.** Keep the analyzer outside the target repository. Run purely statically (no LLM, no network calls) and leave the target codebase untouched. Repeated runs on unchanged code produce byte-identical JSON.
- **Explicit config and honest caveats.** Put every threshold, exclusion, and entry point in a single config file and print it in the report. Flag oversized components by relative project percentile (default: top 10%) rather than arbitrary fixed numbers.

## Workflow

### 1. Scout and Scope

Inspect the target repository before writing any analyzer code:

1. Identify the frontend stack, template/component syntax, styling system (e.g., Tailwind utility classes vs CSS modules), and package/folder layout.
2. Measure file counts and locate noise sources: demos, stories, tests, generated files, icon/logo wrappers.
3. Locate base UI packages/folders (where raw `<button>`, `<input>`, `<table>` are expected) and application entry points (for reachability/usage tracing).
4. Resolve open forks with the user in one concise pass before building:
   - **Audience & purpose:** one-off audit report vs reusable team tool.
   - **Active criteria:** repeated markup, similar components, bypassed shared components (resemblance + native tags), unused components (unimported vs demo/story-only), size/complexity.
   - **Shared logic:** show matching state/handlers/calls inside markup-matched groups (default) vs markup-only.
   - **Inclusions/exclusions:** confirm excluded folders/packages, base UI packages, and entry points.
   - **Output location & language:** folder outside the target repo (e.g., `../component-audit`), report language (default: English if shared with an engineering team).

**Done when:** the target stack/parser, included/excluded paths, base UI packages, entry points, active criteria, and external tool path are agreed with the user.

### 2. Build the Deterministic Analyzer

Create the tool outside the target repository with a single `config` module holding all thresholds and lists, and output both `<name>.json` and `<name>.html`.

- Read [`references/analysis-algorithms.md`](references/analysis-algorithms.md) for stack-specific parser selection, the normalized markup tree, all five audit criteria, shared-logic comparison, and character-level match span extraction.
- Read [`references/report-schema.md`](references/report-schema.md) for the `ReportData` contract shared between the analyzer and the report app.

Requirements:
- Record every file that fails to parse in `unparsedFiles` rather than silently skipping or crashing.
- Compute character-offset `Span[]` arrays for matching tokens (tags, classes, attributes, text) so the report highlights only what actually repeats.
- Write unit tests covering matching levels, wrapper splitting, span extraction, and usage tracing.

**Done when:** the analyzer runs cleanly on the target repo, unit tests and type checks pass, and two consecutive runs produce byte-identical JSON.

### 3. Build the Self-Contained Report App

Build the report viewer as an offline single-file HTML web app (React + Vite + shadcn/ui + `vite-plugin-singlefile`, or equivalent) that opens directly from disk via `file://` with zero network requests.

- Read [`references/report-app-ux.md`](references/report-app-ux.md) for the layout, treemap overview, master-detail views, diff viewer, global persisted highlight toggle, keyboard navigation, and URL hash state.
- Inject `{ report, sources }` into the built HTML via `<script type="application/json" id="report-data">` escaping `<` as `\u003c` (see [`references/report-schema.md`](references/report-schema.md)).

**Done when:** the app builds to a single HTML file, the CLI embeds the real project data into it without errors, and every active audit section renders from `ReportData`.

### 4. Verify in Browser and Deliver

Serve the generated HTML locally (e.g., a temporary static server) and inspect it in a real browser before handing it off:

- Desktop and mobile viewports; light and dark themes.
- Overview treemap renders on first paint with non-zero dimensions; package table links filter target sections.
- `⌘K` search, `J`/`K` list navigation, and browser Back/Forward via URL hash state.
- Global match-highlight toggle updates views across sections and persists across page reload.
- Zero console or runtime errors.

Stop the temporary server when verification finishes.

Deliver to the user:
1. Paths to the generated HTML and JSON reports and the command to regenerate them.
2. Summary counts per section (explicitly noting that sections overlap and counts cannot be summed).
3. **Mandatory caveats** tailored to what you observed in this codebase:
   - Automated findings are unverified and may contain coincidental matches.
   - Sections overlap (the same pattern can appear in both repeated markup and similar components).
   - The HTML report embeds full source code of all analysed files (flag before sharing externally).
   - Stack-specific false positives discovered during scouting (e.g., routed demo pages marked demo-only, shared config prop types inflating parameter counts, packages published for external consumers).

**Done when:** browser checks pass on both viewports and themes, the temporary server is stopped, the target repo has zero modified files, and the user has the report paths, counts, and caveats.
