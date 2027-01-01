---
name: build-visualizations
description: Use when building or reviewing Canvas charts, simulations or interactive apps.
---

# Build visualizations

A Canvas block is a React view on a page. It can draw anything and use live model data.

## What to draw

- Build something people can run the company with, in the spirit of Bret Victor. They take hold of one part of the business and see everything that depends on it change.
- Show how the business works in one picture. Draw the things that drive the outcome people care about most.
- Draw each thing as what it is, such as launches along a timeline or a team as people.
- Let people drag the drawing itself, using `useWhatIf`. If a knob or a text box would work just as well, the drawing isn't finished.
- Learn how to build a view from the examples in `inspect_canvas_library`. Don't copy what they draw.
- For a new company, draw the few things that decide whether it wins: what brings in most of its money, what drives growth, what constrains it, and where the cash goes. Put them in one picture, so that moving one moves the rest.
- For a specific request, build only what it needs. Sometimes that is one chart.
- Title the page with what it always shows, such as "Stores and cash", not "The fifth store". The title should still fit when the plan changes.
- Start from the main plan. Leave out saved scenarios. The tables already show the plan, so don't repeat it in the view.

## Checking the view

- Save with `visual_review`, then fix everything listed in `faults`.
- Look at the picture as a new reader would. Can they tell what each mark means, and how much a change matters?
- When you revise a view, replace the old text instead of adding more. Cut sentences that only repeat a chart or table. Keep comparisons that show different things, and explain why the figures matter.
- When a background task will build or substantially redesign an interactive app, plan a step for someone else to try the saved app. Then plan a step to improve it and test it again.

## Page layout and colors

Wrap the view in `<main className="cb-page">` and write plain HTML inside it. The stylesheet sets every size, gap and line, so don't set any yourself.

```jsx
<h1>Stores and cash</h1>
<section>
  <header><h2>Cash</h2><output>$1.2m</output></header>
  <figure><svg /></figure>
</section>
<details><summary>How this works</summary></details>
```

Draw with `currentColor` and one of these classes:

| Class        | Use it for                       |
| ------------ | -------------------------------- |
| `cb-result`  | The main result                  |
| `cb-support` | What feeds the main result       |
| `cb-plan`    | What the result is compared with |
| `cb-grab`    | Anything people can change       |
| `cb-broken`  | A limit that has been broken     |

- Label each thing once. Put a setting's label beside the thing that moves it, and a result's label where its line ends.
- Put a table's `<h2>` in its first header cell.
- Put findings and advice in your reply. Put any other explanation under "How this works".

## Data

- For a list of records, put the fields in `layout.rows` and the record-ID dimension in `layout.columns` with `NO_GRANULARITY`. Give mapped dimensions `useAs: "VARIABLE"`.
- To keep sensitive rows out of a view, use the dataset's `include`. A filter in the code only hides them.
- Before you build a view that saves to the financial model, read `[[save-canvas-inputs]]`.
