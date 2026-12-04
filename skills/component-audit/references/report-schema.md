# Report Schema & Single-File Embedding

Keep the schema file runtime-agnostic (zero Node imports) so both the analyzer and the browser report app import the same types.

## Core Types

```ts
export type Match = 'exact' | 'grouped' | 'structure' | 'wrapper' | 'wrapper-children';
export type Usage = 'application' | 'demos' | 'unused-code' | 'none';
export type SizeMeasure = 'lines' | 'elements' | 'state' | 'parameters';

export type Range = { file: string; line: number; endLine: number };
export type Place = Range & { component: string }; // component ID from Report.components
export type Span = [start: number, end: number];   // JavaScript string indices in the file
export type MatchedPlace = Place & { repeated: Span[] };

export type DraftParameter = {
  name: string;
  kind: 'value' | 'classes' | 'attribute' | 'content';
  detail: string;
};

export type LogicReport = {
  components: string[];
  state: { name: string; components: number }[];
  calls: { name: string; components: number }[];
  functions: { a: Range & { name: string }; b: Range & { name: string }; similarity: number }[];
};

export type GroupReport = {
  id: string;                 // e.g. G001, nested: G001.1
  match: Match;
  order: number;              // display ordering only, not a quality score
  nodes: number;
  places: MatchedPlace[];
  draft: { jsx: string; parameters: DraftParameter[] };
  sharedLogic?: LogicReport;
  nested: GroupReport[];
};

export type DiffLine = { type: 'same' | 'removed' | 'added'; text: string };

export type SimilarReport = {
  id: string;                 // e.g. C01
  components: string[];
  pairs: { a: string; b: string; similarity: number; diff?: DiffLine[] }[];
  sharedLogic?: LogicReport;
};

export type ComponentReport = Range & {
  id: string;                 // stable unique ID, e.g. "path/to/File.tsx#Button"
  name: string;
  package: string;            // package or top-level folder name
  ownsFile: boolean;
  lines: number;
  elements: number;
  state: number;
  parameters: number;
  routePage: boolean;
  aboveLimit: SizeMeasure[];  // metrics >= sizeLimits[metric]
  usage: Usage;
  importedBy: string[];
  repeatedLines: number;      // unique lines in non-wrapper repeated groups
};

export type Report = {
  project: string;
  settings: Record<string, unknown>; // serialized config printed in About/Settings
  analysedFiles: number;
  unparsedFiles: { file: string; errors: string[] }[];
  components: ComponentReport[];
  sizeLimits: Record<SizeMeasure, number>;
  repeatedMarkup: GroupReport[];
  similarComponents: SimilarReport[];
  resemblingMarkup: {
    component: string;
    repeated: Span[];
    places: (MatchedPlace & { similarity: number })[];
  }[];
  nativeElements: (Place & { tag: string })[];
};

export type ReportData = {
  report: Report;
  sources: Record<string, string>; // full text of every analysed file
};
```

## Single-File HTML Data Injection

1. In the report app's `index.html`, include an empty JSON script placeholder:
   ```html
   <script type="application/json" id="report-data"></script>
   ```
2. Build the app with `vite-plugin-singlefile` so all JS and CSS inline into `app/dist/index.html`.
3. In the CLI, inject `ReportData` into the placeholder, escaping `<` to prevent `</script>` breakout, and omitting precomputed diffs if the app computes them on the fly:
   ```ts
   const PLACEHOLDER = /(<script type="application\/json" id="report-data">)(<\/script>)/;

   export function renderHtml(template: string, data: ReportData): string {
     if (!PLACEHOLDER.test(template)) {
       throw new Error('Report template missing #report-data placeholder. Rebuild the app first.');
     }
     const json = JSON.stringify(data, (k, v) => (k === 'diff' ? undefined : v))
       .replace(/</g, '\\u003c');
     return template.replace(PLACEHOLDER, (_, open, close) => open + json + close);
   }
   ```
4. Write `report` alone (pretty-printed, deterministic key/item ordering) to `<name>.json` and the injected HTML to `<name>.html`.
