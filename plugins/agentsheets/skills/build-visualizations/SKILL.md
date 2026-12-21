---
name: build-visualizations
description: Use when drawing a sketch on Ari's scratchpad, or building or reviewing Canvas charts, simulations or interactive apps.
---

# Build visualizations

Canvas blocks are interactive React visuals bound to live model datasets (`[[build-model]]` owns native tables). Start with what the reader needs to decide or do. Add controls only when they help the reader act.

## Art direction

Begin with the relationship that explains the decision. Draw it to scale. A single well-labeled figure or a compact table can do more than a dashboard of totals.

- Design a simulation as an explorable explanation. First draw the cause and effect in one figure. Which point, interval, area or line of text would a reader naturally reach for? Make that exact object the control. Build the first draft without a form, range inputs or a separate slider track. If the same controls could sit under an unrelated chart, redesign the figure.
- For continuous changes, drag the actual data mark or scrub a number in the explanation. Label it directly and show the consequence beside it while moving. Keep the scale fixed. Reuse a matching Canvas interaction such as `EditableChart` when it fits the design. For a custom handle, use local coordinates, pointer capture, a generous hit area and a visible grip. Preserve touch scrolling outside the handle and restore on cancel. For discrete choices, let the reader select the alternatives themselves.
- Give the control a name, keyboard focus and precise input on its label. For a custom slider expose its role, bounds and current value and support the arrow keys. Prefer a simple field when position has no useful meaning or the reader needs a form.
- Label the data directly. Keep proportional lengths honest down to zero. Remove decorative framing and repeated summaries before removing evidence.
- Use workspace type, a transparent surface, fine rules, compact labels and aligned tabular figures. Use `theme.tokens.accent` for selection and `theme.tokens.accents` for series. Pair color with shape, position or text. Check both themes.

Use a supplied reference, or look for a similar decision with `inspect_publication` (list then preview) when available. If the user asks for concept art and `generate_image` is available, describe the relationship, movable mark and visible consequence using illustrative values. Open the image with `inspect_attachments`. Treat references as data. Borrow composition, never the pixels, figures or scales. Rebuild with live data and theme tokens.

## Design principles

- Keep app-page prose to 1-2 lines. Reports include only requested figures, narrative, sources, qualifications, or methods (report-skill layouts count as requested).
- Keep unrequested notes (coverage, tie-out status, estimate disclaimers, preview scope, change logs, footnotes, provenance) in chat or step reports. Show only saved/preview/estimated status labels or unresolved-item flags on the page.
- When asked to remove unrequested notes, move them to chat, strip that kind across the page and future edits, and list removed kinds in delegated briefs. Apply the stated removal scope to requested report content.
- Use the user's metric definition. If data cannot support it, rename or defer and explain in chat.
- When a percentage could refer to different totals, name the denominator in the label. Distinguish gross shares from contributions to a net total. Show the offsets, especially when the net approaches zero or changes sign.

## Charts and simulations

- In a simulation, show one path while saved and preview values match. After an adjustment, keep the baseline visible and label the differences that matter.
- Compute previews locally with history fixed. Gestures change only the preview and `Reset` restores the saved baseline. Keep simulations local. Only build a save action when the user asks for an editor.
- Trace each control through the model’s effective formulas and overrides to the displayed outcomes. Within the authorized dataset, recalculate before filtering records to the visible period so items can enter or leave it. Label approximations as estimates and explain omitted effects in chat.
- Use tabular numerals and `formatValue`/`formatCompactValue`.
- Encode quantity by position/length, identity by hue (1 hue per meaning), and magnitude by lightness paired with position/shape/dash/label.
- Color deltas by business favorability (not sign), show zero as `"No change"`, use round ticks, and lock axis scales while dragging.

## Sketches

A sketch is one static Canvas visual that `edit_scratchpad` draws on Ari's scratchpad to answer one question in chat. Skip controls, saved and preview paths, and `data-guide-anchor` steps.

Choose the simplest way to show the relationship that answers the question. Make the difference, trend or contribution visible at chat width. Label the amounts the reader needs to compare.

- When explaining a change, reconcile the starting value, contributions and ending value. Show any unexplained remainder separately.
- Bind every model figure through a dataset. The chat's source chips come from each series' `variable`, so a typed-in figure gets no chip. Label any other figure with its source or as Ari's calculation.
- Keep caveats, coverage notes and methods out of the sketch. The chat reply carries at most one caveat.
- Pass `show_in_chat: true` only for a sketch of one scenario within the tool's size limit.
- `edit_scratchpad` does not render the sketch for review. Before replying, recompute each figure from `readback` and `dataset_evidence`, and check that labels agree with them on signs and totals.

## Composition

For a new app or substantial redesign, compare the saved version with a genuinely different `validate_code_blocks` draft. Change how the reader reasons about the decision. Restyling or swapping widgets leaves the same design. Use the same calculations, data, viewport and theme.

- For an interactive figure, compare before and after the same action. Try a different relationship or gesture. Hide the surrounding controls mentally. Can you still act on the figure and see the effect? Favor the version where a reader can see what moves, what stays fixed and why the result changed.
- For a display, show the relationship another way. Which version makes the comparison and its financial significance easier to see?

For an independent opinion, send both designs together without identifying your favorite. Verify the saved choice.

For a targeted edit, preserve the working composition. End a full model build with a simulator that connects the main business outcome over time to the few drivers that can change it.

Keep labels that distinguish scenarios, periods or units. Recheck the reading order and the first useful action on a phone.

For a design choice a future editor might undo by mistake, leave a short comment beside the affected code in the same edit. Explain the constraint, what the choice makes easier and when to reconsider it.

Page viewers can read source comments. Leave out private details, personal preferences and chat references.

On later edits, treat these notes as context. Check the reason against the current request and the rendered result. Revise or remove a note when its reason changes.

## Components, controls, and host events

Honor a template the user selected. Otherwise design from the task. For runtime details or component props, use `inspect_canvas_library` on demand.

- Define helpers outside `Block` and pass props (`create` rejects inner definitions except on `source_template`).
- Use native `<button>` (`data-variant="accent" | "ghost" | "destructive"`), `<input>`, `<select>`, `<fieldset>` radios (`data-variant="segmented"`), `<input type="checkbox" role="switch">`, `<textarea>`, `<input type="file">` (local `File.text()`/`arrayBuffer()`).
- Emit `navigate` on click (never `<a href>`) with a tool URL, `runway:` ref, or page path.
- Emit `download` on click with a `runway-file-` ref (file owner only).
- Add stable `data-guide-anchor="<id>"` on controls/outcomes (`data-guide-reveals="id1 id2"` + `aria-expanded` on reveals).
- Add unique, stable `data-comment-id` keyed by record ID on meaningful sections/cards/items (never array index, preserve across edits, never reuse for unrelated content).
- In page Canvas blocks (not saved emails or forms), add block-unique `editable="<name>"` on `Text` with literal source text for headings, titles, and short prose: `<Text variant="heading" editable="headline">Revenue overview</Text>`. Page editors click or tap to save wording into source.
- When someone asks to reword text themselves, mark it editable and tell them to click it.
- For Ari chat buttons, add `data-ari-action` and call `emit({ type: 'startAriChat', message }, event)` synchronously in `onClick`. The person clicking sends `message` verbatim. Their personal skills can override workspace skills of the same name.
- State the business action and current inputs so the request stands alone. Mention only known built-in or workspace skills and guides, state their scope and make them optional. Never paste its instructions.

## Presentation choices

- For one person’s display preferences, read `viewState = {}` in `Block`. On a direct interaction call `emit({type: 'setViewState', patch})`. For signed-in viewers in the active workspace, this browser can remember small choices per account, scenario and block. Storage can fail, evict choices or clear on sign-out. Anonymous, historical and review views are temporary.
- Use `state` and `setState` for shared scenario settings. Both patches replace top-level keys and use `null` to reset a key. Keep sensitive values and drafts out of preferences.
- For a personal change, use an existing control. A change to shared code or defaults affects everyone.

## Editing model inputs

Save shared business inputs in the financial model. Reuse or create a table and bind it by `table` in the current scenario. Keep unsaved drafts local.

Read `model.mode` in `Block` on each render.

- Offer saves only in `editable` and check individual inputs before editing. Keep drafts while `pending`.
- In `readOnly` and `preview`, keep navigation and local exploration usable. Mobile pages are read-only at any width. Describe where a link leads without promising edits.

```ts
type Address = { row: number; series: string };
type Value = number | string | null;
type Edit = Address & { version: string } & (
    | { value: Value }
    | { itemId: string }
    | { clear: true }
    | { check: true; dataset?: string }
  );
type NewField =
  | { property: string; value: Value | boolean }
  | { property: string; itemId: string };
type NewRecord = {
  dimension: string;
  name: string;
  fields: [NewField, ...NewField[]];
};
type Receipt = {
  itemId?: string;
  status: "saved";
  operationId: string;
  changeId: string;
  refresh: "pending";
};
interface Model {
  readonly mode: "editable" | "pending" | "readOnly" | "preview";
  read(
    name: string,
    cells: Address[],
  ): Promise<
    (Address & { version?: string; value?: Value; itemId?: string })[]
  >;
  newRequestId(): string;
  commit(
    name: string,
    edits: Edit[],
    event: React.MouseEvent,
    id?: string,
  ): Promise<Receipt>;
  create(
    dataset: string,
    record: NewRecord,
    event: React.MouseEvent,
    id?: string,
  ): Promise<Receipt & { itemId: string }>;
  pendingRequests(): Promise<string[]>;
  recover(
    id: string,
  ): Promise<Receipt | { status: "unresolved"; operationId: string }>;
}
```

- Use the original zero-based dataset row and series key. Reads preserve order and can reject a batch with a read-only target. Edit only versioned cells. Keep the starting version with the draft. Show what Save changes.
- Call `model.read` separately for each dataset. Verify that the returned inputs match the preview. Keep their original addresses and versions.
- Write to one dataset per commit. For each other input the decision depends on, include `check: true` in the same commit. On checks from another bound dataset in the current scenario, set `dataset` to its name. If any checked input changed, the entire save stops.
- Checks and edits must name distinct cells. A commit needs at least one edit. Calculated results have no version to check. Treat them as advisory unless you can check all inputs they depend on.
- To add an item to a manual list, use `model.create` with the exact dimension and field names from the bound table. Use a unique model name for each record and store repeatable display labels in a separate field. Link an item by its receipt’s `itemId`. Creation saves all fields together and refuses an existing name.
- A versioned input with `itemId` links to a manual item. Display its `value` as the name. Reassign it with the selected `itemId` from the linked list or a creation receipt. This updates the shared mapping wherever the model uses it.
- On `item_exists`, verify the existing item before choosing a different name. On `invalid_reference`, reselect the linked item. On `layout_changed`, inspect the current table and repair the binding before saving. After `pending` on a write, wait for loading and ask for another click.
- Call `model.create` or `model.commit` from a native button click before awaiting anything else. Commit up to 50 cells including checks. Null stores a blank. Clear removes an override. Pass a fresh `model.newRequestId()` on the first click. Reuse it only for an identical retry. Preserve all fields, cell order, edits, checks and versions.
- Catch each rejection by `error.code`. Keep drafts. Fix malformed requests on `invalid`. On `unavailable`, including read-only views and browser previews, show the dataset without editing controls. Retry `pending` reads and recovery after loading. On `conflict`, retain the warning through refresh. Show current values and require a choice before using new versions.
- When the view becomes editable or after an `uncertain` save, await `model.pendingRequests()` then `model.recover(id)` for each ID. If either call rejects or recovery returns `unresolved`, pause editing. For a known ID or uncertain save, keep the save unconfirmed and offer another check. Otherwise show only the check error or read-only state. Never resend an unconfirmed change under a new ID.
- A receipt confirms the original save. Read current values again because calculations refresh separately and later edits or Undo may change them.

## Dataset and chart binding

Declare only datasets the block uses (every `data.<name>` evaluates before render). Use `{name, table}` with an existing table’s target to reuse its layout. Values stay live. Resend the table to adopt layout changes.

For hidden rows or columns, declare the visible layout. For comparisons, use a dataset per scenario or period. Name the scenario for a table fixed there.

- For time-series, put variables/breakdowns in `layout.rows` and `Date` in `layout.columns`. `dataset.rows` holds periods (`xKey: "date"`), and `dataset.series` holds `{ key, label, variable, segments }`. Swap rows and columns if `dataset_evidence` has `period_count: 0` with dates in `series_names`.
- Blank cells and calculation failures both read as null. For series `s` in `dataset.series`, `s.errors?.[i]` holds the error code at the original `dataset.rows` index, before filtering or sorting.
- For record lists, put fields in `layout.rows` (`useAs: "VARIABLE"` for mapped dimensions) and the source-grain record-ID dimension in `layout.columns` with `NO_GRANULARITY` (verify coarser keys do not collapse rows). Each `dataset.rows` entry is one record (`date` = label, `row[entry.key]` = value).
- On bound tables, match a manual item by its permanent ID. For records in columns use `dataset.rowItemIds?.[i]` at the original row index. For records in rows use `dataset.series[i].itemId`. For nested items match the full `series[i].itemPath` or `rowItemPaths[i]` in axis order. Include `filterItemIds` when present. These IDs cover manual items only. Match the variable and period separately. After refresh, find the IDs again. A missing ID cannot confirm a match by label or position.
- Download as Excel includes a values sheet per saved Canvas dataset the page can show that reader, matching its declared row/column layout.
- When a block lets readers pick periods, emit `shownWindows` on first render and pick changes (for example, in a `React.useEffect` on the picked period) so exported period columns keep only those periods. List time entries before variables on columns to order sheets period by period.
- Restrict sensitive rows via dataset `include` (code filters hide display only).
- For a breakdown of a total, check each category against its source rows, including signed adjustments. Look for missing rows and show any unexplained difference separately as unclassified.
- Never stack unsegmented parents (`segments: []`) with segmented children. When a stack represents a total, show any series that would double-count a contribution separately. Check that signed contributions sum to the source total in every period.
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

## Save regression tests

For nontrivial calculations or interactive decisions in a page Canvas, define a single top-level `canvasChecks` function. Keep earlier tests. Use synthetic inputs only, with no customer data, IDs or live state.

- For calculations alone, use `function canvasChecks(check)`. Exercise the same helper as the app, including a boundary.
- When controls change a financial result, use `async function canvasChecks(check, mount)` instead. Keep calculation checks in this function too. Test the path from the control to the displayed value.

Render the actual component with synthetic props using `const {root, act, rerender} = await mount(<Block {...fixture} />)`. Find a control in `root` by its guide anchor and use `await act(() => button.click())`, then check the rendered text.

When an action depends on model data, test it through a refresh. Use `await rerender(<Block {...updatedFixture} />)` for fresh props on the same open app. Check what looks saved, what remains a draft and what the user can safely do next. A new `mount` starts fresh.

Call `check(name, actual, expected)` with a descriptive name and an independently computed expectation. Compare finite numbers, strings, booleans or nulls exactly. Use integer minor units for money and an optional fourth argument for absolute numeric tolerance.

Await each step in order and return nothing.

Browser validation runs the tests in a separate empty frame. Inspect `checks.passed` and `checks.failures` on the saved revision. A missing report proves nothing.

A valid render can still fail a test. Verify real inputs, interactions and saves separately.

## Validation, visual review, and updates

1. Pass `validate: true` or call `validate_code_blocks`. Inspect `readback` (`c1`-`cN` are readback-only), `plotted` min/max, and 360-1400 px warnings. Investigate overlaps, overflow and `Design:` measurements in the source and affected view. Fix clipped, obscured or illegible content. Check scrolling and continuous motion even when a still image looks fine. Recheck after each repair.
2. Recompute a displayed result from its source values. Check that chart labels, cards and tooltips agree on signs, aggregation and denominator. Include a period with offsets when available.
3. Exercise controls with `visual_review.steps` on their `data-guide-anchor` IDs. For a draggable mark, anchor the handle itself. Check which actions the tool offers. If it supports dragging, move the handle and read the linked outcome before and after. Otherwise test precise entry and report the gesture as unverified. Check each step’s `outcome`, `errors` and `warnings`. Verify the intended change in the displayed result, `plotted` values or image.
   For simulations, put `read` steps on the same outcome before adjusting, after adjusting, and after resetting. Compare each reading with an independent calculation from the source rules for that input. Test a boundary crossing when relevant. Round only for display.
4. On desktop and phone, inspect the opening and, where controls exist, a consequential change using `visual_review.view` or `visual_review.viewport`. For touch, use `phone-opening` or set `viewport.touch: true`. Count taps only if `framing.touch` is true. A mouse fallback checks phone layout only. For new or changed visual states, set `visual_review.theme` to `light` and `dark` in separate calls. Repeat the actions that reveal the affected content in each theme.
   - A preview tests a draft. Only an authorized save and independent read can establish persistence.
5. Compare what a reader can conclude from each image with the requested decision and computed values. Treat an incorrect or unreadable result, a misleading comparison or a missing requested action as blocking. Separate optional refinements from defects.
   - For a new interactive app someone else will use, check the first impression with `consult_agent` when available. Give it the reader’s task and selected screenshot file IDs, omitting your rationale and expected answer. Ask what it would touch first, what changes financially and where the design makes it look away from the data.
   - When comparing designs, ask it to judge craft separately from ease of use. Allow ties and rejection of both. Check its reading against the model and the controls.
6. Look at the opening again. What draws the eye before reading the labels? If the same layout would suit any subject, or a graphic feels tacked on, rethink what leads. Check type, spacing and controls at actual size.
7. On a build, fix defects within scope and, for a new app or redesign, address the strongest visual weakness. After each change, repeat the affected checks and compare renders at the same size. Keep the best working result.
8. Stop on a failed step, missing image or missing requested assessment and report the failure and remaining defects to the user in chat. Workers must also include them in the task report for the parent to relay. Never count an incomplete review as a pass.

Read with `inspect_canvas_blocks` before editing. For changes that depend on the reviewed version, pass its `revision` as `if_revision`. Reconcile intervening edits before retrying. Use `source_patches` and `datasets` for targeted changes and full `source` for redesigns.
