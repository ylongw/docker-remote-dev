# Remote Docker Web Service Dev Workflow

A reusable workflow for developing and deploying web services (FastAPI, Flask, Node, etc.) on remote servers — NAS, VPS, or any cloud host.

Reference project: `pt-brush` (M-Team PT auto-brush + Web UI)

---

## Project Structure

```
my-service/
├── app/                                  # Backend source code
├── static/                               # Frontend static files
├── data/                                 # Runtime data (state, logs — excluded from git)
├── Dockerfile                            # Production image definition
├── docker-compose.yml                    # Production config (the only file users need to touch)
├── docker-compose.override.yml           # Dev hot-reload config (excluded from git)
├── docker-compose.override.yml.example   # Example override (committed to git)
├── requirements.txt
├── .gitignore
└── README.md
```

### .gitignore Essentials

```
data/
__pycache__/
*.pyc
.env
docker-compose.override.yml   # Excluded from git; only .example is committed
```

---

## Configuration Philosophy

**All user configuration is passed via environment variables in `docker-compose.yml`.**

No extra `config.yaml`. Users only need to edit one file — this is the Docker Compose standard.

```yaml
# docker-compose.yml
services:
  my-service:
    build: .
    container_name: my-service
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./data:/app/data
    environment:
      - TZ=Asia/Shanghai
      - MY_API_KEY=            # Required
      - MY_HOST=localhost
      - MY_PORT=8080
```

**Sensitive values** (API keys, passwords) are only filled in on the remote server. Keep them empty in the local repo before committing.

---

## Two Operating Modes

### Production Mode (for end users)

Code is baked into the image. Users just pull and run — no need to understand the codebase.

```bash
docker compose up -d
```

Without `docker-compose.override.yml` present, only `docker-compose.yml` is used — clean and stable.

### Development Mode (hot reload)

Source code is volume-mounted into the container. File changes take effect in seconds — no rebuild needed.

```yaml
# docker-compose.override.yml (not committed to git)
services:
  my-service:
    volumes:
      - ./app:/app/app
      - ./static:/app/static
      - ./data:/app/data
    command: uvicorn app.main:app --host 0.0.0.0 --port 8080 --reload
```

```bash
# Development: override is merged automatically
docker compose up -d

# Production: skip override explicitly
docker compose -f docker-compose.yml up -d
```

---

## Development Workflow

### Initialize a New Project

```bash
# 1. Create project locally
mkdir ~/Documents/dec/my-service && cd my-service
git init

# 2. Push to a private GitHub repo
gh repo create ylongw/my-service --private --source . --remote origin --push

# 3. Sync to remote server
rsync -av -e "ssh -p 2782" ./ root@100.89.48.16:/vol1/1000/docker/my-service/ \
  --exclude=data/ --exclude=__pycache__/

# 4. Create override on the server (never sync back to local)
ssh -p 2782 root@100.89.48.16 \
  "cp /vol1/1000/docker/my-service/docker-compose.override.yml.example \
     /vol1/1000/docker/my-service/docker-compose.override.yml"

# 5. Fill in sensitive config (on server only)
ssh -p 2782 root@100.89.48.16 "nano /vol1/1000/docker/my-service/docker-compose.yml"

# 6. First build and start
ssh -p 2782 root@100.89.48.16 \
  "cd /vol1/1000/docker/my-service && docker compose up -d --build"
```

### Day-to-Day Development

```bash
# 1. SSH into server and edit files directly (hot reload picks up changes instantly)
ssh -p 2782 root@100.89.48.16
vim /vol1/1000/docker/my-service/app/main.py
# uvicorn auto-reloads on save — no further action needed

# 2. Verify in browser or via curl

# 3. Sync back to local
rsync -av -e "ssh -p 2782" \
  root@100.89.48.16:/vol1/1000/docker/my-service/ \
  ~/Documents/dec/my-service/ \
  --exclude=data/ --exclude=docker-compose.override.yml

# 4. Commit and push
cd ~/Documents/dec/my-service
git add . && git commit -m "feat: ..." && git push
```

### When a Full Rebuild Is Required

The following changes require `docker compose up -d --build` (not covered by hot reload):

- `requirements.txt` modified (dependencies added/removed)
- `Dockerfile` modified
- `docker-compose.yml` `environment:` modified

```bash
ssh -p 2782 root@100.89.48.16 \
  "cd /vol1/1000/docker/my-service && docker compose up -d --build"
```

---

## External Access: Cloudflare Tunnel

The NAS already runs a `cloudflared` process. Config file: `/root/.cloudflared/nas-relay.yml`

To expose a new service, add one entry to the `ingress` block:

```yaml
# /root/.cloudflared/nas-relay.yml
ingress:
  # ... existing services ...
  - hostname: my-service.ylongwang.top
    service: http://localhost:8080
  - service: http_status:404
```

```bash
# Reload cloudflared without downtime
kill $(pgrep cloudflared)
nohup /usr/local/bin/cloudflared tunnel \
  --config /root/.cloudflared/nas-relay.yml run \
  > /root/.cloudflared/cloudflared.log 2>&1 &
```

**Always check for port conflicts before assigning a new port:**

```bash
ss -tlnp | grep <port>
```

---

## Dockerfile Template

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -i https://pypi.tuna.tsinghua.edu.cn/simple -r requirements.txt

COPY app/ ./app/
COPY static/ ./static/

RUN mkdir -p /app/data

EXPOSE 8080

CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${WEB_PORT:-8080}"]
```

---

## Quick Reference

```bash
# Tail logs
docker logs my-service --tail 50 -f

# Restart without rebuild
docker compose restart

# Rebuild (after dependency or Dockerfile changes)
docker compose up -d --build

# Open a shell inside the container
docker exec -it my-service bash

# Check port usage
ss -tlnp | grep -E '8[0-9]{3}'

# List all running containers
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

---

## Gotchas

- **Port conflicts**: always run `ss -tlnp` before assigning a port — never stomp on an existing service
- **Secrets**: API keys and passwords live only in the server's `docker-compose.yml`; keep them empty in the local repo
- **In-memory state**: container restarts reset runtime state (e.g. a `paused` flag); for persistent config changes use environment variables
- **pip mirror**: direct PyPI access is flaky on NAS — always use `https://pypi.tuna.tsinghua.edu.cn/simple` in Dockerfile
- **Host networking**: use `network_mode: host` on NAS so the container can reach other local services (e.g. Transmission) without port mapping
