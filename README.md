# 🚀 Backend App Deployment Guide (Beginner-Friendly)

This guide, authored by **Samuel Aberra**, provides a **clear, step-by-step checklist** to deploy a Node.js backend application with MongoDB and an optional Telegram bot, using Docker Compose, Nginx, and Certbot for SSL on an Ubuntu VPS. It's designed for beginner programmers or interns, with copy-paste commands, explanations of key concepts, and troubleshooting tips.

**What this deploys:**
- MongoDB database (with replica set for reliability).
- Backend API server (Node.js, running on port 7001 internally).
- Nginx as a reverse proxy (routes traffic to the backend).
- HTTPS via free Let's Encrypt certificates.
- Optional Telegram bot integration (if included in your app).

**Assumptions:**
- You have a VPS (ubuntu os) with root/sudo access.
- You own a domain (e.g., `[YOUR_DOMAIN]`) managed via cPanel or similar.
- Your Git repo contains `docker-compose.yml`, `server/.env.example`, and `[APP_NAME]-api.[YOUR_DOMAIN].conf` (Nginx config).
- Replace placeholders like `[YOUR_VPS_IP]`, `[YOUR_DOMAIN]`, `[YOUR_REPO_URL]`, and `[APP_NAME]` with your actual values.


---

## Prerequisites
- Basic terminal knowledge (copy-paste commands).
- SSH client (e.g., Terminal on Mac/Linux, PuTTY/git bash/powershell on Windows).
- GitHub account with SSH access for private repos (see Step 2).

---

## 1. SSH into Your VPS & Prepare the Server (One-Time Setup)

**What is SSH?** Secure Shell lets you control your server remotely.

Connect to your VPS:
```bash
ssh youruser@[YOUR_VPS_IP]
```

Update the system (installs security patches):
```bash
sudo apt update && sudo apt upgrade -y
```

Install tools:
- **Docker**: Runs your app in containers (like isolated mini-servers).
- **Docker Compose**: Manages multiple containers (e.g., backend + MongoDB).
- **Nginx**: Web server that forwards web requests to your app.
- **Certbot**: Adds free HTTPS certificates.
- **Git**: Clones your code from GitHub.

```bash
sudo apt install -y docker.io nginx certbot python3-certbot-nginx git
```

(Optional) Install Docker Compose plugin (v2+ recommended):
```bash
mkdir -p ~/.docker/cli-plugins/
curl -SL https://github.com/docker/compose/releases/download/v2.27.1/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose
chmod +x ~/.docker/cli-plugins/docker-compose
```

Enable Docker to start on boot:
```bash
sudo systemctl enable docker && sudo systemctl start docker
```

Verify installations:
```bash
docker --version
docker compose version  # Should show v2.x
nginx -v
```

Add your user to the Docker group (avoids needing `sudo` for Docker):
```bash
sudo usermod -aG docker $USER
```
Log out and SSH back in for this to take effect.

---

## 2. Set Up SSH Key for GitHub (If Repo is Private)

This lets you securely clone private repos without passwords.

Check for an existing SSH key:
```bash
ls ~/.ssh/id_*.pub
```

If none, generate one:
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
Press Enter for defaults (no passphrase for simplicity).

Copy the public key:
```bash
cat ~/.ssh/id_ed25519.pub
```

Add it to GitHub:
1. Go to [github.com/settings/ssh/new](https://github.com/settings/ssh/new).
2. Paste the key and save.

Test connection:
```bash
ssh -T git@github.com
```
Expected: "Hi username! You've successfully authenticated..."

---

## 3. Clone the Project

Choose a directory for your project (e.g., `/home/[APP_NAME]` for organization):
```bash
sudo mkdir -p /home/[APP_NAME]
sudo chown $USER:$USER /home/[APP_NAME]
cd /home/[APP_NAME]
```

Clone your repo (use SSH URL for private repos):
```bash
git clone [YOUR_REPO_SSH_OR_HTTPS_URL] .
```
Example: `git clone git@github.com:youruser/[APP_NAME].git .`

Stay in `/home/[APP_NAME]` for all steps.

---

## 4. Configure Environment Variables

**What are environment variables?** These are settings like database credentials and API keys stored in a `.env` file. **Never commit real secrets to Git!**

Copy the example file:
```bash
cp server/.env.example server/.env
nano server/.env  # Or use vim/emacs
```

Update these for production (use real values):
- `MONGOURL=mongodb://root:sam12345@[APP_NAME]-mongo:27017/[APP_NAME]?authSource=admin&replicaSet=rs0` (matches Docker service name).
- `JWT_SECRET`: Generate a secure key: `openssl rand -base64 32`. **Never use defaults!**
- `FRONTEND_URL=https://[YOUR_FRONTEND_DOMAIN]` (if applicable).
- `BACKEND_URL=https://[APP_NAME]-api.[YOUR_DOMAIN]`
- Payment credentials (e.g., `ADDISPAY_PUBLIC_KEY`, `ADDISPAY_PRIVATE_KEY` for AddisPay).
- Telegram: `TELEGRAM_BOT_TOKEN=[YOUR_BOT_TOKEN_FROM_BOTFATHER]` (if using bot).
- Add if missing: `WITHDRAWAL_NOTIFY_URL=[YOUR_CALLBACK_URL]` (check code requirements).
- `SUPPORT_USERNAME`: Set if your app uses it (else remove).

Save and exit (Ctrl+O, Enter, Ctrl+X in nano).

**Tip:** Store secrets in a password manager. Restart services after changing `.env`.

---

## 5. Generate MongoDB Keyfile (For Replica Set Security)

MongoDB uses this file to secure communication in a replica set (even for a single node).

- Generate a secure random key file (756 bytes, base64 encoded)
```bash
openssl rand -base64 756 > mongo-keyfile
```
- Set ownership to UID/GID 999 (commonly used by MongoDB container/user)
```bash
chown 999:999 mongo-keyfile
```
- Restrict permissions (read/write for owner only)
```bash
sudo chmod 600 mongo-keyfile
```
If `mongo-keyfile` already exists, skip this step.

---

## 6. Verify Docker Compose File

Your repo should include a `docker-compose.yml`. Here's a sample for reference (replace `[APP_NAME]`):

```yaml
version: '3.8'

services:
  [APP_NAME]-mongo:
    image: mongo:7.0
    container_name: [APP_NAME]-mongo
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: sam12345
    volumes:
      - [APP_NAME]-mongo-data:/data/db
      - ./mongo-keyfile:/etc/mongo-keyfile:ro
    command: mongod --replSet rs0 --bind_ip localhost,[APP_NAME]-mongo --oplogSize 128 --keyFile /etc/mongo-keyfile
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "db.runCommand({ping: 1}).ok", "mongodb://root:sam12345@localhost:27017/admin"]
      interval: 10s
      timeout: 5s
      retries: 15
      start_period: 90s
    networks:
      - [APP_NAME]-network

  [APP_NAME]-backend:
    build:
      context: ./server
      dockerfile: Dockerfile
    container_name: [APP_NAME]-backend
    ports:
      - "7001:7001"
    restart: always
    env_file:
      - ./server/.env
    environment:
      NODE_ENV: production
    depends_on:
      [APP_NAME]-mongo:
        condition: service_healthy
    networks:
      - [APP_NAME]-network

volumes:
  [APP_NAME]-mongo-data:

networks:
  [APP_NAME]-network:
    driver: bridge
```

Ensure this file exists in `/home/[APP_NAME]`. If not, create it with the above content, replacing `[APP_NAME]`.

---

## 7. Start Services with Docker Compose

From `/home/[APP_NAME]`:

Build and start containers in the background:
```bash
docker compose up -d --build
```

Check status (all should show "Up"):
```bash
docker compose ps
```

View backend logs (live updates with `-f`):
```bash
docker compose logs -f [APP_NAME]-backend
```
Press Ctrl+C to stop following.

---

## 8. Initialize MongoDB Replica Set (First Deploy Only)

**What is a replica set?** It ensures your database is reliable by allowing backups or failover.

Enter MongoDB shell:
```bash
docker exec -it [APP_NAME]-mongo mongosh -u root -p sam12345 --authenticationDatabase admin
```

Run this **once**:
```javascript
rs.initiate({
  _id: "rs0",
  members: [{ _id: 0, host: "[APP_NAME]-mongo:27017" }]
})
```

Verify (should return `1` or detailed status):
```javascript
rs.status().ok
```

Exit: `exit`

If it fails, check logs: `docker compose logs [APP_NAME]-mongo`.

---

## 9. Set Up DNS (Point Subdomain to VPS)

### create subdomain for your app
  1. Go to domains section **Domains** > create a new Domain
  2. create subdomain with [APP_NAME]-api.[YOUR_DOMAIN]

This makes `[APP_NAME]-api.[YOUR_DOMAIN]` point to your VPS IP.

### In cPanel (or your DNS provider):
1. Go to domains section  **Zone Editor** > Manage your domain.
2. Search for `[APP_NAME]-api`.
3. Delete old A/CNAME/AAAA records for `[APP_NAME]-api`.
4. Add A record:
   - Name: `[APP_NAME]-api` (cPanel adds `[YOUR_DOMAIN]`).
   - Address: `[YOUR_VPS_IP]`
   - TTL: Default (e.g., 14400).
5. (Optional) Add for `www`:
   - Name: `www.[APP_NAME]-api`
   - Address: Same IP.
6. Save.

Wait 5-15 minutes for DNS propagation.

Verify from VPS:
```bash
dig +short [APP_NAME]-api.[YOUR_DOMAIN]
```
Expected: `[YOUR_VPS_IP]`

If not propagated: `dig @8.8.8.8 [APP_NAME]-api.[YOUR_DOMAIN]` (uses Google's DNS).

---

## 10. Configure Nginx Reverse Proxy

**What is Nginx?** It handles web traffic and forwards it to your backend.

Your repo should include `[APP_NAME]-api.[YOUR_DOMAIN].conf`. Copy and enable it:
```bash
sudo cp [APP_NAME]-api.[YOUR_DOMAIN].conf /etc/nginx/sites-available/
sudo ln -s /etc/nginx/sites-available/[APP_NAME]-api.[YOUR_DOMAIN].conf /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default  # Remove if conflicting
sudo nginx -t  # Test config
sudo systemctl reload nginx
```

Sample Nginx config (ensure `server_name` matches your domain):
```nginx
server {
    listen 80;
    server_name [APP_NAME]-api.[YOUR_DOMAIN] www.[APP_NAME]-api.[YOUR_DOMAIN];

    location / {
        proxy_pass http://localhost:7001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location /socket.io/ {
        proxy_pass http://localhost:7001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Test HTTP access:
```bash
curl -I http://localhost:7001
```
Expected: `HTTP/1.1 200 OK` or similar.

---

## 11. Enable SSL (HTTPS) with Certbot

After DNS propagates, secure your site with HTTPS:
```bash
sudo certbot --nginx -d [APP_NAME]-api.[YOUR_DOMAIN] -d www.[APP_NAME]-api.[YOUR_DOMAIN]
```

- Choose "2" to redirect HTTP to HTTPS.
- Certbot updates your Nginx config automatically.

Test certificate renewal:
```bash
sudo certbot renew --dry-run
```

Visit `https://[APP_NAME]-api.[YOUR_DOMAIN]` to confirm.

---

## 12. Check Telegram Bot (If Applicable)

If your app includes a Telegram bot, it starts with the backend. Test:
- In Telegram: Search `@[YOUR_BOT_NAME]` > Send `/start`.
- Check logs: `docker compose logs -f [APP_NAME]-backend | grep -i bot`

If it fails:
- Verify `TELEGRAM_BOT_TOKEN` in `server/.env`.
- Restart: `docker compose restart [APP_NAME]-backend`.
- Get a token: Message @BotFather on Telegram > `/newbot`.

---

## 13. Health Checks & Logs

Monitor your app:
- All logs: `docker compose logs -f`
- Backend only: `docker compose logs -f [APP_NAME]-backend`
- Mongo status: `docker exec -it [APP_NAME]-mongo mongosh -u root -p sam12345 --authenticationDatabase admin --quiet --eval "rs.status().ok"`
- Backend test: `curl -I https://[APP_NAME]-api.[YOUR_DOMAIN]`

---

## 14. Updating the App (For New Code Releases)

Pull new code and rebuild:
```bash
cd /home/[APP_NAME]
git pull origin main  # Or your branch (e.g., master)
docker compose up -d --build
```

Check logs for errors: `docker compose logs -f [APP_NAME]-backend`.

---

## 15. Common Problems & Fixes

| Problem | Symptom | Fix |
|---------|---------|-----|
| Backend crashes | Container "Restarting" in `docker compose ps` | Check `server/.env` (e.g., `MONGOURL`, secrets); view `docker compose logs [APP_NAME]-backend`. |
| Mongo unhealthy | Replica set fails or loops | Run `rs.initiate` once; verify `mongo-keyfile` permissions; check `docker compose logs [APP_NAME]-mongo`. |
| Bot inactive | No Telegram response | Wrong `TELEGRAM_BOT_TOKEN`; restart backend; ensure outbound network to Telegram APIs. |
| 502 Bad Gateway | Nginx error page | Backend not running on port 7001; run `docker compose restart [APP_NAME]-backend`; check Nginx `proxy_pass`. |
| DNS not resolving | `dig` shows wrong/no IP | Wait 15-30 min; flush cache (`sudo systemd-resolve --flush-caches`); fix A record. |
| SSL fails | Certbot errors | DNS not propagated; domain mismatch; rerun `sudo certbot --nginx`. |
| Port conflict | Docker fails to start | Check port 7001: `sudo netstat -tuln | grep 7001`; stop conflicting services or change port in `docker-compose.yml`. |

**Pro Tip:** Logs are key! Use `docker compose logs -f` to debug.

---

## 16. Manual Backup (Protect Your Data)

Backup MongoDB weekly:
```bash
DATE=$(date +%F)
docker exec [APP_NAME]-mongo mongodump -u root -p sam12345 --authenticationDatabase admin --out /data/db/backup-$DATE
docker cp [APP_NAME]-mongo:/data/db/backup-$DATE ./mongo-backups/
```

Store `./mongo-backups` off-server (e.g., Google Drive). To restore: Use `mongorestore`.

---

## 17. Quick Reference Commands

| Action | Command |
|--------|---------|
| Build and start | `docker compose up -d --build` |
| Start (no rebuild) | `docker compose up -d` |
| Stop | `docker compose down` |
| Check status | `docker compose ps` |
| View all logs | `docker compose logs -f` |
| View backend logs | `docker compose logs -f [APP_NAME]-backend` |
| Restart backend | `docker compose restart [APP_NAME]-backend` |
| Mongo shell | `docker exec -it [APP_NAME]-mongo mongosh -u root -p sam12345 --authenticationDatabase admin` |
| Check DNS | `dig +short [APP_NAME]-api.[YOUR_DOMAIN]` |
| Test backend | `curl -I https://[APP_NAME]-api.[YOUR_DOMAIN]` |

---

## 🎉 Congratulations!

Your backend is live at:
```
https://[APP_NAME]-api.[YOUR_DOMAIN]
```


**Next Steps for Interns:**
- Study `docker-compose.yml` to learn how services connect.
- Try locally: Install Docker Desktop and run `docker compose up`.
- Learn more: Check [Docker Docs](https://docs.docker.com) or freeCodeCamp's Docker tutorials.

For issues: Check logs, search errors online, or ask your team lead.

Happy deploying! 🚀
