<!-- Projekt.md - Shopware6 - START -->
# Docker Stack: Shopware 6 (WSC Standard Stack) — mit WSC_SWPlugin_AiSeoTools

Fork von `Docker-Stacks/projekt-sw6` für Shops, die das Plugin
[`WSC_SWPlugin_AiSeoTools`](https://git.web-seo-consulting.eu/SW-Plugins/wsc_swplugin_aiseotools)
(KI-Bildkennzeichnung, Art. 50 Abs. 4 KI-VO) einsetzen. Selbst gehosteter Shopware-6-Shop auf
Basis des offiziellen `ghcr.io/shopware/docker-base`-Images.

## Services
- **app**: Shopware (nginx + PHP-FPM, Port 8000), Traefik-Einstieg
- **scheduler**: `scheduled-task:run` (zyklisch via --time-limit)
- **worker**: `messenger:consume async low_priority` (failed -> SQL). Eigener Build mit
  `c2patool` (siehe unten) statt reinem Base-Image.
- **opensearch**: OpenSearch 3 (Produktsuche)
- **redis-cache**: Sessions/Locks/Object-Cache (volatile-lru)
- **redis-messenger**: Message-Queues (noeviction)
- **sql**: MariaDB 11.4
- **backup-helper**: idle alpine, Ziel fuer das Ofelia-Datei-Backup

## Integrationen (zentrale Stacks)
- **Traefik**: Routing/TLS via `traefik_proxy_network`
- **Autoheal**: `autoheal=true` auf app/opensearch/redis×2/sql (mit Healthcheck)
- **Ofelia**: Shopware-Wartungs-Cronjobs (app) + Datei-Backup (backup-helper)
- **shyim/docker-backup**: DB-Backup (Label auf sql)

## Abweichungen gegenüber `projekt-sw6` (Plugin-Voraussetzungen)
- **`worker`**: baut `c2patool` (v0.9.12, gepinnt) nativ für musl aus Source (`cargo install`,
  Rust-Alpine-Builder-Stage) für `ScanMediaForAiContentHandler` — scannt hochgeladene Medien auf
  C2PA/KI-Herkunftsnachweise. Das offizielle `c2patool`-Release-Binary ist ein glibc-Build;
  `gcompat` (Alpine-Kompatibilitätsschicht) reicht dafür **nicht** — Absturz mit
  `Error relocating ...: __res_init: symbol not found` (getestet, das Resolver-Symbol fehlt im
  gcompat-Shim). Deshalb der Eigenbau statt Binary-Download.
- **`configs/shopware/z-shopware.yaml`**: `shopware.media.remote_thumbnails.enable: true` —
  Thumbnails laufen über imagor (`RemoteThumbnailUrlSubscriber` im Plugin) statt lokaler
  Generierung, live gegen craftingbay.de getestet. Setzt einen erreichbaren imagor-Endpunkt
  voraus (`Docker-Stacks/docker-imagor-media`), sonst brechen alle Produktbilder.
- Plugin selbst zusätzlich `imagorBaseUrl` im Plugin-Admin konfigurieren (zeigt auf die
  imagor-Instanz, z. B. `img.clicklocal.de`).

## Shopware-Konfiguration
`configs/shopware/z-shopware.yaml` ist die Stack-spezifische Shopware-Config
(Redis/Messenger/OpenSearch, Media). Sie muss in den Shopware-Projektcode unter
`config/packages/` deployed werden.

Kein `.env.local` im Shopware-Projektcode nötig: alle relevanten Env-Variablen
(`APP_SECRET`, `DATABASE_URL`, `INSTANCE_ID`, Redis-/Messenger-DSNs, `MAILER_DSN`, ...)
kommen als echte Container-Umgebungsvariablen aus `docker-compose.yml`/`.env` — Symfony
überschreibt vorhandene Env-Vars nie aus `.env.local`.

## Doku
<https://developer.shopware.com/docs/guides/hosting/installation-updates/docker.html>
<!-- Projekt.md - Shopware6 - ENDE -->
