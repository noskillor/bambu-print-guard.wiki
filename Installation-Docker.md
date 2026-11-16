# Installation: Docker

Works on any machine with Docker and Docker Compose v2 – mini PC, NAS (Synology, Unraid,
TrueNAS), Raspberry Pi 4/5, a VM. About **1 GB free RAM** while printing.

## 1. Get the code

```bash
git clone https://github.com/noskillor/bambu-print-guard.git
cd bambu-print-guard
mkdir -p config data
```

## 2. Configuration

```bash
cp config.example.json config/config.json
nano config/config.json
```

At minimum change:

| Key | What to enter |
|---|---|
| `ha_url` | your Home Assistant, e.g. `http://192.168.1.10:8123` |
| `camera`, `status_sensor`, `layer_sensor`, `total_layer_sensor`, `progress_sensor`, `task_sensor` | your printer's entity IDs (see [[Home Assistant Setup|Home-Assistant-Setup]]) |
| `public_url` | how **Home Assistant** reaches this machine: `http://<docker-host-ip>:8098` |

Keep `ml_api` (`http://ml:3333/p/`) and `frame_base_url` (`http://guard:8098`) – those are the
container names inside Compose.

## 3. Token

Create a **non-admin** Home Assistant user and a long-lived token for it
([[how|Home-Assistant-Setup#1-user-and-token]]), then:

```bash
nano config/ha_token        # paste the token, nothing else
chmod 600 config/ha_token
```

## 4. Start

```bash
docker compose up -d --build
```

The first build downloads Obico's repository and builds the ML image (~700 MB, a few minutes).

## 5. Check

```bash
docker compose ps
docker compose logs -f guard
```

While a print is running you should see lines like `layer 120  score=0.00  ewm=0.00  hits=0/4`.
A single test cycle:

```bash
docker compose exec guard python print_guard.py --once
```

## Update

```bash
git pull
docker compose up -d --build
```

Next: [[Home Assistant Setup|Home-Assistant-Setup]]
