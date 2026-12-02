# Step-by-step construction log — `ArcGIS_D3.html`

This file explains **everything that was changed in the starter file, in the order it was
done, and why**. It is meant to be read next to the code: each step gives the section of
the file it touches, the code that was written, the reason for the decision, and the
alternatives that were rejected.

`RAPPORT.md` is the short report for the submission; this file is the long version.

---

## Step 0 — Reading the starter file before touching it

The starter `ArcGIS_D3.html` already contained:

* an ArcGIS `MapView` with a `GraphicsLayer` and one `SimpleMarkerSymbol` per wilaya, all
  of them blue (`#2676b8`), orange when selected;
* a D3 bar chart driven by a dropdown (`population` / `unemployment`);
* a `selectWilaya()` function and a one-way link: clicking a bar zoomed the map, clicking
  a marker highlighted the bar;
* 8 wilayas.

What it did **not** contain, although the subject mentions it:

* no colour scale (task 2);
* no pie chart (task 3);
* no `zoomToWilaya()` helper — the `view.goTo()` call was **inlined inside the bar click
  handler**, so no other view could reuse it (the subject says the helper "already
  exists"; it had to be extracted);
* no in-map chart and no fisheye (task 6).

Two constraints were written down before starting:

1. **Everything stays in one file.** The subject forbids splitting HTML, CSS and JS. This
   is why the fisheye plugin was ported by hand instead of adding `d3.fisheye.js` next to
   the page.
2. **No API key.** The `streets-vector` basemap is served without a token, so the page
   works for anyone who opens it with Live Server.

---

## Step 1 — Task 1: extending the dataset

**Where:** section 2 of the script, the `data` array.

```js
{ wilaya: "Batna",   longitude: 6.1741, latitude: 35.5559, population: 1.20, unemployment: 15.5 },
{ wilaya: "Ouargla", longitude: 5.3253, latitude: 31.9497, population: 0.55, unemployment:  7.8 }
```

**Why these two.** The eight supplied wilayas describe the coastal strip plus Ghardaia.
Adding two more coastal cities would have added data without adding information. Batna
sits in the eastern highlands (Aurès) and Ouargla deep in the Sahara, so the map now
samples the three bands of the country. They are also the two extremes of the unemployment
indicator (15.5 % and 7.8 %), which gives the bar chart a visible range.

**Why only two.** Task 2 asks for one colour per wilaya. A categorical palette stays
readable up to about ten hues (`d3.schemeTableau10` has exactly ten). Going further would
have forced repeated or near-identical colours and would have broken the identity
encoding that the whole dashboard relies on.

**Honesty about the figures.** The values are invented, exactly like the eight original
ones. They are declared as illustrative in the footer of the page and in the report, and
no source is cited because no real figure is claimed. Citing a fake source would be worse
than citing none.

---

## Step 2 — Task 2: one colour scale for the whole page

**Where:** new section 3 of the script, before anything is drawn.

```js
const color = d3.scaleOrdinal()
  .domain(data.map(d => d.wilaya))
  .range(d3.schemeTableau10);
```

Then the scale is called in **four** places:

| View | Call |
|---|---|
| ArcGIS marker | `color(d.wilaya)` inside `createMarkerSymbol()` |
| Bubble | `color(d.wilaya)` |
| Pie slice | `color(d.data.wilaya)` |
| Bar chart | `color(d.wilaya)` |
| Legend swatch | `color(d.wilaya)` |

**The important point is that no other colour is ever assigned to data.** Because the
scale has an explicit `.domain()`, the mapping name → colour is fixed by the order of the
`data` array and cannot drift from one view to another, nor from one reload to another.
(With an implicit domain, D3 assigns colours in order of first call, which would make the
pie and the map disagree if they were built in a different order.)

### Selection must not reuse the colour channel

The starter highlighted the selected bar by **repainting it orange**. That is a mistake in
a linked dashboard: the bar loses the colour that identifies its wilaya, so the reader can
no longer match it to the map. The rule applied here is:

* **hue = identity** (which wilaya);
* **outline width + darkness = state** (selected or not);
* **opacity = context** (the non-selected items drop to 35 %).

```css
.bar.selected   { stroke: #11263c; stroke-width: 2.5; }
.slice.selected { stroke: #11263c; stroke-width: 3;   }
.bar.dimmed, .slice.dimmed { opacity: 0.35; }
```

and for the ArcGIS marker, the symbol is rebuilt with the same fill and a different
outline:

```js
function createMarkerSymbol(d, isSelected) {
  return new SimpleMarkerSymbol({
    style: "circle",
    color: color(d.wilaya),                       // identity, never changes
    size: isSelected ? 14 : 9,
    outline: { color: isSelected ? "#11263c" : "#ffffff",
               width: isSelected ? 3 : 1.5 }      // state
  });
}
```

A detail about ArcGIS: a `Graphic`'s symbol is **immutable**, so the selection code
assigns a *new* symbol (`marker.symbol = ...`) rather than editing the existing one.
Mutating `marker.symbol.color` silently does nothing.

---

## Step 3 — Task 3: the pie chart

**Where:** new section 6 of the script, new `#pie` container in the right-hand panel.

```js
const pie = d3.pie().value(d => d.population).sort(null);
const arc = d3.arc().innerRadius(0).outerRadius(110);
const arcSelected = d3.arc().innerRadius(0).outerRadius(118);
```

**Decisions and their reasons.**

1. `.value(d => d.population)` — the angle encodes the population, as the subject asks.
2. `.sort(null)` — without it, `d3.pie` sorts slices by decreasing value; the slice order
   would then differ from the legend order and from the bar order. Keeping the data order
   makes the three views tell the same story in the same sequence.
3. `arcSelected` is used **only** for the selected slice (`+8 px`): the "exploded slice"
   is a second cue on top of the dark outline, and it costs nothing because `updateSelection()`
   re-evaluates the `d` attribute anyway.
4. **Labels are conditional**, because ten slices include very thin ones:

```js
.text(function (d) {
  const share = d.data.population / totalPopulation;
  if (share >= 0.11) return `${d.data.wilaya} ${fmtShare(share)}`;  // name + %
  if (share >= 0.05) return fmtShare(share);                        // % only
  return "";                                                        // nothing
});
```

The exact value is never lost: every slice carries a `<title>` tooltip with the population
in millions and the share of the total.

5. **The pie ignores the dropdown.** This is deliberate and is the one place where the
   subject's wording was interpreted rather than followed literally. An angle encodes a
   *part of a whole*: population is additive, so "Algiers = 27 % of the total shown" is a
   true statement. Unemployment is a *rate*; summing ten rates produces a number with no
   meaning, and a pie built on it would show percentages of nothing. The pie therefore
   stays the "population distribution" view, and the comparison of unemployment is handled
   by the bar chart, which is the correct mark for it. This is stated in the panel
   subtitle so the reader is not surprised.

---

## Step 4 — Task 4: the bar chart

**Where:** section 7, the existing chart was rebuilt and moved to a full-width panel.

What was kept from the starter: `scaleBand` + `scaleLinear`, the transition on indicator
change, the rotated names.

What was changed, and why:

| Change | Reason |
|---|---|
| `fill: color(d.wilaya)` instead of a single blue | task 2 — the bar must carry the identity of its wilaya |
| Value printed above each bar | a length gives a ranking, not a quantity; the number gives the quantity |
| Y axis label driven by the indicator, X axis labelled "Wilaya" | explicitly required by the subject |
| The X axis is drawn by hand (`line` + one `text` per wilaya) instead of `d3.axisBottom` | **needed for step 7**: the fisheye moves the bars, and `d3.axisBottom` would keep its ticks at the undistorted positions. Drawing the labels myself lets them follow the bars |
| `viewBox` of 650 × 420 and `max-width: 640px` on the SVG | the chart shares the right-hand column with the two other charts; with `width: 100%` over a `viewBox` and no cap, it grew to 670 px high on a wide screen |

The layout of the bars is computed by a dedicated function, `barLayout()`, which returns a
centre and a width per wilaya. Without a fisheye focus it returns exactly what the band
scale gives, so the chart is unchanged when the lens is off. This indirection is what
makes step 7 a few lines instead of a rewrite.

---

## Step 5 — Task 5: linking the views

**Where:** section 10.

The pattern is a textbook **single source of truth**:

```
click (marker | slice | bar | name | bubble | legend)
        ↓
  selectWilaya(name)         // stores the state, decides whether to zoom
        ↓
  updateSelection()          // the only function allowed to touch the views
        ↓
  A markers · B slices · C bars + bubbles · D legend + banner + map labels
```

```js
function selectWilaya(wilayaName, options) {
  const settings = options || {};
  if (selectedWilaya === wilayaName) {   // clicking the selection again clears it
    selectedWilaya = null;
    updateSelection();
    return;
  }
  selectedWilaya = wilayaName;
  updateSelection();
  if (wilayaName && settings.zoom !== false) zoomToWilaya(wilayaName);
}
```

**Points worth noting.**

* `updateSelection()` is the **only** function that writes to the views. Each view is
  updated by a declarative expression, never by a "remove the old highlight / add the new
  one" sequence — that style is where linked dashboards usually break (a highlight left
  behind in one view after a fast double click).
* The datum differs per view, exactly as the subject's hint says: `d.wilaya` for a bar,
  `d.data.wilaya` for a pie slice, `d.wilaya` again for a bubble, and `it.d.wilaya` inside
  the fisheye code (which wraps the record with its screen position).
* **`zoomToWilaya()` was extracted** from the bar click handler so the pie, the bubble
  chart and the legend can call it too:

```js
function zoomToWilaya(wilayaName) {
  const d = data.find(item => item.wilaya === wilayaName);
  if (!d) return;
  view.goTo({ center: [d.longitude, d.latitude], zoom: 7 }, { duration: 700 })
      .catch(function () { /* the user interrupted the animation */ });
}
```

The `.catch()` is not decoration: ArcGIS **rejects** the promise returned by `goTo()` when
the user pans during the animation, and an uncaught rejection pollutes the console.

* Clicking a **marker** does not zoom (`{ zoom: false }`): the user is already looking at
  that place on the map, and an unexpected zoom would make them lose the overview.
  Clicking in a *chart* does zoom, because there the map is the view that must catch up.
* Clicking the **map background** clears the selection, because `view.hitTest()` returns no
  graphic of our layer. There is also an explicit *Clear selection* button, since
  "click on empty space" is not discoverable.
* The banner is a sentence, not just a name:
  `Selected wilaya: Setif — population 1.00 million (9 % of the total shown), unemployment 12.0 %`.
  It is the "details on demand" step of Shneiderman's mantra, and it keeps **both**
  indicators visible even when the charts show only one.

---

## Step 6 — One chart at a time: the pie / bar / bubble switch

### 6.1 Why a switch

The first version showed the pie *and* the bar chart at the same time (map and pie side by
side, bar chart full width underneath). Two charts of the same ten values, permanently on
screen, cost a visual search before every comparison, and one of the two always answered a
question nobody had asked. The three statistical views now share **one slot** of the
dashboard, chosen with a three-button segmented control in the panel heading.

```
.dashboard { grid-template-areas: "map chart"; }   /* two columns, one chart slot */
.hidden    { display: none !important; }
```

```html
<div class="chart-switch" role="group" aria-label="Choose the chart to display">
  <button id="showPieButton"    class="chart-tab is-active" aria-pressed="true">Pie chart</button>
  <button id="showBarButton"    class="chart-tab"           aria-pressed="false">Bar chart</button>
  <button id="showBubbleButton" class="chart-tab"           aria-pressed="false">Bubble chart</button>
</div>
```

```js
function showChart(which) {
  currentChart = which;
  pieContainer.classList.toggle("hidden", which !== "pie");
  chartContainer.classList.toggle("hidden", which !== "bar");
  bubbleContainer.classList.toggle("hidden", which !== "bubble");
  // active button + aria-pressed, then:
  if (which === "bar")    { barFocusX = null;   applyBarLayout(false); }
  if (which === "bubble") { bubbleFocus = null; updateBubbles(false);  }
  updateChartHeading();
  updateSelection();
}
```

**Points worth noting.**

* `display: none` (not `visibility` or `opacity`) — a hidden chart must not take space, and
  must not be reachable with the keyboard either.
* The hidden charts are **not destroyed and rebuilt**: they keep their DOM and their data
  join, so switching is instantaneous and the selection is never lost.
* A chart may have been hidden while the indicator changed, and a fisheye distortion must
  never survive a switch; `showChart()` therefore resets the distortion of the chart it
  reveals and re-lays it out.
* `updateChartHeading()` rewrites the title **and** the subtitle of the panel, so the panel
  always says which question is on screen.
* `aria-pressed` is set on the three buttons: the switch is a group of toggle buttons, and
  a screen reader has to be able to say which one is active.
* The **legend is shown with the pie chart only**. The bar chart already writes the names
  under the bars and the network under the bubbles: a legend there repeats information
  that is already in the picture. The pie has no names of its own — the slices carry only
  their percentage — so it keeps the legend, which doubles as a way of selecting a wilaya.
* The selection and the indicator are **independent of the switch**, so a wilaya can be
  followed from one chart to another.

### 6.2 The bubble chart: a force-directed network

The third view went through three versions. It is worth writing down why, because the
reasoning is the interesting part.

| Version | What it was | Why it was replaced |
|---|---|---|
| 1 | A scatter plot: x = population, y = unemployment, area = the chosen indicator | six of the ten bubbles overlapped in the lower left corner |
| 2 | The same, with a fisheye on the two axes | correct, but a lens only helps while the cursor is in the right place |
| 3 (final) | A **force-directed network**, modelled on the *Topic Modeling* notebook of **@alibor** on Observable | — |

The notebook draws a word2vec graph: a node per topic and per word, `d3.forceLink` for the
similarities, `forceManyBody` for the repulsion, `d3.drag` to pull a node around, and a
`mouseover` that thickens the links leaving the hovered node. The same four ingredients
are used here, with wilayas instead of words.

#### Building the graph

Population is in millions and unemployment in percent, so the two are first rescaled to
`[0, 1]` — otherwise the distance between two wilayas would be nothing but the difference
of their populations. The similarity is one minus the normalised euclidean distance:

```js
function similarity(a, b) {
  const dx = normPopulation(a.population) - normPopulation(b.population);
  const dy = normUnemployment(a.unemployment) - normUnemployment(b.unemployment);
  return 1 - Math.sqrt(dx * dx + dy * dy) / Math.SQRT2;   // 0 .. 1
}
```

Every wilaya then keeps a link to its **two nearest neighbours**, and the union of those
pairs (duplicates removed with a `Map` keyed by the sorted pair) forms the graph: 13 links
for 10 wilayas.

**Why "two neighbours each" and not a threshold on the similarity.** With a threshold, a
wilaya that resembles nobody — Algiers, three times bigger than any other — ends up with
no link at all, and an isolated node in a force graph drifts wherever the repulsion sends
it: the reader cannot tell "no strong neighbour" from "bug". Fixing the degree guarantees
that every wilaya is attached to the network and keeps the number of edges readable.

#### The forces

```js
d3.forceSimulation(bubbleNodes)
  .force("link", d3.forceLink(bubbleLinks).id(n => n.d.wilaya)
     .distance(l => 48 + (1 - l.value) * 120)   // dissimilarity = length
     .strength(0.45))
  .force("charge", d3.forceManyBody().strength(-130).distanceMax(240))
  .force("x", d3.forceX(bubbleInnerW / 2).strength(0.06))
  .force("y", d3.forceY(bubbleInnerH / 2).strength(0.09))
  .force("collide", d3.forceCollide(n => bubbleRadius(n) + 10).strength(1))
  .force("center", d3.forceCenter(bubbleInnerW / 2, bubbleInnerH / 2).strength(0.5))
  .on("tick", renderBubbles);
```

| Force | Role | Tuning |
|---|---|---|
| `forceLink` | holds two similar wilayas together | the length of a link **is** the dissimilarity, so distance in the picture means something |
| `forceManyBody` | keeps the nodes from piling up | `-130` with `distanceMax(240)`: without that ceiling, ten mutually repelling nodes flatten themselves against the four walls (this happened in the first run) |
| `forceCollide` | no two bubbles overlap | radius + 10 px, which also leaves room for the label written under the bubble |
| `forceX` / `forceY` + `forceCenter` | keep the graph inside the panel | weak, so they shape nothing; they only stop the drift |

Positions are clamped on every tick (`r + 34` on the sides, so the label of a bubble
pushed against the edge is never cut — the first version printed "Bej…" and "Ann…").

**The layout is settled before it is ever shown.** All ten nodes used to start at the
exact centre of the panel, so the first ticks threw them against the four walls and the
reader saw several seconds of chaos when opening the view. They now start spread on a
small circle, and the simulation is run to convergence once, off-screen:

```js
bubbleSim.stop();
for (let i = 0; i < 250; i++) bubbleSim.tick();   // no rendering, no animation
renderBubbles();
```

Opening the view then only reheats it (`alpha(0.2)`), which is enough for it to breathe
without rearranging itself under the reader's eyes.

#### The interaction, which is the point of the view

```js
d3.drag()
  .clickDistance(4)
  .on("start", (event, node) => { if (!event.active) bubbleSim.alphaTarget(0.3).restart();
                                  node.fx = node.x; node.fy = node.y; })
  .on("drag",  (event, node) => { node.fx = event.x; node.fy = event.y; })
  .on("end",   (event, node) => { if (!event.active) bubbleSim.alphaTarget(0);
                                  node.fx = null;  node.fy = null; });
```

* This is the notebook's drag, transposed to the D3 v7 signature (`(event, d)` instead of
  the global `d3.event` of v5). **`alphaTarget(0.3)` while the node is held** is what makes
  the rest of the network follow the hand instead of staying frozen; `alphaTarget(0)` on
  release lets it cool down.
* `fx`/`fy` **fix** a node; setting them back to `null` hands it back to the forces, so a
  released bubble drifts into its place instead of staying where it was dropped.
* `clickDistance(4)` stops a drag of a few pixels from also firing a click, which would
  select a wilaya by accident.
* `pointerenter` / `pointerleave` on a bubble store a `hoveredWilaya`, and
  `highlightBubbleNetwork()` turns its links dark and fades the others. The selected
  wilaya keeps its links lit permanently, so hovering and selecting use the same code.
* The simulation is **stopped when the view is hidden** (`showChart()`), because an
  invisible simulation running at 60 fps is pure waste.

The nodes are a **separate array** (`{ d, x, y, vx, vy }`), never the `data` records: a
force simulation writes into its nodes, and the dataset of the application must stay
clean. This is why the bubble handlers read `node.d.wilaya` where the bar chart reads
`d.wilaya`.

#### What the picture says

Algiers hangs at the end of the network on long links — no other wilaya has anything like
its population. Ghardaia, Ouargla and Annaba form a tight triangle (small, low
unemployment), and Batna, Tlemcen and Constantine cluster on the high-unemployment side.
Neither the pie nor the bar chart can show that grouping: they rank the wilayas on one
indicator at a time.

---

## Step 7 — Task 6: the lens (magnifying glass + fisheye)

### 7.0 Two answers to the same problem

The lens is a `<select>` with three states, under the map:

| Mode | Implementation | Character |
|---|---|---|
| *Off* | — | the default; no distortion anywhere |
| *Fisheye — zoom the region and reveal it* | `view.magnifier` + the overlay writing the names on the magnified image + propagation of the covered wilayas to the charts | an **overlay**: nothing moves, nothing lies, but the disc covers what is under it |
| *Magnifying glass — zoom only* | the same optics, without the reading aids | the same, for a reader who only wants to see closer |

```js
function updateMagnifier() {
  if (lensMode === "loupe" && lensFocus) {
    view.magnifier.position = { x: lensFocus[0], y: lensFocus[1] };
    view.magnifier.size = lens.radius();                 // "Size" slider
    view.magnifier.factor = 1 + lens.distortion() / 4;   // "Strength" slider
    view.magnifier.visible = true;
  } else {
    view.magnifier.visible = false;
    view.magnifier.position = null;
  }
}
```

The magnifying glass costs four lines because the SDK already has it: `view.magnifier` is
an `Accessor` with `position`, `size`, `factor`, `visible`, a mask and a crosshair. It was
added because a reader who switches a "lens" on expects a lens — a circle that magnifies —
and because putting the two techniques side by side in the same page is exactly the
comparison the course makes between *overlay* and *distortion* focus+context methods.

The two sliders are shared: **Size** is the radius of the loupe and the radius of the
fisheye, **Strength** is the magnification factor of the loupe and the distortion `D` of
the fisheye. One control, two readings, no duplicated UI.

### 7.1 Why a fisheye

At the starting zoom level the coastal wilayas (Algiers, Bejaia, Setif, Constantine,
Annaba) are a few pixels apart. Zooming in separates them but pushes Ghardaia and Ouargla
out of the view: the detail is gained and the context is lost. This is exactly the problem
**focus + context** techniques address, and the fisheye is the distortion-based member of
that family. The same crowding happens in the bar chart (ten rotated names) and in the
lower left corner of the bubble chart, so the same algorithm serves all three views.

### 7.2 The algorithm

The `d3.fisheye.js` file used in the force-graph lab targets D3 v3 (it calls `d3.rebind`,
removed in v4) and would have been a second file, which the subject forbids. The circular
distortion was therefore ported into the page:

```js
function fisheyeCircular() {
  let radius = 190, distortion = 5, focus = [0, 0], k0, k1;

  function fisheye(d) {
    const dx = d.x - focus[0], dy = d.y - focus[1];
    const dd = Math.sqrt(dx * dx + dy * dy);
    if (!dd || dd >= radius) return { x: d.x, y: d.y, z: dd >= radius ? 1 : 10 };
    const k = k0 * (1 - Math.exp(-dd * k1)) / dd * 0.75 + 0.25;
    return { x: focus[0] + dx * k, y: focus[1] + dy * k, z: Math.min(k, 10) };
  }

  function rescale() {
    k0 = Math.exp(distortion); k0 = k0 / (k0 - 1) * radius;
    k1 = distortion / radius;
    return fisheye;
  }
  // .radius(), .distortion(), .focus() accessors, then:
  return rescale();
}
```

How to read it (this is the part to be able to explain at the defence):

* `focus` is the cursor, `radius` (R) the size of the lens, `distortion` (D) its strength.
* `dd >= radius` → the point is returned **unchanged**: outside the lens the context is
  strictly preserved.
* Inside, the point is moved **along the ray** that joins it to the focus:
  `new = focus + (old − focus) · k`. The direction is never changed, so the neighbourhood
  relations (left of, above, between) are preserved — this is what makes the distorted map
  still readable as a map.
* `k` comes from the saturating function `(1 − e^(−dd·k1)) / dd`: it is large for points
  close to the focus and decreases towards the rim, which is what pushes the cluster apart.
  `k0` and `k1` are precomputed from R and D so that the transformation is continuous at
  the border of the lens.
* `z` is the local magnification, used to enlarge the marker under the cursor.

### 7.3 On the map: the lens moves the ArcGIS graphics themselves

```js
const distorted = lens({ x: x0, y: y0 });          // x0, y0 = view.toScreen(true point)
const k = Math.max(1, Math.min(3.4, distorted.z)); // 3.4 = the strongest magnification
marker.geometry = view.toMap({ x: distorted.x, y: distorted.y });
marker.symbol   = createMarkerSymbol(d, isSelected, k);
```

* The true `Point` of each wilaya is **kept and never modified**; every frame recomputes
  the distortion from it, so panning or moving the cursor can never accumulate error.
* `view.toScreen()` projects geography to pixels, the lens works in pixels, and
  `view.toMap()` converts the result back — this is why the markers really move on the
  map instead of being drawn over it.
* `createMarkerSymbol()` takes a magnification factor. An ArcGIS symbol is **immutable**,
  so a new `SimpleMarkerSymbol` is assigned; mutating `marker.symbol.size` does nothing.
* The marker size is `(selected ? 15 : 10) × k`, up to 3.4×, so a marker under the cursor
  is genuinely zoomed in, while the outline only grows up to 1.6× (a stroke that scales
  with the marker looks heavy).

**The lens is aimed at a region, not at a marker.** An earlier version turned the most
magnified marker into the loupe; it was removed, because a lens that snaps onto a point
answers "what is this marker?" when the question being asked is "what is **here**?". The
magnifier is now centred on the cursor and its diameter equals the lens circle:

```js
view.magnifier.position = { x: lensFocus[0], y: lensFocus[1] };
view.magnifier.offset   = { x: 0, y: 0 };
view.magnifier.size     = 2 * lens.radius();
view.magnifier.factor   = 1 + lens.distortion() / 2.5;
```

And the wilayas caught inside the circle — tested on their **true** position, so the set
does not depend on the distortion — are highlighted in the pie, the bar chart and the
network (teal outline, the others dimmed) and listed in the banner. A selected wilaya
still wins over the lens.

**Nothing is displaced, so nothing lies.** A magnifier of factor *f* centred on the cursor
already draws a point *p* at `focus + (p − focus)·f`: inside the disc the markers are
bigger **and further apart** without a single pixel of their real geometry being touched.
That is why the earlier version, which moved the ArcGIS graphics with the Sarkar & Brown
transform, was dropped: it produced the same separation at the cost of a false position.

The overlay therefore draws only two things above the disc: the **dashed ring** marking
where the magnification stops, and the **name of each uncovered wilaya at the place the
disc draws it**:

```js
const ax = lensFocus[0] + (x0 - lensFocus[0]) * factor;
const ay = lensFocus[1] + (y0 - lensFocus[1]) * factor;
const shown = distance * factor <= radius - 14;   // still inside the disc?
```

A wilaya magnified out of the circle is not labelled — the label would point at nothing.
Ten permanent labels over a basemap that prints its own toponyms would be unreadable
anyway, which is why the names only exist while the lens is there.

The overlay keeps `pointer-events: none` so that it can never steal panning from the map,
and the lens listens on the wrapper:

```js
mapWrap.addEventListener("pointermove", function (event) {
  if (!fisheyeEnabled) return;
  const box = mapWrap.getBoundingClientRect();
  lensFocus = [event.clientX - box.left, event.clientY - box.top];
  lens.focus(lensFocus);
  scheduleOverlay();           // one redraw per animation frame, never more
});
```

**A note on what was removed.** An earlier version drew, instead of plain markers, one
**two-bar chart glyph per wilaya** (population + unemployment) in that overlay — task 6 of
the subject asks for a "bar chart in the map". Those glyphs were removed on request:
with ten plates of 30 × 50 px, the coast was covered and the map stopped being a map. The
two indicators are now compared in the bar chart and in the bubble chart, and the map
carries what only a map can carry: position and identity. The overlay machinery
(projection, synchronisation, `requestAnimationFrame` scheduling) is the same, so the
glyphs could be put back behind a checkbox without redoing any of it.

### 7.4 Keeping the overlay in sync with the map

```js
reactiveUtils.watch(
  () => [view.extent, view.rotation, view.width, view.height],
  () => scheduleOverlay()
);
window.addEventListener("resize", scheduleOverlay);
```

* `reactiveUtils.watch` is the modern replacement for `view.watch()`, deprecated in recent
  versions of the SDK.
* Watching `view.extent` covers pan **and** zoom in one expression.
* `scheduleOverlay()` coalesces every request into one `requestAnimationFrame`; without it
  a single drag fires several callbacks per frame and the redraw cost is multiplied for
  nothing.
* `drawOverlay()` starts with `if (!view.ready) return;` because `toScreen()` throws
  before the view is ready, and the first `updateSelection()` runs long before the map has
  finished loading.

### 7.5 On the bar chart: a one-dimensional lens

```js
function fisheye1d(x, focusX, D, min, max) {
  if (x === focusX) return focusX;
  const left = x < focusX;
  let m = left ? focusX - min : max - focusX;
  if (m === 0) m = max - min;
  return (left ? -1 : 1) * m * (D + 1) / (D + (m / Math.abs(x - focusX))) + focusX;
}
```

It maps `[0, innerWidth]` onto itself, so the chart never grows: the bars near the cursor
widen, the others are compressed, and all ten stay on screen. Bar widths are derived from
the distorted centres:

```js
const w = Math.max(4, Math.min(gapLeft, gapRight) * 0.78);
```

Taking the **minimum** of the two neighbouring gaps (not the average) guarantees that two
bars can never overlap, whatever the distortion. Two readability rules follow: the value
above a bar is hidden below 24 px of width, and a name whose bar is narrower than 26 px
fades to 30 % opacity. Both exist because the first version produced a row of overlapping
rotated names at the compressed ends of the axis.

`applyBarLayout(false)` begins with `bars.interrupt()` (and the same for the labels): a
fisheye update must win over a transition that is still running, otherwise the transition
would overwrite the distorted layout when it ends.

The cursor position is converted with `d3.pointer(event, chartGroup.node())`, which applies
the inverse of the current transformation matrix — required because the SVG is responsive
(`width: 100%` over a `viewBox`), so one CSS pixel is not one user unit.

### 7.6 Why the bubble chart does not use the lens

The lens was tried there, in two versions, and removed in both.

1. **The circular lens on the bubbles** (as on the map). Wrong: a bubble moved freely no
   longer sits on its gridline, and magnifying its radius corrupts the **area**, which
   *is* the value. In a scatter plot the position and the size are the data; only the
   space between the marks may be distorted.
2. **The one-dimensional lens on the two axes** (grid and ticks following, radii
   untouched). Correct, and it worked — but the view then became a force-directed network
   (step 6.2), where `forceCollide` already guarantees that no two bubbles overlap and
   where the reader can simply pull a node aside with the mouse. Keeping both would have
   meant two decluttering mechanisms fighting for the same pixels.

The force layout won because it is **always on**: the view is readable before the reader
touches anything, where a lens only helps while the cursor is in the right place.

### 7.7 Why the lens is optional

A permanent distortion would make the bar chart impossible to read quantitatively and the
map geographically false. The dropdown is on **Off** by default, it governs the map and
the bar chart at once, and leaving it resets both instead of leaving the last distortion
frozen on screen. The two sliders exist so the parameters of the algorithm can be
demonstrated at the defence.

---

## Step 8 — Verification

The page was loaded in a real browser engine (headless Chrome, the engine Live Server users
also run) and checked scenario by scenario, with the browser console open:

| Scenario | What was verified |
|---|---|
| Initial load | `ArcGIS map is ready.` + `Number of wilayas loaded: 10`, no error; map, pie chart, legend and banner drawn |
| Click on the *Setif* pie slice | slice exploded and outlined, marker enlarged and labelled, other markers dimmed, legend entry boxed, banner filled with both indicators, **map zoomed to Setif** |
| *Bar chart* button | the pie disappears, the bar chart takes the slot, the heading and the subtitle change |
| *Bubble chart* button | the bubble chart takes the slot; bubble areas follow the dropdown |
| Dropdown → *Unemployment (%)* | bar chart title, Y axis, values and heights updated; bubble areas updated; the selection survived the switch |
| Hover a bubble | its links turn dark, the others fade |
| Drag a bubble | the node follows the cursor, its neighbours are pulled along, and it settles back when released |
| Click on a bubble (*Batna*) | marker, legend and banner follow, the map zooms |
| Lens = *Magnifying glass*, cursor over the coast | the disc follows the cursor and shows the map enlarged; nothing else changes |
| Lens = *Fisheye*, cursor over the coastal cluster | same disc, plus the names written on the magnified image, the six covered wilayas outlined in teal in the chart and listed in the banner, Ghardaia and Ouargla dimmed |
| Lens on, cursor over the bar chart | bars under the cursor widened, compressed names faded, hidden values |


No JavaScript error appeared in any run. The messages from the ArcGIS SDK ("Using ArcGIS
Maps SDK for JavaScript 5.2.9", "Only use ES modules from ArcGIS CDN for testing") are
informational and expected when the SDK is loaded from the CDN, as the subject requires.

The screenshots in `screenshots/` come from those runs (the interactions were triggered
programmatically on the submitted file, so they show exactly what a user sees). The
screenshots of the first version of the dashboard are kept in
`screenshots/previous-version/`.

---

## Step 9 — Summary of the differences with the starter file

| Starter | Submitted file |
|---|---|
| 8 wilayas | 10 wilayas |
| One blue for all markers, orange for the selection | One ordinal scale, ten hues, shared by map, pie, bars, bubbles and legend; selection = outline + dimming |
| No pie chart | Population pie chart with conditional labels and exploded selected slice |
| Bar chart, single colour, no value labels, no X title | Bar chart coloured by wilaya, value on each bar, both axes labelled |
| No third chart | Bubble network: a force-directed graph of the wilayas that resemble each other, area = the chosen indicator (`scaleSqrt`) |
| One chart, always visible | Three charts sharing one slot, chosen with a switch, with title and subtitle following |
| Two-way link map ↔ bars only | Five entry points (marker, slice, bar, bubble, legend) and one `updateSelection()` |
| `view.goTo()` inlined in the bar handler | `zoomToWilaya()` helper reused by every view, with the rejection caught |
| No selection clearing | Click on the background, click again on the selection, and a *Clear selection* button |
| No lens, no distortion technique | Two lens modes on the map (ArcGIS magnifying glass, Sarkar–Brown fisheye on the markers) plus a one-dimensional fisheye on the bar axis, with shared size and strength sliders |
| Static layout | Force simulation in the bubble network: links, collision, drag and hover highlighting |
| ~510 lines | ~1650 lines, still a single file |

---

## Step 10 — What was deliberately *not* done

* **The in-map bar-chart glyphs were removed** (see step 7.3). They were built, they
  worked, and they were taken out because they covered the coast; the subject's task 6
  asks for them, so this is a conscious departure from the statement and it is written in
  the report as such.
* **No clustering and no automatic label de-confliction.** Both are real answers to marker
  overlap, but the subject asks for a fisheye, and mixing two decluttering strategies would
  make it impossible to see what the fisheye contributes.
* **No pie driven by the dropdown** — see step 3; a pie of rates has no meaning.
* **No real statistics.** Replacing the illustrative values with official ONS figures would
  be a one-line change per record, but it would then require a source and a reference year;
  the subject allows illustrative values as long as they are declared as such.
* **No `When` dimension.** The dataset has no year, so the dashboard covers only *Where*
  and *What* in Peuquet's triad. Adding a year per record is the natural extension.
