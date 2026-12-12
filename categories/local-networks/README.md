[All categories](../../README.md)

# LAN infrastructure

Software for local networks, including name services, shared storage, email, media servers and home automation.

[Dashboards and monitoring](#dashboards-and-monitoring) · [DNS, DHCP and discovery](#dns-dhcp-and-discovery) · [Home automation](#home-automation) · [Local email](#local-email) · [Local media and broadcasting](#local-media-and-broadcasting) · [Local search and indexing](#local-search-and-indexing) · [Local time and positioning](#local-time-and-positioning) · [Local web servers](#local-web-servers) · [NAS and file sharing](#nas-and-file-sharing) · [Private cloud](#private-cloud)

## Dashboards and monitoring

| Resource | Description | Type |
| --- | --- | --- |
| [Grafana OSS](https://grafana.com/grafana/download?edition=oss) | Local dashboard server packages for plotting data from sources such as Prometheus. | Collection |
| [Homepage](https://gethomepage.dev/installation/docker/) | Docker setup and configuration for a LAN start page linking knowledge, media, storage and communication services. | Reference |
| [Network UPS Tools (NUT)](https://networkupstools.org/download.html) | UPS monitoring drivers, server and client software for sharing battery status and coordinating shutdowns. | Collection |
| [Prometheus and exporters](https://prometheus.io/download/) | Metrics server, Alertmanager and exporters for collecting host, service and endpoint health data. | Collection |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma/releases) | Self-hosted service checks and status pages for tracking availability of LAN applications and servers. | Release |

## DNS, DHCP and discovery

| Resource | Description | Type |
| --- | --- | --- |
| [Avahi](https://github.com/avahi/avahi/releases) | Multicast DNS and DNS Service Discovery for local hostnames and advertised network printers or other services. | Release |
| [BIND 9](https://downloads.isc.org/isc/bind9/) | ISC source release archive for serving authoritative DNS zones or running a resolver. | Collection |
| [dnsmasq](https://thekelleys.org.uk/dnsmasq/) | Lightweight DNS, DHCP, TFTP and network-boot services for a small LAN. The index includes signed source archives. | Collection |
| [ISC Kea DHCP](https://www.isc.org/download/) | Kea server and repository links for managing IPv4 and IPv6 addresses, reservations and subnet pools. Also lists Stork monitoring. | Collection |
| [Pi-hole for Docker](https://docs.pi-hole.net/docker/) | Docker Compose configuration for DNS filtering and local records. | Reference |
| [Unbound](https://nlnetlabs.nl/projects/unbound/download/) | Validating DNS resolver with caching and local record support. Downloads include source and platform packages. | Collection |

## Home automation

| Resource | Description | Type |
| --- | --- | --- |
| [ESPHome](https://pypi.org/project/esphome/) | Python tooling to build firmware for local microcontroller sensors and automation devices. | Release |
| [Home Assistant OS](https://github.com/home-assistant/operating-system/releases) | Appliance images for supported computers, single-board systems and virtual machines running local automations. | Release |
| [Node-RED](https://github.com/node-red/node-red/releases) | Visual automation runtime for connecting local devices, MQTT messages, dashboards and LAN services. | Release |
| [Zigbee2MQTT](https://github.com/Koenkk/zigbee2mqtt/releases) | Bridge between Zigbee devices and a local MQTT broker for switches, lights and environmental sensors. | Release |

## Local email

| Resource | Description | Type |
| --- | --- | --- |
| [Delta Chat](https://delta.chat/en/download) | Email-based messenger apps for desktops and phones. | Release |
| [Dovecot](https://github.com/dovecot/core) | IMAP and POP mail service for local mailboxes. | Repository |
| [Mozilla Thunderbird](https://www.thunderbird.net/en-US/thunderbird/all/) | Full desktop email client installers by language, operating system and release channel. | Collection |
| [Postfix](https://www.postfix.org/download.html) | SMTP mail-transfer software and release verification links. | Release |
| [Roundcube Webmail](https://roundcube.net/download/) | Browser-based mail client for an existing IMAP and SMTP server on the LAN. | Collection |
| [Stalwart Community](https://github.com/stalwartlabs/stalwart/releases) | Self-hosted mail server offering SMTP delivery and IMAP access between local accounts. | Release |

## Local media and broadcasting

| Resource | Description | Type |
| --- | --- | --- |
| [AzuraCast](https://www.azuracast.com/docs/getting-started/installation/docker/) | Self-hosted web radio automation with Docker installation files for scheduled playlists, live inputs and station management. | Reference |
| [Icecast](https://icecast.org/download/) | Streaming audio server with downloads for distributing a local audio feed to multiple listeners over IP. | Collection |
| [Jellyfin Desktop](https://github.com/jellyfin/jellyfin-desktop/releases) | Desktop playback client releases for browsing and playing media from a local Jellyfin server. | Release |
| [Jellyfin server](https://jellyfin.org/downloads/server/) | Media server downloads for local movies, shows, music and recordings, with platform and container options. | Collection |
| [Kodi](https://kodi.tv/download/) | Media center downloads for standalone or shared-folder playback and optional live TV clients. | Collection |
| [Navidrome](https://github.com/navidrome/navidrome/releases) | Compact web music server for an existing audio library, with support for compatible Subsonic clients. | Release |
| [Tvheadend](https://docs.tvheadend.org/documentation/installation/linux) | Linux binary package links and install guidance for a tuner-based TV server, IPTV input and recording. | Reference |

## Local search and indexing

| Resource | Description | Type |
| --- | --- | --- |
| [Apache Tika](https://tika.apache.org/download.html) | Text and metadata extraction software for PDF, office and other documents, with command-line and server distributions. | Collection |
| [Pagefind](https://github.com/pagefind/pagefind/releases) | Static website indexing tool that generates a search interface and index files for local HTML collections. | Release |
| [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx/releases) | Self-hosted document archive with OCR, tags and full-text search for household paperwork, manuals and scanned records. | Release |
| [sist2](https://github.com/sist2app/sist2/releases) | Local file indexing and search with metadata and previews across mixed folders of documents and media. | Release |

## Local time and positioning

| Resource | Description | Type |
| --- | --- | --- |
| [chrony](https://chrony-project.org/download.html) | NTP client and time server source archives for synchronizing computers to a local clock. | Collection |
| [GPSD](https://gpsd.gitlab.io/gpsd/) | Daemon, client tools and manuals for reading local GPS receivers and sharing position and time data with other software. | Collection |

## Local web servers

| Resource | Description | Type |
| --- | --- | --- |
| [Apache HTTP Server](https://httpd.apache.org/download.cgi) | Source distributions and signatures for a modular HTTP server with virtual hosts and directory listings. | Collection |
| [Caddy](https://github.com/caddyserver/caddy/releases) | Cross-platform web server and reverse proxy with simple configuration for serving static sites on a LAN. | Release |
| [nginx](https://nginx.org/en/download.html) | Stable and mainline source archives, signatures and Windows builds for a local software depot or reverse proxy. | Collection |

## NAS and file sharing

| Resource | Description | Type |
| --- | --- | --- |
| [openmediavault](https://sourceforge.net/projects/openmediavault/files/) | Project file archive containing AMD64 installation ISOs for a Debian-based NAS with web administration. | Collection |
| [Samba](https://www.samba.org/samba/download/) | SMB server and client source archives for sharing files and printers with Windows, macOS and Linux systems. | Collection |
| [Syncthing](https://syncthing.net/downloads/) | Peer-to-peer file synchronization binaries for copying selected libraries across computers and storage nodes. | Collection |
| [TrueNAS Community Edition](https://www.truenas.com/download/) | Free storage appliance installer, signed checksums and manual update images for a ZFS-based file server. | Collection |

## Private cloud

| Resource | Description | Type |
| --- | --- | --- |
| [Immich](https://github.com/immich-app/immich/releases) | Self-hosted photo and video library releases, deployment assets and version-specific upgrade notes. | Release |
| [Nextcloud desktop clients](https://download.nextcloud.com/desktop/releases/) | Separate Windows, macOS and Linux release directories for syncing folders to a private Nextcloud server. | Collection |
| [Nextcloud server](https://download.nextcloud.com/server/releases/) | Versioned server distribution archives, integrity files and signatures for self-hosted file access and collaboration. | Collection |

[All categories](../../README.md)
