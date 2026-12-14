# Minecraft VPS Server - Project Notes

## Overview
- **Repo:** https://github.com/hapis1703/minecraftserver
- **Target:** Ubuntu/Debian VPS (multi-server). systemd, no Docker.
- **Sebelumnya:** Google Cloud Shell (screen/bpytop/playit per-session) — sudah diganti.

## Perancangan
- Satu VPS bisa banyak server: `/opt/minecraft/<nama>/`, service `minecraft-<nama>`
- Port otomatis: 25565+ (Java), 25577+ (Velocity), 19132+ (Bedrock) — konflik dihindari via `.mcport` milik server lain
- playit.gg **tetap dipertahankan**, tapi sekarang global: 1 service `playit`, banyak tunnel (1 per server)
- User sistem khusus: `minecraft` (semua server + playit jalan di user ini)
- Firewall `ufw`: 22/tcp, 25565/tcp, 25577/tcp, 19132/udp

## File (di repo)
| File | Fungsi |
|---|---|
| `install` | entry: pilih nama + tipe → update sistem, user `minecraft`, ufw, playit service global, jalankan `installJava`/`installBedrock`. Env `AUTO_UPDATE=1` untuk cron mingguan |
| `installJava` | dispatch Vanilla/Paper/Purpur/Fabric/Velocity → tulis meta `.mc*` → systemd `minecraft-<nama>` → helper scripts → cron backup |
| `installBedrock` | scrape minecraft.wiki, backup/restore config, systemd `minecraft-<nama>` port UDP |
| `installGeyser` | pakai nama server (argumen/env); standalone → systemd `geyser-<nama>`, plugin → `plugins/geyser.jar` |
| `Java/vanilla, paper, purpur, fabric, velocity` | unduh JAR via mcutils API, tulis `.mcversion`, optional `VERSION_INDEX` |
| `start` / `stop` | wrapper systemctl; start juga geyser (bila `.mcgeyser=standalone`) + playit; stop TIDAK matikan playit |
| `update` | cek versi terbaru (exit 1 bila ada), `--apply` download + restart + backup JAR/config |
| `backup` | `tar.gz` world+config ke `./backups/` (retensi 7); cron harian 04:00 dari installer |
| `check, stopScript, startScript` | LEGACY Cloud Shell (tidak dipakai lagi) |

## Meta per server (/opt/minecraft/<nama>/)
`.mcname .mctype .mcversion .mcport .mcmem .mcxms .mcjava .mcgeyser`

## Tipe server
- Java: vanilla/paper/purpur/fabric (JAR `server.jar`), velocity (proxy, JAR `velocity.jar`, forwarding-secret)
- Bedrock: binary `bedrock_server`
- JDK (SDKMAN di user minecraft): ≥26.1→25, ≥1.20.6→21, ≥1.18→17, <1.18→8, Velocity→21

## Operasi
```bash
cd /opt/minecraft/<nama>
./start | ./stop | ./update [--apply] | ./backup
journalctl -u minecraft-<nama> -f
journalctl -u playit -f          # klaim agent + Add Tunnel per port (.mcport)
```

## API eksternal
mcutils.com (server-jars), minecraft.wiki (bedrock), download.geysermc.org, playit-cloud PPA

## Belum dikerjakan
- Panel web, plugin/mod helper, Forge/BungeeCord
