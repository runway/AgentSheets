---
name: build-visualizations
description: Use when building or reviewing Canvas charts, simulations or interactive apps.
---

# Build visualizations

Canvas blocks are interactive React visuals bound to live model datasets (`[[build-model]]` owns native tables). Build a focused simulator for a focused decision, or end a full model build with a system-wide simulator of the primary outcome over time and top levers.

## Design principles

- Keep app-page prose to 1-2 lines. Reports include only requested figures, narrative, sources, qualifications, or methods (report-skill layouts count as requested).
- Keep unrequested notes (coverage, tie-out status, estimate disclaimers, preview scope, change logs, footnotes, provenance) in chat or step reports. Show only saved/preview/estimated labels or unresolved-item flags on the page.
- When asked to remove unrequested notes, move them to chat, strip that kind across the page and future edits, and list removed kinds in delegated briefs. Apply the stated removal scope to requested report content.
- Use the user's metric definition. If data cannot support it, rename or defer and explain in chat.
- Put primary controls and their financial consequence in the opening view, using business objects as controls (drag events along time, segment boundaries for allocations, endpoints for growth).
- Selecting a mark opens inline numeric/keyboard entry with exact currency, unit, and precision. Avoid separate form panels and redundant KPI strips.
- Show one path labeled saved + preview at rest. Once adjusted, keep the saved baseline beside preview and label key shifts (cash troughs, threshold crossings).
- Compute live preview in local JS with history fixed. Gestures change preview only (`Reset` restores baseline). Write model data only via modeling tools under user intent.
- Use injected theme tokens, typography roles, tabular numerals, and `formatValue`/`formatCompactValue`.
- Encode quantity by position/length, identity by hue (1 hue per meaning), and magnitude by lightness paired with position/shape/dash/label.
- Color deltas by business favorability (not sign), show zero as `"No change"`, use round ticks, and lock axis scales while dragging.

## Full-business simulator layout

Order the opening view top to bottom:

1. One-sentence live headline stating the business question and outcome in company terms (optional inline draggable inputs).
2. Primary outcome chart over time with saved baseline, milestones, and labeled threshold crossings (such as min cash).
3. Top revenue, cost, and funding levers beside or beneath on a shared axis with a small sensitivity curve showing current value and threshold crossing.
4. Lower-priority supporting detail below the fold.

## Components, controls, and host events

Inspect target components and templates via `inspect_canvas_library` (`read`) first.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Component | Use |
| --- | --- |
| `Timeline`, `DecisionTimeline` | Schedules |
| `EditableChart` | Draggable points/bars |
| `BusinessDriver` | Amounts |
| `EditableAllocation` | Fixed-total splits |
| `InteractiveFunnel` | Conversions |
| `Chart` | Comparisons |

- Combine with HTML/SVG when one geometry must unify controls and outcomes.
- List `kind: "template"` in `inspect_canvas_library`, read a match, and bind to real datasets.
- Define helpers outside `Block` and pass props (`create` rejects inner definitions except on `source_template`).
- Use native `<button>` (`data-variant="accent" | "ghost" | "destructive"`), `<input>`, `<select>`, `<fieldset>` radios (`data-variant="segmented"`), `<input type="checkbox" role="switch">`, `<input type="range">` + `<output>`, `<textarea>`, `<input type="file">` (local `File.text()`/`arrayBuffer()`).
- Emit `navigate` on click (never `<a href>`) with a tool URL, `runway:` ref, or page path.
- Emit `download` on click with a `runway-file-` ref (file owner only).
- Add stable `data-guide-anchor="<id>"` on controls/outcomes (`data-guide-reveals="id1 id2"` + `aria-expanded` on reveals).
- Add unique, stable `data-comment-id` keyed by record ID on meaningful sections/cards/items (never array index, preserve across edits, never reuse for unrelated content).
- In page Canvas blocks (not saved emails or forms), add block-unique `editable="<name>"` on `Text` with literal source text for headings, titles, and short prose: `<Text variant="heading" editable="headline">Revenue overview</Text>`. Page editors click or tap to save wording into source.
- When someone asks to reword text themselves, mark it editable and tell them to click it.
- For Ari chat buttons, add `data-ari-action` and call `emit({ type: 'startAriChat', message }, event)` synchronously in `onClick`. The person clicking sends `message` verbatim. Their personal skills can override workspace skills of the same name.
- State the business action and current inputs so the request stands alone. Mention only known built-in or workspace skills and guides, state their scope and make them optional. Never paste its instructions.

## Dataset and chart binding

Declare only datasets the block uses (every `data.<name>` evaluates before render).

- For time-series, put variables/breakdowns in `layout.rows` and `Date` in `layout.columns`. `dataset.rows` holds periods (`xKey: "date"`), and `dataset.series` holds `{ key, label, variable, segments }`. Swap rows and columns if `dataset_evidence` has `period_count: 0` with dates in `series_names`.
- For record lists, put fields in `layout.rows` (`useAs: "VARIABLE"` for mapped dimensions) and the source-grain record-ID dimension in `layout.columns` with `NO_GRANULARITY` (verify coarser keys do not collapse rows). Each `dataset.rows` entry is one record (`date` = label, `row[entry.key]` = value).
- Download as Excel includes a values sheet per saved Canvas dataset the page can show that reader, matching its declared row/column layout.
- When a block lets readers pick periods, emit `shownWindows` on first render and pick changes (for example, in a `React.useEffect` on the picked period) so exported period columns keep only those periods. List time entries before variables on columns to order sheets period by period.
- Restrict sensitive rows via dataset `include` (code filters hide display only).
- Never stack unsegmented parents (`segments: []`) with segmented children.
- Share axes only across comparable units/scales.

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| Chart type | Binding |
| --- | --- |
| Line, bar, area | `xKey: "date"` |
| Pie, donut | Slice one row |
| Waterfall | Signed deltas + `totals` |

Check `dataset.error` before rendering:

```jsx
function Block({ data }) {
  const ds = data.revenue || { rows: [], series: [] };
  if (ds.error) return <Text variant="soft">{ds.error}</Text>;
  return (
    <Chart
      options={{
        data: ds.rows,
        series: ds.series.map((s) => ({
          type: "line",
          xKey: "date",
          yKey: s.key,
          yName: s.label,
        })),
      }}
    />
  );
}
```

## Validation, visual review, and updates

1. Pass `validate: true` or call `validate_code_blocks`. Inspect `readback` (`c1`-`cN` are readback-only), `plotted` min/max, and 360-1400 px warnings. Fix overlaps, overflows (Grid `minColumnWidth`, wrapping, horizontal scroll), and `"Design:"` warnings before visual review.
2. Test built tabs, inputs, selects, and sliders with `visual_review.steps` on their `data-guide-anchor` IDs. Read each step's `outcome` and `errors` plus the review's `plotted` values and image (state changes do not save).
3. For interactive apps, call `validate_code_blocks` with `view: "desktop-opening"` and a `brief` of intended hierarchy and constraints. Check hierarchy, alignment, direct editor placement, and baseline clarity:

<!-- Keep table columns compact in the prompt. -->
<!-- prettier-ignore -->
| `visual_review` result | Action |
| --- | --- |
| `assessmentError` or absent `assessment` | Stop and disclose in chat. Never treat as passed. |
| `assessment.revision` null | Stop (`assessment.refinement` triggers no extra edits). |
| `assessment.revision` non-null | Apply one repair pass keeping all levers manipulable (after data-only edits, fix only defects caused by that change), then run one confirming `visual_review` with the same target, view, and brief. Stop after confirmation regardless of outcome and disclose any remaining blocking defect or unavailable check. |

Read via `inspect_canvas_blocks` before updating. Use `source_patches` + `datasets` for targeted updates and full `source` only for redesigns.
