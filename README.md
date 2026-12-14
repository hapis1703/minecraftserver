# Minecraft VPS Server — hapis1703

Host Java/Bedrock Minecraft servers on Ubuntu VPS with **systemd**, **playit.gg tunnel**, and multi-server support. Free, no Docker required.

## ✨ Fitur

- **Multi-server**: Banyak server di satu VPS, setiap punya folder `/opt/minecraft/<nama>` dan service `minecraft-<nama>.service`
- **playit.gg tunnel**: 1 agent global, banyak tunnel (1 per server). Tidak perlu port forwarding.
- **Tipe server**: Vanilla, Paper, **Purpur**, **Fabric**, **Velocity (proxy)**, **Bedrock**
- **JDK otomatis**: SDKMAN, pemetaan versi → JDK (1.20.6+→JDK 21, 1.18+→JDK 17, <1.18→JDK 8)
- **Helper scripts**: `./start`, `./stop`, `./update`, `./backup` — di setiap folder server
- **Firewall**: ufw otomatis (22/25565/25577/19132UDP)
- **Auto-update**: Cron mingguan (`AUTO_UPDATE=1` saat install)
- **Backup harian**: Cron 04:00, retensi 7 hari

## 📦 Instalasi

```bash
bash <(curl -s https://raw.githubusercontent.com/hapis1703/minecraftserver/main/install)
```

Non-interaktif (env vars):

```bash
SERVER_NAME=survival SERVER_TYPE=java JAVA_TYPE=paper RAM=4G bash <(curl -s https://raw.githubusercontent.com/hapis1703/minecraftserver/main/installJava)
SERVER_NAME=bedrock1 SERVER_TYPE=bedrock bash <(curl -s https://raw.githubusercontent.com/hapis1703/minecraftserver/main/installBedrock)
```

## 📁 Struktur per Server (`/opt/minecraft/<nama>`)

| File meta | Isi |
|---|---|
| `.mcname` | nama server |
| `.mctype` | vanilla / paper / purpur / fabric / velocity / bedrock |
| `.mcversion` | versi terpasang |
| `.mcport` | port server |
| `.mcmem` / `.mcxms` | alokasi RAM |
| `.mcjava` | JDK SDKMAN id |
| `.mcgeyser` | `standalone` / `plugin` / tidak ada |

Helper scripts: `./start`, `./stop`, `./update`, `./backup`.

## 🛠 Operasi Harian (per server)

```bash
cd /opt/minecraft/<nama>
./start           # systemctl start minecraft-<nama> (+ geyser bila ada)
./stop            # systemctl stop (playit TIDAK ikut mati)
./backup          # tar.gz -> ./backups/ (retensi 7, cron harian 04:00)
./update          # cek versi terbaru (exit 1 kalau ada update)
./update --apply  # download versi terbaru, restart server
journalctl -u minecraft-<nama> -f   # log/konsol
```

Status semua: `systemctl list-units 'minecraft-*'`

## 🌐 Jaringan (playit.gg)

- Service global `playit` (user `minecraft`) — 1 agent, banyak tunnel
- Klaim: `journalctl -u playit -f` → **Add Tunnel** per server pada port `.mcport`
- Firewall ufw: 22/tcp (SSH), 25565/tcp (Minecraft), 25577/tcp (Velocity), 19132/udp (Bedrock+Geyser)

## 🔧 GeyserMC

```bash
bash <(curl -s https://raw.githubusercontent.com/hapis1703/minecraftserver/main/installGeyser) <nama-server>
```

- **[1] Standalone** → service `geyser-<nama>` sendiri
- **[2] Plugin** → `plugins/geyser.jar` (Paper/Spigot/Purpur)

## � Tipe Server Java

| Tipe | Catatan |
|---|---|
| Vanilla | server resmi Mojang |
| Paper | performa + plugin Bukkit/Spigot/Paper |
| Purpur | fork Paper, fitur tambahan |
| Fabric | mod loader (butuh di folder `mods/`) |
| Velocity | proxy — pemain masuk ke Velocity |

Versi dari API `mcutils.com`; Bedrock dari `minecraft.wiki`.

## ⚙️ JDK Otomatis (SDKMAN, user `minecraft`)

| Versi Minecraft | JDK |
|---|---|
| ≥ 26.1 | JDK 25 (`25.0.3-ms`) |
| ≥ 1.20.6 | JDK 21 (`21.0.2-open`) |
| ≥ 1.18 | JDK 17 (`17.0.18-tem`) |
| < 1.18 | JDK 8 (`8.0.472-tem`) |
| Velocity | JDK 21 |

## ⚠️ Batas & Tips

- RAM server total jangan melebihi RAM VPS (default = setengah RAM VPS, cek `free -h`)
- Cloud Shell tidak didukung — asumsikan systemd + sudo
- Cracked/offline: `server.properties` → `online-mode=false`, lalu `./start`

## 🛠 Bantuan

Submit issue: https://github.com/hapis1703/minecraftserver/issues
