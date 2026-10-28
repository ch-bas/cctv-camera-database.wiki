Where to find the **official** spec source for a camera, brand by brand, and the traps each brand's documents set. Use it when you add a camera, correct a record, or check a value against its source.

If you just want a camera added, you don't need any of this: open an **Add a camera** issue from [the issue chooser](../issues/new/choose) with the brand, model and a link to the official datasheet.

## General sourcing rules

These apply to every brand.

- **Official sources only.** A record is built from the manufacturer's own datasheet, spec sheet, user manual or product page for that exact model. Retailer and forum listings can corroborate a value, never be its only source. An archived (Wayback Machine) copy of the manufacturer's own file counts as official.
- **Never guess.** If the source doesn't state a value, leave the field out. Don't copy it from a sibling model, a predecessor, or what the model code "should" mean. An empty field is honest; a plausible wrong value is not.
- **The exact model.** Check that the document names the model you are building. Vendor links are sometimes mislabeled and serve another model's sheet or a generic manual.
- **Minimum illumination:**
  - record the colour figure as `night_vision.min_lux_color` and the black-and-white figure as `night_vision.min_lux`;
  - a figure that isn't labelled colour or black-and-white is **not** recorded;
  - never record "0 lux with IR" (or "0 lux, illuminator on"). That is the light switched on, not a sensitivity.
- **Variants become aliases.** Order codes that differ only in packaging or options (lens size, housing colour, PAL/NTSC, mount, a regional suffix such as `-GOV` or `/IN`, an add-on strobe) are one camera: one record, the other codes in `aliases`. A code gets its own record when the hardware differs: sensor, resolution, lens type, housing, or its own datasheet.
- **Spec table over marketing.** When a datasheet's headline text and its spec table disagree (an IR range, for example), use the spec table.
- **Stream paths come from the brand's own documentation.** If the brand publishes no RTSP path, the record uses ONVIF discovery instead of a made-up URL. See [Stream URLs by Brand](Stream-URLs-by-Brand).
- **`ndaa_compliant` is set from an official statement only:** a brand-wide declaration, a published compliant-model list, or the model's own datasheet. `false` is for brands named in Section 889 (and their sub-brands); otherwise, with no statement, the field is omitted. Datasheets rarely mention NDAA, so the brand's compliance page is usually the source.
- **Commit before you build.** The `added` date comes from git history: when the camera file was first committed. If you run the build locally on uncommitted new files, they get no `added` date. In a pull request, CI handles this; only commit the camera JSON (see [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md)).

### Reading a datasheet

- `pdftotext -layout` keeps the columns of a spec table aligned. Without `-layout`, multi-column tables get scrambled.
- If a PDF gives almost no text, it is **image-only** (or its text is outlined). Read it visually, page by page.
- Multi-model sheets put one model per column. Read the column whose header matches your model.
- A value can wrap onto the line above its label (Dahua's colour minimum illumination does this), so read the whole cell.

### Spotting a mis-branded record

Marketing and codec names are brand-specific. If one record mixes two brands' tokens, it was templated, not read from a datasheet:

| Family | Tokens |
|---|---|
| Hikvision (incl. HiLook, HiWatch, Hikvision OEMs) | ColorVu, AcuSense, DarkFighter, EXIR, `H.265+`/`H.264+`, `/Streaming/Channels/101` |
| Uniview | ColorHunter, LightHunter, `Ultra265`, `/unicast/c1/s0/live` or `/media/video1` |
| Dahua (incl. OEMs) | WizSense, WizMind, `/cam/realmonitor` |

ColorVu and Ultra265 in the same record cannot both be right.

## Hikvision, HiLook and HikMicro

- **Where:** Hikvision's **Resource Center** (hikvision.com → Support → Download) lists the data sheet of every product line, including the HiLook lines. The PDFs themselves are on `assets.hikvision.com`. The site is script-heavy and runs a bot check, so search it in a normal browser.
- **Brands by prefix:**
  - `DS-2CD…`, `DS-2DE…`, `DS-2TD…`/`DS-2TX…` (thermal): **Hikvision**
  - `IPC-B…`/`IPC-T…`/`IPC-D…` with an `HA` core (for example IPC-B120HA): **HiLook**. These look like Uniview codes but the datasheet says HiLook.
  - `HM-…` thermal: **HikMicro**, Hikvision's thermal sub-brand
  - `DS-2AE…` and Turbo HD models are **analog** (coax): no IP video block, no RTSP.
- **Gotchas:**
  - Resource Center entries sometimes link the wrong document: another model's datasheet, or a generic network-camera user manual with no model specs. Those can't be used.
  - The list also contains accessories (mounts, junction boxes, cables, batteries, solar panels) and regional re-listings of models already covered.
  - Suffixes such as `/SL`, `/SRB` (strobe), `/SX` (two-way audio) and thermal `/P`, `/PY`, `/QA` are aliases of the base record when the datasheet names that exact code.
  - Frame rates: use the 60 Hz figure at full resolution. 8MP ColorVu models top out at 24 fps and some 4MP models at 20, not 30.
  - Thermal cameras: `resolution` is the thermal module (for example 384x288), with the detector and NETD in `sensor`. Thermography `T` models have a measurement range that is not the operating temperature.
- **Stream path:** `/Streaming/Channels/101` (main), `/102` (sub). Shared by Hikvision, HiLook and HikMicro.
- **NDAA:** `false` for all three (Section 889).

## Dahua, Imou and Dahua OEMs

- **Where:** each model's product page on dahuasecurity.com shows the specs and links the datasheet PDF on `materialfile.dahuasecurity.com`. The site's **Download Center** (product resources) lists the whole catalogue. The datasheet wins over the product page.
- **Lines:** `IPC-…` IP cameras (the id keeps the `IPC-` prefix), `SD…`/`PTZ…` PTZ, `TPC-…` thermal, `HAC-…` **HDCVI = analog** (coax, no RTSP).
- **Gotchas:**
  - The colour minimum illumination often sits on the line **above** the "Min. Illumination" label. Full-colour and WizColor models always have one.
  - Many WizSense models list a real third stream at `352x288 @ 1 fps`. Keep it; it isn't a range floor.
  - Main-stream resolution can be lower than the sensor's maximum. Record the stream value.
  - Fold Dahua codec names (`H.264H`, `H.264B`, `Smart H.265+`) to the dataset's codec values.
- **Imou** (Dahua's consumer brand): specs are on `imou.com/en/product/specs/<model>`. Imou publishes no RTSP documentation. Records use the Dahua path where the camera supports RTSP; battery models that sleep between events have no local stream.
- **OEMs:** Amcrest, Lorex, IC Realtime, Intelbras, EmpireTech, CP Plus (U-series) and many budget brands run Dahua firmware. Source each from **its own** brand's datasheet, not Dahua's.
- **Stream path:** `/cam/realmonitor?channel=1&subtype=0` (main), `subtype=1` (sub).
- **NDAA:** `false` for Dahua and Imou (Section 889). OEM brands are omitted unless the brand itself states compliance for that line.

## Hanwha Vision (Wisenet)

- **Where:** the product page `hanwhavision.com/<locale>/products/product-details/<MODEL>` links the datasheet, specifications or manual PDFs on Hanwha's storage (`hvsgmpprdstorage.blob.core.windows.net/pim/...`). If one locale page has no PDF, try another. Older models may only have a manual; its specifications section is an acceptable source.
- **Gotchas:**
  - Suffixes such as G, RW, LPR, `:MEA` and `-(CF)` are usually variants of an existing model.
  - Explosion-proof TNO/TNU-X6320 families: `-C`, `-M` and `-Z` only change the certification (CSA, INMETRO, cULus), so they are one record with aliases. Weights given only as "up to" are not recorded.
  - Some documents are generic housing manuals or blank templates with no spec table. Those models can't be built (see [Brands Wanted and Not Addable](Brands-Wanted-and-Not-Addable)).
- **Stream path:** `/profile2/media.smp` (main), `/profile3/media.smp` (sub).
- **NDAA:** list-based. Use Hanwha's published compliance list, not the datasheet.

## Axis

- **Where:** the axis.com product page and its datasheet (`ds_<model>_..._en_....pdf` under `axis.com/dam/public/` or `axis.com/files/datasheet/`). User manuals are also official sources.
- **Discontinued models:** their pages often just say "see the datasheets" and link nothing. The files are usually archived: search the Wayback Machine for axis.com datasheets and manuals (see below), and many archived URLs still download live.
- **Gotchas:**
  - Check the **exact variant** in the PDF. Mk I vs Mk II, `-E` vs `-C`, a mount-specific manual and a regional sheet are easy to mix up.
  - F-series sensor units: record only the sensor unit's own specs. Codecs and streaming come from the F-series main unit.
- **Stream path:** `/axis-media/media.amp`.
- **NDAA:** `true` (Axis's portfolio-wide declaration).

## Bosch (now IQSIGHT by Keenfinity)

- **Where:** Bosch's video business is now **IQSIGHT** by Keenfinity. Current product pages are on iqsight.com and link `<sku>_data_sheet_enus_*.pdf` datasheets.
- **Legacy models:** family datasheets named `<Family>_Data_sheet_enUS_<n>.pdf` are still live at `resources.keenfinity.tech/public/documents/`. If you only have an old `resource.boschsecurity.com` link, try the same filename there, or the Wayback Machine.
- **One sheet, many order numbers:** read the **Ordering information** section. Codes that differ only by PAL/NTSC, housing colour, bubble, mount (`-P`/`-C`) or a regional suffix (`-GOV`, `-IN`) are aliases of one record. Existing Bosch records are named like `FAMILY (SKU)`, so search model and aliases for the SKU before adding.
- **Gotchas:**
  - AUTODOME VG4 has hundreds of build-to-order codes (housing x power x colour). They are not separate records.
  - `-OC` (open camera platform) models have their own datasheet and get their own record.
  - At least one file is mislabeled: the MIC 7604 Z12WR OC file holds the Z30WR sheet. Check the model name inside.
  - Minimum illumination: use the colour **Sensitivity** figure (30 IRE, SensUp off), not the monochrome one.
- **Stream path:** `/?inst=1` (main), `/?inst=2` (sub). Some records use `/rtsp_tunnel`.
- **NDAA:** set only where the datasheet states it for that order number.

## Uniview (UNV)

- **Where:** the product page on `global.uniview.com` (or `sgcdn.uniview.com`) under `/Products/Network_Cameras/<Series>/...`. It links the datasheet PDF, often hosted on Uniview's `aliyuncs.com` storage. The series part of the URL (for example `Sharp/IR`, `OwlView`, `Eco_Camera/IR`) can't be guessed from the model code; find the page through the site's search or menu.
- **Gotchas:**
  - Uniview's codec is written `Ultra265` (no space).
  - ColorHunter models are colour night vision (no IR).
- **Stream path:** `/unicast/c1/s0/live` (main), `/unicast/c1/s1/live` (sub). Some older records use `/media/video1`.
- **NDAA:** list-based: Uniview publishes an NDAA model list. Uniarch models are on it too.

## Milesight

- **Where:** datasheets on `resource.milesight.com/milesight/security/document/datasheet/ipc/...`. Each datasheet covers a product **family**, with one column per SKU.
- **Model codes:** `MS-C####-…` (IR/standard) and `MS-CQ####-…` (TrueColor). Text extraction sometimes drops the `MS-C`/`MS-CQ` prefix, so restore it from the column header. Letters: `R` motorized, `I` P-Iris, `T` high frame rate, `H` hybrid light, `PG1`/`PE`/`PD`/`PA` series, `X##` optical zoom.
- **Gotchas:**
  - A code like `MS-C2966-X12R(T)(I)PE` is several SKUs; each gets a record built from its own column.
  - Discontinued SKUs can have a successor with an extra letter (for example the motorized `R`). Don't copy the successor's specs onto the old model.
  - The colour minimum illumination goes inside `night_vision`.
- **Stream path:** `/main`, `/sub`.
- **NDAA:** read the datasheet **body**. NDAA editions say so even when the file name doesn't; some PTZ variants are not compliant.

## Vivotek

- **Where:** the vivotek.com **Download Center**, Network Cameras. Use the **Specification** category: files named `Spec_<MODEL>_EN.pdf`, one per model. The **Datasheet** category is series-level marketing, not per-model specs.
- **Gotchas:**
  - Lens and option parentheticals in the file names (`(3.6 mm)`, `(No-Lens)`, `(V)`/`(N)`) collapse to one record.
  - VS-series units are video encoders, not cameras.
  - "NEMA 4X" is not an IP rating; mention it in `features`.
- **Stream path:** `/live.sdp` (main), `/live2.sdp` (sub). Stream names are configurable on the camera.
- **NDAA:** `true` (Vivotek's brand-wide statement).

## ACTi

- **Where:** acti.com product pages. The Specifications tab is filled in by script, so it may look empty outside a browser. The **Resources** tab and the Download Center have a standalone datasheet PDF for each model, which is useful as a cross-check.
- **Gotchas:**
  - `max_fps` is the frame rate at the **highest resolution**. Skip rows tagged "(High Frame Mode)", which some models list first.
  - An "ONVIF compliant" row alone doesn't prove RTSP support. RTSP must appear in the network protocol list.
  - Bispectral models list thermal and visual values in the same field, marked "(Thermal camera)" and "(Visual camera)".
- **Stream path:** `/stream1` (main), `/stream2` (sub). Default RTSP port is **7070** on most firmware (V, A, S, C series) and **554** on newer models and the Z series; check the model's own firmware manual (linked from its ACTi product page under Resources).
- **NDAA:** list-based. ACTi publishes a per-model list at acti.com/products/ndaa. Listed models are `true`; models not on it are recorded as `false`.

## Mobotix

- **Where:** the Mobotix download centre's **Technical data sheets** page is a plain list of PDFs (`Mx_TS_<MODEL>_..._EN_....pdf`). It also lists apps, recorders, power injectors and accessories; skip those.
- **Gotchas:**
  - MxPEG is not a codec value. Record `MJPEG` (plus `H.264` only if the sheet lists real H.264 streaming) and mention MxPEG in `features`.
  - ONVIF support varies: some legacy models state "ONVIF: No". Follow the datasheet.
  - Thermal and bispectral models: thermal module resolution in `resolution`, NETD in `sensor`.
- **Stream path:** varies by generation and firmware; see [`data/rtsp-patterns.json`](../blob/main/data/rtsp-patterns.json). Many records use ONVIF discovery.
- **NDAA:** `true` (brand-wide statement).

## GeoVision

- **Where:** datasheets under `dlcdn.geovision.com.tw/Manual/...`, mirrored at `s3.amazonaws.com/geovision_downloads/Manual/...` (use the mirror if the main host starts refusing requests). File names are **inconsistent** across generations:
  - newer models: `.../IPCAM/Datasheet/<Category>/Datasheet_GV-<MODEL>.pdf`
  - older ones: `.../IPCAM/Datasheet/<SERIES>/Datasheet_IPCam<MODEL>.pdf`
  - PTZ: `.../Speed-Dome/Datasheet/...` or `.../IPCAM/Datasheet/PTZ/...`
- **Cross-check:** GeoVision's master spec table `GV-IPCAM_Spec_table.pdf` covers every model.
- **Gotchas:**
  - "Series" models have lens variants (`-0F`, `-2F`, `-3F`) as aliases.
  - Fisheye field of view is the 180° optical view; 360° is the dewarped view.
  - The US-market **UA-** (USAVision) models are filed under GeoVision. Their datasheets are under `.../IPCAM/UVSline/IP/`.
- **Stream path:** port **8554**, `/CH001.sdp`.
- **NDAA:** set only where GeoVision states it.

## Kedacom

- **Where:** en.kedacom.com. Each category page (box, bullet, dome, speed dome, PTZ, explosion-proof and so on) links model pages, and **each model page carries the full spec table** in HTML. Datasheet PDFs are also linked.
- **Gotchas:** pages that list two codes for one camera (FN/FNB, HN/HNB) are one record, with both codes in `aliases`.
- **Stream path:** `/id=0` (main), `/id=1` (sub), from Kedacom's manuals.
- **NDAA:** omitted (no statement).

## Intelbras

- **Where:** specs are in the **Portuguese (pt-br) datasheet PDFs**, linked from the pt-br product pages on intelbras.com. The English pages are marketing only. The site may refuse non-browser requests.
- **Gotchas:**
  - Many datasheets put several models side by side in columns. Use the column that matches your model.
  - HDCVI models are analog (coax).
  - The "Especiais" category also holds storage servers (SVS), PTZ keyboards (VTN) and pinhole heads (VPH) that aren't cameras.
- **Stream path:** Dahua-style `/cam/realmonitor?channel=1&subtype=0`.
- **NDAA:** omitted.

## TVT Digital

- **Where:** en.tvt.net.cn. The category grids are drawn by script, but each model page (`/products/<number>.html`) has the full spec table. Cite the model page: the site's PDF download links are signed and expire.
- **Gotchas:**
  - Take the model code from the model page, not the grid title, which can carry lens text.
  - `H.265S`/`H.264S` are not codec values in the schema.
  - Bi-spectrum `VT` models are dual-lens, with the thermal resolution in `resolution`.
- **Stream path:** `/profile1` (main), `/profile2` (sub), from TVT's user manual.
- **NDAA:** set only where TVT's own material states it.

## Sunell

- **Where:** datasheets at `sunellsecurity.com/resources/file/YYYY/MM/DD/<MODEL>_Datasheet_<YYYYMM>.pdf`. The product page embeds the exact link.
- **Gotchas:**
  - The site answers **unknown URLs with a normal page** instead of a 404, so a guessed URL can look like it worked. Make sure you actually got a PDF with a spec table.
  - Thermal (`SN-TP…`): the operating temperature is the device's working range (typically -40 to 60), not the temperature-measurement range.
  - `SN-CHP` is a real explosion-proof / anti-corrosion line.
  - Renamed or revised SKUs (`-M` motorized vs `-F` fixed, `(II)` revisions) really differ. Don't fill one from the other.
- **Stream path:** `/snl/live/1/1` (main), `/snl/live/1/2` (sub).
- **NDAA:** list-based (Sunell's compliance list).

## i-PRO (formerly Panasonic)

- **Where:** the i-PRO product page (`i-pro.com/products_and_solutions/en/surveillance/products/<model>`) links a spec sheet PDF. i-PRO's **documentation database** has spec sheets for older models.
- **Gotchas:**
  - Catalogues list base codes (`WV-X15300`), while the dataset stores the full suffixed models (`WV-X15300-V3L`, `-V3LN`). Search for the base code before calling a model new.
  - Panasonic **PM-series** (Middle East) cameras are a different, TVT-made line with different stream paths.
- **Stream path:** `/Src/MediaInput/stream_1` (main), `/Src/MediaInput/stream_2` (sub).
- **NDAA:** `true` (i-PRO's portfolio-wide declaration).

## CP Plus

- **Where:** cpplusworld.com's sitemap lists the datasheets as `cpplusworld.com/prodassets/datasheet/<MODEL>.pdf`. Many are outlined (no text layer), so read them visually.
- **Prefixes:** UNC/VNC IP, UNP/VNP PTZ, USC/VAC/UVC/USP/GPC analog, LNC floodlight, SNC vehicle, E2x Wi-Fi pan-tilt. The consumer EzyKam line is `CP-E…`.
- **Gotchas:** not every file under that path is a product datasheet. Use a file only if it is a datasheet that names your model.
- **Stream path:** U-series IP models use the Dahua-style `/cam/realmonitor` path from CP Plus's own camera manual. V-series (Ultra265), floodlight, vehicle and Wi-Fi models use ONVIF discovery.
- **NDAA:** omitted.

## UNICAM (UNICAM Systems, India)

- **Where:** unicamsystems.com category pages (`<Category>-Cameras.html`) link datasheets at `unicamsystems.com/PDF/<category>/<model>.pdf`.
- **Gotchas:**
  - Many pages and PDF links are dead. Wayback Machine copies recover some, but some captures are **cut off at exactly 1 MB**; pick a later, complete capture.
  - Many datasheets are image-only.
  - The IP sheets give minimum illumination without saying colour or black-and-white, so it isn't recorded.
- **Stream path:** none published, so ONVIF discovery.
- Not to be confused with CAMEA's **UnicamVELOCITY** traffic system (see [Brands Wanted and Not Addable](Brands-Wanted-and-Not-Addable)).

## Datasheet gone? Use the Wayback Machine (CDX)

When the live page has no PDF link or the file returns 404, the manufacturer's file is often archived. The Wayback **CDX API** lists every archived file under a path, so you can find datasheets without knowing their exact names.

1. Find the folder the brand's datasheets live in, from any one known datasheet URL (for example `axis.com/files/datasheet`, `resource.boschsecurity.com/documents/`, or a Shopify store's `cdn.shopify.com/s/files/1/<store-id>/files/`).
2. List the archived PDFs under it:
   ```
   https://web.archive.org/cdx/search/cdx?url=<folder>/*&filter=original:.*\.pdf&output=json&fl=original,timestamp&collapse=urlkey&limit=20000
   ```
3. Match file names to your model loosely: names are inconsistent, may drop variant suffixes, or cover a whole family.
4. Download the raw file with `https://web.archive.org/web/<timestamp>id_/<original-url>` (the `id_` returns the file without the Wayback toolbar). Check it starts with `%PDF` and isn't truncated.
5. Confirm the PDF names your exact model, then cite **both** the original manufacturer URL and the archive URL in `sources`.

Archived product pages are often script-only shells with no specs; archived PDFs are what helps. Models released after the last crawl won't be there.

## Related pages

- [Stream URLs by Brand](Stream-URLs-by-Brand): the documented RTSP paths
- [Brands Wanted and Not Addable](Brands-Wanted-and-Not-Addable): models researched but blocked for lack of an official source
- [FAQ](FAQ): what empty fields, `ndaa_compliant` and `added` mean
- [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md): the JSON format and pull-request steps
