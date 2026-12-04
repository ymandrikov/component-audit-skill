# Analysis Algorithms

Reference for implementing the deterministic static analyzer across frontend stacks. Markup comparison follows the `erb_dedup` approach (multi-level normalized subtree matching + wrapper families + draft extraction).

## 1. Parser Selection by Stack

Prefer the target project's own compiler/parser so syntax extensions and version quirks parse identically to production:

| Stack | Parser | Notes |
|---|---|---|
| React / Solid / Preact (TSX/JSX) | Target project's `typescript` compiler API | Gives full AST, source offsets, import resolution, and type-based prop counts. |
| Vue SFC | `@vue/compiler-sfc` + `@vue/compiler-dom` | Parse `<template>` for markup tree and `<script>` via TS/Babel for logic & imports. |
| Svelte | `svelte/compiler` (`parse`) | Walk `html` fragment for markup and `instance` script for state/handlers. |
| ERB / Rails templates | `herb` / `better_html` / `nokogiri` | Normalize ERB control blocks (`if`/`each`) into control nodes. |
| Angular templates | `@angular/compiler` | Parse component templates + TypeScript class metadata. |

Use a single normalized AST (`Node`) regardless of stack so every downstream algorithm stays identical.

## 2. Normalized Markup Tree

Convert each template/JSX root into a tree of `Node` objects with exact file byte/character offsets (`start`, `end`) and `parts: { key, start, end }[]` for every tag, class, attribute, and text token:

- **Node kinds:** `element` (HTML tag or component call), `control` (conditional/loop/fragment), `text`, `expression`.
- **Ignored attributes:** strip noise attributes via regex (e.g., `/^(id|style|ref|key|aria-.*)$/`).
- **Utility-class grouping (Tailwind / UnoCSS):** map utility classes into semantic groups (spacing, layout, typography, color, border, etc.) so `grouped` matching treats `p-2` and `p-4` as the same styling slot while keeping `exact` distinct.
- **Three canonical digests per node:**
  1. `exact` — tag/component name + exact sorted classes + exact attribute names/values + static text + children.
  2. `grouped` — tag/component name + utility-class groups + attribute names + normalized text/expression placeholders + children.
  3. `structure` — tag/component name + children structure only.

## 3. Five Audit Criteria

### A. Repeated Markup
1. **Subtree grouping:** group nodes by `exact`, then `grouped`, then `structure`.
   - Enforce `minOccurrences` (default `2`), `minNodes` (`5` for `exact`/`grouped`, `8` for `structure`).
   - Keep a looser-level group only if it merges nodes from more than one stricter-level digest (prevents duplicating an `exact` group at `grouped` and `structure`).
2. **Nesting:** sort groups largest-first; move a group under a parent group's `nested[]` when every occurrence lies inside an occurrence of the parent.
3. **Wrapper families:** find `element` nodes with `classes.size >= wrapperMinClasses` (default `4`) regardless of children:
   - Group exact `(tag, attributeKey, classes)` variants with `>= minOccurrences`.
   - Cluster variants with identical `tag` and `attributeKey` using union-find when Jaccard class similarity `>= wrapperFamilySimilarity` (default `0.6`).
   - Guard against chaining: if the class intersection across a union-find family drops below `wrapperMinClasses`, split the family back into its constituent variants.
   - Require `>= wrapperMinFiles` distinct files (default `3`).
   - Optionally split wrapper occurrences into `wrapper-children` nested subgroups by direct child structure.
4. **Ordering:** rank groups deterministically by a combined score of occurrences (capped per file, e.g. `occurrenceCapPerFile = 2`), subtree size, and distinct file count. Treat this strictly as display order, never as a quality score. Include all groups (no top-N truncation).
5. **Draft extraction:** align occurrences in a group to emit a draft template (`draft.jsx` or target syntax) and a list of varying slots (`parameters` with kind `value` | `classes` | `attribute` | `content`).

### B. Similar Components
- Filter components with markup size `>= componentMinNodes` (default `6`).
- Represent each component's markup as a multiset/bag of normalized node features (tag + class groups) and compute pairwise similarity (e.g., Dice/cosine/Jaccard on multisets).
- Keep pairs with similarity `>= componentSimilarity` (default `0.7`) and merge touching pairs into connected sets (`C01`, `C02`, ...).
- Sort sets and pairs deterministically by descending similarity, then component ID.

### C. Bypassed Shared Components
Use both signals together — hand-written markup often differs structurally from the shared component it replaces:
1. **Resemblance to existing components:** extract each component's outermost element(s) of its largest markup root (requiring `classes.size >= resemblanceMinClasses` and covering `>= resemblanceMinShare` of the component's nodes). Match against elements in other files (excluding already-listed similar component pairs) by same tag, shared class count `>= resemblanceMinClasses`, and Jaccard similarity `>= resemblanceSimilarity` (default `0.6`).
2. **Raw native elements:** flag `nativeTags` (default `['table', 'button', 'input']`) appearing outside `basePackages`.

### D. Unused Components
- Build a static import graph (including dynamic imports and re-exports) across all project files, including demo/story packages.
- Trace reachability from `entryPoints` without crossing into `demoPackages` → `application`.
- Trace reachability from `demoPackages` → `demos`.
- Classify each component:
  - `application` — reachable from app entry points.
  - `demos` — imported only by demo/story files.
  - `unused-code` — imported only by unreachable files.
  - `none` — never imported anywhere.

### E. Component Size & Complexity
Measure four metrics per component: `lines`, `elements` (markup nodes), `state` (state/reactive hooks, refs, signals, `data()`), and `parameters` (props/inputs). Compute the `sizePercentile` (default `0.9`, top 10%) threshold per metric across all analysed components and record `aboveLimit: SizeMeasure[]` on each component.

## 4. Shared Logic Comparison

For each repeated-markup group (spanning multiple components) and each similar-component set, compare the owning components' non-markup logic:
- **Shared state:** state/reactive hook names or store selectors used in `>= 2` components.
- **Shared calls:** API/helper/hook calls used in `>= 2` components.
- **Similar functions:** normalize handler/helper function bodies into token streams (ignoring local identifier names) and report pairs above `functionSimilarity` (default `0.7`) with at least `functionMinTokens` (default `20`).

## 5. Character-Level Match Spans (`Span[]`)

To highlight *only* what repeats inside each code snippet:
- Align matched subtrees in parallel (unwrapping transparent conditional wrappers when branches differ in length).
- At each aligned node, intersect `part.key` sets across all occurrences and collect `[start, end]` file offsets for the intersecting parts.
- Limit traversal depth by match type: `wrapper` → depth `0` (outer element only), `wrapper-children` → depth `1`, subtree matches → `Infinity`.
- Merge overlapping spans and spans separated only by whitespace (`joinSpans`).
