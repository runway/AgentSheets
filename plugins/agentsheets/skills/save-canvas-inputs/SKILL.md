---
name: save-canvas-inputs
description: Use when a Canvas app saves model inputs, adds records or needs regression tests.
---

# Save inputs from a Canvas

`[[build-visualizations]]` owns the design, data binding and review of the block.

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
