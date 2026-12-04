# Analysis Algorithms

Reference for implementing the deterministic static analyzer across frontend stacks. Markup comparison follows the `erb_dedup` approach (multi-level normalized subtree matching + wrapper families + draft extraction).

## 1. Parsing

Choose a parser that meets three requirements. The project's own compiler usually does.

- It reads the project's syntax exactly as the production build does.
- It gives the start and end position of every tag, class, attribute, and piece of text in the original file. Line numbers alone are too coarse for highlighting.
- It keeps conditions and loops, so they can become nodes of the tree.

Store positions as JavaScript string indices, because the report app slices the source with them. Byte offsets drift after the first non-ASCII character, and positions inside a template block need the block's own offset added.

Convert every syntax to one normalized tree, so the algorithms below stay the same for any stack.

## 2. Normalized Markup Tree

Each template becomes a tree of nodes with `start`, `end`, and `parts: { key, start, end }[]` for every tag name, class, attribute, and text token.

- **Node kinds:** `element` (native tag), `component`, `control` (condition, loop, fragment), `text`, `expression`.
- **Component identity:** the file and export a component comes from. Two components named `Button` from different files are different.
- **Ignored attributes:** leave out noise such as `id`, `style`, `ref`, `key`, and `aria-*`.
- **Style tokens:** collect the classes of an element wherever the project writes them, including strings inside class helpers and templates.
- **Style groups:** map each token to the property it sets (padding, margin, background, font size), so `p-2` and `p-4` fall into one group while padding and margin stay apart. Keep variants such as `hover:` and `md:` as part of the group.
- **Styling without utility classes:** when one class name stands for a whole set of styles, compare the declarations behind it. If they are out of reach, skip the `grouped` and wrapper rules and say so in the caveats.

Each node gets three digests, from strictest to loosest. The contents of text, expressions, and attribute values never count, because copies usually differ exactly there. Only the kind of node does.

| Digest | Compares, together with the children |
|---|---|
| `exact` | identity, style tokens, attribute names, and whether each value (the class list included) is fixed or computed |
| `grouped` | identity, style groups |
| `structure` | identity alone; a block shown on a condition equals the same block shown always |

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
- Describe each component's markup as a multiset of features: every parent–child pair of nodes, and every element with its style groups.
- Compare two multisets with the Dice coefficient: `2 × shared / (size A + size B)`. The threshold below belongs to this formula; another coefficient needs its own threshold.
- Keep pairs with similarity `>= componentSimilarity` (default `0.7`) and merge touching pairs into connected sets (`C01`, `C02`, ...).
- Sort sets and pairs deterministically by descending similarity, then component ID.

### C. Bypassed Shared Components
Use both signals together — hand-written markup often differs structurally from the shared component it replaces:
1. **Resemblance to existing components:** extract each component's outermost element(s) of its largest markup root (requiring `classes.size >= resemblanceMinClasses` and covering `>= resemblanceMinShare` of the component's nodes). Match against elements in other files (excluding already-listed similar component pairs) by same tag, shared class count `>= resemblanceMinClasses`, and Jaccard similarity `>= resemblanceSimilarity` (default `0.6`).
2. **Raw native elements:** flag `nativeTags` (default `['table', 'button', 'input']`) appearing outside `basePackages`.

### D. Unused Components
Usage belongs to a component, not to its file: one file can export both used and unused components.

1. Build an import graph across all project files, including demos. Count dynamic imports and re-exports.
2. Find the files reachable from `entryPoints` without passing through demos, and the files reachable from demos.
3. For each component, list the files that import that particular export, or the whole module.
4. Take the first status that fits:
   - `application` — an importer is reachable from an entry point, or the component is an entry point itself.
   - `demos` — an importer is reachable from demos.
   - `unused-code` — it has importers, and none of them is reachable.
   - `none` — nothing imports it.

### E. Component Size & Complexity
Measure four metrics per component: `lines`, `elements` (markup nodes), `state` (state/reactive hooks, refs, signals, `data()`), and `parameters` (props/inputs). Compute the `sizePercentile` (default `0.9`, top 10%) threshold per metric across all analysed components and record `aboveLimit: SizeMeasure[]` on each component.

## 4. Shared Logic Comparison

For each repeated-markup group (spanning multiple components) and each similar-component set, compare the owning components' non-markup logic:
- **Shared state:** state/reactive hook names or store selectors used in `>= 2` components.
- **Shared calls:** API/helper/hook calls used in `>= 2` components.
- **Similar functions:** compare pairs of neighbouring tokens with the same Dice coefficient, ignoring comments and the contents of strings, and report functions above `functionSimilarity` (default `0.7`) with at least `functionMinTokens` (default `20`).

## 5. Character-Level Match Spans (`Span[]`)

To highlight *only* what repeats inside each code snippet:
- Align matched subtrees in parallel (unwrapping transparent conditional wrappers when branches differ in length).
- At each aligned node, intersect `part.key` sets across all occurrences and collect `[start, end]` file offsets for the intersecting parts.
- Limit traversal depth by match type: `wrapper` → depth `0` (outer element only), `wrapper-children` → depth `1`, subtree matches → `Infinity`.
- Merge overlapping spans and spans separated only by whitespace (`joinSpans`).
