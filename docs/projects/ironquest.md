# IronQuest — Project Overview & Deployment Plan

## What the Project Is

**IronQuest** (repository `KithupaG/IronQuest`, local folder `Strength Goals App`) is a full-stack personal progression dashboard for tracking strength-training personal records and a caloric-deficit cut. It began as a single-page tracker and now supports multiple registered users with shared, read-only stats viewing.

### Features

- **Strength goals**: baseline, current, and target weight/reps for 12 seeded lifts, including bodyweight exercises tracked as `BW +Xkg`. Progress uses an Epley-style effective load score so both weight and rep increases move the bar.
- **Interactions**: quick `+/-` steppers for weight and reps, full edit/add/delete modals, PR history sparklines, XP/rank badges, Push/Pull/Legs filters, search, and celebration bursts on milestones.
- **Caloric deficit**: configurable date window and daily calorie cap, per-day **Hit** (advances progress) / **Missed** (records the day without reducing progress) statuses, and summary stats.
- **Accounts & sharing**: signup/login with scrypt-hashed passwords and Postgres-backed bearer sessions. The homepage lists all registered users with strength and deficit summaries; anyone can view a user's stats read-only, and only the logged-in owner can change their own data (enforced server-side).
- **Seeded default account**: `Kithupa` / `Kithupa`, assigned the existing 12 strength goals and the existing caloric deficit plan during migration.

### Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, `lucide-react` |
| Backend | Node.js, Express (`server/index.js`), REST JSON API |
| Database | PostgreSQL (`pg`), schema in `db/schema.sql` |
| Local dev DB | Docker Compose (`docker-compose.yml`) |
| Tooling | `tsc --noEmit`, Vite build, npm scripts |

### Repository Layout

```text
src/
  App.tsx             # App shell, auth state, homepage navigation
  UsersHome.tsx       # Registered users list (homepage)
  AuthModal.tsx       # Login / signup form
  StatsDashboard.tsx  # Strength dashboard (owner-editable / read-only)
  CalorieTracker.tsx  # Caloric deficit view
  api.ts / types.ts   # Typed API client and data models
server/
  index.js            # Express routes, static dist serving
  auth.js             # Password hashing, sessions, default user, auth middleware
  init.js / calories.js / db.js / seed-data.js
db/schema.sql         # users, sessions, goals, goal_history, calorie_plans, calorie_days
```

### Key Commands

```bash
npm install
npm run dev           # API (:4000) + Vite dev server (:5173) concurrently
npm run typecheck     # tsc --noEmit
npm run build         # production bundle in dist/
npm start             # serves built SPA + API on PORT (default 4000)
npm run db:migrate    # apply db/schema.sql
npm run db:seed       # ensure default user and baseline goals
```

### Configuration

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Postgres connection string (required by the server) |
| `PORT` | API listen port (default `4000`) |
| `VITE_API_URL` | Optional frontend API base override |
| `API_PROXY_TARGET` | Optional Vite dev proxy target |

### API Surface

- Public: `/api/health`, `/api/auth/signup`, `/api/auth/login`, `/api/auth/logout`, `/api/users`, `/api/users/:username/stats`
- Authenticated (`Authorization: Bearer <token>`): `/api/auth/me`, `/api/goals`, `/api/goals/:id`, `/api/reset`, `/api/calorie-plan`

## Deployment Plan (Into the Homelab Server)

IronQuest will be self-hosted on the [Debian 13 VM](../debian/vm-setup.md) running on Proxmox. The Node/Express server will serve both the built React app and the API on a single port, backed by a local PostgreSQL instance, with Nginx in front and automatic backups to the 512 GB HDD.

### Target Layout

```text
Proxmox VE (128 GB SSD + 512 GB HDD)
└── VM 100: debian-13 (2 vCPU, 4 GB RAM, 64 GB disk on local-lvm, static IP 192.168.1.50)
    ├── PostgreSQL 16 (local DB "ironquest")
    ├── Node.js app at /opt/ironquest (systemd service, 127.0.0.1:4000)
    └── Nginx reverse proxy (:80 / :443)
512 GB HDD (hdd-storage)
└── /mnt/hdd/backups/ironquest/ (VM backups + nightly pg_dump)
```

### Step 1 — Prepare the Debian 13 VM

Confirm the VM from [Debian 13 VM Setup](../debian/vm-setup.md) is running with a static LAN IP (example `192.168.1.50`), SSH key access, and `qemu-guest-agent` active. Keep the VM's virtual disk on the SSD for responsive DB reads/writes.

### Step 2 — Install Runtime Dependencies

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y curl git nginx postgresql postgresql-contrib ufw \
  ca-certificates gnupg

# Debian 13 ships Node.js 20+; verify (install from NodeSource if older than 20)
node -v
npm -v
```

### Step 3 — Configure PostgreSQL

```bash
sudo -u postgres psql
```

```sql
CREATE USER ironquest WITH PASSWORD 'choose-a-strong-password';
CREATE DATABASE ironquest OWNER ironquest;
GRANT ALL PRIVILEGES ON DATABASE ironquest TO ironquest;
\q
```

Test the connection:

```bash
psql "postgres://ironquest:choose-a-strong-password@127.0.0.1:5432/ironquest" -c "SELECT 1;"
```

### Step 4 — Deploy the Application

```bash
# Create a dedicated service account
sudo useradd --system --home /opt/ironquest --shell /usr/sbin/nologin ironquest

sudo mkdir -p /opt/ironquest
sudo chown ironquest:ironquest /opt/ironquest
sudo -u ironquest git clone https://github.com/KithupaG/IronQuest.git /opt/ironquest
cd /opt/ironquest
sudo -u ironquest npm ci
```

Create `/opt/ironquest/.env` (mode `600`, owned by `ironquest` — never commit it):

```dotenv
DATABASE_URL=postgres://ironquest:choose-a-strong-password@127.0.0.1:5432/ironquest
PORT=4000
```

Initialize the schema and seed the default `Kithupa` account with the existing stats, then build the frontend:

```bash
sudo -u ironquest npm run db:migrate
sudo -u ironquest npm run db:seed
sudo -u ironquest npm run build
```

### Step 5 — Run as a systemd Service

Create `/etc/systemd/system/ironquest.service`:

```ini
[Unit]
Description=IronQuest Strength & Caloric Deficit Tracker
After=network.target postgresql.service
Wants=postgresql.service

[Service]
Type=simple
User=ironquest
WorkingDirectory=/opt/ironquest
EnvironmentFile=/opt/ironquest/.env
ExecStart=/usr/bin/node server/index.js
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ironquest
sudo systemctl status ironquest
curl http://127.0.0.1:4000/api/health
```

The Express server serves `dist/` and `/api` together, so no separate static web server is needed.

### Step 6 — Nginx Reverse Proxy & Firewall

Create `/etc/nginx/sites-available/ironquest`:

```nginx
server {
    listen 80;
    server_name ironquest.homelab.local 192.168.1.50;

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/ironquest /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx

sudo ufw allow OpenSSH
sudo ufw allow from 192.168.1.0/24 to any port 80,443 proto tcp
sudo ufw enable
```

Optional: add HTTPS with Certbot (`sudo apt install certbot python3-certbot-nginx && sudo certbot --nginx`) once a domain or local CA is configured.

### Step 7 — Verification Checklist

- `curl http://192.168.1.50/api/health` returns `{"ok":true}`
- Log in at `http://192.168.1.50` with `Kithupa` / `Kithupa` and confirm all 12 lifts and the caloric deficit plan are present
- Confirm the homepage lists registered users and their stats are viewable read-only when logged out or viewing another account
- Confirm editing a lift as `Kithupa` persists after a page refresh and VM reboot
- Check logs with `journalctl -u ironquest -f`

### Step 8 — Backups & Monitoring

- **VM backups**: schedule Proxmox `vzdump` of VM 100 to `hdd-storage` (the 512 GB HDD).
- **Database dumps**: nightly cron on the Debian VM writing to the mounted HDD:

```bash
# /etc/cron.d/ironquest-backup
0 2 * * * ironquest pg_dump "$DATABASE_URL" | gzip > /mnt/hdd/backups/ironquest/ironquest-$(date +\%F).sql.gz
```

- **Monitoring**: run [`scripts/monitoring/server-stats.sh`](../../scripts/monitoring/server-stats.sh) on the Debian VM for quick CPU/RAM/disk checks.

### Future Improvements

- GitHub Actions pipeline to run `npm run typecheck`, `npm run build`, and deploy over SSH after pushing to `main`
- Containerize the app with Docker Compose (app + Postgres) for easier migration between VMs
- Expose IronQuest remotely via Cloudflare Tunnel or dynamic DNS + TLS instead of LAN-only access
- Add Prometheus + Grafana metrics alongside the existing shell script

## Related

- [Hardware Overview](../hardware/overview.md)
- [Installing Proxmox VE](../proxmox/installation.md)
- [Debian 13 VM Setup](../debian/vm-setup.md)
- [First Deployment (K3s)](../deployment/first-deployment.md)
