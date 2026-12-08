---
name: "typst-cetz-figures"
description: "Write or edit CeTZ drawings in Typst as data-driven figures a person can restyle and resize: data, style tokens, components and layout, then a draw step with no arithmetic. Use for any cetz.canvas, @preview/cetz or cetz-plot code."
---

# CeTZ figures a person can edit

Someone will open the file later to change one thing: the page size, a data point, a colour, the spacing. Write the figure so each of those changes touches one line.

Checked on Typst 0.15.1 with CeTZ 0.4.2 and 0.5.3. Every pattern here renders the same on both. For a new file, import the latest CeTZ. For an existing file, keep the version it imports.

## The edit test

Run this test before delivering. Each change must touch one place:

| Change | Touches |
|---|---|
| Different page size or aspect ratio | nothing, or one `--input` |
| Add or remove a data point | one line of data |
| All spacing tighter, all text bigger | one token |
| One colour or one label's side | one line |
| Longer text in a header or label | nothing: the layout measures it |

If a change fails the test, fix the structure. Don't retune numbers.

## The pipeline

Build the figure the way a web page is built: content, then CSS variables, then components, then the page that puts them together. Write the file in five sections, in this order. Typst sees a name only below its definition, so the order is forced.

1. **Data.** What the figure says: one record per item, such as `(year: 2030, value: 316, label: "above")`. No colours, sizes or positions. A per-item layout hint, such as which side its label sits, may stay with the item.
2. **Style tokens.** Every length, font size, stroke width and colour.
3. **Helpers**, of two kinds:
   - **Components** say how one thing looks. Data in, content out.
   - **Layout** says where everything goes. Data, tokens and the room (`width`, `height`) in; a dictionary of positions out.
4. **Draw.** Puts components at layout positions inside `cetz.canvas`.
5. **Page.** Set rules, then a grid that gives the figure whatever room is left.

Each section holds one kind of value. That separation is what keeps edits local:

| Section | Holds | Units |
|---|---|---|
| Data | values, fractions, text | none |
| Tokens | fixed lengths, sizes, colours | always |
| Layout | derived lengths | computed, never typed |
| Draw | nothing new | names only |

## Style tokens

- Group tokens by category into scales: `pad = (s: ..., m: ..., l: ...)`, `font = (xs: ..., s: ..., ...)`, `stroke-w`, `ink`, `palette`.
- Build the spacing scale from one base, so one edit rescales it: `#let pad = (s: pad-unit, m: 2 * pad-unit, l: 4 * pad-unit)`.
- No length literal appears outside this section, except `0mm` for the origin. A value that belongs to one element is an expression of tokens, computed in the layout (`label-gap = mark-r + pad.s`), or a measurement.
- A category with one member is fine (`mark-r`). The rule is that call sites name a token. Scale steps that nothing uses are noise.
- Merge near-duplicates. If two sizes differ by less than one step, such as 9pt and 9.5pt, they are one size.
- Colour categories by position from a palette: `palette.at(calc.rem(i, palette.len()))`. The data then carries no colour.
- Plain numbers that aren't lengths are fine anywhere: 0.5 for a centre, 2 for padding on both sides, `50%` in an interpolation.

Units matter because CeTZ converts `mm`, `pt` and `em` itself, whatever the canvas `length` (default `1cm`). A figure written in lengths draws the same at any `length`. Bare numbers are multiples of `length`, so in a figure that mixes the two, changing `length` moves some parts and not others. Ratio lengths are gone: since CeTZ 0.4, `canvas(length: 50%)` panics. Use `layout(room => ...)` to get the room instead.

One exception: a diagram with no data and nothing to fit, where you want everything to scale together, such as a tree or a geometric construction. There, bare numbers with `length` as the single zoom knob are honest. Text still won't scale with it.

## Layout

The layout is one function: `#let my-layout(width, height) = { ...; (frame: (width, height), plot: ..., items: ...) }`.

- Subtract the fixed bands from the room: axis labels, headers, headroom above the top label. Size each band from the text it holds. The plot gets what remains.
- `measure` needs context. It works inside a `layout` callback; elsewhere, wrap the call in `context`.
- Ask CeTZ how big a label will be: `#let cetz-size(body) = measure(cetz.canvas(cetz.draw.content((0mm, 0mm), body)))`. Typst's `measure` of bare text stops at the baseline, but CeTZ's box covers descenders. A band sized with `measure` alone comes out short, and the figure overflows.
- CeTZ's box for text of several lines also has extra room at the bottom, about one descender per line. At an edge of the figure, reserve it with `cetz-size`. Where the text's bottom faces something inside the figure, Typst's `measure` gives the tighter spacing that looks right.
- If the plot gets too small, fail with a message the reader can act on: `assert(step > pad.l, message: "chart too short: give it more height")`.
- Compute only what CeTZ can't: scales, bands, slot positions. Placing one thing next to another is CeTZ's job, through anchors in the draw step.
- To inspect the layout, print it: `#context repr(my-layout(200mm, 100mm))`.

## Draw

The draw step does no arithmetic. If you need to add or subtract, the sum belongs in the layout.

- Draw an invisible frame first: `rect((0mm, 0mm), L.frame, stroke: none)`. CeTZ sizes the canvas to the bounding box of what you draw. Without the frame, the figure shrinks or shifts whenever its outermost element changes.
- Anything that sticks out of the frame grows the canvas. In a fixed-height grid row Typst gives no warning: the figure overlaps its neighbours or runs off the page.
- Pass two corners in one array and spread them: `rect(..b.corners, fill: b.colour)`.

Place things with anchors, not offsets. An offset like `(x, y + 3.6)` hides its purpose and breaks when a size changes.

- **Anchor plus padding.** `content(pt, anchor: "south", padding: pad.s, body)` puts the label above `pt`. The anchor names the side of the label that touches the point, so `"south"` means above.
- **Placement as words.** Store `label: "above"` in the data. Map the words to anchors once: `(above: "south", below: "north", below-right: "north-west", above-left: "south-east")`. One `content` call then serves every label.
- **Named elements.** Hang one thing off another: `rect(..e.rule, name: "rule")`, then `content("rule.south-west", anchor: "north-west", padding: pad.m, body)`.
- **Between points.** `(a, 50%, b)` interpolates. `(rel: (pad.s, 0mm), to: "a.east")` offsets. `(a, "|-", b)` takes x from `a` and y from `b`.

Two traps:

- Padding becomes part of a content element's box, so its named anchors sit on the padded edge.
- On rotated content, anchors follow the text's own frame. With `angle: 90deg`, `anchor: "north"` puts the text to the right of the point.

## Page

Keep titles, captions and footnotes outside the canvas, as ordinary Typst text. Typst sets running text better than CeTZ does, and the grid hands the figure the rest:

```typst
#grid(rows: (auto, 1fr, auto), row-gutter: pad.m,
  title,
  layout(room => my-figure(room.width, room.height)),
  footnote,
)
```

Read build options from `sys.inputs`, so a new format needs no edit:

```typst
#let paper = sys.inputs.at("paper", default: "presentation-16-9")
#let debug = "debug" in sys.inputs
```

With `debug` set, draw the frame and the plot box last, so they sit on top.

Narrow pages are the weak spot. Labels keep their size, so they crowd sideways, and no derived length moves them apart. Test the narrowest format you expect.

## cetz-plot

For a standard chart with axes, ticks and a legend, cetz-plot saves work. Version 0.1.4 builds on CeTZ 0.5. The rules above still apply around it, with two differences:

- `plot.plot(size: ...)` takes plain numbers in canvas units, not lengths. Convert them: `size: (w / 1cm, h / 1cm)` with the default `length: 1cm`.
- `size` covers the axes box only. Tick labels and axis titles hang outside it, so subtract a band for them.

## Checking

1. Compile to PNG and look at it: `typst compile --ppi 150 fig.typ fig-{p}.png`.
2. Compile every format you support, including the narrowest.
3. Count the pages. A second page means something overflowed. So does a caption that overlaps the figure.
4. Check the figure fills its box exactly. `#context calc.round(measure(my-figure(200mm, 100mm)).height.mm(), digits: 2)` must print 100. A larger number means a label sticks out of the frame.
5. Search everything after the tokens for length literals such as `3mm`, `8pt` or `0.3em`. Only `0mm` may appear.
6. Run the edit test.

When refactoring an existing figure, render the original first at the same size and compare. Moving values onto a token scale changes the picture slightly; say which sizes merged.

## Skeleton

```typst
// Bars with value labels.
// typst compile bars.typ [--input paper=a5] [--input debug=1]
#import "@preview/cetz:0.5.3"
#let paper = sys.inputs.at("paper", default: "a6")
#let debug = "debug" in sys.inputs

// 1. data: what the figure says; no sizes, colours or positions
#let title = [Widgets sold]
#let bars = (
  (name: "Alpha", value: 42),
  (name: "Beta", value: 17),
  (name: "Gamma", value: 29),
)

// 2. style tokens: every length, size and colour; call sites name a token
#let palette = (rgb("#257de0"), rgb("#008a17"), rgb("#f2a600"))
#let font = (s: 8pt, m: 9pt, l: 14pt)
#let pad-unit = 1.5mm
#let pad = (s: pad-unit, m: 2 * pad-unit, l: 4 * pad-unit)
#let stroke-w = (thin: 0.4pt)

// 3a. components: how one thing looks
#let name-label(bar) = text(font.m, bar.name)
#let value-label(bar) = text(font.s, str(bar.value))

// 3b. layout: data, tokens and the room in; positions out.
// Call inside `layout` or `context`: it measures text.
#let lerp(a, b, t) = a + (b - a) * t
#let cetz-size(body) = measure(cetz.canvas(cetz.draw.content((0mm, 0mm), body)))
#let bar-layout(width, height) = {
  // a row of labels needs its tallest label plus padding on both sides
  let band(labels) = calc.max(..labels.map(l => cetz-size(l).height)) + 2 * pad.s
  let plot = (
    x0: 0mm, x1: width,
    y0: band(bars.map(name-label)),
    y1: height - band(bars.map(value-label)),
  )
  assert(plot.y1 - plot.y0 > pad.l, message: "bar chart too short: give it more height")
  let top = calc.max(..bars.map(b => b.value))
  let slot = (plot.x1 - plot.x0) / bars.len()
  (
    frame: (width, height),
    plot: plot,
    bars: bars.enumerate().map(((i, b)) => (
      bar: b,
      colour: palette.at(calc.rem(i, palette.len())),
      corners: (
        (plot.x0 + slot * i + pad.m / 2, plot.y0),
        (plot.x0 + slot * (i + 1) - pad.m / 2, lerp(plot.y0, plot.y1, b.value / top)),
      ),
    )),
  )
}

// 4. draw: components at layout positions; no arithmetic
#let bar-chart(width, height) = {
  let L = bar-layout(width, height)
  cetz.canvas({
    import cetz.draw: *
    rect((0mm, 0mm), L.frame, stroke: none)  // invisible frame pins the canvas size
    for b in L.bars {
      rect(..b.corners, fill: b.colour, stroke: none, name: "bar")
      content("bar.north", anchor: "south", padding: pad.s, value-label(b.bar))
      content("bar.south", anchor: "north", padding: pad.s, name-label(b.bar))
    }
    if debug { rect((L.plot.x0, L.plot.y0), (L.plot.x1, L.plot.y1), stroke: red + stroke-w.thin) }
  })
}

// 5. page: text outside the canvas; the grid gives the figure what is left
#set page(paper: paper, flipped: true, margin: pad.l)
#grid(rows: (auto, 1fr), row-gutter: pad.m,
  text(font.l, weight: "bold", title),
  layout(room => bar-chart(room.width, room.height)),
)
```