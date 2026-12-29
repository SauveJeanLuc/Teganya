# Teganya

**Teganya** is a personal finance and expense tracker built with React and Vite for tracking **RWF** balances across **MTN MoMo**, **Physical Cash**, and **Bank Accounts**, plus quick-fill **USSD shortcuts** and real **spending trends**.

![Teganya logo](public/teganya-logo.png)

## Features

- **Unified Balance Overview** — Live **Total Net Balance** broken down by MoMo Wallet, Physical Cash, and Bank Accounts, with editable current balances.
- **Expenses & Income Tracking** — Log money spent (`-`) or money received (income adds automatically with no `+` sign), filter transactions, and export CSV.
- **Analytics & Spending Trend** — Category budgets and real 7-day / 4-week spending bars computed from your transactions.
- **Clickable USSD Shortcuts** — Pick any pre-configured operator shortcut (MoMo Send, MoMo Pay, Airtime, EUCL Cashpower, Irembo, Bank-to-MoMo), fill in the fields, and copy, dial (`tel:`), or log the expense.
- **Smart Reminders** — Review and confirm or dismiss cash reminders.
- **Supabase Auth & Database (with local demo fallback)** — Each signed-in user sees only their own data protected by PostgreSQL Row Level Security (RLS). If `.env` isn't configured, the app runs in local demo mode using `localStorage`.

---

## Quick Start (Local Development)

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Start the dev server:**
   ```bash
   npm run dev
   ```
3. Open **http://localhost:5173**.

Without a `.env` file, Teganya runs immediately in **local demo mode** (sample data saved in your browser's `localStorage`).

---

## Setting Up Supabase (Beginner's Guide)

Follow these steps to connect your own real database and user accounts. You don't need any backend coding!

### Step 1: Create a free Supabase project
1. Go to [supabase.com](https://supabase.com) and click **Start your project** (sign in with GitHub or email).
2. Click **New Project**.
3. Choose:
   - **Name:** e.g. `teganya`
   - **Database Password:** create a strong password and save it somewhere safe
   - **Region:** pick the region closest to you
4. Click **Create new project** and wait about 1–2 minutes for it to finish setting up.

### Step 2: Create the database tables
1. In the left sidebar of your Supabase project, click **SQL Editor**.
2. Click **New query**.
3. Open [`supabase/schema.sql`](supabase/schema.sql) from this repo, **copy the entire file**, and paste it into the SQL Editor.
4. Click **Run** (or press `Cmd/Ctrl + Enter`).
   - This creates the `profiles`, `transactions`, and `reminders` tables, Row Level Security (RLS) policies, automatic profile creation on signup, and the required `GRANT` permissions.
   - You should see **Success. No rows returned**.

### Step 3: Copy your Project URL and Public Key
1. In the left sidebar, click **Project Settings** (the gear icon at the bottom).
2. Open **API Keys** (or **API** in older dashboards).
3. Copy two values:
   - **Project URL** — looks like `https://abcdefghijkl.supabase.co`
   - **Public client key** — use **either**:
     - **Publishable key** (`sb_publishable_...`) on the new dashboard, **or**
     - **`anon` `public`** key (`eyJ...`) under the **Legacy anon, service_role API keys** tab.

> **Safety warning:** Never copy the **`service_role`** or **`secret`** key into your frontend `.env` file. Anything starting with `VITE_` is visible in the browser.

### Step 4: Add the keys to `.env`
1. In the root folder of this project, copy `.env.example` to a new file named `.env`:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and replace the placeholders with your real values:
   ```env
   VITE_SUPABASE_URL=https://your-project-ref.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-or-publishable-key
   ```
3. Save the file. (`.env` is already listed in `.gitignore`, so it will **not** be pushed to GitHub.)

### Step 5: Restart the app and sign up
1. Stop `npm run dev` (press `Ctrl + C`) and start it again so Vite loads `.env`:
   ```bash
   npm run dev
   ```
2. Open **http://localhost:5173** — you will now see the **Sign in to Teganya** screen.
3. Click **Create one**, enter your email and password, and sign in.
   - *Tip:* If Supabase asks you to confirm your email and you just want to test quickly, go to **Authentication → Sign In / Providers → Email** in Supabase and temporarily toggle off **Confirm email** (remember to turn it back on for production).

### Common Beginner Errors & Fixes
- **Still seeing demo data instead of the login screen**
  Make sure your file is named `.env` (not `.env.txt` or `.env.example`), both keys start with `VITE_`, and you restarted `npm run dev`.
- **`Invalid API key` or login fails**
  Double-check there are no extra spaces or quotes around the values in `.env`, and that you copied the **Publishable / `anon` public** key (not `service_role`).

---

## Deploying to Strettch Cloud (Ubuntu + Nginx)

A small Ubuntu VM serving the built `dist/` folder with Nginx is the cheapest and simplest way to host Teganya on Strettch Cloud.

### 1. Install Nginx, Git, and Node.js 20
```bash
sudo apt update && sudo apt install -y nginx git curl
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### 2. Clone the repo and configure `.env`
```bash
cd /var/www
sudo git clone https://github.com/devfromthehills/Teganya.git teganya
sudo chown -R $USER:$USER /var/www/teganya
cd /var/www/teganya
cp .env.example .env
nano .env   # add VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
```

### 3. Add swap and build the app
Small servers (512 MB RAM) need swap, or the build may crash. Run this once:
```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Then build:
```bash
npm ci
NODE_OPTIONS=--max-old-space-size=1536 npm run build
ls dist/index.html   # must exist before you continue
```

### 4. Configure Nginx
```bash
sudo tee /etc/nginx/sites-available/teganya > /dev/null <<'EOF'
server {
  listen 80;
  server_name _;

  root /var/www/teganya/dist;
  index index.html;

  gzip on;
  gzip_types text/plain text/css application/javascript application/json image/svg+xml;
  gzip_min_length 1024;

  location /assets/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    try_files $uri =404;
  }

  location / {
    try_files $uri $uri/ /index.html;
  }
}
EOF

sudo ln -sf /etc/nginx/sites-available/teganya /etc/nginx/sites-enabled/teganya
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

### 5. Allow HTTP/HTTPS (if `ufw` is enabled)
```bash
sudo ufw allow 'Nginx Full'
```

### 6. Optional — Enable HTTPS with a domain
Replace `server_name _;` in `/etc/nginx/sites-available/teganya` with your domain, then run:
```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```

Also add your server URL or domain under **Supabase → Authentication → URL Configuration → Site URL & Redirect URLs**.

### Updating the deployed app
Create the deploy command (once):
```bash
sudo tee /usr/local/bin/deploy-teganya > /dev/null <<'EOF'
#!/bin/bash
set -e
cd /var/www/teganya
git pull
npm ci
NODE_OPTIONS=--max-old-space-size=1536 npm run build
chmod -R a+rX dist
systemctl reload nginx
echo "Done! Site updated."
EOF
sudo chmod +x /usr/local/bin/deploy-teganya
```

After every push to GitHub, run this on the server:
```bash
sudo deploy-teganya
```

---

## Deploying to Strettch Cloud with Dokploy (Beginner's Guide)

This guide puts **both** parts of Teganya on one server you control: the front-end (the screens) and the back-end (Supabase: logins and database). Most of it is clicking. You paste one command.

### Words used in this guide

| Word | Meaning |
|---|---|
| **Server / Compute** | A computer you rent that stays on all day |
| **IP address** | The server's address on the internet, e.g. `203.0.113.10` |
| **Dokploy** | A control panel, installed on your server, that puts apps online |
| **Supabase** | The back-end: user accounts plus a PostgreSQL database |
| **Environment variable** | A setting an app reads when it is built or started |
| **Deploy** | Put the app on the server and turn it on |

### Before you start

- A [Strettch Cloud](https://cloud.strettch.com) account with enough credits. The size below cost about RWF 62,000 per month, public IP included, in December 2026. Check the current price before you buy.
- A place to save passwords, such as a password manager.

Throughout this guide, replace:

- `YOUR-IP` with your server's IP address, with **dashes** instead of dots: `203.0.113.10` becomes `203-0-113-10`
- `YOUR-SUPABASE-DOMAIN` with the address Dokploy gives Supabase in Step 4

### Step 1: Rent the server

1. In Strettch Cloud, click **Create Compute**.
2. Under **Choose Image**, select **Dokploy**.
3. Choose **4 vCPU / 8 GB RAM**. Supabase runs about ten programs at once, so smaller sizes may run out of memory.
4. Keep **Assign a Public IP Address** turned on. Without it, nobody can reach your app.
5. Set a strong **root password** and save it. Strettch does not email it to you.
6. Check the price, then click **Create Compute**.
7. Wait until the state is **Running**, then copy the IP address.

### Step 2: Finish the Dokploy setup

Dokploy does not open until you complete this one-time setup.

1. Click your server's name, then the **terminal icon** near the top right.
2. If you see **SSH connection failed**, the server is still starting. Wait a minute and click **Retry Connection**.
3. Answer the questions: admin email, your name, and an admin password of at least 12 characters. Nothing appears while you type the password. That is normal.
4. Wait for **Setup complete!** This can take a few minutes.
5. Open `http://203.0.113.10:3000` (your own IP, with dots) and sign in with that email and password.

### Step 3: Create a project

A project is a folder that keeps the parts of one app together.

1. In Dokploy, open **Projects** and click **Create Project**.
2. Name it `Teganya` and click **Create**.

### Step 4: Add Supabase (the back-end)

1. In the project, click **Create Service** → **Template**.
2. Search for `supabase`. If there are two, choose the one marked **dokploy >= 0.22.5**.
3. Click **Create**, then **Confirm**. Dokploy generates the passwords and keys for you.
4. Open the new **supabase** card, then the **Domains** tab. Copy the address ending in `.sslip.io`. This is `YOUR-SUPABASE-DOMAIN`.
5. Open the **Environment** tab and click the **eye icon** so you can edit.
6. Find these five lines and change them. Leave everything else alone:

   ```env
   SITE_URL=http://teganya-YOUR-IP.sslip.io
   ADDITIONAL_REDIRECT_URLS=http://teganya-YOUR-IP.sslip.io/*,http://YOUR-SUPABASE-DOMAIN/*,http://localhost:5173/*
   API_EXTERNAL_URL=http://YOUR-SUPABASE-DOMAIN/auth/v1
   SUPABASE_PUBLIC_URL=http://YOUR-SUPABASE-DOMAIN
   ENABLE_EMAIL_AUTOCONFIRM=true
   ```

7. Click **Save**.
8. Open the **General** tab, click **Deploy**, then **Confirm**.
9. Wait a few minutes, then open the **Containers** tab. Continue when every row says **healthy**.

> **Why `ENABLE_EMAIL_AUTOCONFIRM=true`?** Supabase normally emails each new user a confirmation link. No email service is connected yet, so nobody could finish signing up. This setting skips the email, which also means people can sign up with an address that isn't theirs. Use it for testing only.

### Step 5: Create the database tables

1. Go back to the Strettch **terminal** from Step 2. If it says **Disconnected**, click **Retry Connection**.
2. Paste this and press **Enter**:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/SauveJeanLuc/Teganya/main/supabase/schema.sql -o teganya-schema.sql
   DB=$(docker ps --format '{{.Names}}' | grep 'supabase.*-db-1$')
   docker exec -i "$DB" psql -U postgres -d postgres -1 -v ON_ERROR_STOP=1 < teganya-schema.sql && echo "Tables created!"
   ```

3. You should see **Tables created!** Lines saying `does not exist, skipping` are normal.

This creates the `profiles`, `transactions` and `reminders` tables, and the rules that let each user see only their own data.

### Step 6: Add the front-end

1. Go back to the **Teganya** project and click **Create Service** → **Application**.
2. Name it `frontend`, click **Create**, then open its card.
3. Under **Provider**, choose **Git**, fill in the following, and click **Save**:
   - **Repository URL:** `https://github.com/SauveJeanLuc/Teganya.git`
   - **Branch:** `main`
   - **Build Path:** `/`
4. Under **Build Type**, keep **Nixpacks**, set **Publish Directory** to `dist`, and click **Save**.
5. Open the **Domains** tab, click **Add Domain**, fill in the following, and click **Create**:
   - **Host:** `teganya-YOUR-IP.sslip.io`
   - **Container Port:** `80`
   - **HTTPS:** off for now

### Step 7: Connect the front-end to Supabase

1. Open **supabase** → **Environment**, click the **eye icon**, and find the line starting with `ANON_KEY=`. Copy only the text after the `=`. It starts with `eyJ`.
2. Open **frontend** → **Environment**, click the **eye icon**, and paste this with your own values:

   ```env
   NIXPACKS_NODE_VERSION=22
   NIXPACKS_INSTALL_CMD=npm ci
   NIXPACKS_BUILD_CMD=npm run build
   VITE_SUPABASE_URL=http://YOUR-SUPABASE-DOMAIN
   VITE_SUPABASE_ANON_KEY=paste-your-anon-key-here
   ```

3. Click **Save**.

> **Safety warning:** Never use `SERVICE_ROLE_KEY` here. It is on the line below `ANON_KEY` and looks similar, but it bypasses all the privacy rules. Anything starting with `VITE_` is visible to every visitor.

### Step 8: Deploy and test

1. In **frontend** → **General**, click **Deploy**, then **Confirm**.
2. Open the **Deployments** tab and click **View** to follow along. The first build can take several minutes.
3. When it is done, open `http://teganya-YOUR-IP.sslip.io`. Type the `http://` part too.
4. You should see **Sign in to Teganya**. Click **Create one** and sign up with a throwaway password.
5. Add a small expense and refresh the page. If it is still there, the database is working.

### Common problems

- **`404 page not found`**
  You reached the server, but not at the app's exact address. Check that it starts with `http://`, not `https://`, has no `www.`, and is the full `sslip.io` name rather than only the IP. Phone browsers often add `https://` by themselves, so try a private tab.
- **The Dokploy page never loads**
  Finish the terminal setup in Step 2.
- **You see sample data instead of the login screen**
  A `VITE_` value is missing. Fix it in **frontend** → **Environment**, then click **Deploy** again. These values are only read during the build.
- **The front-end build fails while installing packages**
  Check that `NIXPACKS_INSTALL_CMD=npm ci` is set. This project has an npm lockfile, but its `package.json` names pnpm.
- **Sign-up or loading data fails**
  Check that `VITE_SUPABASE_URL` and `SUPABASE_PUBLIC_URL` are the same address, both starting with `http://`.

### Before real people use it

With `http`, passwords are not encrypted on their way to the server. Before you invite anyone:

1. **Get a domain name and turn on HTTPS** for the front-end, Supabase and Dokploy. HTTPS is a setting on each domain in Dokploy. Afterwards, change every `http://` address from Steps 4 and 7 to the matching `https://` address and deploy both services again.
2. **Connect an email service** with the `SMTP_*` settings in Supabase, then set `ENABLE_EMAIL_AUTOCONFIRM=false` and deploy again.
3. **Set up database backups.** Dokploy's volume backups do not include this database. Use `pg_dump`, and keep copies somewhere other than this server.

> **Warning:** Deleting the **supabase** service in Dokploy also deletes your database.

### Updating the app later

After pushing changes to GitHub, open **frontend** in Dokploy and click **Deploy**. Your data stays in place.

---

## Scripts

- `npm run dev` — Start Vite dev server on `http://localhost:5173`
- `npm run build` — Build production bundle into `dist/`
- `npm run preview` — Preview the production build locally
