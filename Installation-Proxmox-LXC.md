# Installation: Proxmox LXC

The guard runs natively in a small Debian container. Optionally the Proxmox host starts the
container only while printing and shuts it down afterwards – RAM and CPU are free the rest
of the time.

## 1. Create the container

Debian 12 or 13 template, **unprivileged**, **nesting + keyctl** (Docker needs them),
2 cores, 1.5 GB RAM, 10 GB disk, static IP, **start at boot off**:

```bash
pct create 200 local:vztmpl/debian-13-standard_13.6-1_amd64.tar.zst \
  --hostname print-guard --cores 2 --memory 1536 --swap 512 --rootfs local-lvm:10 \
  --net0 name=eth0,bridge=vmbr0,ip=192.168.1.60/24,gw=192.168.1.1 \
  --unprivileged 1 --features nesting=1,keyctl=1 --onboot 0
pct start 200
```

## 2. Install inside the container

```bash
pct enter 200
apt update && apt install -y git
git clone https://github.com/noskillor/bambu-print-guard.git
cd bambu-print-guard
bash deploy/lxc/install.sh
```

The installer sets up Docker, builds the Obico ML container from Obico's repository, installs the
guard to `/opt/print-guard` and starts the `print-guard` service.

Then:

```bash
nano /opt/print-guard/config.json     # entity IDs, ha_url, public_url = http://<LXC-IP>:8098
nano /opt/print-guard/ha_token        # token of the non-admin HA user
systemctl restart print-guard
journalctl -u print-guard -f
```

Tip: without knowing the container's root password you can edit files from the host:
`pct exec 200 -- nano /opt/print-guard/ha_token`.

## 3. Only run while printing (optional)

On the **Proxmox host**, from a checkout of the repository:

```bash
install -m 700 deploy/proxmox/print-guard-ctl.sh /usr/local/bin/
install -m 644 deploy/proxmox/print-guard-ctl.service deploy/proxmox/print-guard-ctl.timer /etc/systemd/system/
install -m 600 deploy/proxmox/print-guard-ctl.conf.example /etc/print-guard-ctl.conf
nano /etc/print-guard-ctl.conf                 # VMID, HA_URL, STATUS_SENSOR, TOKEN_FILE
nano /root/.print-guard-ha-token && chmod 600 /root/.print-guard-ha-token
systemctl daemon-reload && systemctl enable --now print-guard-ctl.timer
```

Every 30 s the timer reads the print status. `running/pause/prepare/slicing/init` → container
starts (~30 s); about 2 minutes after the print → container shuts down. If Home Assistant is
unreachable nothing changes. Log: `journalctl -t print-guard-ctl`.

Combine it with the **watchdog blueprint** – if the container ever fails to start you get a
warning after a few minutes.

## Backup

*Datacenter → Backup → Add*, include the container. Stopped containers are backed up normally.

## Update

```bash
pct exec 200 -- bash -c "cd /root/bambu-print-guard && git pull && bash deploy/lxc/install.sh"
```

Next: [[Home Assistant Setup|Home-Assistant-Setup]]
