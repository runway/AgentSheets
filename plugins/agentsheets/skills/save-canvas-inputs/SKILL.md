---
name: save-canvas-inputs
description: Use when a Canvas app saves model inputs, adds records or needs regression tests.
---

# Save inputs from a Canvas

`[[build-visualizations]]` covers the block's design, data and review.

## Set up the inputs

- Save shared business inputs in the financial model. Reuse a table or create one, and bind the block to it by `table` in the current scenario. Keep unsaved drafts in the block.
- Read `model.mode` in `Block` every time it renders:
  - `editable`: Offer Save, only in this mode. Check that each input can be edited first.
  - `pending`: Keep the person's drafts.
  - `readOnly` and `preview`: Let people still navigate and explore. Say where a link leads, but don't promise that they can edit.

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

## Read and save

- Identify a cell by its original dataset row, counting from zero, and its series key. Edit only cells that have a `version`. Keep the starting version with the draft, and show people what Save will change.
- Call `model.read` separately for each dataset. Results come back in the order you asked. A read-only cell can make the whole call fail. Check that the values match what's on screen, and keep their addresses and versions.
- Each commit writes to one dataset. It needs at least one edit and can hold up to 50 cells, including checks. Every check and edit must name a different cell.
- If the decision depends on other inputs, include each one in the same commit with `check: true`. If any of them has changed, nothing is saved. To check an input from another bound dataset in the current scenario, set `dataset` to its name.
- A calculated result has no version, so you can't check it. Treat it as a guide only, unless you can check every input behind it.
- `value: null` saves a blank. `clear` removes an override.
- Call `model.create` or `model.commit` directly from a native button click, before you await anything else.
- Pass a new `model.newRequestId()` on the first click. Reuse it only to retry exactly the same request, with the same fields, cell order, edits, checks and versions.
- A receipt confirms that the save happened. Then read the values again, because calculations refresh separately and a later edit or Undo may have changed them.

## Add and link items

- To add an item to a manual list, use `model.create` with the exact dimension and field names from the bound table. It saves all the fields together, and refuses a name that already exists.
- Give each record a unique name in the model. If display labels can repeat, keep them in a separate field.
- Link to the new item with the `itemId` in its receipt.
- An input that has both a `version` and an `itemId` links to a manual item. Show its `value` as the name. To change the link, save the `itemId` of the item the person picks, from the linked list or a receipt. This changes the shared mapping everywhere the model uses it.

## Handle errors

Catch every rejection by its `error.code`, and keep the person's drafts.

| `error.code`        | What to do                                                                                                                        |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `invalid`           | Fix the request                                                                                                                   |
| `unavailable`       | This includes read-only views and browser previews. Show the data without editing controls                                        |
| `pending`           | For a read or recovery, try again after loading. For a write, wait for loading and ask for another click                          |
| `conflict`          | Keep the warning on screen through a refresh. Show the current values, and make the person choose before you use the new versions |
| `item_exists`       | Check the existing item before you choose another name                                                                            |
| `invalid_reference` | Have the person pick the linked item again                                                                                        |
| `layout_changed`    | Look at the current table and fix the binding before you save                                                                     |
| `uncertain`         | The save may have gone through. Recover it as below                                                                               |

When the view becomes editable, and after an `uncertain` save, await `model.pendingRequests()`. Then await `model.recover(id)` for each ID.

- If either call fails, or a recovery returns `unresolved`, pause editing.
- If you know the ID, or the save was uncertain, show the save as unconfirmed and offer to check again. Otherwise show only the check error or the read-only state.
- Never send an unconfirmed change again under a new ID.

## Save regression tests

If a page's Canvas has calculations or interactive decisions that aren't trivial, define one top-level `canvasChecks` function. Keep earlier tests. Use only made-up inputs, never customer data, IDs or live state.

- To test only calculations, use `function canvasChecks(check)`. Call the same helper the app uses, and include an edge case.
- If a control changes a financial result, use `async function canvasChecks(check, mount)`. Keep the calculation checks in it too. Test all the way from the control to the value on screen.

To test a control:

1. Render the real component with made-up props: `const {root, act, rerender} = await mount(<Block {...fixture} />)`. Each `mount` starts fresh.
2. Find the control in `root` by its guide anchor and use `await act(() => button.click())`. Then check the text on screen.
3. If the action depends on model data, test it through a refresh. `await rerender(<Block {...updatedFixture} />)` gives the open app new props. Check what looks saved, what is still a draft and what the person can safely do next.

Call `check(name, actual, expected)` with a clear name and an expected value you worked out separately. It compares numbers, strings, booleans and nulls exactly. Compare money in the smallest unit, such as cents. For other numbers, you can pass a tolerance as a fourth argument.

Await each step in order, and return nothing.

The browser check runs these tests in a separate empty frame. Read `checks.passed` and `checks.failures` on the saved revision. If there's no report, nothing was proved. A block can render correctly and still fail a test. Check real inputs, interactions and saves separately.
