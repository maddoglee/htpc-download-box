# Automated Media & Music Downloader Stack

qBittorrent • Gluetun (ProtonVPN WireGuard + Port Forwarding) • Prowlarr • FlareSolverr • Sonarr • Radarr • Bazarr • Seerr • Profilarr • Cleanuparr • Portainer • slskd • Navidrome

A Docker Compose-based stack for automated TV, movie, and music workflows. Torrent, indexer, and Soulseek traffic are routed through **Gluetun** (ProtonVPN WireGuard), while media automation, requests, management, and streaming run on standard bridge ports.

---

## Table of Contents

- [Overview](#overview)
- [Included Services](#included-services)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Directory Layout](#directory-layout)
- [Environment Variables](#environment-variables)
- [Quick Start](#quick-start)
- [Service Configuration](#service-configuration)
  - [Gluetun (ProtonVPN WireGuard)](#gluetun-protonvpn-wireguard)
  - [qBittorrent](#qbittorrent)
  - [Prowlarr](#prowlarr)
  - [FlareSolverr](#flaresolverr)
  - [Sonarr](#sonarr)
  - [Radarr](#radarr)
  - [Bazarr](#bazarr)
  - [Seerr](#seerr)
  - [Profilarr](#profilarr)
  - [Cleanuparr](#cleanuparr)
  - [Portainer](#portainer)
  - [slskd](#slskd)
  - [Navidrome](#navidrome)
  - [DroppedNeedle (Optional / Commented)](#droppedneedle-optional--commented)
- [Maintenance](#maintenance)
- [Notes & Tips](#notes--tips)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Overview

This compose stack separates network boundaries so downloaders and indexers share Gluetun's tunnel while library managers stay reachable on the LAN:

1. **Seerr** handles media requests and feeds **Sonarr** / **Radarr**.
2. **Prowlarr** aggregates indexers and uses **FlareSolverr** when needed.
3. **qBittorrent** downloads torrents through **Gluetun** with port forwarding enabled.
4. **slskd** handles Soulseek music transfers through **Gluetun**.
5. **Sonarr**, **Radarr**, and **Bazarr** manage imports, upgrades, and subtitles.
6. **Profilarr** and **Cleanuparr** assist with profile tuning and queue/download cleanup.
7. **Navidrome** streams the music library, and **Portainer** provides container management.

---

## Included Services

| Service | Purpose | Network | Published Ports |
|---|---|---|---|
| `gluetun` | ProtonVPN WireGuard tunnel + port forwarding | Bridge (shares namespace) | `8000`, `8080`, `9696`, `8191`, `7474`, `5030`, `5031`, `50300` |
| `qbittorrent` | Torrent client | `service:gluetun` | Via `gluetun` (`8080`) |
| `prowlarr` | Indexer manager | `service:gluetun` | Via `gluetun` (`9696`) |
| `flaresolverr` | Cloudflare solver for indexers | `service:gluetun` | Via `gluetun` (`8191`) |
| `slskd` | Soulseek client | `service:gluetun` | Via `gluetun` (`5030`, `5031`, `50300`) |
| `sonarr` | TV automation | Default bridge | `8989` |
| `radarr` | Movie automation | Default bridge | `7878` |
| `bazarr` | Subtitle management | Default bridge | `6767` |
| `seerr` | Media requests portal | Default bridge | `5055` |
| `profilarr` | ARR profile tuning | Default bridge | `6868` |
| `cleanuparr` | Download/queue maintenance | Default bridge | `11011` |
| `portainer` | Docker management UI | Default bridge | `9000`, `9443` |
| `navidrome` | Music streaming server | Default bridge | `4533` |
| `droppedneedle` | Music automation helper (commented out) | Default bridge (optional `service:gluetun`) | `8688` |

> Note: `7474` (autobrr) is published on `gluetun`, and `8688` (`droppedneedle`) is commented out on `gluetun`, even though no `autobrr` service is defined in the compose file.

---

## Architecture

```text
Seerr ──▶ Sonarr / Radarr ──▶ Bazarr
              │
              ├── (API) ──▶ Prowlarr ──▶ FlareSolverr   [inside gluetun]
              └── (DL)  ──▶ qBittorrent                 [inside gluetun]

slskd ────────────────────────────────────────────────── [inside gluetun]
Navidrome ◀── ${DATA}/media/music (ro)
Portainer ◀── /var/run/docker.sock