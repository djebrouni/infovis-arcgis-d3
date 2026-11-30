# Algerian Wilayas Dashboard — ArcGIS Maps SDK + D3.js

Practical work for the **Information Visualization** course (Master, ESI Algiers):
an interactive geographic dashboard built as a **single HTML file**, combining the
ArcGIS Maps SDK for JavaScript 5.2 with D3.js 7.9.

**Live page:** _published with GitHub Pages — see the link in the repository description._

## What it does

* An **ArcGIS map** with one coloured marker per wilaya (10 wilayas).
* A **lens** on the map, with two modes:
  * *Magnifying glass* — the ArcGIS magnifier: a circle that shows the map enlarged;
  * *Fisheye* — the Sarkar & Brown circular distortion, which spreads the crowded
    coastal markers apart and magnifies them, with leader lines back to their true
    positions.
* Three statistical views sharing one slot, chosen with a switch:
  * **pie chart** — share of the total population;
  * **bar chart** — ranking on the indicator chosen in the dropdown, with a
    one-dimensional fisheye on its axis;
  * **bubble chart** — population against unemployment, laid out by a **force
    simulation**: the bubbles never overlap, they can be dragged, and the cursor
    pushes them apart.
* **Linked selection**: clicking a marker, a slice, a bar, a bubble or a legend entry
  selects the wilaya everywhere and zooms the map to it.

## Files

| File | Content |
|---|---|
| `ArcGIS_D3.html` | The whole application: HTML, CSS and JavaScript in one file |
| `index.html` | Entry point for GitHub Pages (redirects to `ArcGIS_D3.html`) |
| `RAPPORT.md` | The report: what was done for each task and why |
| `STEP_BY_STEP.md` | The detailed construction log |
| `screenshots/` | Screenshots of each state of the dashboard |

## Running it locally

Open the folder in Visual Studio Code and start `ArcGIS_D3.html` with the *Live Server*
extension. An internet connection is required: the ArcGIS Maps SDK, the basemap and D3.js
are loaded from their CDNs. No ArcGIS API key is needed.

## Data

The population and unemployment values are **illustrative teaching data, not official
statistics**. Coordinates are approximate city-centre positions.
