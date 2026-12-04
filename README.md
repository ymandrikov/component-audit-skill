# component-audit-skill

An agent skill for running deterministic frontend component extraction audits and generating offline, single-file interactive HTML + JSON reports.

## Install

```bash
npx skills add ymandrikov/component-audit-skill
```

## What the Skill Covers

1. **Scout & Scope** — inspect the target codebase (React/TSX, Vue, Svelte, ERB, Angular, etc.), locate noise (demos, tests, icons, logos), base UI packages, and entry points, and agree on scope before writing code.
2. **Deterministic Static Analyzer** — lives outside the target repository, runs without LLMs or network access, produces reproducible JSON + character-level match spans (`Span[]`) across five criteria:
   - Repeated markup (3 strictness levels + wrapper families + draft extraction)
   - Similar components (pairwise markup similarity + diffs)
   - Bypassed shared components (resemblance to existing components + raw native tags)
   - Unused components (application-reachable vs demo-only vs unimported)
   - Component size & complexity (relative top-10% thresholds)
   - Shared logic comparison attached to repeated-markup and similar-component groups
3. **Self-Contained Report App** — React + Vite + shadcn/ui + `vite-plugin-singlefile` SPA with an overview treemap, package summary table, master-detail code views, diffs, `⌘K` search, `J`/`K` navigation, URL hash routing, and a global persisted match-highlight toggle.
4. **Browser Verification & Delivery** — verify desktop/mobile viewports, light/dark themes, keyboard navigation, and persistence in a real browser, then deliver report paths, counts, and honest caveats.

## Structure

```text
skills/component-audit/
├── SKILL.md
└── references/
    ├── analysis-algorithms.md
    ├── report-schema.md
    └── report-app-ux.md
```
