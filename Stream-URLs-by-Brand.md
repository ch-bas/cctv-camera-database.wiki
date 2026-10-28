How to get a camera's video into **Frigate**, **Home Assistant** or **Blue Iris** using the dataset.

## Fastest way: the camera's own page

Search for your model at **[cctv-database.com](https://www.cctv-database.com)**. Each camera page shows the stream URL and a copy-paste Frigate config. The same data is in the camera's JSON record under `configs`:

```json
"configs": {
  "frigate": {
    "rtsp_url_template": "rtsp://{user}:{pass}@{ip}:554/Streaming/Channels/101",
    "best_substream":    "rtsp://{user}:{pass}@{ip}:554/Streaming/Channels/102",
    "onvif_port": 80,
    "verified": false
  },
  "home_assistant": { "integration": "onvif" },
  "blue_iris":      { "profile": "Hikvision" }
}
```

Replace `{user}`, `{pass}` and `{ip}` with your camera's values. Use `best_substream` for Frigate's **detect** role and the main stream for **record**.

### What `verified` means

- **`verified: true`**: someone ran this config on this model and reported that it works. The record names who tested it (`tested_by`) and with which Frigate version (`tested_version`).
- **`verified: false`**: the config is generated from the manufacturer's **documented** stream path for that brand or line. It usually works, but nobody has confirmed it on this exact model yet.

Most configs are still unverified. If one works for you, please [report it](Reporting-a-Working-Config): it takes two minutes and turns the config into a verified one.

## Brand stream paths

These are the documented RTSP paths for common brands, from [`data/rtsp-patterns.json`](../blob/main/data/rtsp-patterns.json). Each path there is checked against the manufacturer's own manual, API guide or knowledge base, and the source is linked in the file. The full file covers 200+ brands.

Build the URL as `rtsp://{user}:{pass}@{ip}:{port}{path}`. `<N>` is the channel number, which is **1** for a standalone camera.

| Brand | Port | Main stream | Sub stream |
|---|---|---|---|
| ACTi | **7070** (most models) · 554 (newer models, Z series) | `/stream1` | `/stream2` |
| Amcrest / Dahua / Lorex | 554 | `/cam/realmonitor?channel=1&subtype=0` | `/cam/realmonitor?channel=1&subtype=1` |
| ANNKE | 554 | `/H264/ch1/main/av_stream` | `/H264/ch1/sub/av_stream` |
| Avigilon | 554 | `/defaultPrimary?streamType=u` | `/defaultSecondary?streamType=u` |
| Axis | 554 | `/axis-media/media.amp` | `/axis-media/media.amp?videocodec=h264&resolution=640x480` |
| Bosch | 554 | `/?inst=1` | `/?inst=2` |
| EZVIZ | 554 | `/ch1/main` | `/ch1/sub` |
| Foscam | **88** | `/videoMain` | `/videoSub` |
| GeoVision | **8554** | `/CH001.sdp` | — |
| Hanwha (Wisenet) | 554 | `/profile2/media.smp` | `/profile3/media.smp` |
| Hikvision | 554 | `/Streaming/Channels/101` | `/Streaming/Channels/102` |
| i-PRO (Panasonic) | 554 | `/Src/MediaInput/stream_1` | `/Src/MediaInput/stream_2` |
| IDIS | 554 | `/trackID=1` | `/trackID=2` |
| Milesight | 554 | `/main` | `/sub` |
| Pelco (Sarix) | 554 | `/stream1` | `/stream2` |
| Reolink | 554 | `/Preview_01_main` | `/Preview_01_sub` |
| Sunell | 554 | `/snl/live/1/1` | `/snl/live/1/2` |
| Swann | 554 | `/ch1/0` | `/ch1/1` |
| TP-Link Tapo / VIGI | 554 | `/stream1` | `/stream2` |
| Uniview | 554 | `/media/video1` | `/media/video2` |
| Vivotek | 554 | `/live1s1.sdp` | `/live1s2.sdp` |

### Brand notes

- **ACTi**: the default RTSP port depends on the firmware platform. ACTi's manuals give **7070** for most models (V, A, S and C series) and **554** for newer models such as the A214/A426/A711/A713/A826/A95x/Q450/Q83 and the Z-series OEM line. Each camera's record uses the port its own manual states; if one doesn't answer, check the camera's Network page. The access name (`stream1`) can be changed in the camera's web UI.
- **Hikvision**: the path number is `channel × 100 + stream` (101 = channel 1 main, 102 = channel 1 sub, 103 = third stream).
- **Dahua and its OEMs** (Amcrest, Lorex, IC Realtime and many budget brands): `subtype=0` is main, `1` is sub, `2` is the third stream. If an unknown brand's camera answers on `/cam/realmonitor`, it's almost certainly Dahua-based.
- **Hanwha**: `profile1` is MJPEG, `profile2` main and `profile3` sub on the default Wisenet profile layout.
- **Bosch**: the default admin user is `service`, and there is no factory password; set one first.
- **Tapo**: RTSP uses a separate *camera account* (username and password of 6–32 characters) that you set in the Tapo app, not your TP-Link cloud login. Dual-lens models add `/stream6` and `/stream7` for the telephoto lens.
- **Reolink**: the channel is two digits (`01`). On an NVR or Home Hub, use the camera's channel number.
- **Vivotek**: the stream names are configurable on the camera, and older firmware used `/live.sdp`.
- **UniFi Protect**: there is no fixed path. Enable RTSP per camera in Protect and copy the generated URL; it is served by the console on port 7441 (RTSPS) or 7447.
- **Brands with no published path** (for example most Eufy cameras, and the line-specific ONVIF-only records): the config uses ONVIF discovery instead. Add the camera by its ONVIF port and let Frigate, Home Assistant or Blue Iris find the stream.

## Home Assistant

Most IP cameras work with the built-in **ONVIF** integration (default port 80), which is what `configs.home_assistant.integration` says for most records. Some brands have a dedicated integration, and the record names it when one applies: **Axis** (auto-discovery), **Amcrest**, **Reolink**, **Tapo**, **UniFi Protect**, **EZVIZ**, **Eufy Security** and **Wyze**.

## Blue Iris

`configs.blue_iris.profile` names the camera profile to pick when you add the camera (for example `Hikvision`, `Dahua`, `Axis`, `Samsung/Hanwha`). `Generic/ONVIF` means "add it as a generic ONVIF camera and let Blue Iris discover the stream".

## Something didn't work?

- The path worked after a change (a different port, profile or path)? [Report the working config](Reporting-a-Working-Config) so the record can be fixed and marked verified.
- The camera does something odd (drops the sub-stream, needs a firmware setting, breaks after an update)? Open a **Report a quirk / behavior** issue from [the issue chooser](../issues/new/choose).
