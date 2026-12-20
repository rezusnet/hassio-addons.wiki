# Add-on Catalog

This page lists every add-on in the [rezusnet/hassio-addons](https://github.com/rezusnet/hassio-addons) repository. Version badges that update dynamically live on the [repository README](https://github.com/rezusnet/hassio-addons#add-ons-provided-by-this-repository); this page gives a stable overview. Full per-add-on documentation is in each add-on's `DOCS.md` (shown on the **Documentation** tab inside Home Assistant).

| Add-on | Description | Ingress | Arch |
| --- | --- | --- | --- |
| [Audiobookshelf](https://github.com/rezusnet/hassio-addons/tree/master/audiobookshelf) | Self-hosted audiobook and podcast server; supports audio formats, ebooks and library scanning | — | aarch64, amd64 |
| [Bazarr](https://github.com/rezusnet/hassio-addons/tree/master/bazarr) | Subtitle manager for Sonarr and Radarr | Yes | aarch64, amd64 |
| [BookOrbit](https://github.com/rezusnet/hassio-addons/tree/master/bookorbit) | Self-hosted library management and reading platform (ebooks, PDFs, comics, audiobooks); needs an external PostgreSQL with pgvector | — | aarch64, amd64 |
| [Bookshelf](https://github.com/rezusnet/hassio-addons/tree/master/bookshelf) | Book manager and automation for Usenet and BitTorrent (Readarr fork with rreading-glasses metadata) | Yes | aarch64, amd64 |
| [Fail2ban](https://github.com/rezusnet/hassio-addons/tree/master/fail2ban) | Intrusion prevention framework monitoring log files and banning malicious IPs | — | aarch64, amd64 |
| [Filebrowser](https://github.com/rezusnet/hassio-addons/tree/master/filebrowser) | Web-based file manager for browsing, uploading, editing and sharing files | Yes | aarch64, amd64 |
| [HAProxy SNI Router](https://github.com/rezusnet/hassio-addons/tree/master/haproxy) | SNI/Host-header TCP/HTTP routing proxy in front of Nginx Proxy Manager | — | aarch64, amd64 |
| [Jellyfin](https://github.com/rezusnet/hassio-addons/tree/master/jellyfin) | The Free Software Media System with hardware transcoding support | Yes | aarch64, amd64 |
| [LightRAG](https://github.com/rezusnet/hassio-addons/tree/master/lightrag) | Retrieval-Augmented Generation system with web UI (external LLM provider required) | Yes | aarch64, amd64 |
| [Mastodon](https://github.com/rezusnet/hassio-addons/tree/master/mastodon) | Self-hosted, federated microblogging platform (ActivityPub / Fediverse) | Yes | aarch64, amd64 |
| [MinIO](https://github.com/rezusnet/hassio-addons/tree/master/minio) | S3-compatible object storage server with web console | Yes | aarch64, amd64 |
| [OpenBao](https://github.com/rezusnet/hassio-addons/tree/master/openbao) | Identity-based secrets and encryption management (open source Vault fork) | — | aarch64, amd64 |
| [OpenCode](https://github.com/rezusnet/hassio-addons/tree/master/opencode) | Open source AI coding agent with a browser-based interface | Yes | aarch64, amd64 |
| [PairDrop](https://github.com/rezusnet/hassio-addons/tree/master/pairdrop) | Cross-platform local file sharing via browser (AirDrop-like, WebRTC) | Yes | aarch64, amd64 |
| [Prowlarr](https://github.com/rezusnet/hassio-addons/tree/master/prowlarr) | Indexer manager for PVR applications (Torznab/Newznab) | Yes | aarch64, amd64 |
| [qBittorrent](https://github.com/rezusnet/hassio-addons/tree/master/qbittorrent) | Cross-platform BitTorrent client with web UI | Yes | aarch64, amd64 |
| [Radarr](https://github.com/rezusnet/hassio-addons/tree/master/radarr) | Movie collection manager for Usenet and BitTorrent | Yes | aarch64, amd64 |
| [RezusCloud](https://github.com/rezusnet/hassio-addons/tree/master/rezuscloud) | Personal cloud management — run Kubernetes clusters from home | Yes | aarch64, amd64 |
| [Rreading Glasses](https://github.com/rezusnet/hassio-addons/tree/master/rreading-glasses) | Drop-in replacement for Readarr's defunct metadata service | — | aarch64, amd64 |
| [Semaphore UI](https://github.com/rezusnet/hassio-addons/tree/master/semaphore) | Modern UI and API for Ansible/Terraform/OpenTofu automation | — | aarch64, amd64 |
| [Sonarr](https://github.com/rezusnet/hassio-addons/tree/master/sonarr) | Smart PVR for newsgroup and bittorrent users (TV series) | Yes | aarch64, amd64 |
| [Transmission](https://github.com/rezusnet/hassio-addons/tree/master/transmission) | Fast, lightweight BitTorrent client with web interface | Yes | aarch64, amd64 |
| [Valkey](https://github.com/rezusnet/hassio-addons/tree/master/valkey) | High-performance in-memory data store, Redis-compatible (Valkey 9.x) | — | aarch64, amd64 |
| [Valkey 8](https://github.com/rezusnet/hassio-addons/tree/master/valkey8) | Valkey 8.x, pinned to the 8 major line | — | aarch64, amd64 |

## Add-on families

- **\*arr suite** — Sonarr, Radarr, Prowlarr, Bazarr, Bookshelf and [Rreading Glasses](https://github.com/rezusnet/hassio-addons/tree/master/rreading-glasses) form a media-automation stack; see each add-on's `DOCS.md` for how they connect.
- **Valkey 8 / Valkey 9** — versioned twins of the same Redis-compatible data store; [Valkey 8](https://github.com/rezusnet/hassio-addons/tree/master/valkey8) is pinned to the 8.x line via `major_version` in its `updater.json` (see [Updater Pipeline](Updater-Pipeline)).
- **LSIO-based** — most add-ons wrap a [LinuxServer.io](https://docs.linuxserver.io/images/) Docker image. The shared build pattern is documented in [Dockerfile Pattern](Dockerfile-Pattern) and [Startup Scripts and Templates](Startup-Scripts-and-Templates).
