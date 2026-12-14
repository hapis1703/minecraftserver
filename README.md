# Minecraft VPS (Ubuntu) — Multi-Server, systemd, playit.gg tunnel

Host banyak server Minecraft dalam satu VPS Ubuntu:
tiap server = folder sendiri di `/opt/minecraft/<nama>`, service systemd sendiri
(`minecraft-<nama>`), port sendiri. Satu agent **playit.gg** global melayani semua tunnel.

## Instalasi

```bash
bash <(curl -s https://raw.githubusercontent.com/hapis1703/minecraftserver/main/install)
```

Pilih tipe: Java (Vanilla / Paper / Purpur / Fabric / Velocity-proxy) atau Bedrock.
Tiap server bisa beda tipe, beda versi, beda RAM — tanpa konflik port (auto-increment).

Non-interaktif:

```bash
SERVER_NAME=survival SERVER_TYPE=java JAVA_TYPE=paper RAM=4G bash <(curl -s https://raw.githubusercontent.com/hapis1703/minecraftserver/main/installJava)
SERVER_NAME=bedrock1 SERVER_TYPE=bedrock bash <(curl -s https://raw.githubusercontent.com/hapis1703/minecraftserver/main/installBedrock)
```

Auto-update mingguan (Senin 05:00, restart otomatis): `AUTO_UPDATE=1` saat install.

## Struktur per server (`/opt/minecraft/<nama>`)

| File meta | Isi |
|---|---|
| `.mcname` | nama server |
| `.mctype` | vanilla / paper / purpur / fabric / velocity / bedrock |
| `.mcversion` | versi terpasang |
| `.mcport` | port server ini |
| `.mcmem` / `.mcxms` | alokasi RAM |
| `.mcjava` | versi JDK (SDKMAN id) |
| `.mcgeyser` | `standalone` / `plugin` / tidak ada |

Script helper terpasang di tiap folder: `./start`, `./stop`, `./update`, `./backup`.

## Operasi harian (per server)

```bash
cd /opt/minecraft/<nama>
./start                          # systemctl start minecraft-<nama> (+ geyser-nya bila ada)
./stop                           # systemctl stop (playit TIDAK ikut mati)
./backup                         # tar.gz world+config -> ./backups/ (retensi 7, cron harian 04:00)
./update                         # cek versi terbaru (exit 1 bila ada update)
./update --apply                 # download versi terbaru, restart
journalctl -u minecraft-<nama> -f   # konsol / log
```

Status semua: `systemctl list-units 'minecraft-*'`

## Jaringan (playit.gg dipertahankan)

- Service global `playit` (user `minecraft`) — 1 agent, banyak tunnel.
- Klaim agent: `journalctl -u playit -f` → klik Claim URL → **Add Tunnel**
  per server pada port lokalnya (`cat .mcport`).
- Firewall VPS (ufw) dibuka: 22/tcp (SSH), 25565/tcp, 25577/tcp (Velocity), 19132/udp (Bedrock+Geyser).

## GeyserMC

```bash
bash <(curl -s https://raw.githubusercontent.com/hapis1703/minecraftserver/main/installGeyser) <nama-server>
```

- **[1] Standalone** → service `geyser-<nama>` (RAM 1G, `GEYSER_RAM=2G` untuk override)
- **[2] Plugin** → `plugins/geyser.jar` (Paper/Spigot/Purpur; ikut start server)

## Pilihan tipe Java

| Tipe | Catatan |
|---|---|
| Vanilla | server resmi Mojang |
| Paper | performa + plugin Bukkit/Spigot/Paper |
| Purpur | fork Paper, fitur gameplay tambahan |
| Fabric | mod loader (butuh mod di folder `mods/`) |
| Velocity | proxy — pemain masuk ke Velocity, backend server lain |

Versi diambil dari API `mcutils.com` (Bedrock dari `minecraft.wiki`).

## JDK otomatis (SDKMAN, user `minecraft`)

| Versi Minecraft | JDK |
|---|---|
| ≥ 26.1 | JDK 25 (`25.0.3-ms`) |
| ≥ 1.20.6 | JDK 21 (`21.0.2-open`) |
| ≥ 1.18 | JDK 17 (`17.0.18-tem`) |
| < 1.18 | JDK 8 (`8.0.472-tem`) |
| Velocity | JDK 21 |

## Batas & tips

- RAM server total jangan melebihi RAM VPS (cek `free -h`; default = setengah RAM total).
- Cloud Shell tidak lagi didukung — script ini mengasumsikan systemd + sudo.
- Cracked/offline: `server.properties` → `online-mode=false`, lalu `./start`.

## Bantuan

Submit issue: https://github.com/hapis1703/minecraftserver/issues
