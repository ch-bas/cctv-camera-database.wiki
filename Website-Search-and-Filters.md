How to find cameras on [cctv-database.com](https://www.cctv-database.com/): the search box, the filters, sorting, the quick-view panel, comparing and exporting, plus the brand pages. Everything on the site comes from this repo's data, so what you find there is what you get in [`data/cameras.json`](../blob/main/data/cameras.json) (see [Using the Data](Using-the-Data)).

## The home page at a glance

![The home page](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/home.png)


From top to bottom, the [home page](https://www.cctv-database.com/) has:

- **Search box**, with a row of example searches ("Try: Hikvision 4K, Dahua RTSP, WiFi PTZ, PoE, Frigate, ONVIF"). Clicking one fills in the search.
- **Recently added**: the five newest cameras, with a **View all** link to https://www.cctv-database.com/recent/.
- **Quick filters**: one-click tiles for **Frigate**, **PoE**, **WiFi**, **4K**, **RTSP**, **Verified** and **No subscription**, each with a camera count. Click a tile to turn it on (it highlights); click again to turn it off.
- **Browse by type**: a chip for every camera type (bullet, dome, PTZ, turret, box, panoramic, fisheye, dual-lens, doorbell, covert, floodlight) with its count. Chips toggle the same way.
- **Filters** sidebar on the left and the **results table** on the right.
- **Browse brands**: the eight biggest brands plus a **View all … brands →** link to the [Brands page](#the-brands-page).

### Before the full list loads

When the page first opens it shows a plain, static list of the first 250 cameras. The full interactive database (search, filters, all 29,000+ cameras) is fetched the first time you move the mouse, tap, press a key or focus something on the page. While it loads you'll see *"Loading search, filters and all … cameras…"*. If it fails (a flaky connection, for example), a notice with a **Retry** button appears and the static list stays in place.

## Searching

Type in the box under the headline ("Search by brand, model, feature, protocol..."). Press **`/`** from anywhere on the page to jump to it. Results update as you type.

A camera matches when **every word** you type matches something about it. Words can match:

| You can type | Examples |
|---|---|
| Brand, model or any alias (alternative order number) | `hikvision`, `DS-2CD2387G2-LU`, `p1365` |
| Camera type | `ptz`, `turret`, `doorbell` |
| Resolution | `4mp`, `8mp`, `4k` (matches every camera of 8 MP and up), or the resolution label |
| Protocols, connectivity, power | `onvif`, `rtsp`, `wifi`, `poe`, `battery`, `solar` |
| Night vision type | `ir`, `color`, `hybrid` |
| Environment | `indoor`, `outdoor` |
| IP / IK rating | `ip67`, `ik10` |
| Chipset (SoC), when known | the SoC name from the record |
| Feature tags from the record | words from the camera's features list |
| Integration configs | `frigate`, `home assistant`, `blue iris` (finds cameras that have that config) |

Model codes don't need their punctuation: `ds2cd2387g2lu` finds DS-2CD2387G2-LU. This punctuation-free matching applies to model names and aliases, for terms of three or more letters and digits. Search is not case-sensitive.

Because every word must match, `hikvision 4k` means "Hikvision **and** 4K". Search and the sidebar filters work together.

## The filter sidebar

![Searching "turret 4k" with the filter sidebar on the left](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/home-search-filters.png)


Each filter group is collapsed except **Brand**; click a heading to open it. A small badge on a collapsed heading shows how many options in it are ticked. Long groups show the first few options with **+ Show more** / **− Show less**. **Brand**, **Sensor Format** and **Market** have their own search box inside the group.

The number next to each option is how many cameras you'd get by ticking it, given everything else you've already selected. Options that would give zero results are greyed out but stay in the list, so the list doesn't jump around as you filter.

| Filter | What it does |
|---|---|
| **Brand** | Manufacturer. |
| **Video Type** | `IP` or `Analog (coax)`. Hybrid cameras with both outputs count as both. Records with no connectivity listed appear under neither. |
| **Frame Rate** | `50+ fps`, `30–49 fps` or `Under 30 fps`, from the camera's maximum frame rate. |
| **Field of View** | Panoramic, Wide, Standard or Narrow, from the horizontal angle. A varifocal lens counts at its widest. |
| **Cold Rating** | `-20°C`, `-30°C` or `-40°C or colder`, from the lowest rated operating temperature. |
| **Availability** | `Not discontinued` or `Discontinued`. Records with no status count as not discontinued. |
| **Sensor Size** | Sensor buckets: `1/1.8" or larger`, `1/2"–1/2.7"`, `1/2.8"–1/3"`, `Smaller than 1/3"`. Only cameras whose record states a sensor size appear here. |
| **Sensor Format** | The exact optical format (`1/2.8"`, `1/1.8"`, `1"`…), largest first. |
| **Type** | Form factor: bullet, dome, ptz, turret, box, and so on. |
| **Environment** | Indoor / Outdoor. |
| **Resolution** | `2 MP (1080p)` (anything under 3 MP), `3 MP`, `4 MP (2K)`, `5 MP`, `8 MP (4K)`, `12 MP+`. |
| **Night Vision** | The record's night-vision type: `ir`, `hybrid`, `color`, `none`, or `unknown` (not stated in the record). |
| **IP Rating** | `IP68+` (IP68/IP69), `IP67`, `IP66`, `IP65`, `IP64`, `IP55` (IP55 to IP59). |
| **Integrations** | `Frigate`, `Home Assistant`, `Blue Iris` (a config for that platform exists), `Frigate Verified` (the Frigate config was confirmed working by someone), `Autotracking` (Frigate autotracking supported). |
| **Features** | `PoE`, `WiFi`, `ONVIF`, `RTSP`, `Two Way Audio`, `SD Card Slot`, `Optical Zoom`, `Vandal-rated` (IK08 to IK11), `H.265`, `Color Night Vision`, `No Subscription`, `Battery`, `Solar`, `Has Substream`, `NDAA Compliant`, `Local (No Cloud)`. |
| **Market** | Region codes from the record's `markets` field (`global`, `us`, `eu`, `cn`, …). |

### How filters combine

- **Different groups** combine with AND: Brand = Axis **and** Type = dome.
- **Inside most groups**, ticking several options means OR: Resolution = 4 MP **or** 5 MP.
- **Features** and **Integrations** are the exception: ticking several means the camera must have **all** of them (PoE **and** ONVIF **and** H.265).

A few filters only match what the manufacturer actually states. **NDAA Compliant** matches only cameras recorded as compliant (an unknown status doesn't match), and **Local (No Cloud)** matches only cameras recorded as working locally. A missing value in the data means "not stated", not "no" (see the [FAQ](FAQ)).

### Sharing a filtered list

The address bar keeps your filters, search and sort order, so you can bookmark a filtered list or share it. **Copy link** in the results toolbar copies that address.

### Clearing filters

- Untick an option, or click an active quick-filter tile or type chip again.
- **Reset all** at the top of the sidebar clears every sidebar filter (it appears once something is ticked).
- If nothing matches, the table says *"No cameras match these filters."* with a **Reset filters** link.

On the home page, the active filters are shown by the ticked boxes, the count badges on group headings and the highlighted quick-filter tiles and type chips. (Brand pages also show removable filter chips; see [below](#a-brand-page).)

### On a phone

The sidebar becomes a **☰ Filter** button (with a badge showing how many filters are on). It opens a filter panel; tap **Show … cameras** to close it and see the results.

## Sorting

Above the table:

- **Sort** dropdown: **Brand** (the default), **Model**, **Type**, **Resolution**, **Sensor size**, **Low light (color)**, **IR range**, **Max fps**, **Release year**.
- The **▲ / ▼** button next to it flips ascending/descending.

You can also click these column headings in the table: **CAMERA** (sorts by brand), **TYPE**, **MP**, **SENSOR**, **NIGHT VISION** and **SUBSTREAMS**. Clicking the active heading again flips the direction.

Cameras that don't have a value for the sort field (no stated IR range, say) always go **at the end**, whichever direction you choose. They are never treated as zero.

## The results table

The header line shows how many cameras match ("… cameras") and, when there are more than shown, "Showing first … results".

Each row has:

- a **compare checkbox** (see [Comparing cameras](#comparing-cameras));
- the **brand** and the **model** (the model name links to the camera's full page), with small chips for `CFG` (an integration config exists) and Indoor/Outdoor, and a speech-bubble count when the camera has community notes;
- a short note for cameras without their own RTSP stream: *"coax · local NVR/DVR only"*, *"cloud-dependent · no local RTSP"* or *"vendor app or hub only · no RTSP"*;
- columns **TYPE**, **MP**, **SENSOR**, **CONNECTIVITY**, **POWER**, **NIGHT VISION**, **SUBSTREAMS** (number of sub-streams and the largest one's resolution, or "Main only") and **INTEGRATIONS** (`CFG`, plus a green shield when the Frigate config is community-verified).

**Columns** button: tick or untick columns to show or hide them. Your choice is remembered in your browser.

**Identical columns are folded away.** When a column has the same value for every result (filter to one brand and type, say), it's hidden and the shared values are listed in a strip above the table: *"All … results: …"*. Click **Show anyway** to bring those columns back, and **Collapse redundant columns** to fold them again.

### Loading more

The table shows 50 cameras at a time in a scrollable box. Click **Load 50 more** under it ("Showing … of …" tells you where you are); the view scrolls to the new rows and briefly highlights them. Changing the search, a filter or the sort goes back to the first 50.

## The quick-view panel

![The quick-view panel, opened by clicking a row](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/home-quick-view.png)


Click anywhere on a row (other than the model link or the checkbox) to open a side panel with the camera's details, without leaving the list:

- **Specs**: ID, type, environment, resolution, sensor, SoC, lens, field of view, PTZ/autotracking, night vision (range and lux figures), IP and impact ratings, power and power draw, end of sale / end of support, last verified.
- **Video**: codecs, max fps, sub-streams and each stream's details.
- **Connectivity & Storage**: connectivity, power source, protocols, microSD, NVR compatibility, cloud, NDAA status.
- **Audio & Markets**, **Features**.
- **Integration Configs**: the Frigate config as YAML with a **Copy** button (marked **✓ Verified Config** or **Brand Template**), and the Home Assistant and Blue Iris details when the record has them. Cameras with no config explain why (cloud-dependent, app/hub only, analog/coax) or invite you to contribute one.
- **Sources**: the manufacturer links the specs come from.

**View full page →** opens the camera's own page. Close the panel with **✕**, by clicking outside it, or with **Esc**.

## Comparing cameras

Tick the checkbox on up to **four** rows. The **Compare (n)** button above the table becomes active once two are ticked; it opens a side-by-side **Compare Cameras** view. Close it with **✕ Close** or **Esc**.

While the comparison is open, the page address ends in `#compare=<id>,<id>,…`, but that link only reopens the comparison after the full list has loaded. **To share a comparison, use the Compare page instead**: `https://www.cctv-database.com/compare/?ids=<id>,<id>` always opens directly (see [Comparing Cameras](Website-Comparing-Cameras#sharing-a-comparison)). There's also a separate compare page at https://www.cctv-database.com/compare/ (the **Compare cameras** button under the headline).

## Exporting results

The **CSV** and **JSON** buttons download **every camera matching the current search and filters**, not only the rows on screen:

- **CSV** (`cameras-export.csv`): brand, model, type, megapixels, connectivity, power source, night vision, min lux, min lux colour, IP rating, IK rating, two-way audio.
- **JSON** (`cameras-export.json`): the camera records as the home page has them. This is a slimmed-down list; for full records (configs, streams, sources) use the dataset files or the API in [Using the Data](Using-the-Data).

## Sharable links

- **Sort** is saved in the address: `?sort=<key>&dir=asc|desc` (for example `https://www.cctv-database.com/?sort=ir_range&dir=desc`). The default (brand, A to Z) leaves the address clean.
- **Comparisons**: share them as `/compare/?ids=…` links (above).
- **Search text and filters are not saved in the address.** To share a filtered view, share the search terms or filter choices, or link to a [brand page](#a-brand-page).

## Keyboard shortcuts

| Key | Where | Does |
|---|---|---|
| `/` | Home page, Brands page | Jump to the search box |
| `Esc` | Any page with the quick-view panel or comparison open | Close it |

## Header

On every page:

- **Cameras** (home), **New** (recently added), **Frigate**, **RTSP**, **Compare** and **Articles**. On narrow screens these move into a menu button.
- **Theme toggle** (☀️ / 🌙): switches between dark (the default) and light. Your choice is remembered in your browser.
- **RSS** icon: a feed of newly added cameras.
- **+ Add camera**: opens the "Add a camera" issue form on GitHub.
- **★ GitHub**: this repository.

## The Brands page

![The Brands page](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/brands.png)


https://www.cctv-database.com/brands/ lists every brand, with totals for brands, cameras and cameras with configs.

- **Search brands...** filters the list by name (`/` jumps to it). **Clear search** appears when nothing matches.
- The sort button switches between **A–Z** (grouped by first letter) and **Most cameras**.
- Each brand card shows its camera count and, where relevant, pills for **… configs** (cameras with an integration config), **RTSP paths** (the brand has verified RTSP URL patterns, see [Stream URLs by Brand](Stream-URLs-by-Brand)) and **cloud-only** (every camera of the brand depends on the cloud and none has a local config).
- **Brand missing?** links to adding a camera. A new brand starts with a single camera; see the [FAQ](FAQ).

## A brand page

![A brand page (Axis)](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/brand-page.png)


Each brand has a page at `https://www.cctv-database.com/brand/<slug>/`, for example https://www.cctv-database.com/brand/axis/.

At the top: the brand's total camera count, its camera types with counts, how many models have Frigate/Home Assistant configs, and, when the brand has known stream URLs, a **<Brand> RTSP URL reference →** link.

The full model list loads automatically (until it does, you'll see the first 250 models and "loading search and filters…"). Then you get:

- **Search <Brand> cameras...**: the same search rules as the home page, within this brand.
- The **same filter sidebar** as the home page (and the same **☰ Filter** panel on phones).
- **Sort**: **Resolution ↓** (the default, highest first), **Resolution ↑**, **Model A–Z**, **Model Z–A**.
- **Active filter chips** above the table, one per filter, e.g. `Type: dome`, `Res: 4 MP (2K)`, `NV: ir`, `IP: IP67`, `PoE`, or your search text in quotes. Click a chip's **×** to remove it; **Clear all** appears when more than one is active.
- A table with **Model**, **Type**, **Resolution** and **Night Vision**. Models are tagged **✓ Frigate** (verified Frigate config) or **CFG** (config available, not yet verified), plus Indoor/Outdoor, the SoC when known and **Support ends <year>** when the manufacturer has announced it.
- **Load 50 more** at the bottom, and the same quick-view panel when you click a row.

Compare checkboxes, the column picker and CSV/JSON export are only on the home page.

## Spotted a wrong spec?

Open a **Correct an existing entry** issue from [the issue chooser](../issues/new/choose) with a link to the official source. Missing cameras go in an **Add a camera** issue. See [Reporting a Working Config](Reporting-a-Working-Config) to confirm a Frigate config works for you.

_Screenshots taken October 2026; counts and layout may have changed since._
