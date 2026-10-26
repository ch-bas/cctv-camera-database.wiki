Most camera configs in the dataset are generated from the manufacturer's documented stream path and marked `verified: false`. **One report from someone who runs the camera** turns a config into a verified one, shown with a **✓ Community-verified** badge on the website. It takes about two minutes.

Reports that a config **didn't** work are just as useful: they're how wrong paths get fixed.

## The quick way: on the website (no GitHub account needed)

On the camera's page at [cctv-database.com](https://www.cctv-database.com), scroll to **Did this configuration work?** under the Frigate config:

1. Click **Yes, it works** or **No, it doesn't**.
2. Optionally add your software version, the stream you used (Main / Sub), what you changed or what went wrong, and a name or handle for credit.
3. Complete the captcha and click **Submit report**. The report is filed for review; you'll get a **Track on GitHub →** link when one is available.

Prefer GitHub? The same box has **Open a prefilled issue instead →**, which opens the issue below with the camera, its id and the config version already filled in. The **generated · untested — verify it →** link next to the config opens the blank GitHub form.

## On GitHub

1. Open **[New issue](../issues/new/choose)** and choose **✅ Verify a Frigate config**.
2. Fill in:
   - **Brand** and **Model**, exactly as printed on the camera's label or in its web UI.
   - **Did the generated config work?**: *worked as-is*, *worked, but I had to change something*, or *did not work*.
   - **Frigate version** (e.g. `0.17.2`).
   - **Camera firmware version** (optional, but very helpful when a firmware update changes stream paths).
   - **Your working config**, if you had to change anything. Paste the part that works: usually the `inputs` path and roles, or the `go2rtc` stream.
   - **Credit as**: your GitHub handle, or leave it blank to stay anonymous.
3. Tick the confirmation that you've removed private data, then submit.

For **Home Assistant** or **Blue Iris**, or a camera whose record has no config yet, choose **🔧 Add a camera config** instead and pick the platform.

## Before you paste: remove private data

Replace these with placeholders, as the dataset does:

| Real value | Write instead |
|---|---|
| username | `{user}` |
| password | `{pass}` |
| IP address or hostname | `{ip}` |

Never paste a real password, a public IP or a cloud/P2P device ID.

```yaml
# Good
cameras:
  driveway:
    ffmpeg:
      inputs:
        - path: rtsp://{user}:{pass}@{ip}:554/Streaming/Channels/101
          roles: [record]
        - path: rtsp://{user}:{pass}@{ip}:554/Streaming/Channels/102
          roles: [detect]
```

## What happens next

A maintainer checks the report and updates the camera's record:

- **Worked as-is:** `verified: true`, plus `tested_by` (your credit) and `tested_version` (your Frigate version). `last_verified` is set to that day.
- **Worked with changes:** the record's config is corrected to yours, then marked verified.
- **Didn't work:** the config is reviewed against the manufacturer's documentation and fixed or annotated. A firmware note may be added.

Named reporters are credited in the record and in the release's changelog. If you report from GitHub, the commit also credits you as a co-author.

## Other ways to help

- **Odd behaviour** (the sub-stream drops, a firmware setting is needed, ONVIF is broken on a firmware version): choose **🔧 Report a quirk / behavior** in [the issue chooser](../issues/new/choose). Use one issue per behaviour.
- **Wrong spec:** choose **✏️ Correct an existing entry** and include the official source.
