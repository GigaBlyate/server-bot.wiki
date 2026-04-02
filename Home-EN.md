<p align="center">
  <a href="Home"><img alt="Wiki Home" src="https://img.shields.io/badge/Wiki-Home-111827?style=flat-square"></a>
  <a href="Home-RU"><img alt="Русский" src="https://img.shields.io/badge/RUS-Switch-2563EB?style=flat-square"></a>
  <a href="Setup-Tokens-and-Google-Drive-EN"><img alt="Setup" src="https://img.shields.io/badge/Telegram%20%26%20Google%20Drive-Setup-16A34A?style=flat-square"></a>
</p>

<h1 align="center">🧭 G-PANEL BOT — Home (EN)</h1>

<p align="center">
  Complete overview of the bot features, Telegram menu, commands and console workflow.
</p>

---

<a id="overview"></a>
## What it is

**G-PANEL BOT** is a Telegram bot for Linux server administration from the owner's private chat.  
It brings together:

- **live server status**
- **resource alerts**
- **system and bot updates**
- **network diagnostics**
- **backup workflow**
- **VPS rental tracking**
- **traffic quota control**
- **key service visibility**
- **certificate checks**

> **Important:** the bot is designed for a strict model:  
> **one server → one owner → one private chat**.

Only the owner can manage it, and only from a **private chat**.

---

<a id="quick-nav"></a>
## Quick navigation

- [Main features](#main-features)
- [Daily workflow](#daily-workflow)
- [Telegram main menu](#telegram-menu)
- [Telegram commands](#telegram-commands)
- [Console commands](#console-commands)
- [Paths, files and services](#paths-and-services)
- [Things to know before deployment](#before-you-start)
- [Related pages](#related-pages)

---

<a id="main-features"></a>
## Main features

| Feature | What it does |
|---|---|
| **📊 Live dashboard** | Shows CPU, RAM, SSD, network rate, uptime, OS, IP, load state, traffic status, last backup age, expiring certificates and key services |
| **⚠️ Resource monitoring** | Tracks CPU / RAM / disk thresholds, stores metrics and sends alerts |
| **📬 Daily report** | Sends a scheduled summary with average load, traffic, alerts, services, certificates and VPS renewals |
| **🔄 System update flow** | Checks available package updates and runs server upgrades |
| **🤖 Bot self-update** | Compares local code with GitHub, shows pending commits and can update the bot |
| **🏓 Network diagnostics** | Quick ping tests, DNS checks, regional endpoints and custom host probing |
| **🔐 Password generator** | Generates ready-to-use random passwords of common lengths |
| **📦 Backups** | Creates a project backup and a migration-style smart backup; can upload archives to Google Drive |
| **📋 VPS rental tracking** | Stores expiry dates, sends reminders and helps extend rentals in a few taps |
| **📶 Traffic quota control** | Supports unlimited and package modes, tracks remaining quota, cycle and overage price |
| **🧩 Key service monitoring** | Auto-detects common services and supports manual additions via systemd / process / docker |
| **🔐 Certificate visibility** | Finds certificates and highlights the ones expiring in the next 30 days |
| **🖥️ Detailed server info** | Displays hardware, kernel, disks, NICs, local/public IPs, provider and Docker state |
| **🔁 Safe reboot flow** | Confirms reboot, stores a reboot marker and returns to the admin after the server comes back |

---

<a id="daily-workflow"></a>
## How the bot works day to day

### 1. The main menu is the control center
After `/start` or `/status`, the bot builds a current snapshot of the server and sends a **single dashboard message**.  
For convenience, that dashboard **auto-refreshes roughly every 15 seconds** for a short period.

### 2. Background jobs keep watching
The bot keeps running background jobs for:

- resource samples
- threshold checks
- traffic quota checks
- VPS expiry reminders
- daily reports

### 3. Buttons first
Most actions are intentionally moved away from raw text commands into **menu buttons**, so day-to-day use stays simple.

### 4. Owner-only access
Access control is strict:

- only the user whose ID matches `ADMIN_ID`
- only inside a **private chat**
- groups and other users cannot manage the server

---

<a id="telegram-menu"></a>
## Telegram main menu

The main menu contains 8 primary buttons:

| Button | What it does |
|---|---|
| **🔄 Refresh** | Refreshes the dashboard |
| **🏓 Ping** | Opens the network diagnostics section |
| **📋 VPS** | Opens VPS rental tracking |
| **📦 Backup** | Opens the backup section |
| **ℹ️ Information** | Opens server details and certificate view |
| **⚙️ Settings** | Thresholds, reports, traffic, key services, update actions |
| **🔐 Password** | Opens the password generator |
| **🔁 Reboot** | Starts a confirmed reboot flow |

---

<a id="what-the-bot-can-do"></a>
## What the bot actually does

### 📊 Main dashboard
The dashboard is compact but useful. It includes:

- CPU load
- RAM usage
- SSD usage
- current network speed
- uptime
- OS name
- public IP and geolocation
- current bot version
- load state
- known system update status
- traffic status
- last backup age
- certificates expiring soon
- key service statuses

### ⚠️ Resource monitoring and alerts
The bot stores metrics and compares them with thresholds.

**Default values:**
- CPU: **85%**
- RAM: **90%**
- Disk: **90%**
- monitor interval: **60 seconds**

When a threshold is exceeded, the owner receives an alert.

### 📬 Daily report
When enabled in settings, the bot sends a daily summary with:

- average and peak load
- daily traffic
- alert count
- top CPU and RAM processes
- backup status
- VPS renewals due soon
- certificates expiring within 30 days
- key service statuses

### 🔄 System updates
From settings, the bot can:

1. check package updates
2. show the list of packages
3. ask for confirmation
4. run the upgrade workflow
5. show the outcome and remaining count

### 🤖 Bot updates
The bot compares the current checkout with `origin/main` and shows:

- current version
- how many commits are ahead
- a short list of pending commits

After confirmation it updates the code and restarts the bot service.

### 🏓 Network diagnostics
Four main scenarios are available:

- **Quick check** — Cloudflare, Google DNS, Quad9
- **DNS** — domain and resolution checks
- **Regional points** — hosts closer to the server region
- **Custom host** — your own IP or domain

For each test the bot shows:

- average latency
- packet loss
- min/max
- a short health verdict

### 🔐 Password generator
Ready-made button lengths:

- 10
- 12
- 16
- 20
- 24
- 32

### 📦 Backups
The bot supports two backup modes.

#### 1) Basic backup
Best for the bot itself and quick project recovery.  
Typically includes:

- `vps_data.db`
- `.env`
- `config.py`
- `oauth-credentials.json`
- `token.pickle`
- restore-related files

#### 2) Smart backup
Built for **migration to a new VPS**.  
The scanner looks for:

- known services
- systemd services
- project directories
- sensitive files
- Docker containers and volumes

You can:

- select only the needed components
- save your selection profile
- build an archive with `manifest.json` and `RESTORE.txt`

#### Google Drive
If OAuth files and a folder ID are configured, the bot can upload backup archives to **Google Drive**.

### 📋 VPS rental tracking
The VPS section stores servers with an expiry date.

You can:

- add a VPS
- pick the date from a calendar
- list all VPS entries
- open one VPS card
- extend by 30 days / 3 / 6 / 12 months
- delete an entry

The bot also sends reminders when the expiry date is close.

### 📶 Traffic quota control
Two modes are supported:

- **Unlimited**
- **Package**

Package mode can store and calculate:

- quota size in GB
- activation date
- current billing period
- remaining quota
- overage price
- synced usage value from the hosting provider

### 🧩 Key services
The bot auto-detects common services and reports them as:

- **running**
- **stopped**
- **not found**

Supported categories include:

- SSH
- Nginx / Apache / Caddy
- Docker / containerd / Podman
- Redis
- MySQL / MariaDB
- PostgreSQL
- Fail2Ban
- Certbot
- 3X-UI / X-UI
- Marzban / Remnawave
- WireGuard / OpenVPN / ocserv / strongSwan
- Xray / V2Ray / sing-box / Hysteria / Trojan / Shadowsocks / Gost
- MTProto / TeleMT
- G-PANEL itself

You can also add your own manual entries as:

- `systemd`
- `process`
- `docker`

### 🔐 Certificates
The bot scans common certificate paths and shows:

- total number found
- how many expire within 30 days
- Common Name
- filesystem path
- related service

### 🖥️ Detailed server information
The information page shows:

- hostname
- OS
- kernel and architecture
- uptime
- CPU model
- cores / threads
- RAM
- VPS/server platform
- disks
- network adapters
- public IP
- local IPs
- provider and ASN
- Docker state
- key services

---

<a id="telegram-commands"></a>
## Telegram commands

> Most routine work is button-driven. Commands are mainly entry points into sections.

| Command | What it does |
|---|---|
| `/start` | Opens the main dashboard |
| `/status` | Shows the same dashboard |
| `/update` | Starts system update checking |
| `/reboot` | Opens reboot confirmation |
| `/ping` | Opens the network diagnostics menu |
| `/backup` | Opens the backup menu |
| `/vps` | Opens the VPS section |
| `/addvps` | Starts the guided VPS creation flow |
| `/listvps` | Shows the VPS list |
| `/password` | Opens the password generator |
| `/help` | Sends a short help message |

### Real workflow examples

#### Add a VPS
1. Send `/addvps`
2. Send the VPS name
3. Pick the expiry date from the calendar
4. Done — the entry is saved

#### Create a backup
1. Send `/backup`
2. Choose **Basic** or **Smart**
3. Confirm
4. Get the archive and, if configured, a Google Drive upload

#### Check network quality
1. Send `/ping`
2. Choose a scenario
3. Receive latency, loss and a short diagnosis

---

<a id="console-commands"></a>
## Console commands

After installation, the system exposes:

```bash
bot
```

This opens an interactive management menu.

### What the `bot` menu can do

| Item | Action |
|---|---|
| `1` | Restart the bot |
| `2` | Stop the bot |
| `3` | Fully uninstall the bot |
| `4` | Create a manual project backup |
| `5` | Update the bot from GitHub |
| `6` | Check Python file integrity |
| `7` | Open real-time logs |
| `8` | Show the systemd service status |
| `9` | Exit |

### Useful system commands

```bash
# Service status
sudo systemctl status server-bot

# Restart
sudo systemctl restart server-bot

# Stop
sudo systemctl stop server-bot

# Start
sudo systemctl start server-bot

# Last logs
sudo journalctl -u server-bot -n 100 --no-pager

# Live logs
sudo journalctl -u server-bot -f
```

### When to use Telegram vs console

| Better in Telegram | Better in console |
|---|---|
| Quick health checks | Looking at full systemd state |
| Receiving alerts and reports | Watching logs live |
| Running backups from the UI | Making a manual archive via `bot` |
| Managing VPS expiry dates | Restarting the service directly |

---

<a id="paths-and-services"></a>
## Paths, files and services

Typical installation layout:

| Purpose | Path / name |
|---|---|
| Project directory | `~/server-bot` |
| systemd service | `server-bot` |
| Console manager | `/usr/local/bin/bot` |
| Root helper | `/usr/local/bin/server-bot-rootctl` |
| Logs | `/var/log/server-bot` |
| Database | `~/server-bot/vps_data.db` |
| OAuth credentials | `~/server-bot/oauth-credentials.json` |
| Google token | `~/server-bot/token.pickle` |
| Backup directory | `~/server-bot/backups` |

---

<a id="before-you-start"></a>
## Things to know before deployment

### 1. The current installer targets Debian / Ubuntu
The installer and system actions are oriented to:

- `systemd`
- `apt`
- typical Debian/Ubuntu filesystem layout

### 2. Install as a normal user
The installer expects a **non-root user** with `sudo`, not direct root execution.

### 3. Private chat only
Even the owner cannot manage the bot from a group. The bot is intentionally restricted to **private chat only**.

### 4. Google Drive backups need extra setup
Google Drive upload requires:

- `oauth-credentials.json`
- `token.pickle`
- `google_drive_folder_id`

A dedicated setup page covers this in detail.

### 5. Not every stored setting means a fully automated background workflow yet
Some backup-related values are already stored in the database, but in the current build the primary working scenario is still **manual backup creation** from Telegram or the console menu.

---

<a id="related-pages"></a>
## Related pages

### Main
- [🏠 Wiki Home](Home)
- [🇷🇺 Home (RU)](Home-RU)

### Setup
- [🔐 Telegram Tokens & Google Drive](Setup-Tokens-and-Google-Drive-EN)

---

## Recommended next step

If you are just setting up the project, continue with:

**[Telegram Tokens & Google Drive →](Setup-Tokens-and-Google-Drive-EN)**

That page explains:

- how to get `BOT_TOKEN`
- how to determine `ADMIN_ID`
- how to prepare `oauth-credentials.json`
- how to generate `token.pickle`
- how to enable Google Drive backup uploads
