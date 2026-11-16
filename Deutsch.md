# Deutsch – Kurzanleitung

> [!IMPORTANT]
> **Gemacht für Bambu-Lab-Drucker im _LAN-only-Modus_ mit eingeschaltetem _Developer-Modus_.**
> Home Assistant spricht lokal mit dem Drucker (ha-bambulab, lokales MQTT) – ohne Bambu-Cloud.
> Der Developer-Modus ist nötig, damit Home Assistant **Pausieren / Fortsetzen** senden darf.
> Für Alarme mit Bild unterwegs braucht Home Assistant Fernzugriff – getestet mit
> **Home Assistant Cloud** (Nabu Casa).
>
> Am Drucker: *Einstellungen → Netzwerk/WLAN → LAN-only-Modus an → Developer-Modus an*,
> Zugangscode notieren und ha-bambulab im lokalen Modus einrichten.

**bambu-print-guard** erkennt während eines Drucks lokal und kostenlos Spaghetti, abgelöste Teile
und Klumpen und schickt eine Push-Nachricht über die Home-Assistant-App – mit Foto, Schicht,
**Z-Höhe** und **letzter guter Schicht** (dort in Bambu Studio / Orca schneiden, Rest drucken,
ankleben). Keine Cloud, kein Abo, keine Grafikkarte, funktioniert im LAN-only-/Developer-Modus.

## In 4 Schritten

1. **Guard starten** – mit Docker:
   ```bash
   git clone https://github.com/noskillor/bambu-print-guard.git && cd bambu-print-guard
   mkdir -p config data && cp config.example.json config/config.json
   nano config/config.json     # Entitäts-IDs, ha_url, public_url
   nano config/ha_token        # Token eines HA-Benutzers OHNE Admin-Rechte
   docker compose up -d --build
   ```
   oder in einem Proxmox-LXC: [[Installation: Proxmox LXC|Installation-Proxmox-LXC]] (auf Wunsch nur während des Drucks aktiv).
2. **Home Assistant** – Pakete `print_guard_core.yaml` (+ optional `print_guard_tuning.yaml`), Helfer
   `input_text` (255 Zeichen), Integrationen Downloader / Local File / Generic Camera, Blueprints
   importieren, Dashboard-Reiter einfügen: [[Home Assistant Setup|Home-Assistant-Setup]].
3. **Testen** – während eines Drucks `python print_guard.py --once`; Test-Alarm per `curl` (siehe Setup-Seite).
4. **Feineinstellen** – Score-Verlauf und Feedback-Zähler beobachten, Schwellen per Regler anpassen:
   [[Configuration and Tuning|Configuration-and-Tuning]].

## Entitäts-IDs bei deutscher HA-Sprache (typisch)

| Einstellung | Entität |
|---|---|
| `camera` | `camera.<drucker>_kamera` |
| `status_sensor` | `sensor.<drucker>_druckstatus` |
| `layer_sensor` | `sensor.<drucker>_aktuelle_schicht` |
| `total_layer_sensor` | `sensor.<drucker>_gesamtzahl_der_schichten` |
| `progress_sensor` | `sensor.<drucker>_druckfortschritt` |
| `task_sensor` | `sensor.<drucker>_name_der_aufgabe` |
| `gcode_sensor` | `sensor.<drucker>_gcode_dateiname_heruntergeladen` |
| Pause / Fortsetzen | `button.<drucker>_druckvorgang_anhalten` / `…_fortsetzen` |

## Was die Regler bedeuten

| Regler | Standard | Bedeutung |
|---|---|---|
| Alarmschwelle | 0,4 | geglätteter Score, ab dem ein Alarm kommt – höher = weniger Fehlalarme |
| Bildschwelle | 0,25 | ab wann ein einzelnes Bild als verdächtig zählt |
| Treffer | 3 von 4 | so viele der letzten 4 Bilder (≈ 40 s) müssen verdächtig sein |
| Alarmpause | 15 min | Mindestabstand zwischen zwei Alarmen |
| Anlauf-Schichten | 3 | erste Schichten werden nicht bewertet |
| Schnitt-Abstand | 5 | „letzte gute Schicht“ = erste Erkennung minus so viele Schichten |

Fehlalarme → Alarmschwelle oder Treffer erhöhen · Fehler übersehen → beides senken.

Probleme: [[Troubleshooting]] · Fragen: [[FAQ]]
