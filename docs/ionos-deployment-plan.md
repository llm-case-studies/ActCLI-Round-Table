# IONOS Deployment Plan (Mock API + Info Hub)

This document outlines how we will stand up a public-facing mock API and reference pages on the IONOS VPS so Gemini can consume the contract, palettes, and sample payloads while iterating on the frontend.

## 0. Assumptions

- Ubuntu 22.04 VPS with SSH access and sudo credentials.
- DNS entry (e.g. `roundtable.actcli.com`) pointing to the server’s public IP.
- Firewall ports 22 (SSH), 80/443 (HTTP/S) open.

## 1. Server Bootstrap

1. SSH into the VPS: `ssh user@roundtable.actcli.com`.
2. Update base packages:
   ```bash
   sudo apt update && sudo apt upgrade
   sudo apt install git python3.11 python3.11-venv python3-pip nginx certbot python3-certbot-nginx
   ```
3. (Optional) Install Docker if we decide to containerize:
   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER
   ```

## 2. Repo Layout On Server

We will keep the runtime artifacts under `/srv/roundtable`.

```text
/srv/roundtable
├── app/                  # checkout of ActCLI-Round-Table repo
│   ├── mock_backend/     # FastAPI service
│   └── docs_site/        # static info pages (built locally or via script)
├── venv/                 # python virtualenv for mock API
├── logs/
└── systemd/
```

### Checkout

```bash
sudo mkdir -p /srv/roundtable
sudo chown $USER:$USER /srv/roundtable
cd /srv/roundtable
git clone git@github.com:llm-case-studies/ActCLI-Round-Table.git app
```

> If GitHub SSH is blocked we can temporarily use HTTPS and PAT; mirror to Gitea as fallback.

## 3. Mock Backend Deployment

1. Create venv & install deps:
   ```bash
   cd /srv/roundtable
   python3.11 -m venv venv
   source venv/bin/activate
   pip install --upgrade pip
   pip install -r app/mock_backend/requirements.txt uvicorn gunicorn
   ```
2. Create Gunicorn config `systemd/mock-backend.service`:
   ```
   [Unit]
   Description=ActCLI Round Table Mock API
   After=network.target

   [Service]
   User=www-data
   WorkingDirectory=/srv/roundtable/app/mock_backend
   Environment="PATH=/srv/roundtable/venv/bin"
   ExecStart=/srv/roundtable/venv/bin/gunicorn main:app \
     --bind 127.0.0.1:9000 \
     --workers 3 \
     --timeout 60
   Restart=always

   [Install]
   WantedBy=multi-user.target
   ```
3. Enable service:
   ```bash
   sudo cp systemd/mock-backend.service /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now mock-backend
   sudo systemctl status mock-backend
   ```

## 4. Static Info Pages

- Generate a small documentation site (colors, OpenAPI YAML, sample payloads).
- Simplest option: use a static site generator like MkDocs or VitePress. For speed we can serve pure HTML built from `docs/site`.
- Export `openapi.yaml`, `docs/actcli-theme-reference.md`, `frontend_spec.md` into the site.

### Suggested Approach

1. Add `docs/site/` with:
   - `index.html`: overview + link to API base URL.
   - `specs/`: render Markdown via `mkdocs` or convert using `pandoc`.
   - `assets/palette.css`: tokens for color preview blocks.
2. Build locally (`mkdocs build` or `npm run build`) to produce `/srv/roundtable/app/site_dist`.
3. Configure Nginx to host at `/` and proxy `/api` to Gunicorn.

## 5. Nginx Reverse Proxy

Create `/etc/nginx/sites-available/roundtable.conf`:

```
server {
    listen 80;
    server_name roundtable.actcli.com;

    location /api/ {
        proxy_pass http://127.0.0.1:9000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        add_header Access-Control-Allow-Origin "https://studio.withgoogle.com" always;
        add_header Access-Control-Allow-Methods "GET,POST,PATCH,OPTIONS";
        add_header Access-Control-Allow-Headers "Content-Type,X-Admin-Key";
    }

    location / {
        root /srv/roundtable/app/site_dist;
        try_files $uri $uri/ /index.html;
        add_header Access-Control-Allow-Origin "*";
    }
}
```

Enable & reload:

```bash
sudo ln -s /etc/nginx/sites-available/roundtable.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Run Certbot when DNS is ready:

```bash
sudo certbot --nginx -d roundtable.actcli.com
```

## 6. Content Checklist

- `/` landing page summarizing the show concept + CTA for Gemini.
- `/spec/frontend` – rendered `frontend_spec.md`.
- `/spec/openapi` – prettified `openapi.yaml`.
- `/branding/colors` – tables from `docs/actcli-theme-reference.md` + accent examples.
- `/samples` – downloadable JSON artifacts (topic payloads, session outputs, PDF placeholder).
- `/admin` – instructions for using `X-Admin-Key` (static doc only, no auth in mock).

## 7. Operations & Updates

- Set up GitHub Actions workflow to rsync static site & reload `mock-backend` via SSH, or use manual `git pull && systemctl restart`.
- Log rotation: ensure `journalctl` logs are retained; optionally redirect Gunicorn logs to `/srv/roundtable/logs`.
- Health checks: simple `systemctl` timers hitting `/api/status`.

## 8. Next Steps

1. Create the static site skeleton in this repo (`docs/site/` + build script).
2. Extend `mock_backend` with `/status`, sample data endpoints, and CORS config.
3. Script deployment tasks (Ansible or shell).
4. Schedule dry run on the VPS, validate SSL, share base URL and admin key with the Gemini team.

