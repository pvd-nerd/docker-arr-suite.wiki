# Prerequisites
🖥️ Operating System: Ubuntu (or Debian-based OS) host with at least 4 CPU cores, 4GB RAM, and 60GB of disk space for the OS. Additional CPU/RAM resources are recommended if available.

🌐 Networking: Static IP address and DNS servers are configured on the host's network interface.

🐳 Docker: Docker Engine must be installed and running with Docker Compose for container orchestration.

💾 Storage: NFS shared volume configured for Docker containers, media, and download data. Ensure that the NFS share permissions restrict access to the Docker host IP only.

📡 DNS: An Internal DNS server accessible by your LAN and Docker host, configured with necessary internal DNS records.

🔒 VPN: Active Private Internet Access (PIA) VPN subscription with login credentials.

📺 Plex: Plex.tv account, ideally with a Plex Pass subscription for advanced features.

☁️ Cloudflare: Cloudflare account with a domain already registered and configured.

## Recommended Directory Layout
Storage specifics are flexible; any NFS mount will suffice. However, it's highly recommended to use the following structured layout within a dedicated storage volume, strictly accessible to the Docker host IP:

`/volume1/media/
│
└───docker/
│   ├───gluetun/
│   ├───npm/
│   ├───letsencrypt/
│   ├───prowlarr/
│   ├───sonarr/
│   ├───radarr/
│   ├───bittorrent/
│   ├───unpackerr/
│   ├───overseerr/
│   └───plex/
│
└───downloads/
│   ├───data/
│   ├───movies/
│   └───shows/
│
├───movies/
└───shows/`

## Internal DNS Records
Add the following DNS records on your internal server pointing to the Docker host's IP address (replace 192.168.0.20 with your actual Docker host IP and passthebits.com with your domain):

📌 A Record: media.passthebits.com → 192.168.0.20

🔗 CNAME Records:

proxy.passthebits.com → media.passthebits.com

prowlarr.passthebits.com → media.passthebits.com

sonarr.passthebits.com → media.passthebits.com

radarr.passthebits.com → media.passthebits.com

bittorrent.passthebits.com → media.passthebits.com

overseerr.passthebits.com → media.passthebits.com

plex.passthebits.com → media.passthebits.com

Ensure these DNS entries are properly propagated within your internal network.