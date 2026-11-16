# bambu-print-guard

**Local, free AI failure detection for Bambu Lab printers in Home Assistant.**

*🇩🇪 Deutsche Kurzanleitung: [[Deutsch]]*

> [!IMPORTANT]
> **Made for Bambu Lab printers in _LAN-only mode_ with _Developer mode_ enabled.**
> Home Assistant talks to the printer locally (ha-bambulab, local MQTT) – no Bambu cloud.
> Developer mode is required so Home Assistant may send **Pause / Resume**.
> For alerts with image on the go Home Assistant needs remote access – tested with
> **Home Assistant Cloud** (Nabu Casa). → [[Printer mode and remote access|Home-Assistant-Setup#0-printer-mode-and-remote-access]]

bambu-print-guard watches your printer camera while a print is running, recognises
spaghetti, detached parts and blobs with the open-source [Obico](https://github.com/TheSpaghettiDetective/obico-server)
detection model and sends an **actionable push notification** through the Home Assistant app –
with the photo, the layer where it started, the exact **Z height** and the **last good layer**
so you can cut the model there, print the rest and glue it on.

<p align="center">
  <img src="https://raw.githubusercontent.com/noskillor/bambu-print-guard/main/docs/images/dashboard-status.png" width="360" alt="Status tiles and AI score history">
  <img src="https://raw.githubusercontent.com/noskillor/bambu-print-guard/main/docs/images/dashboard-sensitivity.png" width="360" alt="Last alert, feedback counters, sensitivity and help">
</p>

## Features

| | |
|---|---|
| 📸 **Annotated alert photo** | suspicious area boxed in red |
| 🔢 **Layer + Z height** | read from the G-code ha-bambulab already caches |
| ✂️ **Last good layer** | where to cut and continue |
| ⏸️ **Pause / Resume** | right in the notification, same notification is updated |
| 🧠 **Live AI view** | what the model sees, score history in the dashboard |
| 🎚️ **Live tuning** | sliders in Home Assistant, edit lock, undo, defaults |
| 🛡️ **Watchdog** | warns when the printer prints but the guard is silent |
| 📋 **Summary** | quiet report at the end of every print |
| 👍 **Feedback** | mark alerts as false alarm / real failure, counters tell you if the thresholds fit |
| 💡 **Light** | chamber light on while printing for reliable detection |
| 🔒 **Local & free** | no cloud, no subscription, no GPU, works in LAN-only / Developer mode, non-admin token |

## How it works

```
Home Assistant ──camera snapshot──► guard ──image──► Obico ML container (CPU)
      ▲                               │   ◄── boxes + confidence ──┘
      │                               │  smoothing over several frames
      └── webhooks ◄──────────────────┘  alert · score · summary
```

1. While the printer status is `running`, the guard fetches a camera snapshot every 10 s.
2. The model returns boxes; their confidences add up to the **frame score** (clean print ≈ 0, spaghetti 1–7).
3. The score is smoothed and an alert needs **several suspicious frames in a row** – single reflections don't count.
4. On an alert the guard calls a Home Assistant webhook; a blueprint downloads the image and sends the notification.

~0.35 s per image on an older Intel Core i5 desktop CPU (2 cores assigned), ~360 MB RAM for the model.

## Start here

1. **Run the guard** – [[Installation: Docker|Installation-Docker]] *or* [[Installation: Proxmox LXC|Installation-Proxmox-LXC]]
2. **Connect Home Assistant** – [[Home Assistant Setup|Home-Assistant-Setup]]
3. **Tune it** – [[Configuration and Tuning|Configuration-and-Tuning]]

Problems? → [[Troubleshooting]] · Questions? → [[FAQ]] · More printers? → [[Multiple Printers|Multiple-Printers]]

## Credits & licenses

Detection model and ML service: **Obico** (AGPL-3.0) – built on your machine from Obico's
official repository, nothing of Obico is contained in this project. Not affiliated with Obico or
Bambu Lab. Code of this project: [MIT](https://github.com/noskillor/bambu-print-guard/blob/main/LICENSE).
