Every camera in the dataset has its own page on the website at `https://www.cctv-database.com/camera/<id>/`, where `<id>` is the record's `id` (see [Using the Data](Using-the-Data#finding-a-camera)). For example:

**https://www.cctv-database.com/camera/hikvision-ds-2cd2387g2-lu/**

This page walks through what you'll find there, top to bottom. Every section is built from the camera's record. **If a field is missing from the record, its row or section is left out:** a missing value means "unknown", never "no".

## Header

![Top of a camera page (Hikvision DS-2CD2387G2-LU)](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/camera-page.png)


- **Breadcrumb**: `Home › <Brand> › <Model>`. The brand links to that brand's page.
- **Title**: brand and model, with a subtitle such as *4K UHD Outdoor Turret Camera* (resolution, environment, type).
- **Status and NDAA chips** (top right, only when they apply):
  - **Announced** or **Discontinued**, from the record's `status`.
  - **NDAA compliant** when `ndaa_compliant` is `true` (hover text: Section 889, manufacturer-stated, verify independently for procurement).
  - **Not NDAA compliant** when it's `false`.
  - No NDAA chip at all when the field is absent, because the manufacturer hasn't said.
- **Tags**: brand, type, environment (Indoor / Outdoor) and connectivity (Ethernet, WiFi, …).
- **VERIFIED** badge with *"Verified on &lt;date&gt;"*, shown when the record lists at least one source. It reads *"Camera data verified (checked against sources)"* and is about the **spec data**. It says nothing about whether the Frigate config has been tested; that has its own badge (see below). The date is the record's `last_verified`.
- **Summary sentence**: a short description generated from the specs, for example resolution, type, night vision, IP rating, lens, connectivity, power and protocols. If the record has a Frigate config, it ends with *"A ready-to-use Frigate configuration is included."*

## Quick answers

A box with the facts people search for most. A row appears only when the record supports it:

| Row | What it shows |
|---|---|
| **RTSP URL (main stream)** | The camera's own `rtsp_url_template`, with a **Copy** button. |
| **RTSP URL (substream)** | `best_substream`, with a **Copy** button. |
| **ONVIF** | *Supported*, plus the ONVIF port and the PTZ move type when the record has them. |
| **Substream** | Resolution, fps and codec of each secondary stream listed in `video.streams`. |
| **Frigate** | *Community-verified config (Frigate x.y)*, *Config available (not yet community-verified)* or *Brand-default config (not camera-verified)*, with a **View config ↓** link to the integration section. |

Below the RTSP rows is a reminder to replace `{user}`, `{pass}` and `{ip}` with your camera's username, password and IP address.

**Brand fallback.** When a camera has no model-specific stream path but its brand has a verified pattern (see [Stream URLs by Brand](Stream-URLs-by-Brand)), the RTSP rows show the brand's typical path instead. They're labelled *"&lt;Brand&gt;'s typical path"* and link to the brand's RTSP reference page at `https://www.cctv-database.com/rtsp/<brand>/`. This is only done for cameras that stream locally, not for cloud-only or analog models.

## Spec strip and section tabs

A row of headline figures follows: **Resolution**, **Max resolution**, **Max FPS**, **Connectivity**, **Protocols**, **Streaming** (when RTSP is listed) and **Storage** (when it has a microSD slot).

Under it are tabs: **Overview**, **Specifications**, **Integration**, and, when the record has them, **Sources** and **Community notes**. They jump to that part of the page. Nothing is hidden, so everything is also there if you just scroll.

## Specifications

The spec table is split into up to four groups. A row is left out when the record has no value for it.

| Group | Rows |
|---|---|
| **CORE** | Type, Environment, Resolution, Max resolution, Sensor, SoC, Lens (focal length, aperture, *varifocal*), Field of view, Autotracking, Night vision, IP rating, Impact rating (IK, *IEC 62262*), Frigate autotracking, Released, End of sale, End of support, Last verified |
| **VIDEO** | Codec, Max FPS, Sub-streams (count and max resolution), then one row per stream in `video.streams` (for example *Main stream*, *Sub stream (detect)*: resolution @ fps (codec)) |
| **POWER & CONNECTIVITY** | Connectivity, Power source, Power method, Power draw (watts, plus PoE class when known), Protocols |
| **STORAGE & AUDIO** | microSD (*Yes (up to N GB)* / *Yes* / *No*), NVR compatible, Cloud, Microphone, Two-way audio |

Notes on a few rows:

- **Night vision** packs the type, range and lux into one line, for example `color · 30m · 0.0005 lux color`.
- **Autotracking** shows *Camera-side (onboard)* or *No onboard tracking*, plus the ONVIF PTZ move type when there is one.
- **Two-way audio** can read *Yes (via external mic)* or *Yes (via external speaker)* when the camera needs add-on hardware for it.
- When any codec or stream is H.265, the VIDEO group shows a warning: *"H.265 stream — may need HW acceleration / go2rtc decoding on older setups."*

## Features

The record's `features` list, shown as tiles (for example *130 dB WDR*, *AcuSense human/vehicle classification*).

## Frigate / Integration

![The Frigate / Integration section with the "Did this configuration work?" box](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/camera-frigate.png)


This section depends on what the record has.

### When there is a Frigate config

**Chips** at the top describe the config:

| Chip | Meaning |
|---|---|
| **Verified config** | Someone confirmed this camera-specific config works (`verified: true`). Followed by *"by &lt;tester&gt;"* when credited. |
| **Brand template** | A camera-specific config generated from the manufacturer's documented path, not yet tested. |
| **Brand default** + **Not camera-verified** | The record has no stream path of its own, so the brand's verified pattern is used. Includes a link to the brand's RTSP reference. |
| **Autotracking ✓** / **No Frigate autotracking** | Whether Frigate's PTZ autotracking works with this camera, when known. |

Then, when present:

- **Recommended input**: the record's `recommended_stream_type`, with *"tested on vX"* if a tested version is recorded.
- **RTSP configuration**: the main-stream URL, with a **Copy** button.
- **Sub-stream (detect)**: the substream URL, with a **Copy** button.
- **Full Frigate config**: a ready-to-paste YAML block, with its own **Copy** button (shows *Copied!*).

Above the YAML block is one of two labels:

- **✓ Community-verified** (with *· Frigate x.y* when the tested version is known): the config was confirmed working. Hovering shows who confirmed it.
- **generated · untested — verify it →**: nobody has confirmed it yet. The link opens the **✅ Verify a Frigate config** issue form on GitHub. See [Reporting a Working Config](Reporting-a-Working-Config).

**What's in the YAML:**

- **Untested configs** use Frigate's recommended go2rtc restream layout: go2rtc connects to the camera once, and Frigate reads `rtsp://127.0.0.1:8554/<name>` with `preset-rtsp-restream`. The main stream gets `record` and the substream gets `detect`; with no substream, the main stream does both.
- **The camera name** in the YAML comes from the record id (for example `hikvision_ds_2cd2387g2_lu`).
- **Detect size** is filled in only from the record's real substream resolution, capped at 5 fps, with the comment `# sized to this camera's substream spec`. If the substream resolution isn't known, the `detect` block is left out and Frigate uses the stream's native size.
- **PTZ cameras** with ONVIF and a known ONVIF port also get an `onvif:` block, so Frigate's PTZ controls appear.
- **Recording**: a commented reminder that recording is off by default in Frigate, with the lines to enable it.
- **Verified configs** are shown exactly as tested, with direct camera inputs and the record's own `detect` block. They are not rewritten into the restream layout. Configs whose `recommended_stream_type` is `rtsp` or `ffmpeg` also keep direct inputs.

Any Frigate `notes` from the record appear under the YAML.

**Configuration status** is a three-step tracker: **Generated → Untested / Tested → Verified**. Only the first step is lit until the config is community-verified.

**DID THIS CONFIGURATION WORK?** lets you report back without a GitHub account:

- Click **Yes, it works** or **No, it doesn't**.
- Optionally fill in *Software version*, *Stream used* (Main / Sub), what you had to change or what went wrong, and a *Name or handle for credit*.
- Complete the captcha, then **Submit report**. The report is filed for review, and you get a **Track on GitHub →** link when one is available.
- Prefer GitHub? Use **Open a prefilled issue instead →**. It opens an issue with the camera, its id and a short config hash already filled in, so maintainers know exactly which version of the config you tested.

### When there is no Frigate config

You get one of these instead:

| Case | What you see |
|---|---|
| Local streaming, and the brand has a verified RTSP pattern | A generated Frigate YAML built from the brand's path, with **Brand default** / **Not camera-verified** chips, a **Copy** button and a link to the brand's RTSP reference |
| **Cloud-dependent device** | A notice that the camera relies on cloud services and can't be integrated locally with Frigate, Home Assistant local or Blue Iris |
| **Vendor app or hub only** | No open stream. It records to its microSD card or hub and is viewed in the vendor's app; some models reach Home Assistant or RTSP through the vendor's hub |
| **Analog / coax camera** | An HD-over-coax camera: integrate it through your DVR/NVR's stream, not the camera directly |
| **No config contributed yet** | The camera supports RTSP/ONVIF but nobody has added a config. **Share a config →** opens the website's contribute form, or use **or on GitHub →** |

### Home Assistant and Blue Iris

When the record has them, they appear under the Frigate part of the same section:

- **Home Assistant**: the integration name (for example `onvif`) and connection type, ✓/✗ for *Doorbell press entity*, *Two-way audio* and *ONVIF motion events* when known, and any notes.
- **Blue Iris**: the profile to pick (for example *Hikvision*) and any notes.

These are shown as information, not as copyable YAML.

## Sources

Shown when the record has `sources`. Each source is a card labelled by kind:

| Card | Badge |
|---|---|
| Datasheet (PDF) | PDF |
| ONVIF Profile (onvif.org) | ONVIF |
| Community (this project) | Community |
| Product page (anything else) | Official |

Each card shows the domain and a **View** link. The intro reads *"Evidence and documentation for this camera."*

## Community notes

User-reported quirks (stream paths missing from the datasheet, firmware bugs, settings you need to change). They're labelled *"Reported by users. Not from the datasheet, not verified by the project."*

Each note shows its category, firmware (if given), *reported by &lt;handle&gt;* and date. It also shows either a **source** link or *tested on own device*.

Below the notes, or on its own when there are none, is a link to report a quirk on the website (**Report it →**) or **or on GitHub →**. The GitHub link opens the **🔧 Report a quirk / behavior** form.

## Frequently asked questions

A collapsible list of plain-language Q&As written from the record, for example:

- *What is the RTSP URL for the …?*
- *Does the … support ONVIF?*
- *What is the …'s substream resolution?*
- *Does the … work with Frigate?*
- *What resolution does the … record?*
- *Does the … have night vision?*
- *Is the … weatherproof?*
- *How is the … powered?*
- *Is the … NDAA compliant?*
- *Does the … have a microSD card slot?*

A question only appears when the record has the data to answer it. For example, ONVIF is only ever answered "Yes", and NDAA only when the manufacturer has stated it either way.

## Corrections and dataset info

A footer box reads *"CCTV Database is community-driven and CC0. Help keep this database accurate."* It shows:

- **Dataset version**: the date of the data build the page was made from.
- **Added on**: when the camera first entered the dataset.
- **Improve this page**: opens the website's correction form with the camera filled in. **or on GitHub →** opens a prefilled *Correction: &lt;id&gt;* issue that asks what's wrong and for a source URL confirming the correct value.

Please always include an official source (datasheet or product page) with a correction.

## Similar and related cameras

- **SIMILAR CAMERAS**: up to five cameras from **other** brands with a close match on type, resolution, connectivity and environment. Current models are preferred. On a discontinued camera's page the heading reads **SIMILAR CAMERAS (CURRENT ALTERNATIVES)**.
- **MORE &lt;BRAND&gt; CAMERAS**: up to 12 other models from the same brand, the camera's alphabetical neighbours by model name. Below them is **View all &lt;Brand&gt; cameras →**.

## Comparing cameras

There's no compare button on the camera page itself. To compare up to four cameras side by side, you can:

- Tick **Add to compare** on rows in the camera list on the [homepage](https://www.cctv-database.com/), then click **Compare (n)**.
- Use the [compare page](https://www.cctv-database.com/compare/). Search and add cameras there; the selection is kept in the URL (`?ids=id-a,id-b`), so you can share a comparison.

## Getting the record as JSON

The camera page doesn't link to the raw record, but the same data is available as JSON:

- `https://www.cctv-database.com/api/cameras/<id>.json`, the full record (for example [hikvision-ds-2cd2387g2-lu.json](https://www.cctv-database.com/api/cameras/hikvision-ds-2cd2387g2-lu.json)).
- The source file in this repo under [`cameras/<brand>/`](../tree/main/cameras).

See [Using the Data](Using-the-Data) for all formats.

## Renamed and removed cameras

Camera ids sometimes change: a duplicate is merged, a model code is corrected, or a record is split by lens size. Old camera URLs keep working:

| Situation | What the old URL does |
|---|---|
| The camera was renamed or merged into another record | **301** permanent redirect to the surviving camera's page |
| The camera was removed, but its brand is still in the dataset | **301** redirect to the brand's page |
| The whole brand was removed | **410 Gone** |

Any other unknown URL shows a *404 — Page not found* page. So a bookmarked or linked camera page lands somewhere sensible rather than breaking. If you use the data programmatically, match cameras by `model` and `aliases` rather than storing ids forever (see [Using the Data](Using-the-Data#finding-a-camera)).

## Updates

The website is rebuilt from the dataset on each release. A fix merged here shows up on the camera page after the next release and site update, not instantly.

_Screenshots taken October 2026; counts and layout may have changed since._
