# Embedded Nexus — Old Laptop to Home Server
## Section-by-section commands & references

This is a **fresh-server tutorial**. Do **not** reinstall services on an existing working server. Commands have not been executed against your machine. Check current official documentation before filming.

**Placeholders**: `mediauser` and `192.168.1.50` are *example* username/IP from the script. Replace them with your own; hide actual private details in recordings.

## 01 — Hook & finished result
No terminal commands. Show the real Jellyfin movie library, Immich photo timeline and secure Tailscale access. Use only permitted demonstration media.

## 02 — Hardware & Ubuntu Server
Download Ubuntu Server 24.04 LTS, write USB installation media with Rufus, install Ubuntu and enable OpenSSH during the installation. **Warning:** making bootable media or installing the OS can erase data.

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install openssh-server curl wget nano openssl -y
sudo systemctl enable --now ssh
hostname -I
```

References: https://ubuntu.com/download/server ; https://ubuntu.com/tutorials/install-ubuntu-server ; https://rufus.ie/

## 03 — SSH, Docker & storage
From **Windows PowerShell**:

```powershell
ssh mediauser@192.168.1.50
```

After SSH connects, run on **Ubuntu**:

```bash
pwd
ls -la
cd /srv
id
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h /
```

Set up the official Docker apt repository (source guide uses the Docker deb822 `docker.sources` format):

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF_REPO
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF_REPO
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin -y
sudo systemctl enable --now docker
sudo docker run --rm hello-world
sudo docker compose version
```

This Docker install block is for a **fresh** installation: don't blindly reinstall Docker on an existing setup. The original source uses `EOF`; this guide uses `EOF_REPO` for clarity (same here-document mechanism).

Prepare storage:

```bash
sudo mkdir -p /srv/docker/jellyfin/{config,cache}
sudo mkdir -p /srv/docker/immich
sudo mkdir -p /srv/media/{movies,tvshows,music}
sudo mkdir -p /srv/photos /srv/photo-library /srv/backups
sudo chown -R "$USER":"$(id -gn)" \
  /srv/docker /srv/media /srv/photos /srv/photo-library /srv/backups
ls -la /srv
```

**Caution:** Ownership command applies only to freshly created directories, not populated databases or existing service folders.

Optional LVM investigation:

```bash
sudo vgs
sudo lvs
df -h /
```

The following is **not routine**; only after checking the exact device, free extents and backups, as in the PDF:

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

Reference: https://docs.docker.com/engine/install/ubuntu/

## 04 — Jellyfin media server

```bash
cd /srv/docker/jellyfin
id
nano compose.yaml
```

Example `compose.yaml` from the supplied production script:

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    user: "1000:1000"
    restart: unless-stopped
    ports:
      - "8096:8096"
      - "7359:7359/udp"
    volumes:
      - /srv/docker/jellyfin/config:/config
      - /srv/docker/jellyfin/cache:/cache
      - /srv/media:/media:ro
    environment:
      - TZ=Europe/Paris
```

Replace UID/GID with values from `id`. A **tested pinned version** may be preferable to `latest` for repeatable tutorials. Keep ports private.

```bash
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose ps
```

Open `http://SERVER-IP:8096` and create libraries with `/media/movies`, `/media/tvshows`, `/media/music`.

Optional Intel GPU acceleration:

```bash
ls -l /dev/dri
getent group render
getent group video
```

If `/dev/dri/renderD128` exists, under `jellyfin:` in YAML (replace example group numbers with actual outputs):

```yaml
    group_add:
      - "993"
      - "44"
    devices:
      - /dev/dri/renderD128:/dev/dri/renderD128
```

```bash
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker exec jellyfin /usr/lib/jellyfin-ffmpeg/vainfo \
  --display drm --device /dev/dri/renderD128
sudo apt install intel-gpu-tools -y
sudo intel_gpu_top
```

Enable VA-API only for codecs supported by the actual GPU. Direct-play can produce no activity in `intel_gpu_top`.

References: https://jellyfin.org/docs/general/installation/container/ ; https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/

## 05 — Samba file sharing

```bash
sudo apt install samba -y
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo nano /etc/samba/smb.conf
```

Append these shares once at the **bottom of** `/etc/samba/smb.conf`, replacing `mediauser` with your Ubuntu username:

```ini
[Media]
   path = /srv/media
   browseable = yes
   read only = no
   guest ok = no
   valid users = mediauser
   create mask = 0644
   directory mask = 0755

[Photos]
   path = /srv/photo-library
   browseable = yes
   read only = no
   guest ok = no
   valid users = mediauser
   create mask = 0644
   directory mask = 0755
```

```bash
sudo smbpasswd -a "$USER"
sudo testparm -s
sudo systemctl enable --now smbd
sudo systemctl restart smbd
```

In **Windows File Explorer**, open `\\SERVER-IP\Media\movies` or `\\SERVER-IP\Photos` and sign in with Samba credentials. Copy a permitted test video, refresh the Jellyfin library, and play it. Keep SMB on trusted private networks only.

Reference: https://ubuntu.com/server/docs/how-to/samba/file-server/

## 06 — Immich photo cloud

**Only on a fresh install**, not an upgrade or a running server:

```bash
cd /srv/docker/immich
wget -O docker-compose.yml \
  https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O .env \
  https://github.com/immich-app/immich/releases/latest/download/example.env
chmod 600 .env
```

The script's initial fresh-install `.env` example:

```bash
sed -i 's|^UPLOAD_LOCATION=.*|UPLOAD_LOCATION=/srv/photos|' .env
sed -i 's|^DB_DATA_LOCATION=.*|DB_DATA_LOCATION=/srv/docker/immich/postgres|' .env
sed -i 's|^# *TZ=.*|TZ=Europe/Paris|' .env
sed -i "s|^DB_PASSWORD=.*|DB_PASSWORD=$(openssl rand -hex 24)|" .env
```

**Critical:** Generate DB_PASSWORD *before initial database creation only*. Do not change an existing database password this way. Confirm variable names in the downloaded release's `.env`, since they may change.

```bash
grep -E '^(UPLOAD_LOCATION|DB_DATA_LOCATION|TZ|IMMICH_VERSION)=' .env
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose ps
```

Open `http://SERVER-IP:2283` and create account. To add preexisting folders, insert this under `immich-server.volumes` in the Compose file, **preserving all other mounts**:

```yaml
      - /srv/photo-library:/external-photos:ro
```

```bash
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker exec immich_server ls -la /external-photos
```

Then use **Immich Administration → External Libraries**, configure `/external-photos`, and scan. On Android enable backup of the Camera album. Do not manually move anything inside Immich's managed uploads folder.

References: https://docs.immich.app/install/docker-compose/ ; https://docs.immich.app/guides/external-library/ ; https://docs.immich.app/administration/backup-and-restore/

## 07 — Tailscale remote access

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
sudo tailscale up
tailscale ip -4
tailscale status
```

Install Tailscale on Windows and phone, sign into the same authorized tailnet. Example URL patterns: `http://TAILSCALE-IP:8096` and `http://TAILSCALE-IP:2283`. To demonstrate remote access, **disable Wi-Fi and enable mobile data** on the phone and verify service access. Hide private addresses, sign-in links and credentials; do not forward Jellyfin/Immich ports from the router.

References: https://tailscale.com/docs/install/linux ; https://tailscale.com/download

## 08 — Always-on laptop

```bash
sudo systemctl is-enabled docker
sudo systemctl is-enabled tailscaled
sudo systemctl is-enabled ssh
sudo systemctl is-enabled smbd
sudo docker inspect jellyfin --format '{{.HostConfig.RestartPolicy.Name}}'
sudo mkdir -p /etc/systemd/logind.conf.d
sudo tee /etc/systemd/logind.conf.d/99-home-server.conf <<'EOF'
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
IdleAction=ignore
EOF
```

For **dedicated** servers only, optional prevention of sleep (blocks intentional sleep too):

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target \
  hybrid-sleep.target suspend-then-hibernate.target
```

```bash
sudo reboot
# Reconnect after reboot:
sudo docker ps
tailscale status
```

Close the lid, then test Jellyfin on another device. **Firmware power-on after power loss is a separate capability**, not provided by a container restart policy. Keep airflow clear.

Reference: https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html

## 09 — Demo, backups and closing

```bash
hostname -I
ip -br a
df -h /
free -h
sudo docker ps -a
sudo docker stats --no-stream
sudo docker logs --tail 50 jellyfin
sudo docker logs --tail 50 immich_server
sudo du -sh /srv/media /srv/photos /srv/photo-library
df -h /
```

Demonstrate Windows movie copy → Jellyfin scan/playback → Immich Android photo upload → Tailscale via mobile data. Save independent backups of media, photos, config folders, and a **consistent Immich database backup**. Follow the Immich restore procedure and perform a restore test; do not treat a folder on the same disk as an independent backup.

Reference: https://docs.immich.app/administration/backup-and-restore/

---

## YouTube edit & publication reminders

- Use real terminal and application footage for results; illustration/mock screenshots are **not** evidence of successful configuration.
- Place nine numbered chapter cards (3–5 s each); fill real timestamps **after** final export.
- Video V1 screen recording, V2 chapter/B-roll, V3 labels, A1 voice-over, A2 low-volume licensed music.
- Redact actual passwords, browser sessions, private addresses and personal photos.
- Use copyright-permitted demonstration photos, videos and music.
- **No destructive reinstallation on your working home server.**

