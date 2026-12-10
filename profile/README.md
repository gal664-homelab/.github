# gal664-homelab

Private homelab org. Media + photos + voice assistant on a home server
(migrating Windows → Linux, see `general#17`).

## Stacks

| Area | Code / configs | Tracker |
|---|---|---|
| *arr media (Sonarr, Radarr, Prowlarr, qBittorrent, Bazarr, Jellystat, Jellyseerr, Reclaimarr) | [`infra-configs`](https://github.com/gal664-homelab/infra-configs) (sanitized compose) | [`arr`](https://github.com/gal664-homelab/arr) ([project 1](https://github.com/orgs/gal664-homelab/projects/1)) |
| Immich photos (+ pet-tagger) | [`infra-configs`](https://github.com/gal664-homelab/infra-configs) (sanitized compose) | [`immich`](https://github.com/gal664-homelab/immich) ([project 3](https://github.com/orgs/gal664-homelab/projects/3)) |
| Jellyfin server + Simkl sync | [`gal664/jellyfin-simkl-sync`](https://github.com/gal664/jellyfin-simkl-sync) (personal repo) | [`jellyfin`](https://github.com/gal664-homelab/jellyfin) ([project 4](https://github.com/orgs/gal664-homelab/projects/4)) |
| BMO voice assistant | [`BMO`](https://github.com/gal664-homelab/BMO) | [`BMO`](https://github.com/gal664-homelab/BMO) ([project 5](https://github.com/orgs/gal664-homelab/projects/5)) |
| Cross-cutting (rebuild, migration, backups) | [`infra-configs`](https://github.com/gal664-homelab/infra-configs) | [`general`](https://github.com/gal664-homelab/general) ([project 2](https://github.com/orgs/gal664-homelab/projects/2)) |

Live secrets stay in local `.env` files (git-ignored), never in the repos.
Restore reference is the local wiki (`wiki/HOT.md`).

## Repos

- [BMO](https://github.com/gal664-homelab/BMO) — app code
- [infra-configs](https://github.com/gal664-homelab/infra-configs) — sanitized compose + backup scripts
- [arr](https://github.com/gal664-homelab/arr) / [general](https://github.com/gal664-homelab/general) / [immich](https://github.com/gal664-homelab/immich) / [jellyfin](https://github.com/gal664-homelab/jellyfin) — issue trackers only, no code
