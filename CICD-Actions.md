<!-- CICD-Actions.md - Shopware6 - START -->
# CI/CD – Shopware6 Stack

Self-hosted Forgejo, moeglichst ohne externe Actions (Runner-Abhaengigkeiten gering halten).
Pipeline nur als echtes Gate – kein Job-Theater.

## Sinnvolle Checks fuer diesen Stack

- **Compose-Validierung:** `docker compose config -q`
  (prueft Syntax + dass alle `.env`-Variablen aufgeloest werden)
- **YAML-Lint:** `yamllint docker-compose.yml configs/shopware/z-shopware.yaml`
- **Cron-Format:** Ofelia-Schedules sind **6-Feld** (mit Sekunden!),
  shyim-Schedules **5-Feld** – bei Aenderungen pruefen.
- **Secret-Scan:** keine echten Passwoerter/Domains/APP_SECRET committen
  (`.env` darf nur Platzhalter `CHANGE_ME` / `example.*` enthalten)

## Pipeline (`.forgejo/workflows/ci.yml`)

Runner-Label: `ubuntu-latest`. **Ganz ohne externe Actions** – Checkout per `git clone` (kein
`uses:`, vermeidet die Action-Cache-Abhängigkeit des Runners); Compose-Tool: bevorzugt das **docker compose v2** des Runners (das `ubuntu-latest`-Image muss es
mitbringen – hier `catthehacker/ubuntu:act-latest`; nötig für v2-only-Keys wie `dockerfile_inline`),
sonst apt `docker-compose-v2`, sonst apt `docker-compose` (v1). **Kein** 64-MB-github-Download mehr.
`yamllint` über apt, `gitleaks` als gepinnte Binär-Datei.

- **Job `validate`** – läuft bei jedem Push/PR auf `main` und bei jedem Tag:
  `docker compose config -q` (daemon-frei) + `yamllint` (relaxed) + `gitleaks dir .`
  (scannt nur den Working-Tree, nicht die Historie).
- **Job `release`** – nur bei Tag `v*` (z. B. `v1.1`):
  baut ein schlankes Deploy-ZIP (nur `docker-compose.yml`, `.env`, `README.md`, `Projekt.md`,
  `configs/` – ohne `volumes/`, `logs/`, `.git`, `.idea`, Meta-Dateien) und hängt es an ein
  Forgejo-Release **und** – als Backup – an ein Codeberg-Release.

## Kein Code-Mirror nach Codeberg

Anders als bei den Nachbar-Stacks gibt es hier **keinen `mirror`-Job** — Code (`main`) und Tags
werden nicht automatisch nach Codeberg gespiegelt. Der `release`-Job hängt ein Deploy-ZIP
weiterhin zusätzlich an ein Codeberg-Release (Backup), pusht dafür aber nur den jeweiligen Tag
selbst, nicht die volle Historie.

## Benötigte Secrets / Variablen (Repo- oder Org-Ebene)

- `secrets.GITHUB_TOKEN` – wird von Forgejo automatisch bereitgestellt (Forgejo-Release + Checkout).
- `secrets.CODEBERG_TOKEN` – Codeberg Access-Token mit Scope `write:repository` (nur für das
  Codeberg-Release/ZIP im `release`-Job).
- `vars.CODEBERG_USER` – Codeberg-Owner = Org/Benutzer (hier `Docker-Stacks`).
- `vars.CODEBERG_REPO` – *optional*: abweichender Repo-Name auf Codeberg (Override).

Fehlen `CODEBERG_TOKEN` / `CODEBERG_USER`, überspringt der `release`-Job den Codeberg-Teil
einfach – die Pipeline bleibt grün.

## Release auslösen

```bash
git tag v1.1
git push origin v1.1
```

## Hinweis

Vor jedem Push die Jobs lokal 1:1 nachstellen – nicht „blind" pushen und testen.
<!-- CICD-Actions.md - Shopware6 - ENDE -->
