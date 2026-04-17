# Wineroad Back Deployment

This backend is configured for one-click deployment to Hostinger using GitHub Actions.

## 1) Push this repo to GitHub

Repository target:

- `https://github.com/vache5/wineroad-back-vc`

## 2) Prepare Hostinger server (one-time)

Run on the server:

```bash
# install PM2 once (if not installed)
npm i -g pm2

# clone repo in your preferred path
git clone https://github.com/vache5/wineroad-back-vc.git /var/www/wineroad-back
cd /var/www/wineroad-back

# create production env
cp .env.example .env
# then edit .env with real production values
```

Start app once:

```bash
npm ci
npm run build
pm2 start ecosystem.config.js
pm2 save
```

## 3) Add GitHub Actions secrets

In GitHub repo settings, add these secrets:

- `HOSTINGER_HOST` -> server IP or domain
- `HOSTINGER_USER` -> SSH username
- `HOSTINGER_SSH_KEY` -> private key (the key that can SSH into server)
- `HOSTINGER_PORT` -> usually `22`
- `HOSTINGER_APP_PATH` -> e.g. `/var/www/wineroad-back`

## 4) Deploy with one click

Open **Actions** -> **Deploy to Hostinger** -> **Run workflow**.

Also, every push to `main` auto-deploys.
