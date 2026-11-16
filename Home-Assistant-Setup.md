# Home Assistant Setup

Requirements: [ha-bambulab](https://github.com/greghesp/ha-bambulab) (works in LAN-only /
Developer mode – Developer mode is needed so Home Assistant may pause the printer) and the
Home Assistant Companion App on your phone.

## 0. Printer mode and remote access

| Setting | Why |
|---|---|
| **LAN-only mode** on the printer | ha-bambulab reads status, layers and camera locally – no Bambu cloud |
| **Developer mode** on the printer | lets Home Assistant send commands – needed for *Pause* / *Resume* |
| **Remote access** to Home Assistant, e.g. **Home Assistant Cloud** (tested) | the push always arrives, but the alert image and the dashboard opened by tapping are loaded from your Home Assistant – without remote access only at home |

On the printer: *Settings → Network / WLAN → LAN Only Mode on → Developer Mode on* (names vary by
model/firmware). Note the access code and add the printer to ha-bambulab in local / LAN mode.
In LAN-only mode Bambu Handy and the Bambu cloud are not available – print from Bambu Studio /
Orca Slicer over LAN.

## 1. User and token

The guard only reads states and the camera and talks to Home Assistant via webhooks – it does
**not** need admin rights.

1. *Settings → People → Users → Add user*, e.g. `print-guard`, **Administrator off**,
   "Can only log in from the local network" on.
2. Open a private browser window, log in as that user, *Profile → Security →
   Long-lived access tokens → Create token*.
3. Put the token into the guard's `ha_token` file (`chmod 600`).

## 2. Find your printer's entity IDs

*Settings → Devices & services → Bambu Lab → your printer*, or *Developer tools → States*.
Names depend on printer name and language:

| config.json key | English HA (typical) | German HA (typical) |
|---|---|---|
| `camera` | `camera.<printer>_camera` | `camera.<drucker>_kamera` |
| `status_sensor` | `sensor.<printer>_print_status` | `sensor.<drucker>_druckstatus` |
| `layer_sensor` | `sensor.<printer>_current_layer` | `sensor.<drucker>_aktuelle_schicht` |
| `total_layer_sensor` | `sensor.<printer>_total_layer_count` | `sensor.<drucker>_gesamtzahl_der_schichten` |
| `progress_sensor` | `sensor.<printer>_print_progress` | `sensor.<drucker>_druckfortschritt` |
| `task_sensor` | `sensor.<printer>_task_name` | `sensor.<drucker>_name_der_aufgabe` |
| `gcode_sensor` (optional) | `…_gcode_filename_downloaded` | `…_gcode_dateiname_heruntergeladen` |

For exact Z heights also set `gcode_url_path` to `/local/media/ha-bambulab/<SERIAL>/prints/`
(the serial number is in the printer's device info). Without it the notification shows `Z ?`.

## 3. Packages

Enable packages once in `configuration.yaml`:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Copy into `/config/packages/` and restart:

| Package | Provides |
|---|---|
| [`print_guard_core.yaml`](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/packages/print_guard_core.yaml) **(recommended)** | `sensor.print_guard_score`, feedback counters + scripts, summary switch, daily cleanup of old alert images |
| [`print_guard_tuning.yaml`](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/packages/print_guard_tuning.yaml) (optional) | six sliders, edit lock with auto-lock after 3 min, undo (6 steps), defaults |

## 4. Helper and integrations

| What | Setting |
|---|---|
| Helper **Text** `print_guard_last_alert` | max length **255** |
| Integration **Downloader** | download directory `/media` |
| Integration **Local File** | any existing image under `/media/print-guard/`, rename the camera to `camera.print_guard_alert` |
| Integration **Generic Camera** | still image `http://<guard>:8098/live.jpg`, 0.2 fps, verify SSL off → `camera.print_guard_live` |

## 5. Blueprints

Import (*Settings → Automations & scenes → Blueprints → Import blueprint*, paste the GitHub link)
and create one automation from each:

| Blueprint | Purpose |
|---|---|
| [print_guard_alert](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/blueprints/automation/print_guard_alert.yaml) | alert notification with image, layer, Z, Pause / False alarm / Real failure |
| [print_guard_actions](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/blueprints/automation/print_guard_actions.yaml) | Pause / Resume buttons, updates the same notification |
| [print_guard_feedback](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/blueprints/automation/print_guard_feedback.yaml) | false alarm / real failure → counters + logbook |
| [print_guard_watchdog](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/blueprints/automation/print_guard_watchdog.yaml) | warning when the guard is silent during a print |
| [print_guard_summary](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/blueprints/automation/print_guard_summary.yaml) | quiet end-of-print report |
| [print_guard_light](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/blueprints/automation/print_guard_light.yaml) | chamber light on while printing |

## 6. Dashboard

Paste [`print-guard-view.yaml`](https://github.com/noskillor/bambu-print-guard/blob/main/homeassistant/dashboard/print-guard-view.yaml)
as a new view (*Edit dashboard → ⋮ → Raw configuration editor*, under `views:`) and replace the
entity IDs marked `# <-`.

## 7. Test the chain

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"task":"TEST","progress":"50","layer":120,"total_layers":300,"confidence":0.6,
       "first_layer":118,"first_z":23.8,"good_layer":113,"good_z":22.8,
       "image_url":"http://<guard>:8098/live.jpg","image_file":"test.jpg","time":"now"}' \
  http://<home-assistant>:8123/api/webhook/print_guard_alert
```

You should get the notification with image and buttons. **Don't press "Pause" during a real print.**

Next: [[Configuration and Tuning|Configuration-and-Tuning]]
