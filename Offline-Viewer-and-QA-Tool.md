The dataset repo ships two small browser tools that work without the website:

| Tool | For | File |
|---|---|---|
| **Offline viewer** | Browsing, filtering and exporting the dataset on your own machine, with no internet | [`docs/demo.html`](../blob/main/docs/demo.html) + [`docs/cameras.json`](../blob/main/docs/cameras.json) |
| **QA grid** | Contributors checking camera data for gaps and mistakes before opening a PR | [`tools/qa.html`](../blob/main/tools/qa.html) + [`tools/qa-validator.js`](../blob/main/tools/qa-validator.js) |

Both are single HTML files with no build step and no dependencies. Neither sends your data anywhere.

For the full experience (camera pages, compare pages, config generator, always-current data) use https://www.cctv-database.com/.

---

## Offline viewer (`docs/demo.html`)

### Getting it

You need two files side by side: `demo.html` and `cameras.json`. Any of these works:

- **Clone the repo**: `git clone https://github.com/ch-bas/cctv-camera-database.git`, then go to its `docs/` folder.
- **Download a release**: the "Source code" archive on any [release](../releases) contains the `docs/` folder at that version.
- **Just the two files**: download [`docs/demo.html`](../blob/main/docs/demo.html) and [`docs/cameras.json`](../blob/main/docs/cameras.json) into the same folder.

### Running it

Serve the folder with any static web server and open `demo.html`. The simplest:

```sh
cd docs
python3 -m http.server
# then open http://localhost:8000/demo.html
```

`npx serve`, `php -S localhost:8000` or any other static server works too.

**Why not just double-click it?** The page loads its data with a `fetch('cameras.json')` request at startup. Browsers block that kind of request for pages opened directly from disk (`file://`), so you'd only see the error screen. Serving over `http://localhost` avoids this.

### What you see

![The offline viewer (docs/demo.html)](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/offline-viewer.png)


A blue banner across the top reads *"This is an offline snapshot. For the latest version, visit cctv-database.com."* It's a reminder that the viewer shows whatever `cameras.json` you gave it, not live data.

Below the header (with **+ Add camera**, which opens the add-camera issue form, and **★ GitHub**) is a stats bar: total cameras, brands, **4K+**, **WiFi**, **no subscription**, and **with configs**. Clicking **with configs** toggles the *Frigate compatible* filter.

### Search

The search box (*"Search brand, model, feature…"*) matches anywhere in a camera's brand, model, type, aliases and feature list. Press <kbd>/</kbd> anywhere to jump to it.

### Filters

Each dropdown shows how many cameras have each value. The multi-select ones (marked below) let you tick several values and have their own search box.

| Filter | Type | Matches |
|---|---|---|
| **All brands** | multi | any of the ticked brands |
| **All types** | multi | any of the ticked camera types |
| **Night vision** | single | night-vision type (e.g. `ir`, `color`, `hybrid`) |
| **Any resolution** | single | **12MP+**, **4K (8MP)** (8 to under 12 MP), **4-5MP** (3 to under 8 MP), **1080p (2MP)** (1 to under 3 MP) |
| **All power** | multi | any of the ticked power sources (PoE, DC, USB, Battery, Solar, AC) |
| **All markets** | single | cameras sold in that market |
| **Sensor size** | multi | coarse tiers: `1/1.8" or larger`, `1/2"–1/2.7"`, `1/2.8"–1/3"`, `Smaller than 1/3"` |
| **Sensor format** | multi | exact optical format parsed from the sensor text (e.g. `1/2.8"`) |
| **Environment** | multi | Indoor / Outdoor |
| **IP rating** | multi | buckets: IP68+, IP67, IP66, IP65, IP64, IP55 |
| **Integrations** | multi | Frigate, Home Assistant, Blue Iris, Frigate Verified, Autotracking (**all** ticked must match) |
| **Features** | multi | PoE, WiFi, ONVIF, RTSP, Two Way Audio, SD Card Slot, Vandal-rated, H.265, Color Night Vision, No Subscription, Battery, Solar, Has Substream, NDAA Compliant, Local (No Cloud) (**all** ticked must match) |
| **Frigate compatible** | checkbox | cameras that have a Frigate config |

Active filters appear as chips under the dropdowns; click a chip's **✕** to remove just that one. **Reset all** clears the search box, every filter and the Frigate checkbox.

Your search and filters are written into the address bar (after `#`), so you can bookmark or share a filtered view of your local copy.

### The table, sorting and pages

Columns: **Brand**, **Model** (with a **CFG** badge when the camera has integration configs), **Type**, **MP**, **Sensor**, **Connect**, **Power**, **Night**, **IP**, **IK** and **2-Way**. Click any column header to sort by it; click again to reverse. The default sort is by brand.

Results show **25 per page**. Use **‹ Prev**, **Next ›**, the page numbers, or the <kbd>←</kbd> <kbd>→</kbd> arrow keys. The count on the left reads e.g. "1,234 of 29,000+ cameras" while filters are active.

### Detail drawer

Click any row to open a side panel with that camera's full record, grouped into:

- **Specs**: ID, type, resolution, sensor, lens, field of view, night vision (range and minimum lux), IP and IK rating, power method and draw
- **Video**: codecs, max FPS, and each stream (resolution, fps, codec)
- **Connectivity & Storage**: connectivity, power source, protocols, microSD, NVR compatible, cloud
- **Audio & Markets**
- **Features**
- **Integration Configs**: a ready Frigate YAML snippet (record and detect inputs, detect size), plus Home Assistant integration and Blue Iris profile when present
- **Sources**: links to the datasheets the record was built from

Close it with **✕**, by clicking outside it, or with <kbd>Esc</kbd>.

### Compare

Tick the checkbox at the start of up to **4** rows (a fifth tick is refused). The **Compare (n)** button becomes active once two are ticked. It opens a side-by-side *Compare Cameras* table covering brand, model, type, resolution, sensor, lens, FOV, night vision, connectivity, power, IP rating, two-way audio, protocols, storage and Frigate support. Close it with **✕ Close**, a click outside, or <kbd>Esc</kbd>.

### Export the current view

- **↓ CSV** downloads `cameras-export.csv` with brand, model, type, megapixels, sensor, connectivity, power source, night vision, IP rating, IK rating and two-way audio.
- **↓ JSON** downloads `cameras-export.json` with the full records.

Both export **every camera matching the current search and filters** (not just the visible page), in the current sort order.

### Light / dark mode

The **🌙 / ☀️** button in the header switches theme. Your choice is remembered in the browser.

### If the data doesn't load

The table shows *"Loading cameras…"* while it reads `cameras.json`. If that fails (file missing, opened via `file://`, invalid JSON), it shows **Failed to load data** with the browser's error message. Check that `cameras.json` sits next to `demo.html` and that you're using a local server.

### Refreshing the snapshot

The viewer is only as current as its `cameras.json`. To update it, replace that file with a newer one:

- the `cameras.json` attached to the latest [release](../releases) (same file as [`data/cameras.json`](../blob/main/data/cameras.json)), or
- pull the latest repo; `docs/cameras.json` is regenerated on every build and is identical to `data/cameras.json`.

The expected format is the standard aggregate: **one JSON array of camera records**. Anything shaped like `data/cameras.json` works, including a filtered subset you made yourself. See [Using the Data](Using-the-Data) for the formats.

---

## QA grid (`tools/qa.html`)

![The QA grid (tools/qa.html)](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/qa-tool.png)


A local preview and inconsistency spotter for anyone editing camera JSON. It shows the dataset as one wide table (one row per camera, one column per field) and highlights what looks missing or wrong, **before** you open a PR. The page header says it plainly: *"nothing leaves your machine"*.

### Opening it

Open `tools/qa.html` from a clone of the repo. You can load data in two ways:

- **Automatically**: if you serve the repo root with a local server (e.g. `python3 -m http.server` from the repo root, then open `http://localhost:8000/tools/qa.html`), it tries `../docs/cameras.json`, then `cameras.json`, then `../data/cameras.json`, and loads the first one it finds.
- **File picker / drag and drop**: click the *"Drop camera JSON files here"* box, or drag files onto it. It accepts the aggregate `cameras.json` **or** individual `cameras/<brand>/<model>.json` files, and you can pick several at once. Files that aren't a camera or a camera array are skipped with a notice. This works even when you double-click `qa.html` from disk.

Duplicate IDs are dropped (the first one loaded wins). The header then shows how many cameras are loaded, from where, and the date of the schema validator in use.

> **Tip:** gaps are judged against the *other cameras you loaded*. To check your edits against their siblings, run `npm run build` first (it regenerates `data/cameras.json` and `docs/cameras.json` from the `cameras/` folder) and load the full aggregate, rather than loading only your changed file.

### Narrowing the grid

- **Search** (*"Filter brand, model, id…"*, or press <kbd>/</kbd>)
- **All brands** and **All types** dropdowns
- **Frigate** state: *✓ verified*, *generated (unverified)*, *partial (no RTSP template)*, *no config*
- **Paste IDs**: paste a list of camera IDs (one per line, or comma/space separated). While it's non-empty it **overrides the other filters** and shows exactly those cameras.
- **Flagged only**: hide rows with no gap, warning or error

Click any column header to sort. The grid renders at most **500 rows**; narrow by brand, type or ID list to see the rest.

Columns: id, brand, model, schema, type, mp, max res, sensor, lens, fov°, night, ir m, min lux, ip, ik, power, w, codecs, max fps, main stream, sub streams, mic, 2-way, sd gb, protocols, frigate, src# (number of sources), and Δ (diff, see below). Hover a highlighted cell to see why it's highlighted.

### Colour legend

| Colour | Meaning |
|---|---|
| Red | **rule violation**: almost certainly wrong |
| Orange | **suspicious**: check the datasheet |
| Purple | **gap**: siblings in the same brand + type have this field, this camera doesn't |
| Dim `—` | absent everywhere: fine, the project prefers omitting a value to guessing |

### Gap highlighting

Missing fields are allowed (omit rather than guess), so the tool only flags a gap when it's probably an oversight. Cameras are grouped by **brand + type**. In groups of 3 or more, if at least **60%** of the group has a field, the members without it get a purple cell. That usually means the value was in the datasheet and got missed.

### Outlier flags

Built-in consistency rules, each shown on the relevant cell:

| Rule | Severity | Flags when |
|---|---|---|
| `poe-class-power` | error | power draw exceeds the claimed PoE class (802.3af over 12.95 W, 802.3at over 25.5 W) |
| `ir-no-range` | warning | night vision is `ir` or `hybrid` but no IR range is given |
| `lux-high` | warning | `min_lux` above 1 (likely a unit or field mix-up) |
| `sub-gt-main` | error | a sub stream has a higher resolution than the main stream |
| `stream-gt-sensor` | error | a stream is larger than the camera's max resolution |
| `fps-gt-max` | warning | a stream's fps is above `video.max_fps` |
| `watts-nonpos` | error | power draw is zero or negative |
| `frigate-real-ip` | error | the RTSP template contains a literal IP address (use `{ip}`) |
| `frigate-real-creds` | error | the RTSP template contains a literal password (use `{pass}`) |
| `frigate-no-ip-placeholder` | warning | an RTSP template has no `{ip}` placeholder |
| `frigate-substream-dup` | warning | `best_substream` is identical to the main template |
| `detect-upscale` | warning | the Frigate detect size is larger than every known stream |

The issues bar above the grid summarises the current view (e.g. "2 rule violation(s) 5 suspicious · 12 gap(s)", or "✓ no rule violations in current view"). Click it to expand a list of every issue, errors first; click an issue to scroll to and flash that camera's row.

### Schema validation in the browser

The **schema** column checks every loaded camera against the repo's [`schema/camera.schema.json`](../blob/main/schema/camera.schema.json): **✓** if valid, **✗ n** with the error count if not (hover for the messages). Schema errors also appear in the issues list.

The check runs from [`tools/qa-validator.js`](../blob/main/tools/qa-validator.js), a pre-compiled copy of the schema, so it works fully offline. If that file is missing the column shows **n/a**. After **any schema change**, regenerate it:

```sh
npm install                 # repo dev dependencies (ajv, ajv-formats)
npm i --no-save esbuild     # also needed by the generator
node tools/build-qa-validator.js
```

### Frigate column and preview

The **frigate** column shows each camera's config state: *✓ verified*, *generated*, *partial*, or empty. A strip above the grid totals Frigate coverage for the current view. Click a frigate cell to preview the YAML generated from that record, with **Copy YAML** and **Report a test result ↗** (opens the [verify-a-Frigate-config form](Reporting-a-Working-Config) pre-titled for that camera).

### Diff against the published data

Once data is loaded, a bar offers **Diff vs baseline**. By default the baseline is the current `docs/cameras.json` on the `main` branch (fetched from GitHub, so this one step needs internet). Use **baseline file…** to compare against a local `cameras.json` instead, e.g. an older release.

The result shows "+n new ~n modified −n removed vs baseline". The **Δ** column marks each row `+` (new), `~n` (n fields changed; hover for old → new values) or `=` (unchanged). IDs present in the baseline but missing locally are listed separately, and **Changed only** filters the grid to what your edits would ship.

### Using it before a PR

1. Edit or add files under `cameras/<brand>/`.
2. Run `npm run build` to regenerate the aggregate.
3. Open the QA grid and load `docs/cameras.json` (or `data/cameras.json`).
4. Click **Diff vs baseline**, then **Changed only**, to see just your cameras.
5. Fix every red cell and any **✗** in the schema column. Check orange and purple cells against the datasheet; fill a gap only if the datasheet actually states the value.
6. Run `npm run lint` too (the QA grid is a visual aid, not a replacement for the repo's checks), then open your PR.

See [`CONTRIBUTING.md`](../blob/main/CONTRIBUTING.md) for the full contribution rules. The design notes behind both tools are in [`tools/plan-demo-and-tools.md`](../blob/main/tools/plan-demo-and-tools.md).

_Screenshots taken October 2026; counts and layout may have changed since._
