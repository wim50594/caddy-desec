# Caddy + deSEC DNS-01

This repository builds and publishes a multi-architecture Caddy image with the deSEC DNS provider module to GHCR. Arcane can watch and update the published image like any other registry image.

- Image: `ghcr.io/wim50594/caddy-desec:latest`
- Architectures: `linux/amd64`, `linux/arm64`
- Build triggers: pushes to `main`, a daily check at 21:00 UTC (22:00 CET / 23:00 CEST), and manual dispatch. The scheduled job publishes only when a Caddy base-image digest changes.
- No DNS credentials are stored in this repository. Provide `DESEC_TOKEN` only to the Caddy container through its private environment file.

In Arcane, enable **Settings → Automations → Image Update Watcher** and **Auto Update**. The Caddy service is labeled as an updater candidate in its Compose file.
