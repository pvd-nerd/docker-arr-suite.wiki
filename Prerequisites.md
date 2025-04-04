## 🛠️ System Requirements
- **🖥️ Operating System**: Ubuntu (or Debian-based OS) host with at least 4 CPU cores, 4GB RAM, and 60GB of disk space for the OS. Additional CPU/RAM resources are recommended if available.
- **🌐 Networking**: Static IP address and DNS servers are configured on the host's network interface.
- **🐳 Docker**:  Docker Engine must be installed and running with Docker Compose for container orchestration.
- **💾 Storage**: NFS shared volume configured for Docker containers, media, and download data. Ensure that the NFS share permissions restrict access to the Docker host IP only.
- **📡 DNS**: An Internal DNS server accessible by your LAN and Docker host, configured with necessary internal DNS records.
- **🔒 VPN**: Active VPN subscription supported by Gluetun: https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers. For this example, we'll demonstrate setup using PIA. 
- **📺 Plex**: Plex.tv account, ideally with a Plex Pass subscription for advanced features. **ONLY IF YOU PLAN TO RUN PLEX INSTEAD OF JELLYFIN.**
- **☁️ Cloudflare**:  Cloudflare account with a domain already registered and configured.

## 📂 Recommended Directory Layout
Any NFS mount will work, but it's strongly recommended to follow the structured layout shown below, restricting access exclusively to the Docker host IP. Only create the directories relevant to your setup—the example provided includes a complete structure suitable for Plex and Jellyfin.

```bash
/volume1/media  
├── data  
│   ├── media  
│   │   ├── movies  
│   │   └── tv  
│   └── torrents  
│       ├── movies  
│       ├── torrent_data  
│       └── tv  
└── docker_data  
    ├── bittorrent  
    ├── gluetun  
    ├── jellyfin  
    ├── jellyseerr  
    ├── letsencrypt  
    ├── overseerr  
    ├── plex  
    ├── prowlarr  
    ├── radarr  
    ├── sonarr  
    └── unpackerr  
```

## 🌐 Internal DNS Records
Configure your internal DNS records pointing to your Docker host IP (replace `192.168.0.20` with your Docker host IP and `passthebits.com` with your domain):
- **📌 A Record:**
  - `media.passthebits.com` → `192.168.0.20`
- **🔗 CNAME Records:**
  - `proxy.passthebits.com` → `media.passthebits.com`
  - `prowlarr.passthebits.com` → `media.passthebits.com`
  - `sonarr.passthebits.com` → `media.passthebits.com`
  - `radarr.passthebits.com` → `media.passthebits.com`
  - `bittorrent.passthebits.com` → `media.passthebits.com`
  - `overseerr.passthebits.com` **or** `jellyseerr.passthebits.com` → `media.passthebits.com`
  - `plex.passthebits.com` **or** `jellyfin.passthebits.com` → `media.passthebits.com`

Ensure DNS entries are properly propagated within your internal network.

