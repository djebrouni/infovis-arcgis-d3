# Practical Work — Interactive Geographic Data Visualization

**Information Visualization — Master, ESI Algiers**
Extending an ArcGIS Maps SDK + D3.js dashboard

---

## 1. What is submitted

| File | Content |
|---|---|
| `ArcGIS_D3.html` | The complete application — HTML, CSS and JavaScript in a **single file**, as the subject requires |
| `RAPPORT.md` | This report |
| `STEP_BY_STEP.md` | The detailed construction log: every step, the code written and the reason for it |
| `screenshots/` | Overview, linked selection, second indicator, fisheye lens (the previous version of the dashboard is kept in `screenshots/previous-version/`) |

| Screenshot | What it shows |
|---|---|
| `01_dashboard.png` | The dashboard at load time: map + pie chart |
| `02_selection_linked.png` | *Setif* selected from the pie chart: the map zooms and every view highlights it |
| `03_barchart_switch.png` | The same slot after pressing *Bar chart* |
| `04_bubble_chart.png` | The bubble chart: population against unemployment |
| `05_lens_region_pie.png` | The region lens: six wilayas caught, highlighted in the pie |
| `06_lens_region_bar.png` | The same lens with the bar chart on screen |
| `07_lens_spread_map.png` | The "spread the markers" mode of the lens |
| `08_lens_region_bubble.png` | The same lens with the bubble network |

**How to run.** Open the folder in Visual Studio Code and start `ArcGIS_D3.html` with
*Live Server* (right click → *Open with Live Server*). An internet connection is required:
the ArcGIS Maps SDK 5.2, the basemap and D3.js 7.9 are all loaded from their CDNs. No
ArcGIS API key is needed — the `streets-vector` basemap is served without a token.

**Views.** The dashboard holds an **ArcGIS map** on the left and, on the right, **one
statistical chart at a time**, chosen with a three-button switch in the panel heading:

| View | Question it answers |
|---|---|
| ArcGIS map (one coloured marker per wilaya) | *Where* is each wilaya? |
| Pie chart (task 3) | What **share of the total population** does a wilaya represent? |
| Bar chart (task 4) | How do the wilayas **rank** on the indicator chosen in the dropdown? |
| Bubble network | Which wilayas **resemble each other** on the two indicators? |

The three charts share the same slot: the switch shows one and removes the others from the
page, so the reader is never asked to compare three different encodings of the same ten
values at once.

A **lens** (task 6) can be switched on under the map, with two modes and *off* by default:

* **Fisheye lens — zoom the region** — a circle that follows the cursor and shows the map
  enlarged inside it (1.4× to 4.6×). The lens reads an **area**, never a particular marker;
* **Fisheye — spread the markers** — the Sarkar & Brown circular distortion, which pushes
  the markers around the cursor apart and magnifies them, leaving the rest of the map
  untouched.

In **both** modes, every wilaya whose true position falls inside the lens circle is
**highlighted in the chart on the right** (teal outline, the others dimmed) and listed in
the banner: the lens is a selection of a *region*, propagated to the other views.

As soon as a lens is active it also works on the **bar chart**, where a one-dimensional
fisheye widens the bars under the cursor. The **bubble chart** has its own interaction: a
**force simulation** (see section 7).

---

## 2. Task 1 — Extending the dataset

Two wilayas were added to the eight supplied:

| Wilaya | Longitude | Latitude | Population | Unemployment |
|---|---|---|---|---|
| Batna | 6.1741 | 35.5559 | 1.20 M | 15.5 % |
| Ouargla | 5.3253 | 31.9497 | 0.55 M | 7.8 % |

The coordinates are approximate city-centre positions. **The population and unemployment
values are illustrative teaching data, not official statistics**, exactly like the eight
original records; this is also stated in the footer of the page. No source is cited
because no real figure is claimed.

They were not chosen at random. The starter dataset described the coastal strip plus one
Saharan wilaya; Batna adds the **eastern highlands (Aurès)** and Ouargla a **second
Saharan point**. The map now samples the three bands of the country, which matters for a
map whose purpose is to let the reader compare *regions*, and the two new records are also
the two extremes of the unemployment indicator (15.5 % and 7.8 %), so the bar chart has a
visible range to show.

**Why ten and not twenty.** Every wilaya receives its own colour (task 2), and the course
on perception states that only about eight to twelve hues stay reliably distinguishable.
A twelfth or fifteenth wilaya would force either repeated colours or hues too close to
tell apart, which would break the identity encoding the whole dashboard relies on. The
size of the dataset is therefore a consequence of the encoding decision, not an arbitrary
limit.

---

## 3. Task 2 — One colour per wilaya, shared by every view

```js
const color = d3.scaleOrdinal()
  .domain(data.map(d => d.wilaya))
  .range(d3.schemeTableau10);
```

A **single ordinal scale is the only source of colour in the page**. The ArcGIS marker
(`color(d.wilaya)`), the pie slice (`color(d.data.wilaya)`), the bar (`color(d.wilaya)`),
the bubble (`color(d.wilaya)`) and the legend swatch all call it, so a wilaya physically
cannot end up with two different colours in two views. `d3.schemeTableau10` provides exactly ten categorical hues for ten wilayas, and
it is a palette designed for categorical data (hues of comparable lightness, so no
category looks "more important" than the others).

**Colour encodes identity, not state.** The selected wilaya is marked by an **added**
channel — a thicker, dark (`#11263c`) outline on the map marker, on the slice, on the bar
and on the bubble — while the other items drop to 35 % opacity (45 % for the markers). A selected wilaya
therefore keeps its own colour and stays recognisable in the other views, which would not
be the case if selection repainted it in a single highlight colour (the starter file
painted the selected bar orange, which destroyed the link with the map).

---

## 4. Task 3 — The population pie chart

```js
const pie = d3.pie().value(d => d.population).sort(null);
const arc = d3.arc().innerRadius(0).outerRadius(110);
const arcSelected = d3.arc().innerRadius(0).outerRadius(118);
```

* `.value(d => d.population)` makes the **angle** encode the population.
* `.sort(null)` keeps the slices in dataset order, so the colour sequence around the
  circle is stable from one reload to the next.
* `arcSelected` is used only for the selected slice: it is drawn 8 px larger, the classic
  "exploded slice", which adds a second cue on top of the dark outline.
* Every slice has a `click` handler that calls `selectWilaya(d.data.wilaya)`.

**A slice carries only its percentage**, and only above 5 % of the total — below that, a
thin slice would carry a text wider than itself. The **name is not repeated in the slice**:
it is already in the legend underneath, and writing it twice is redundant. The exact value
is always available in the tooltip.

**Why the pie is bound to population and ignores the dropdown.** An angle encodes a *part
of a whole*. Population is additive, so a share is meaningful: Algiers is 27 % of the
population of the ten wilayas shown. Unemployment is a *rate*; the sum of ten rates is not
a quantity, and a pie of rates would display percentages of nothing. The pie therefore
answers one question only — *what share of the total does each wilaya represent* — and the
dropdown deliberately does not drive it.

---

## 5. Task 4 — The bar chart

The bar chart compares the wilayas on the indicator chosen in the dropdown. It uses:

* `d3.scaleBand()` on the wilaya names, `d3.scaleLinear()` on the values, both redrawn
  through a 450 ms transition when the indicator changes — the transition preserves
  object constancy, so the reader can follow a given wilaya from one indicator to the
  other;
* **both axes labelled**: "Population (millions)" / "Unemployment (%)" on the vertical
  axis, "Wilaya" on the horizontal one, and the panel title changes with the indicator;
* **readable wilaya names**: rotated by 40°, so ten labels fit without overlapping;
* the **value printed on top of every bar**, because a length alone cannot be read
  exactly.

The horizontal axis is drawn by hand (a baseline plus one `text` per wilaya) instead of
`d3.axisBottom`, because the labels must follow the bars when the fisheye distortion of
task 6 moves them.

Position on a common scale is the most accurate magnitude channel, which is why the bar
chart — not the pie — is the view meant for **comparing and ranking** wilayas. The pie is
for part-of-whole, the bars for ranking: the two answer different questions on purpose,
and that is why both are present.

---

## 6. Task 5 — Synchronizing the views

A single state variable, `selectedWilaya`, is the source of truth, and one function
propagates it everywhere:

```js
function updateSelection() {
  // A: ArcGIS markers      -> rebuild the symbol (colour kept, outline + size changed)
  // B: pie slices          -> .selected / .dimmed, exploded arc   (d.data.wilaya)
  // C: bars and bubbles    -> .selected / .dimmed                 (d.wilaya)
  // D: legend, banner and the names drawn on the map
}
```

Every entry point calls `selectWilaya()`, which stores the name and calls
`updateSelection()` exactly once:

| Action | Result |
|---|---|
| Click a map marker, or within 18 px of one | The chart on screen and the legend entry highlight (no zoom: the map is already there) |
| Click the loupe disc of the fisheye | Same: the magnified marker is selectable like any other |
| Click a bar or its name | Marker and legend highlight, **the map zooms to the wilaya** |
| Click a pie slice | Marker and legend highlight, the map zooms |
| Click a bubble | Marker and legend highlight, the map zooms |
| Click a legend entry | Same as above |
| Click the map background, the *Clear selection* button, or the selected item again | Selection cleared everywhere |

`zoomToWilaya(name)` is a separate helper: the starter file had the `view.goTo()` call
inlined inside the bar click handler, so the pie chart, the bubble chart and the legend
could not have reused it. The promise returned by `goTo()` is caught, because ArcGIS rejects it
when the user interrupts the animation and an uncaught rejection would appear in the
console.

The dropdown and the selection are **independent states**: changing the indicator keeps
the current selection, so a wilaya can be followed from one indicator to the other. Batna,
for instance, is the third most populated wilaya of the set but has the highest
unemployment rate of the ten — a comparison that only works if the selection survives the
switch.

---

## 7. The chart switch — one chart at a time

The three statistical views share one slot of the dashboard and are chosen with a
three-button segmented control in the panel heading (*Pie chart* / *Bar chart* /
*Bubble chart*):

```js
function showChart(which) {
  currentChart = which;
  pieContainer.classList.toggle("hidden", which !== "pie");
  chartContainer.classList.toggle("hidden", which !== "bar");
  bubbleContainer.classList.toggle("hidden", which !== "bubble");
  // ... active button, heading, hint, then updateSelection()
}
```

**Why a switch rather than three charts side by side.** Three charts of ten values,
visible at the same time, cost the reader a *visual search* before every comparison,
and two of them would always be answering a question that was not asked. One chart at a
time keeps a single question on screen; the switch makes the change of question explicit,
and the selection and the indicator both survive it, so nothing is lost on the way.

The **title and the subtitle of the panel change with the chart**, so the view always says
what it shows. The **legend is shown with the pie chart only**: the bar chart writes the
wilaya names under the bars and the network writes them under the bubbles, so repeating
them in a legend would be redundant. The pie is the only view with no names of its own,
and there the legend is also a fourth way of selecting a wilaya.

### The bubble chart — a force-directed network

The third view is a **force-directed graph**, built on the model of the *Topic Modeling*
notebook by **@alibor** on Observable (nodes dragged with `d3.drag`, links whose width
carries a similarity, hovering a node to light up its edges). Here:

* a **node** is a wilaya; its **area** is the indicator chosen in the dropdown
  (`d3.scaleSqrt`, because the eye reads the area of a disc, not its radius);
* its **colour** is the colour of the wilaya, the same as everywhere else;
* a **link** joins two wilayas whose **profile is close**, and the thicker it is, the more
  alike they are.

**How the network is built.** Population is in millions, unemployment in percent; before
anything can be compared the two must be put on the same footing, so each is rescaled to
`[0, 1]`. The similarity of two wilayas is then one minus their normalised distance:

```js
function similarity(a, b) {
  const dx = normPopulation(a.population) - normPopulation(b.population);
  const dy = normUnemployment(a.unemployment) - normUnemployment(b.unemployment);
  return 1 - Math.sqrt(dx * dx + dy * dy) / Math.SQRT2;
}
```

Every wilaya keeps a link to its **two closest neighbours**; the union of those pairs is
the graph. A threshold on the similarity was rejected: it leaves isolated nodes when a
wilaya resembles nobody (Algiers), and a node with no link says nothing. "Two neighbours
each" guarantees that every wilaya is in the network and keeps the picture readable
(13 links for 10 wilayas).

**The forces.**

```js
d3.forceSimulation(bubbleNodes)
  .force("link", d3.forceLink(bubbleLinks).id(n => n.d.wilaya)
     .distance(l => 48 + (1 - l.value) * 120).strength(0.45))
  .force("charge", d3.forceManyBody().strength(-130).distanceMax(240))
  .force("x", d3.forceX(width / 2).strength(0.06))
  .force("y", d3.forceY(height / 2).strength(0.09))
  .force("collide", d3.forceCollide(n => bubbleRadius(n) + 10).strength(1))
  .force("center", d3.forceCenter(width / 2, height / 2).strength(0.5));
```

The **length of a link is the dissimilarity**: two wilayas that resemble each other are
pulled close, two that do not are pushed apart — the distance in the picture is therefore
readable, not decorative. `forceCollide` forbids two bubbles from overlapping,
`forceManyBody` with a limited range keeps the graph from exploding, and the weak `x`/`y`
forces plus `forceCenter` keep it inside the panel.

**The interaction is the point.**

* **Drag** — `d3.drag` fixes `fx`/`fy` while a bubble is held and releases them afterwards,
  exactly as in the notebook: pulling one wilaya drags its neighbours and reveals which
  ones are really attached to it.
* **Hover** — the links of the bubble under the cursor turn dark and the others fade, so a
  single wilaya's neighbourhood can be read out of a graph of thirteen edges.
* **Click** — selects the wilaya in every other view and zooms the map to it; the selected
  wilaya keeps its links lit permanently.
* `clickDistance(4)` keeps a drag of a few pixels from being read as a click, which would
  select a wilaya by accident.

What it shows on this dataset: Algiers is the **outlier** — it sits at the end of the
network, attached to the rest by long links, because no other wilaya has anything like its
population. Ghardaia, Ouargla and Annaba form a tight group of small wilayas with low
unemployment, while Batna, Tlemcen and Constantine cluster around high unemployment. That
grouping is invisible in the pie and in the bar chart, which rank the wilayas on one
indicator at a time.

**What it costs.** A force layout has no axes: a position in the picture is a *relative*
statement ("close to" , "far from"), never a readable value. The exact figures stay in the
tooltip, in the bar chart and in the banner — which is why this view is one of three, and
not the only one.

---

## 8. Task 6 — The lens: magnifying glass and fisheye

The ten markers are not evenly spread: five of them sit along the coast, a few pixels
apart at the initial zoom. Zooming in separates them but pushes Ghardaia and Ouargla off
the screen — the classic **focus + context** problem. The lens offers the two classic
answers to it, chosen in a dropdown under the map:

| Mode | What it does | What it costs |
|---|---|---|
| **Zoom the region** | `view.magnifier`: a circle centred on the cursor that renders the map enlarged (1.4× to 4.6×) inside it | nothing is distorted, but the magnified disc **covers** the context it sits on |
| **Spread the markers** | the Sarkar & Brown distortion applied to the markers: they are pushed apart and enlarged near the cursor | nothing is hidden, but the displaced markers are **no longer at their true position** |

Both modes share the same circle, the same radius, and the same consequence on the rest of
the page: the wilayas inside the circle are highlighted everywhere else.

The two are deliberately both present: they are the *overlay* and the *distortion* answers
to the same problem, and the dropdown lets the reader compare them on the same data. The
one-dimensional fisheye of the bar chart (section 8.4) is active in both modes.

### 8.1 Zooming the region

```js
view.magnifier.position = { x: lensFocus[0], y: lensFocus[1] };   // the cursor
view.magnifier.offset = { x: 0, y: 0 };
view.magnifier.size = 2 * lens.radius();                 // the disc covers the circle
view.magnifier.factor = 1 + lens.distortion() / 2.5;     // the "Strength" slider
view.magnifier.visible = true;
```

The disc is centred on the **cursor** and its diameter is exactly the diameter of the lens
circle, so what the reader sees enlarged is precisely the region the lens declares it is
reading. An earlier version attached the loupe to the **most magnified marker**; it was
removed because it made the lens follow a *point* instead of an *area*.

The ArcGIS view carries a `Magnifier` object; it renders a magnified copy of the view
inside a circle at the given screen position, with its own mask and crosshair. Nothing is
displaced and no marker has to be redrawn: the loupe shows the map as it is, only bigger.
It is the honest answer when the question is *what exactly is under the cursor*, and the
natural one when the user expects a lens to behave like a lens.

### 8.2 The fisheye algorithm

The implementation is the **Sarkar & Brown circular fisheye** (1992), the same algorithm
as the `d3.fisheye` plugin used in the force-graph lab. It was ported into the file by
hand because the application must stay in a single HTML file and because the plugin
targets D3 v3 (`d3.rebind`, which no longer exists in v7).

```js
function fisheye(d) {
  const dx = d.x - focus[0], dy = d.y - focus[1];
  const dd = Math.sqrt(dx * dx + dy * dy);
  if (!dd || dd >= radius) return { x: d.x, y: d.y, z: dd >= radius ? 1 : 10 };
  const k = k0 * (1 - Math.exp(-dd * k1)) / dd * 0.75 + 0.25;
  return { x: focus[0] + dx * k, y: focus[1] + dy * k, z: Math.min(k, 10) };
}
// with k0 = e^D / (e^D - 1) * R  and  k1 = D / R
```

Reading of the formula:

* `R` (radius) is the size of the lens, `D` (distortion) its strength; both are exposed as
  sliders, so the effect can be demonstrated and tuned (defaults: R = 190 px, D = 5).
* Outside the radius nothing moves (`k = 1`): the **context is preserved exactly**.
* Inside, a point is pushed **away from the focus** along the line that joins it to the
  focus — the direction, and therefore the topology of the neighbourhood, is preserved.
  Only the distance is distorted, through the saturating function `(1 - e^{-dd·k1})/dd`,
  which spreads the points closest to the focus the most.
* `z` is the local magnification factor.

### 8.3 The fisheye on the map: the lens moves the ArcGIS markers themselves

The lens does not act on a drawing placed over the map: it acts on the **real ArcGIS
graphics**. For every wilaya, the true geographic position is projected to pixels with
`view.toScreen()`, distorted, converted back to map coordinates with `view.toMap()` and
assigned to the graphic; the symbol is rebuilt with a size multiplied by the local
magnification (up to **3.4×**, so the markers under the cursor are genuinely zoomed in):

```js
const distorted = lens({ x: x0, y: y0 });
marker.geometry = view.toMap({ x: distorted.x, y: distorted.y });
marker.symbol = createMarkerSymbol(d, isSelected, magnification);
```

A displaced marker is a lie about geography, so three things are drawn in a thin SVG
overlay above the view, and they are the only things that overlay still draws:

* a **small hollow circle** at the true position of every displaced marker;
* a **dashed leader line** from that true position to the magnified marker;
* a **dashed circle** showing the boundary of the lens, so the reader knows which part of
  the map is distorted and which is not.

The name of a wilaya appears under its marker as soon as the lens magnifies it, and
disappears when the lens leaves — labels are a detail given on demand, not a permanent
layer over the basemap.

### 8.3bis What the lens does to the other views

The lens is not only a reading aid on the map: it is a **selection of a region**, and it is
propagated like any other selection.

```js
const inside = Math.hypot(x0 - lensFocus[0], y0 - lensFocus[1]) <= lens.radius();
```

The test is made on the **true** screen position `x0, y0`, never on the distorted one, so
the set of wilayas caught by the lens does not depend on the mode and does not change
while the markers are being pushed around. Every wilaya in that set gets, in the pie, the
bar chart and the bubble network, a **teal outline** — the same teal as the lens ring, so
the two read as one mechanism — while the others drop to 35 % opacity. The banner lists
them: *"In the lens (6): Algiers, Constantine, Annaba, Bejaia, Setif, Batna"*.

The precedence is explicit: **a selected wilaya wins over the lens**, the lens wins over
the default state. Otherwise two highlights would compete for the same mark.

### 8.4 On the bar chart: a one-dimensional lens

The `scale` variant of the algorithm is applied to the horizontal axis:

```js
function fisheye1d(x, focusX, D, min, max) {
  const left = x < focusX;
  const m = left ? focusX - min : max - focusX;
  return (left ? -1 : 1) * m * (D + 1) / (D + (m / Math.abs(x - focusX))) + focusX;
}
```

It maps `[0, innerWidth]` onto itself: the bars under the cursor widen, the others are
compressed, and the total width is unchanged — ten bars stay on screen. The width of a bar
is `0.78 × min(distance to the left neighbour, distance to the right neighbour)`, which
guarantees that two bars can never overlap. The value printed above a bar is hidden when
the bar becomes narrower than 24 px, and a compressed name fades to 30 % opacity, because
an unreadable label is worse than no label.

### 8.5 Why the bubble network does not use the lens

The lens was tried there, on two different versions of the view, and removed both times.
On the earlier scatter plot it was simply wrong: the **position is the data** and the
**area is a value**, so a bubble moved or enlarged by a lens announces something it is
not. On the network, the simulation already does the decluttering — `forceCollide`
guarantees that no two bubbles overlap — and the reader can pull any node aside with the
mouse, which is a more direct answer than a lens.

### 8.6 Why the lens is optional

A permanent distortion would make the charts impossible to read quantitatively and the map
geographically false. The dropdown is on **Off** by default, it governs the map and the
bar chart at once, and leaving it restores both instead of leaving the last distortion
frozen on screen.

---

## 9. Relation to the course

The dashboard is a small **coordinated multiple views** system and follows Shneiderman's
mantra:

* **Overview first** — the map gives the spatial distribution (*where*); the pie gives the
  structure of the whole; the bar chart gives the ranking; the bubble chart gives the
  relation between the two indicators.
* **Zoom and filter** — zoom and pan on the map, the fisheye lens as a focus+context
  alternative to zooming, selection that dims everything else, indicator switch.
* **Details on demand** — tooltips on the slices, the bars and the bubbles, an ArcGIS
  popup on the markers, names that appear under the magnified markers, and a banner that
  recalls both indicators for the selected wilaya.

In **Peuquet's triad**, the application covers **Where** (the ArcGIS map) and **What** (the
two indicators, in the three charts). The **When** component is absent:
the dataset has no temporal dimension. Adding one year per record would be the natural
next step and would turn the dashboard into a genuinely spatio-temporal visualization.

Marks and channels used:

| Data | Type | Mark | Channel |
|---|---|---|---|
| Wilaya | Categorical | Point / slice / bar / bubble | Colour hue |
| Position | Spatial | Point | Geographic position (longitude, latitude) |
| Indicator | Quantitative | Bar | Length on a common scale |
| Population share | Part of a whole | Slice | Angle |
| Similarity of two wilayas | Quantitative | Link | Thickness + length (force layout) |
| Current indicator | Quantitative | Bubble | Area (`scaleSqrt`) |
| Magnification | Interaction state | Marker | Size + displacement (fisheye) or magnified disc (loupe) |
| Selection | Binary state | All views | Outline width + dimming of the others |

The fisheye belongs to the **distortion-based focus + context** family of the course:
instead of replacing the overview with a detail view (zoom), it deforms the space so that
detail and context coexist in the same image. Its known cost is that positions become
false, which is why the leader lines, the lens outline and the *Off* mode are part
of the design and not decoration.

---

## 10. Known limits

* In **fisheye** mode the markers are **not** at their true geographic position; the hollow
  circles and the leader lines mitigate this, they do not cancel it. In **magnifying
  glass** mode nothing moves, but the disc hides the part of the map it covers.
* The bubble network has no axes: it shows *who resembles whom*, not how much. The
  layout also changes slightly from one run to the next, as every force layout does.
* The subject's task 6 asks for a bar chart drawn *inside* the map. That version was built
  first — one two-bar glyph per wilaya in an SVG overlay — and then removed on request,
  because the glyphs cluttered the coast. The map now carries plain coloured markers, and
  the two indicators are compared in the bar chart and in the bubble chart instead.
* Only one chart is visible at a time, so a direct visual comparison between, say, the pie
  and the bubble chart requires switching back and forth.
* The values are illustrative; no conclusion about Algeria should be drawn from this page.
* The whole application depends on three CDNs; without a network connection the page
  stays empty.
