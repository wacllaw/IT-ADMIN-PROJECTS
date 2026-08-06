# Hosting n8n on a Google Cloud Free-Tier VM

## Overview

I wanted a self-hosted n8n instance that lives outside my local machine — something reachable 24/7 without my laptop or Docker Desktop needing to stay on. Google Cloud's Always Free tier includes one `e2-micro` VM in specific US regions, which is enough compute for a lightweight n8n instance running via Docker Compose. This document walks through provisioning that VM, pointing a domain at it, and running n8n behind Caddy so it's served over HTTPS out of the box.

I'm deploying this in addition to my existing local n8n instance (Docker, self-hosted, used for OpenWeather and Gmail OAuth2 workflows) — this cloud instance is meant to be a persistent, always-on environment rather than a replacement.

**Stack:** Google Cloud Compute Engine (e2-micro, free tier) → Ubuntu 24.04 LTS Minimal → Docker + Docker Compose → n8n + Caddy (reverse proxy handling automatic HTTPS) → reachable at a custom domain.

**Note on the domain:** this walkthrough points a domain you own at the VM so Caddy can issue a real TLS certificate for it. If you don't have a domain yet, skip the DNS step and the `caddy` service in the compose file, expose n8n on port 5678 directly, and access it over `http://<VM_EXTERNAL_IP>:5678` — see [Next Steps](#next-steps) for adding HTTPS later.

---

## Prerequisites

- A Google account with billing enabled (required to create a project, even though the VM itself stays within the free tier).
- A domain name, if you want HTTPS from the start (registered anywhere — Namecheap, etc.).
- Basic familiarity with SSH — GCP gives you a browser-based SSH terminal, so no local SSH client is required.

---

## Step 1: Create a GCP Project

1. Go to [console.cloud.google.com](https://console.cloud.google.com) and sign in.
2. Click the project dropdown at the top of the page and select **New Project**.
3. Name it something identifiable, e.g. `n8n Automation`, and click **Create**.
4. Wait for the project to finish provisioning, then confirm it's selected as your active project in the dropdown.

![Screenshot: GCP new project creation](screenshots/gcp-new-project.png)

---

## Step 2: Create the Free-Tier VM

1. Open the navigation menu → **Compute Engine → VM instances**.
2. Click **Enable** if this is your first time using Compute Engine on this project (short wait while the API activates).
3. Click **Create Instance**.
4. Under **Machine configuration**, set:
   - **Region:** `us-central1` (or `us-west1` / `us-east1` — the only regions covered by Always Free)
   - **Zone:** Any
   - **Machine type:** open the machine type dropdown → **Shared-core** filter → select **e2-micro** (0.25–2 vCPU, 1 GB memory)

![Screenshot: Selecting the e2-micro machine type](screenshots/gcp-machine-type-e2-micro.png)

5. Under **OS and storage**, click **Change** and set:
   - **Operating system:** Ubuntu
   - **Version:** Ubuntu 24.04 LTS Minimal
   - **Boot disk type:** Standard persistent disk
   - **Size:** 10 GB (well within the 30 GB free-tier disk allowance)

6. Under **Networking**, check both:
   - **Allow HTTP traffic**
   - **Allow HTTPS traffic**

   This automatically tags the instance with `http-server` and `https-server` and opens ports 80/443 at the firewall level — you'll need both for Caddy to issue and serve a TLS certificate.

![Screenshot: Allowing HTTP and HTTPS traffic under Networking](screenshots/gcp-networking-http-https.png)

7. Click **Create** and wait for the instance to spin up.

> **Note:** Straying from `e2-micro` in one of the three free-tier regions, or going over the 30 GB standard disk, will start incurring charges. Google shows a live monthly cost estimate on the right of the creation screen — keep an eye on it before clicking Create.

---

## Step 3: Reserve a Static External IP

By default the VM's external IP is ephemeral and can change if the instance restarts. Since a domain will point at this IP, reserve it as static:

1. Go to **VPC network → IP addresses**.
2. Find the external IP currently attached to your VM instance and click the **⋮** menu next to it → **Promote to static address**.
3. Give it a name (lowercase letters, numbers, hyphens only) and click **Reserve**.

![Screenshot: Promoting the ephemeral IP to a static address](screenshots/gcp-promote-static-ip.png)

---

## Step 4: Point Your Domain at the VM

At your domain registrar (Namecheap, etc.), open the DNS management page for your domain:

1. Add an **A Record**:
   - **Host:** `@` (or a subdomain like `n8n` if you'd rather not use the bare domain)
   - **Value:** the static IP reserved in Step 3
   - **TTL:** Automatic
2. Save the record and give DNS a few minutes to propagate.

![Screenshot: Adding the A record at the domain registrar](screenshots/namecheap-a-record.png)

---

## Step 5: SSH into the VM

Back in **VM instances**, find your VM and click the **SSH** button next to it — this opens a browser-based terminal, no local SSH setup needed.

---

## Step 6: Update the System and Install Docker

```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt install docker.io -y
```

Confirm Docker installed correctly:

```bash
docker --version
```

The Docker Compose plugin ships with recent `docker.io` builds on Ubuntu 24.04, so `docker compose` should already be available. If it isn't, install it separately:

```bash
sudo apt install docker-compose-plugin -y
```

---

## Step 7: Create the Project Directory and Compose File

```bash
mkdir n8n && cd n8n
sudo nano docker-compose.yml
```

Paste the following, replacing `your-domain.com` with the domain you pointed at the VM in Step 4:

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    restart: always
    environment:
      - N8N_HOST=your-domain.com
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://your-domain.com/
      - GENERIC_TIMEZONE=Africa/Lagos
    volumes:
      - n8n_data:/home/node/.n8n
    expose:
      - 5678

  caddy:
    image: caddy:latest
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
    depends_on:
      - n8n

volumes:
  n8n_data:
  caddy_data:
```

A few things worth calling out:

- `n8n` doesn't publish port 5678 to the host directly — it's only `expose`d to other containers on the same Docker network. Caddy is the only thing facing the internet, on 80/443.
- `n8n_data` is a named volume, so workflows, credentials, and execution history persist across container restarts and image updates.
- `GENERIC_TIMEZONE` is set to Lagos time so scheduled workflows fire at the expected local time.

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X`).

---

## Step 8: Create the Caddyfile

Caddy needs its own config file to know what to proxy. Still in the `~/n8n` directory:

```bash
sudo nano Caddyfile
```

Paste, again replacing `your-domain.com` with your actual domain:

```
your-domain.com {
    reverse_proxy n8n:5678
}
```

That's the whole file — Caddy uses this to both request a Let's Encrypt certificate for the domain automatically and proxy incoming HTTPS traffic to the `n8n` container on its internal port 5678. Save and exit.

---

## Step 9: Start the Stack

```bash
sudo docker compose up -d
```

Check that both containers came up:

```bash
sudo docker compose ps
sudo docker compose logs -f
```

Give Caddy a minute on first run — it needs to complete the ACME challenge with Let's Encrypt before HTTPS is live. `Ctrl+C` stops following the logs without stopping the containers.

---

## Step 10: Access n8n

In a browser, go to:

```
https://your-domain.com
```

You should land on the n8n setup/editor screen, served over a valid certificate Caddy obtained automatically.

![Screenshot: n8n editor loading over HTTPS](screenshots/n8n-editor-first-load.png)

---

## Troubleshooting Notes

*(To be filled in as I hit real issues during this deployment — following the same pattern as the Snipe-IT and stack docs.)*

- **Domain doesn't resolve yet:** DNS propagation can take anywhere from a few minutes to a few hours depending on the registrar and TTL. Use `dig your-domain.com` or `nslookup your-domain.com` from another machine to check whether it's pointing at the right IP before assuming something's broken on the VM side.
- **Caddy can't get a certificate:** this almost always means ports 80/443 aren't actually reaching the container — double-check the "Allow HTTP/HTTPS traffic" boxes were checked at VM creation, and that the A record points at the *static* IP, not an old ephemeral one.
- **Container exits immediately:** check `sudo docker compose logs` for the real error — a common cause is a malformed `docker-compose.yml` or `Caddyfile` (YAML/Caddyfile syntax is whitespace- and brace-sensitive).
- **`docker compose` not found:** on some minimal Ubuntu images the Compose plugin isn't bundled with `docker.io`; install `docker-compose-plugin` separately as shown in Step 6.

---

## Next Steps

- **No domain yet:** drop the `caddy` service from the compose file, change `n8n`'s `expose` to `ports: ["5678:5678"]`, and access n8n over `http://<VM_EXTERNAL_IP>:5678`. Add the domain and Caddy back in later without losing data, since `n8n_data` persists independently.
- **Move to Postgres:** the current setup uses n8n's default SQLite database inside the `n8n_data` volume; for anything beyond light personal use, an external Postgres instance is more robust.
- **Set up backups:** periodically export the `n8n_data` volume or use n8n's built-in workflow export — this VM has no automatic backup of its own.
- **Basic auth or an owner account:** n8n's own user-management setup screen (shown on first load) handles login, so a separate `N8N_BASIC_AUTH_*` layer isn't strictly necessary here the way it would be without an owner account configured.
