Cameras and brands that were researched but **can't be added yet**, and brands whose stream path isn't published. If you can supply the missing official source, you can unblock them.

## Why a camera can't be added

Every record is built from the manufacturer's own documentation for that exact model (see [Brand Sourcing Notes](Brand-Sourcing-Notes)). A camera is left out when:

- **no official spec source exists** for it anywhere, live or archived;
- the only document is **marketing copy or a generic manual** with no spec table for that model;
- the only source covers a **different variant**, and copying a sibling's specs isn't allowed;
- a **required value is missing**: every record needs at least a resolution, so a camera whose maker never states one can't be built.

Retailer listings, forum posts and third-party reviews don't count as sources, however detailed.

## Researched, not addable

| Brand / model | What's missing |
|---|---|
| **CAMEA UnicamVELOCITY 3 / 4** (section-speed system) | Its UC-D2 camera has no published datasheet. |
| **CAMEA UnicamVELOCITY 5** | The UC-SCA camera's datasheet says only "up to 12 Mpx", with no actual resolution. |
| **Hanwha** QNO-6014R, QNV-6084R, QNO-8081R, XNO-A6014R, XNO-A8014R, ANE-L8082R, TNO-7180R, the TNO-F60 models, XNV-6120RSA | No spec table in any Hanwha document found. |
| **Hanwha** HCB-7000 | The only document is a blank template. |
| **Hanwha** TNU-X6320E and TNU-L2 models | The linked documents are generic housing manuals, not camera specs. |
| **Axis** Q6034-C, Q6035-C, Q6044-ZE, P3344-VE, M1011, M1031-W, Q8721-E, Q8722-E, F2180-TE | No datasheet or manual found for the exact variant. Sheets for neighbouring variants (Mk I vs Mk II, -E vs -C) can't stand in. |
| **Hikvision** Resource Center entries | Some entries link a generic network-camera user manual, another model's datasheet, a datasheet with no resolution, or a dead link. Those models stay out until a correct datasheet appears. |
| **UNICAM** ANPR, Wi-Fi, face-capture, IP fisheye and project-series cameras; the 4MP/5MP/8MP IP lines | Datasheet unavailable everywhere, including the Wayback Machine. |
| **Genetec** AutoVu SharpX VGA, Cloudrunner | Genetec doesn't publish their resolution. |
| **Bosch** AUTODOME VG4 build-to-order codes | Hundreds of codes are housing, power and colour combinations of one camera, not separate cameras. Placeholder SKUs and SKUs whose datasheet gives no resolution are also left out. |
| **Sunell** renamed or revised SKUs (`-M` vs `-F`, `(II)` revisions) without their own datasheet | Siblings genuinely differ in size, weight and power, so they can't be filled from each other. |
| **Avtron** AM-UMS030-MMR3 | Not documented anywhere; resolution unverifiable. |
| **Inner Range** IR-V-C8S-100 (12MP 360° fisheye) | No full spec table published yet. |
| **Siemens** CCIS1337 hybrid camera | No spec sheet. |
| **Dahua** DH-PA269-L, DH-PT249-L | No official datasheet found. |

About CAMEA: it is the confirmed maker of UnicamVELOCITY, which is unrelated to the Indian brand UNICAM. CAMEA's own datasheet for the camera, or a direct answer from CAMEA, would unblock it.

## Brands that are hard to source

These brands have cameras worth adding, but their official spec documents are hard to reach. A direct link to the official PDF for a given model is the most useful contribution.

- **ABUS**: specs are drawn by script on abus.com and the site blocks automated requests; datasheets sit behind viewers.
- **Tiandy**: the current download centre asks for an email before each download. Records come from Tiandy's product pages, including retired pages read through the Wayback Machine.
- **Avigilon** and **Pelco**: product pages are script-only or list no order codes.
- **Hikvision**, **Axis**, **Hanwha** and **Bosch**: largely covered already. New gaps are mostly variant codes, which are added as aliases.

## Brands with no published RTSP path

For these brands the dataset has no official stream path. Records either use **ONVIF discovery** (add the camera by its ONVIF port and let Frigate, Home Assistant or Blue Iris find the stream) or list no local stream at all. Details and sources are in [`data/rtsp-patterns.json`](../blob/main/data/rtsp-patterns.json).

**ONVIF discovery (the camera supports RTSP, but the maker publishes no path):** UNICAM, Homaxi, Avtron, Sparsh, Matrix SATATYA fixed cameras, nearly all Mapesen and Urmet records, the CP Plus V-series, and many Mobotix records.

**A path is used, but not confirmed by the maker's own documents:**

| Brand | Situation |
|---|---|
| IMOU | Runs Dahua firmware and answers on the Dahua `/cam/realmonitor` path, but IMOU documents no RTSP path. RTSP may need enabling in the IMOU Life app first. |
| Jovision | Port **8554**, `/live0.264` (main) and `/live1.264` (sub) is the widely reported pattern; Jovision's own FAQ couldn't be checked. |
| Tiandy | No Tiandy document publishes the path. |
| Safire | Two lines from different OEMs; the official knowledge base isn't public. |
| Novus, ZKTeco, March Networks, LaView, DynaColor | Manuals show RTSP settings or ports but no path. |

**App-only, or no RTSP at all:** Kasa, Netatmo, Bosch Smart Home, Resideo, Toucan, EBITCAM, Merkury (Geeni) and Qubo cameras are cloud or app only. Aqara and Eufy generate a per-camera RTSP URL inside their app; there is no fixed path to publish.

Many budget and app-first brands (ANRAN, BESDER, Jennov, Wanscam, V380 Pro, YCC365 and others) also publish no path. See the file above for the full list.

## How to help

- **Have an official datasheet** for a camera listed here, or for any missing model? Open an **Add a camera** issue from [the issue chooser](../issues/new/choose) with the brand, the model and the link. A link on the manufacturer's own site (or an archived copy of it) is what unblocks a model.
- **Know the brand's documented RTSP path?** Open an issue with a link to the manufacturer's manual, knowledge-base article or API guide that states it.
- **Running one of these cameras?** A working config you tested is useful even without official documentation: [report it](Reporting-a-Working-Config) so the config can be marked verified.
- **Spotted a wrong value?** Open a **Correct an existing entry** issue with the source.

## Related pages

- [Brand Sourcing Notes](Brand-Sourcing-Notes): where each brand's official datasheets live
- [Stream URLs by Brand](Stream-URLs-by-Brand): the documented RTSP paths
- [FAQ](FAQ)
