# Self-Hosting & Installation

TimeStamps ist für den vollständigen Eigenbetrieb auf einem eigenen Linux-Server via Docker Compose ausgelegt.

---

## 1. Systemvoraussetzungen

- Standard-Linux-Server (z. B. Ubuntu/Debian) mit mindestens **2 vCPU, 4 GB RAM, 20 GB SSD**
- **Docker** und **Docker Compose v2**
- Eine eigene Domain oder Subdomain (z. B. `zeit.example.com`) mit DNS-A-Record auf den Server *(für lokale Tests genügt `localhost`)*

---

## 2. 5-Minuten-Start mit `docker-compose.selfhost.yml`

```sh
# 1. Repository klonen und in das App-Verzeichnis wechseln
git clone https://github.com/Ralle1976/timestamps.git timestamps
cd timestamps

# 2. Zufällige Secrets, Domain, E-Mail & Standard-Bundesland einrichten
chmod +x scripts/init-env.sh scripts/test-backup-restore.sh
./scripts/init-env.sh

# 3. Datenbank (Postgres 16), Redis 7, Backend & Frontend starten
docker compose -f docker-compose.selfhost.yml up -d --build
```

`init-env.sh` erzeugt alle Passwörter und Schlüssel (`DB_PASSWORD`, `JWT_SECRET`, `SETTINGS_ENCRYPTION_KEY`, VAPID-Push-Keys und Backup-Passphrase) lokal mit starkem Zufall in `.env` (`chmod 600`). Beim Start führt der Backend-Container automatisch `alembic upgrade head` aus.

---

## 3. Wichtige Umgebungsvariablen (`.env.example` Standard)

Produktiv-Secrets gehören ausschließlich in die lokale `.env` (gitignored) und niemals in Git-Commits:

| Variable | Zweck | Standard / Hinweis |
|---|---|---|
| `DB_PASSWORD` / `APP_DB_USER` | PostgreSQL-Zugang | Bei bestehendem Volume nie unbedacht neu generieren |
| `JWT_SECRET` | Signierschlüssel für Access-/Refresh-Tokens | Rotation invalidiert alle aktiven Sessions |
| `SETTINGS_ENCRYPTION_KEY` | Fernet-Schlüssel (44 Zeichen) für SMTP-/DATEV-Secrets in der DB | **Muss mit gesichert werden**, sonst sind verschlüsselte Settings nicht mehr lesbar |
| `ENVIRONMENT` / `DEMO_MODE` | Laufzeitmodus | Im Eigenbetrieb `production` und `DEMO_MODE="false"` |
| `FRONTEND_URL` / `BACKEND_CORS_ORIGINS` | Erlaubte Origin-URLs | z. B. `https://zeit.example.com` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASSWORD` | Optional für Self-Service-Passwort-Reset | Ohne `SMTP_HOST` antwortet Reset mit `202` (`email_not_configured`); `SMTP_ALLOW_PRIVATE_HOSTS` im Mehrmandantenbetrieb auf `false` lassen |
| `DEFAULT_MINDESTLOHN_EUR` | MiLoG-Fallback-Wert | Standard `13.90` (jährlich prüfen) |
| `TRUSTED_PROXY_CIDRS` | Kommagetrennte CIDR-Liste vertrauenswürdiger Reverse-Proxies | Ergänzt Loopback-/Privatnetze beim Auslesen von `X-Forwarded-For` für Rate-Limits |
| `NTP_SERVER` / `NTP_ALLOW_PRIVATE_HOSTS` | Standard-NTP-Zeitserver & SSRF-Schutz | `NTP_ALLOW_PRIVATE_HOSTS=false` (Standard) blockiert private/Multicast-Ziele nach DNS-Auflösung gegen Rebinding |
| `BMF_PAUSCHALEN_QUELLE_URL` | Optionale `https://`-Quelle für den BMF-Pauschalen-Sync | Für `POST /api/v1/vma/sync` (`quelle: "url"`); ohne URL bleibt manueller JSON-Upload aktiv |

---

## 4. Nginx Reverse-Proxy (`nginx/timestamps.example.conf`)

Die Beispielkonfiguration leitet `/api/` auf `http://127.0.0.1:8001` und `/` auf `http://127.0.0.1:5174` hinter TLS (Let's Encrypt / Certbot) und setzt `client_max_body_size 15m;` für große Bauakte-Uploads (bis 10 MB je PDF/Foto).

**Wichtige Sicherheitsregel im Proxy-Block `/api/`:**
```nginx
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
```
`X-Forwarded-For` muss auf `$remote_addr` **gesetzt** (nicht mit `$proxy_add_x_forwarded_for` angehängt) werden, damit ein Client keinen selbst gewählten `X-Forwarded-For`-Header voranstellen und dadurch das Rate-Limit umgehen kann.

---

## 5. Automatische Backups & Restore-Generalprobe

- **Nacht-Backup (`02:30 UTC`):** Der Backup-Dienst sichert PostgreSQL-Dumps AES-256-CBC-verschlüsselt nach `./data/backups/` (14 Tage Aufbewahrung).
- **Restore-Probe:**
  ```sh
  ./scripts/test-backup-restore.sh
  ```
  Entschlüsselt das neueste Backup in eine temporäre Verifikationsdatenbank, führt `pg_restore` aus und prüft Mandanten- sowie Audit-Zeilen.
- **Offsite-3-2-1-1-0 (`scripts/offsite_backup.sh`):** Optionaler Export in ein clientseitig verschlüsseltes `restic`-Repository (append-only SFTP oder S3 Object Lock) inklusive Hash-Chain-Anker.

---

## 6. Isolierter Demo-Betrieb (`docker-compose.demo.yml`)

Für Test- oder Demo-Instanzen trennt `docker-compose.demo.yml` Ports (`5434` DB, `8002` Backend, `5175` Frontend), Redis und Volumes strikt von produktiven Stacks (`DEMO_MODE=true`, `ENVIRONMENT=demo`, `SMTP_HOST=` leer):
```sh
python scripts/seed_demo.py --reset [--branche bau_handwerk|buero_agentur|...]
```
