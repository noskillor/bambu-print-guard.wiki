# Troubleshooting

First run **one cycle by hand** while a print is running:

```bash
docker compose exec guard python print_guard.py --once                              # Docker
python3 /opt/print-guard/print_guard.py --config /opt/print-guard/config.json --once  # native
```

It prints the printer status, the smoothed score and how many layers have a Z height.

| Symptom | Cause / fix |
|---|---|
| `Cannot read sensor.…` | wrong entity ID – copy it from *Developer tools → States* |
| `401 Unauthorized` | token wrong or deleted; the file must contain only the token |
| `Cycle failed: … 3333` | ML container not running: `docker ps`, `docker logs print-guard-ml` / `docker compose logs ml` |
| ML: `Failed to get image` | `frame_base_url` not reachable **from the ML container** (Compose: `http://guard:8098`, native: `http://127.0.0.1:8098`) |
| Notification without image | Home Assistant cannot reach `public_url`; open `http://<guard>:8098/live.jpg` from another device; Downloader directory must be `/media` |
| No notification at all | webhook ID in `config.json` and blueprint differ – check the automation trace |
| "Pause" does nothing | wrong button in the Pause/Resume blueprint; in LAN-only mode the printer needs **Developer mode** |
| `Z ?` in the notification | `gcode_sensor` / `gcode_url_path` not set, or the G-code is not cached yet |
| Watchdog warns right at print start | raise the start-up grace period in the watchdog blueprint (container boot takes longer) |
| Score sensor `unknown` | core package not installed, or `score_webhook_id` differs from the template sensor's webhook |
| Many false alarms | see [[Configuration and Tuning|Configuration-and-Tuning]] |
| Live camera "unavailable" | guard is stopped – normal between prints with the Proxmox controller |
| Summary counts too few frames | fixed in v1.3.1 – statistics now survive a guard restart during a print |
| Obico log `pthread_setaffinity_np failed` | harmless – the container has fewer cores than ONNX Runtime expects |

Still stuck? Open an [issue](https://github.com/noskillor/bambu-print-guard/issues/new/choose)
with the guard log (`journalctl -u print-guard -n 100` or `docker compose logs guard`) –
remove tokens and addresses you don't want to share.
