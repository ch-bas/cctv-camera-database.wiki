The website can line up **2 to 4 cameras** side by side, field by field, straight from the dataset. Nothing is scored, ranked or guessed: you see what each datasheet states, and a dash where it states nothing.

There are two ways to compare:

| | Where | Best for |
|---|---|---|
| **Compare page** | https://www.cctv-database.com/compare/ | The full, grouped comparison with a "Show only differences" toggle and a shareable link |
| **Quick compare** | The search results on the [homepage](https://www.cctv-database.com/) | A short side-by-side of cameras you ticked while browsing |

## The Compare page

![Comparing three cameras](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/compare.png)


Open https://www.cctv-database.com/compare/ (it's **Compare** in the site header and footer, and the **Compare cameras** button on the homepage).

### Adding cameras
1. Type at least two characters of a brand or model into **Search a camera to add…**.
2. Up to 8 matches appear, each with its brand, model and camera type. Click one to add it.
3. The box changes to **Add another…**. Keep going until you have the cameras you want.

The comparison table appears as soon as two cameras are selected. With one camera you'll see "Add one more camera".

### The limit
You can compare **up to 4 cameras**. Once four are selected the search box disappears; remove one to add a different camera.

### Removing cameras
Each selected camera is shown as a chip (brand above, model below) with a **✕** button. Click it to drop that camera from the comparison.

## Reading the comparison table

Each column is one camera. The column header shows the brand, the model (a link to that camera's own page) and badges for its resolution and type. The **Spec** column on the left stays in place when you scroll sideways, which helps on phones.

Rows are grouped into sections:

| Group | Rows |
|---|---|
| **Imaging** | Resolution, 4K, Sensor, Lens, Optical zoom, Field of view, WDR, Max FPS, Codecs, Main stream, Substream, H.265 |
| **Night vision** | Type, IR range, Min. lux, Min. lux (color) |
| **Connectivity & protocols** | Connectivity, Protocols, PoE, RTSP, ONVIF, ONVIF port, RTSP URL (main) |
| **Power** | Power source, Power method, PoE class, Consumption |
| **Storage & audio** | microSD, NVR compatible, Cloud storage, Cloud dependency, Microphone, Speaker, Two-way audio |
| **Physical** | IP rating, IK rating, Environment, Dimensions, Weight, Operating temp |
| **Integrations & more** | Frigate, Frigate autotracking, Home Assistant, PTZ autotracking, NDAA compliant, SoC, Markets, Last verified |

Some row labels have a tooltip with more detail. Hover over **Substream**, for example, to see "The stream Frigate uses for detection", or over **RTSP URL (main)** to see "Replace {user}, {pass} and {ip}".

### What the symbols mean
A legend under the table explains the symbols:

| Symbol | Meaning |
|---|---|
| Green check | Supported |
| Orange warning | Partial / unverified |
| Grey cross | Not supported |
| **—** | Not documented |

A dash is not a "no". It means the datasheet doesn't state that value (see the [FAQ](FAQ)). The **Frigate** row has three states: a check captioned "Community-verified", a warning captioned "Config, not yet verified", or a cross captioned "No config". See [Reporting a Working Config](Reporting-a-Working-Config) to turn a warning into a check.

### Differences at a glance
Above the table, a line such as *"7 specs differ (marked in the left margin) · identical rows are dimmed"* tells you how many rows differ between the selected cameras. In the table:

- rows where the cameras **differ** have a coloured marker on the left edge of the row label;
- rows where every camera has the **same** value are dimmed.

### Show only differences

!["Show only differences" on: only the rows where the cameras differ remain](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/compare-differences.png)

Tick **Show only differences** (to the right of that line) to hide every identical row and keep just the ones that set the cameras apart. Untick it to bring the full table back. A group with no differing rows disappears completely while the toggle is on.

### Hidden empty rows
A row is left out entirely when **none** of the selected cameras has data for it. If you compare two cameras with no published weight, for example, there's no Weight row. If even one camera has a value, the row is shown, with dashes for the others.

## Sharing a comparison

The Compare page keeps your selection in the address bar, so the URL is always a link to the comparison you're looking at:

```
https://www.cctv-database.com/compare/?ids=<id>,<id>[,<id>,<id>]
```

Each `<id>` is a camera's dataset id: the same slug as in its page URL, `https://www.cctv-database.com/camera/<id>/`. Separate ids with commas. Only the first four are used.

**Example:** a Reolink, a Hikvision and a Dahua 4K camera:

```
https://www.cctv-database.com/compare/?ids=reolink-rlc-810a,hikvision-ds-2cd2387g2-lu,dahua-ipc-hdw3849h-as-pv
```

You can also build these links yourself, from a script or a forum post, using ids from [`data/cameras.json`](../blob/main/data/cameras.json). An id that doesn't match any camera is skipped, so double-check the spelling if a column is missing. The **Show only differences** setting isn't saved in the link, so anyone opening it sees the full table.

## Quick compare from the search results

On the homepage, every row in the camera list has a small checkbox on its left (tooltip "Add to compare").

1. Tick up to **4** cameras. Clicking the box again unticks it. Once four are ticked, further ticks are ignored.
2. Click **Compare (N)** in the toolbar above the list. It stays greyed out until at least two cameras are ticked.
3. A **Compare Cameras** window opens with one column per camera. Values that are the same for every camera are greyed so the differences stand out.
4. Close it with **✕ Close**, the Escape key, or a click outside the window. Your ticks are kept, so you can change them and compare again.

The quick compare covers a shorter list of specs (brand, model, type, resolution, sensor, lens, FOV, night vision, min. lux, connectivity, power, IP and IK rating, NDAA, two-way audio, protocols, storage and Frigate). It has no groups and no "Show only differences" toggle. For those, and for a cleaner link to share, rebuild the comparison on the Compare page using the `?ids=` format above.

## Tips
- To compare cameras from one brand, start on that brand's page (from https://www.cctv-database.com/brands/) to find the models, then copy their ids from the camera page URLs into a `?ids=` link.
- If a value looks wrong, open a **Correct an existing entry** issue from the [issue chooser](../issues/new/choose) with a link to the official source.

_Screenshots taken October 2026; counts and layout may have changed since._
