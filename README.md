# S/Y Aurora

Static GitHub Pages site for **S/Y Aurora**, a 1972 Great Dane 28, hull and sail no. **165**.

The site is a long-term boat archive rather than a sale page. It prioritises the living record of the yacht — current position, ownership, refit work, voyages and media — while keeping the Great Dane 28 design history and comparisons as reference material lower on the page.

## Site sections

1. live / latest known position (AIS first, Garmin inReach as an offshore alternative)
2. Aurora hull 165 ownership history and current equipment
3. maintenance and refit timeline
4. interactive voyage map built from GPX tracks
5. image/video gallery
6. transition from the previous Ohlson 29 Rassvet
7. Great Dane 28 origins, philosophy, specifications and Scandinavian comparisons
8. curated historical sources and useful links

The site uses plain HTML, CSS and JavaScript. There is no application server, database, build framework or analytics dependency.

## Preview locally

Serve the repository over HTTP because the voyage archive is loaded with `fetch()`:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Add photographs and videos

Camera originals live locally under `media/gallery-source/` and are ignored by
Git. The generated public WebP assets live under `media/gallery/` and are
committed.

The gallery uses one classification rule: **the category describes what the
photo documents**. Voyage/time context can be represented by an optional nested
album folder instead of becoming a second category.

```text
media/gallery-source/
  01-overview/
  02-underway/
    2026-skagerrak/
  03-deck-cockpit/
  04-rig-sails/
  05-interior/
  06-storage-service-spaces/
  07-machinery-systems/
  08-hull-underwater/
```

Install the image dependencies once:

```bash
python3 -m pip install -r tools/gallery-requirements.txt
```

Check camera originals before generating anything:

```bash
python3 tools/build_gallery.py --check
```

Then build:

```bash
python3 tools/build_gallery.py
```

The builder supports common JPEG/PNG/TIFF/HEIC and RAW camera files, applies
EXIF orientation, converts to sRGB and removes EXIF/GPS metadata from published
images. It generates a 900 px WebP thumbnail and a 2200 px WebP fullscreen
asset for each photo, then writes `data/gallery-data.js`. Generated gallery
assets and the manifest should be committed; camera originals should not.

Browser-ready MP4/WebM/OGV files can also be staged in the same category tree
and are copied as-is. See `media/gallery-source/README.md` for category
definitions and examples.

## Add GPX voyages

Keep original GPX files under `tracks/source/`. A flat directory still works, but grouping passages by year and voyage gives the website a much better archive structure:

```text
tracks/source/
  2026/
    denmark-delivery/
      Kiel - Sønderborg.gpx
      Sønderborg - Marstal.gpx
    skagerrak/
      Grenaa - Læsø.gpx
      Læsø - Malmön.gpx
```

Install the offline timezone lookup dependency once:

```bash
python3 -m pip install -r tools/track-requirements.txt
```

Generate the lighter web representation with:

```bash
python3 tools/build_tracks.py --tolerance 20
```

The script calculates distance from the original geometry, preserves separate GPX segments rather than drawing false lines across recording gaps, keeps available start/end times and duration, adds a day mark only when a continuous recording crosses **local midnight in the departure timezone**, stores the IANA timezone at both the start and finish coordinates (`start_timezone` / `end_timezone`), and simplifies only the published geometry with Ramer-Douglas-Peucker. Folder names become voyage groups in the map, while years become filters. A tolerance around `15–30 m` is a useful starting point for dense Navionics tracks. The source GPX is never modified.

If no private GPX source files are present, the builder leaves the existing published GeoJSON unchanged rather than replacing it with an empty archive.

### Export a voyage image

A small share/export icon at the end of each leg's metadata line opens
`voyage-card.html`. The exporter reads the same committed
`data/tracks.geojson` as the main atlas; rendered PNG files are never stored in
the repository.

The exporter can render three scopes:

- **Passage** — the selected GPX recording only.
- **Range** — a contiguous range of neighbouring passages within the same voyage.
- **Whole voyage** — every passage with the same `voyage_id`.

The format buttons are ordered story-first:

- **1080 × 1920** Instagram Story / Reel cover
- **1080 × 1350** portrait feed post
- **1600 × 1000** article landscape
- **1920 × 1080** widescreen
- **1920 × 1080** widescreen with voyage context

The card includes the selected route geometry, direction arrows, the date range,
**local start time at the departure position**, recorded distance, recorded
duration and average speed. A continuous multi-day passage gets a sparse marker at
local midnight; ordinary same-day passages get no arbitrary day marker. For a range or whole voyage,
distance and recorded durations are summed across the selected passages; the header
average speed always describes the currently selected scope (one passage, a range or
the whole voyage) and is calculated from recorded underway durations, so time
spent between GPX passages is not counted as underway time.

Local time is formatted from the IANA `start_timezone` stored in GeoJSON, so
historical daylight-saving rules are applied by the browser instead of using the
viewer's current timezone or a fixed UTC offset. Midnight marks store their
`local_date` and timezone alongside the interpolated UTC timestamp. Existing Aurora delivery legs
are tagged with `Europe/Copenhagen` or `Europe/Berlin` as appropriate.

For a range or whole-voyage export, passage metrics are shown as compact two-line
labels at the exact midpoint of each route:

```text
33.9 NM
8h 26m
```

The passage number is intentionally omitted there because the dark terminal callout
already carries the compact `P1`, `P2`, ... identifier. Labels stay aligned with
the route and use one fixed offset from the orange line.

The map also marks every passage boundary. Overall Start/Finish labels keep local
date/time. Intermediate stopovers use a compact passage code to save map space,
for example `P2 · 79.2 NM total` / `Stopover 7h 55m`. Multi-day stopovers omit
minutes to keep the callout short.

Dark terminal/stopover callouts are horizontally centred on their recorded point.
If two dark callouts would overlap, the later one is moved only the minimum distance
needed vertically, with a 2 px clearance. The renderer evaluates both above and below
the point and chooses the closer valid position; callouts are never shifted sideways.

Light passage-metric labels still use an all-or-none rule for the selected Range /
Whole voyage, but the whole set may choose one of a few shared mirrored offsets from
the route. Every label therefore stays visually consistent with every other label.
The first common offset that keeps all labels inside the map, at least 3 px away from
dark callouts, and clear of each other is used. If no common placement works,
**none of the light labels are drawn** for that selection. This uses only recorded GPX metadata — place
names are deliberately not invented or reverse-geocoded.

Map fitting uses adaptive padding based on the preview size and allows one extra zoom
level compared with the earlier exporter, reducing unnecessary empty space around
shorter tracks while retaining room for callouts.

The **Wide + context** layout is available for Passage and Range scopes when the
selected track belongs to a multi-passage voyage. It splits the 1920 × 1080 card
into two maps:

- the left context map shows the voyage from its start through the end of the
  selected Passage / Range; earlier passages are blue and the current selection
  is orange. Its start callout shows the local voyage-start date/time, while the
  current-stop callout shows the accumulated voyage distance through the selected
  passage/range plus the local arrival date/time. Intermediate passage boundaries
  are marked with small stopover circles, direction arrows are drawn along each
  meaningful passage, and a short perpendicular mileage tick is added at every
  100 NM of cumulative voyage distance. Each tick is labelled with its cumulative
  value, for example `100 NM`, `200 NM`, `300 NM`, and so on
- the right detail map keeps the normal close view, callouts, arrows and passage
  metrics for the selected Passage / Range

Future passages after the selected range are not shown on the context map. The
context map deliberately stays sparse, with only the voyage start and current
stop marked. Whole-voyage scope falls back to the ordinary Wide layout because
the two panels would otherwise duplicate the same information.

The exporter reuses the main Aurora stylesheet and the same navy / sand / paper
visual language as the site. The Story layout is the default, and the dark
footer has a minimum height so the Aurora Voyage Atlas strip remains a deliberate
part of the composition instead of collapsing into a thin text band. The route overlay is drawn into a dedicated canvas
above the Leaflet tiles and the same card DOM is used for both preview and PNG
capture. This avoids the
SVG-transform offset that can occur when html2canvas captures Leaflet vector
paths. Map tiles are muted with simple opacity rather than an export-only image filter,
so the browser preview and downloaded image keep the same visual treatment.

Run the site through an HTTP server, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/voyage-card.html` or use the share/export icon
in the voyage atlas.

The main-site voyage atlas keeps overview mode clean, but when a whole voyage is
selected it shows a dedicated high-z-index marker layer: a hollow Start marker,
small hollow Stopover markers at passage boundaries, and a filled Finish marker.
The Leaflet prefix is disabled on both voyage maps while OpenStreetMap attribution
remains visible.

## Live position

The page currently uses a VesselFinder AIS embed for MMSI `218032280` and links to MarineTraffic as a second public AIS source. Garmin MapShare remains available at `https://share.garmin.com/AS424` for satellite tracking when AIS coverage is absent.

Current identifiers:

- Call sign: `DJ2996`
- MMSI: `218032280`
- ATIS: `9211102996`

The radio identifiers were transferred from Rassvet to Aurora; MarineTraffic and VesselFinder list MMSI `218032280` as AURORA.

## Hull 165 ownership record used on the site

- **1972 – June 2022:** `Katinka II`, Lene & John Mathiesen, Copenhagen, Denmark
- **June 2022 – July 2026:** `Aurora`, Jørn & Alena Kragh, Copenhagen, Denmark
- **July 2026 – present:** `Aurora`, Andrei Iatsuk, Kiel, Germany

## Historical data policy

Surviving Great Dane 28 sources are useful but not perfectly consistent. The site therefore uses approximate language where appropriate — for example **about 4 t** displacement — and keeps a small curated source list rather than presenting every secondary database as equally useful.

## Deployment

The repository is intended for GitHub Pages from the root of `main`. No custom `CNAME` is included yet.

## Legal information and optional external content

The footer links directly to the shared multilingual Impressum and Datenschutz at
`https://deelstuff.com/`. Both documents explicitly cover this domain. Address and
contact values are injected by the Deelstuff build from GitHub Actions Variables;
no postal address is stored in this repository. Update the shared documents when
changing hosting, map layers or external services.

Fonts and Leaflet are served locally from `assets/`, with upstream licences.
Optional embedded content requires a per-page visitor choice through
`external-content.js`; removing the block unloads its iframe. The choice is not
stored. The local map still loads OpenStreetMap tiles when displayed.
