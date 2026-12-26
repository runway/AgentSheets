---
name: build-visualizations
description: Use when building or reviewing Canvas charts, simulations or interactive apps.
---

# Build visualizations

A Canvas block can hold anything you can draw and program in React, with live model data.

The tables already report the plan, so a view never repeats one. It lets people run the company, in the spirit of Bret Victor: they take hold of part of the business, move it and see everything that depends on it follow.

**Draw how the business works, as one picture.** Put the outcome they care about most at the top. Beneath it, lined up with it, draw the few parts of the business that drive it, each as itself: launches along the timeline, a team as people, sales as bars they stretch. People move those drawings and the outcome answers. If a knob on a track or a box to type in would do the same job, the drawing isn’t finished.

**Let the situation set the size.** A new company gets one such picture of what it must decide again and again to win. A request gets what it calls for, which is sometimes one chart.

**Make it outlast today’s plan.** Head the page with what it always does, such as “Opening stores”, not today’s question about the fifth one. Start from the main plan and leave out saved scenarios, because people make their own by moving things.

**Then use it as they would.** What would nobody miss? Change the idea, not just the details.

## Look

Wrap the view in `<main className="cb-page">` and write plain HTML. The stylesheet sets every size, gap, line and alignment, so set none yourself.

```jsx
<h1>Opening stores</h1>
<section>
  <header><h2>Cash</h2><output>$1.2m</output><nav>controls</nav></header>
  <figure><svg /><aside><div>Lowest <b>$0.4m</b></div></aside></figure>
  <figure><figcaption>Build cost, each <b className="cb-grab">$750k</b></figcaption><svg /></figure>
</section>
<details><summary>How this works</summary></details>
```

Draw with `currentColor` and a class: `cb-result` for the main result, `cb-support` for what feeds it, `cb-plan` for what it is compared with, `cb-grab` for what people can change, `cb-broken` for a broken limit and `cb-handle` for a drag handle. A page needs only these parts. Label each thing once, where it is drawn, and put a table’s `<h2>` in its first header cell. Findings and advice go in your reply, and the rest in “How this works”.

## Data

- For a list of records, put fields in `layout.rows` (`useAs: "VARIABLE"` for mapped dimensions) and the record-ID dimension in `layout.columns` with `NO_GRANULARITY`.
- Restrict sensitive rows with the dataset’s `include`. A filter in code only hides them.
- When a view saves to the financial model, read `[[save-canvas-inputs]]`.
