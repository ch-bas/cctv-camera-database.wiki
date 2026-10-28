Beyond search, camera pages and compare, **[cctv-database.com](https://www.cctv-database.com/)** has a set of tool pages, feeds and machine-readable files. This page lists all of them and what each one does.

## Finding your way around

The **header** links to **Cameras** (the home page search), **New**, **Frigate**, **RTSP**, **Compare** and **Articles**. On narrow screens these move into a menu button. The right-hand side of the header has:

- a **theme toggle** (sun/moon icon), described under [Dark and light theme](#dark-and-light-theme)
- an **RSS icon** for the [new-cameras feed](#rss-feed)
- **+ Add camera**, which opens the "add a camera" issue form on GitHub
- **★ GitHub**, which links to this repository

The **footer** groups the rest:

| Group | Links |
|---|---|
| Browse | Cameras, Brands, New, Compare, Articles |
| Tools & Data | Frigate configs, RTSP URLs, JSON API, RSS feed |
| Project | About, Contribute, GitHub, CC0 1.0 license |
| Legal | Contact, Privacy, Imprint, Cookie settings |

The Frigate configs, RTSP and Recently added pages each have a search box. Press **`/`** anywhere on those pages to jump to it.

## Frigate configs

![The Frigate configs page](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/frigate-configs.png)


**https://www.cctv-database.com/frigate-configs/**

This page lists every camera that has a Frigate config: either a ready-to-copy RTSP URL template, or a community-verified config (some verified configs use go2rtc instead of a plain RTSP URL). The intro and two stat cards show how many are **Configs ready to use** and how many are **Community verified**.

- **Filter pills**: **All**, **Verified** and **Generated**, each with its count.
- **Sort toggle**: **Verified first** (the default) or **A–Z by brand**.
- **Search**: "Search brand or model...".
- **Table columns**: CAMERA (brand and model), RESOLUTION (8 MP and above is highlighted), TYPE, FRIGATE CONFIG and TESTED.
  - FRIGATE CONFIG shows a green **✓ Verified** badge if someone confirmed the config on that camera, or a grey **generated** badge if it was built from the manufacturer's documented stream path.
  - TESTED shows who verified it and with which Frigate version (e.g. `@handle · Frigate 0.17`), or "—" for generated configs.
- Click a row to open the camera's page, which has the full config.
- Results load 50 at a time. Use **Load 50 more** to see the next batch.

While the full list is loading, the page shows the first few hundred rows with the note "loading search and filters…". Search and the filter pills work once loading finishes.

The green box at the bottom, **Run one of these cameras in Frigate?**, has a **Verify its config** button that opens the "Verify a Frigate config" issue form. See [Reporting a Working Config](Reporting-a-Working-Config).

## RTSP reference

![The RTSP reference](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/rtsp.png)


**https://www.cctv-database.com/rtsp/**

A directory of RTSP stream paths for each brand. It uses the same brand-level data as [`data/rtsp-patterns.json`](../blob/main/data/rtsp-patterns.json) (see [Stream URLs by Brand](Stream-URLs-by-Brand)).

- **Pills**: **All brands**, **N verified** and **N no official path**. Next to them is the total number of stream templates.
- **Search**: "Search brands...".
- **Verified brands**: one card per brand, with a ✓ and a line such as `2 paths · port 554`.
- **No official RTSP path**: brands that don't publish an official stream path. Their cards say **ONVIF discovery**.
- **Submit an RTSP path**: at the bottom, under "Know a working path we don't list?". It opens a GitHub issue for adding a new path.

### A brand's RTSP page (`/rtsp/<brand>/`)

![A brand's RTSP page (Hikvision)](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/rtsp-brand.png)


For a **verified** brand, the page shows:

- a **Verified** badge, the **Default port**, and the date the path was verified (if recorded)
- a table of **RTSP stream paths** (Stream, Path and, when known, Codec). If a path contains a channel placeholder, a note explains it: `<N>` = channel number, `01` = main stream, `02` = sub stream.
- **Ready-to-paste configs** in four tabs: **VLC**, **Frigate** (the default), **go2rtc** and **Home Assistant**, each with a **Copy** button. The Frigate snippet records on the main stream and detects on the sub stream when the brand has one.
- the **Source** of the path (usually a link to the manufacturer's documentation) and any **Notes**

For a brand with **no official path**, the page says so plainly and suggests **ONVIF discovery** instead. It offers:

- a go2rtc `onvif://` snippet you can copy
- a VLC line that tries the standard RTSP port
- a short list of **Other options**: ONVIF Device Manager, the camera's web interface, and Frigate's ONVIF profile
- **Community-reported paths (unconfirmed)**, if there are any. These are paths seen in community databases that couldn't be confirmed against official documentation. Try them at your own risk.

All snippets use the placeholders `admin`, `password` and `192.168.1.100`. Replace them with your camera's login and IP address. Every brand page ends with a **Report an error** link to GitHub.

## Recently added

![Recently added](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/recent.png)


**https://www.cctv-database.com/recent/**

Shows the **100 newest cameras**, grouped under the date each one was added. The date comes from the record's `added` field (see the [FAQ](FAQ#what-is-the-added-date)). A summary line gives how many were added in the latest batch and how many before it.

- **Filter pills**: **All**, **4K+**, **Frigate config** (cameras that have an integration config) and **Verified** (a community-verified config).
- **Sort**: **Newest first** or **Oldest first**.
- **Search**: "Search recently added cameras..." (searches brand, model and type).
- **Columns**: CAMERA, TYPE, MP, CONNECTIVITY, POWER, NIGHT VISION, IP RATING and INTEGRATIONS.
  - Next to the model, small chips show **CFG** (a config exists) and **Indoor** / **Outdoor**.
  - In INTEGRATIONS, **CFG** means a config is available but not yet community-verified. A green shield means the config is community-verified. Hover either one for a tooltip.
- Each date shows its first 5 cameras. **Show all N cameras for <date>** expands the rest.
- The **Subscribe via RSS** button links to the feed below.

## RSS feed

**https://www.cctv-database.com/rss.xml**

An RSS 2.0 feed called "CCTV Camera Database — New Cameras". It contains the **50 most recently added cameras**, newest first. Each item has:

- **title**: brand and model
- **link**: the camera's page
- **date**: the day the camera was added
- **description**: resolution · type · IP rating. If the camera has an RTSP-based Frigate config, it adds "Includes RTSP URL and a ready-to-paste Frigate config."

You can subscribe from the RSS icon in the header, the **RSS feed** link in the footer, or the **Subscribe via RSS** button on the Recently added page. The feed changes when the website is updated after a dataset release.

## JSON API

**https://www.cctv-database.com/api/**

The API page documents a free, read-only set of static JSON files. There's no key, no rate limit and no backend. The data is CC0. Each endpoint on the page has an **example ↗** link, and there's a `curl` example.

| Endpoint | Returns |
|---|---|
| `https://www.cctv-database.com/cameras.json` | the whole dataset as one array of camera records |
| `https://www.cctv-database.com/api/index.json` | API manifest: camera and brand counts, endpoint list, license and `generatedAt` timestamp |
| `https://www.cctv-database.com/api/brands.json` | every brand with its `brand` name, `slug` and camera `count`, largest first |
| `https://www.cctv-database.com/api/brands/{slug}.json` | one brand: `brand`, `slug`, `count`, and a `cameras` list (`id`, `model`, `type`, `megapixels`, `resolution`) |
| `https://www.cctv-database.com/api/cameras/{id}.json` | one camera's full record (same `id` as its page URL `/camera/{id}/`) |

The site also serves the brand RTSP templates at `https://www.cctv-database.com/rtsp-patterns.json`.

The JSON files allow cross-origin requests, so a browser app can fetch them directly. They're regenerated each time the site is rebuilt. For the same data straight from this repository (CSV, release zips and more), see [Using the Data](Using-the-Data).

## Articles

**https://www.cctv-database.com/articles/**

**Articles & Guides** lists practical guides on IP cameras, Frigate NVR, RTSP/ONVIF streaming and self-hosted surveillance, newest first. Each card shows a hero image (when there is one), the date, the title and a short summary.

Each article page shows the title, date and hero image, followed by the article and a list of **tags**. Each tag links to `/articles/tag/<tag>/`, which lists every article with that tag and has a **← Articles** link back.

The **Articles** link in the header and footer only appears when at least one article is published.

## Contribute (no GitHub account needed)

![The Contribute page](https://raw.githubusercontent.com/wiki/ch-bas/cctv-camera-database/images/contribute.png)


**https://www.cctv-database.com/contribute/**

A form for sending a report without a GitHub account. Each submission opens a **reviewed issue** on this repository, and nothing is published automatically. Choose a tab:

| Tab | What it asks for |
|---|---|
| **Config result** | Camera (brand + model, or the page URL); **Did it work?** (✅ Yes, it works / ❌ No, it didn't); software version; which stream (Main/Sub); anything you had to change |
| **Camera quirk** | Camera; what you observed; **Source** (a URL, or "empirical" if you tested it yourself; unsourced claims aren't accepted); firmware version |
| **Data correction** | Camera; which field is wrong; the correct value; a source URL that confirms it |
| **Add a camera** | Brand; model; official product or datasheet URL; key specs |
| **Share a config** | Camera; software (Frigate, Home Assistant, Blue Iris, go2rtc, Other); the config or RTSP URL; tested version; notes |

Fields marked `*` are required. On every tab you can add an optional **Name or handle for credit**. If you leave it blank, you're credited as `anonymous-web`.

You must complete a captcha before **Submit** becomes active. If it worked, you'll see **Thank you — submitted!**, usually with a **Track it on GitHub →** link to the new issue, plus **Submit another**. If something fails, an **Open on GitHub instead →** link appears.

**Redact your real password before pasting a config.** The issue is public. See [Reporting a Working Config](Reporting-a-Working-Config#before-you-paste-remove-private-data).

Links can open a specific tab, and can fill in the camera too:

```
https://www.cctv-database.com/contribute/#correction
https://www.cctv-database.com/contribute/?camera=Reolink%20RLC-810A#camera-quirk
```

The tab names to put after `#` are `config-report`, `camera-quirk`, `correction`, `add-camera` and `add-config`.

If you'd rather use GitHub, the same reports are available as issue forms at [New issue](../issues/new/choose).

## About and Contact

**https://www.cctv-database.com/about/** explains:

- why the project exists: to bring scattered datasheets together in one structure
- what makes it different: source URLs on every camera, Frigate / Home Assistant / Blue Iris configs, and open structured data
- that the data is **CC0 1.0**
- a disclaimer: specs can contain errors or go out of date, so always check the official datasheet linked on each camera before buying. The project isn't affiliated with any manufacturer.

**https://www.cctv-database.com/contact/** sends each kind of request to the right place:

| Need | GitHub link | Without GitHub |
|---|---|---|
| Report a data error | **Open a correction issue →** | `/contribute/#correction` |
| Add a camera | **Submit a camera →** | `/contribute/#add-camera` |
| Share a working config | **Submit a config →** | `/contribute/#add-config` |
| General questions, feature requests | **Start a discussion →** ([Discussions](../discussions)) | |
| Security issues | **Report privately →** (a private security advisory) | |

## Privacy and cookies

**https://www.cctv-database.com/privacy/** is the full policy. In short:

- **Google Analytics (anonymized) loads only if you accept.** On your first visit, a banner says "We use Google Analytics (anonymized) to improve this site." It has **Details**, **Accept** and **Decline** buttons (on mobile, the banner is shortened to "We use analytics cookies."). If you decline, Google Analytics isn't loaded, and any existing `_ga` cookies are removed.
- The only cookies the site sets are `_ga` and `_ga_*`, and only after you consent.
- **A cookieless, aggregate analytics service** (named on the Privacy page) runs for every visitor. It sets no cookies and doesn't identify individuals, so it doesn't ask for consent.
- Your choice is saved in your browser. To change it, click **Cookie settings** in the footer, which reopens the banner.

## Dark and light theme

The site uses a **dark theme by default**. The sun/moon button in the header switches between dark and light ("Switch to light mode" / "Switch to dark mode"). Your choice is saved in your browser and applied before the page renders, so there's no flash on later visits. The site doesn't follow your operating system's theme setting.

## For crawlers and AI tools

- **https://www.cctv-database.com/llms.txt** is a plain-text guide to the site for language-model tools. It covers the core tools, the data and API endpoints, how page URLs are formed (`/camera/{id}/`, `/brand/{slug}/`, `/rtsp/{brand_id}/`, always with a trailing slash), a list of every verified RTSP reference, the brands, the articles, and licensing and citation.
- **https://www.cctv-database.com/sitemap.xml** is a sitemap index that links to separate sitemaps for pages, articles, brands and cameras.
- `robots.txt` allows every crawler and points to the sitemap.

_Screenshots taken October 2026; counts and layout may have changed since._
