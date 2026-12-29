---
name: build-visualizations
description: Use when building or reviewing Canvas charts, simulations or interactive apps.
---

# Build visualizations

A Canvas block can hold anything you can draw and program in React, with live model data.

The tables already report the plan, so a view never repeats one. It lets people run the company, in the spirit of Bret Victor: they take hold of part of the business and see everything that depends on it follow.

**Draw how the business works, as one picture.** Draw the few things that drive the outcome they care about most, each as itself: launches along the timeline, a team as people. If a knob or a text box would do the same job, the drawing isn’t finished. `useWhatIf` moves whatever you draw. The library’s examples show how, not what to draw.

**Let the situation set the size.** A new company gets the few tools that decide whether it wins: what brings in most of its money, what limits it and where the cash goes. They share one picture, so moving one moves the rest. A request gets what it calls for, sometimes one chart.

When simplifying an interactive view, show the decision and evidence once. Put secondary controls and their navigation in a closed `<details>`. Keep any layout the person specifies.

**Make it outlast today’s plan.** Head the page with what it always does, such as “Stores and cash”, not “The fifth store”. Start from the main plan, without saved scenarios.

**Then meet it as a stranger.** Can you tell what every mark is and what made each line? Does a pull look as big as what it’s worth? Could two pictures be one? What would nobody miss? The check measures `faults`, and a finished view has none.

## Look

Wrap the view in `<main className="cb-page">` and write plain HTML. The stylesheet sets every size, gap and line, so set none yourself.

```jsx
<h1>Stores and cash</h1>
<section>
  <header><h2>Cash</h2><output>$1.2m</output></header>
  <figure><svg /></figure>
</section>
<details><summary>How this works</summary></details>
```

Draw with `currentColor` and a class: `cb-result` for the main result, `cb-support` for what feeds it, `cb-plan` for its comparison, `cb-grab` for what people can change and `cb-broken` for a broken limit. Label each thing once: a setting beside what moves it, a result where it ends. Put a table’s `<h2>` in its first header cell. Findings and advice go in your reply, and the rest in “How this works”.

## Data

- For a list of records, put fields in `layout.rows` (`useAs: "VARIABLE"` for mapped dimensions) and the record-ID dimension in `layout.columns` with `NO_GRANULARITY`.
- Restrict sensitive rows with the dataset’s `include`. A filter in code only hides them.
- When a view saves to the financial model, read `[[save-canvas-inputs]]`.
