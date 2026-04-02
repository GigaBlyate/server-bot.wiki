<p align="center">
  <a href="Home"><img alt="Wiki Home" src="https://img.shields.io/badge/Wiki-Home-111827?style=flat-square"></a>
  <a href="Home-EN"><img alt="Back to EN Home" src="https://img.shields.io/badge/ENG-Home-16A34A?style=flat-square"></a>
  <a href="Setup-Tokens-and-Google-Drive-RU"><img alt="Русский" src="https://img.shields.io/badge/RUS-Switch-2563EB?style=flat-square"></a>
</p>

<h1 align="center">🔐 Telegram Tokens & Google Drive (EN)</h1>

<p align="center">
  Detailed setup guide for <code>BOT_TOKEN</code>, <code>ADMIN_ID</code>,
  <code>oauth-credentials.json</code>, <code>token.pickle</code> and <code>google_drive_folder_id</code>.
</p>

---

<a id="quick-nav"></a>
## Quick navigation

- [What you need](#what-you-need)
- [Getting BOT_TOKEN](#telegram-bot-token)
- [Getting ADMIN_ID](#telegram-admin-id)
- [How the installer asks for them](#installer-input)
- [Google Drive overview](#google-drive)
- [Step 1. Google Cloud project and Drive API](#google-cloud-project)
- [Step 2. OAuth Desktop App](#oauth-desktop-app)
- [Step 3. oauth-credentials.json](#oauth-json)
- [Step 4. token.pickle — recommended workflow](#token-pickle-recommended)
- [Step 5. Copy files to the server](#copy-files-to-server)
- [Step 6. Get the Google Drive folder ID](#google-drive-folder-id)
- [Step 7. Save google_drive_folder_id in the bot](#save-folder-id)
- [Verification](#verification)
- [Common errors](#common-errors)

---

<a id="what-you-need"></a>
## What you need

For the minimum bot setup, you only need two values:

- `BOT_TOKEN`
- `ADMIN_ID`

For Google Drive backup uploads, you additionally need:

- `oauth-credentials.json`
- `token.pickle`
- `google_drive_folder_id`

---

<a id="telegram-bot-token"></a>
## 1) Get `BOT_TOKEN`

### What it is
`BOT_TOKEN` is the secret Telegram bot token issued by **@BotFather**.

### Who to message
Open Telegram and message **[@BotFather](https://t.me/BotFather)**.

### What to send
The flow is:

1. Open chat with **@BotFather**
2. Send:

```text
/newbot
```

3. BotFather will ask for:
   - the **display name** of the bot
   - the **username**, which must end with `bot`

Example:

```text
My Server Bot
my_server_guard_bot
```

4. BotFather will return a token like:

```text
1234567890:AAExampleRealTokenStringHere
```

### What to do with it
Save it safely.  
The installer will ask for it as:

```text
Введите BOT_TOKEN от BotFather:
```

### Important
- never publish this token
- never commit it to GitHub
- if it leaks, revoke and regenerate it via BotFather

---

<a id="telegram-admin-id"></a>
## 2) Get `ADMIN_ID`

### What it is
`ADMIN_ID` is the Telegram user ID of the owner who is allowed to manage the bot.

This bot version uses a strict access model:

- one owner
- private chat only
- `effective_user.id` must match `ADMIN_ID`

### Reliable method without third-party bots
This method uses the **official Telegram Bot API**.

#### Step 1. Create your bot and get `BOT_TOKEN`
You need the token first.

#### Step 2. Open your bot in Telegram
Go to:

```text
https://t.me/<YOUR_BOT_USERNAME>
```

or simply search for the bot in Telegram.

#### Step 3. Send the bot any message
For example:

```text
/start
```

or:

```text
hello
```

#### Step 4. Query updates through the Telegram API
On your computer or server, run:

```bash
curl "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates"
```

Example:

```bash
curl "https://api.telegram.org/bot1234567890:AAExampleRealTokenStringHere/getUpdates"
```

#### Step 5. Find your ID
Look for fields like:

```json
"from": {
  "id": 123456789,
```

and/or

```json
"chat": {
  "id": 123456789,
```

If you sent the message in a **private chat**, that number is your `ADMIN_ID`.

### What to enter in the installer
The installer asks:

```text
Введите ADMIN_ID администратора Telegram:
```

Paste the numeric value there, for example:

```text
123456789
```

### Important
If `ADMIN_ID` is wrong, the bot may start correctly but it will refuse to let you manage the server.

---

<a id="installer-input"></a>
## 3) How the installer uses these values

During installation, the script asks:

```text
Введите BOT_TOKEN от BotFather:
Введите ADMIN_ID администратора Telegram:
```

Typical result:

```text
BOT_TOKEN=1234567890:AAExampleRealTokenStringHere
ADMIN_ID=123456789
```

These values are written into the project `.env`.

---

<a id="google-drive"></a>
## 4) Google Drive for backups — overview

To let the bot upload archives to your Google Drive, you need to:

1. create a **Google Cloud** project
2. enable **Google Drive API**
3. create an OAuth client of type **Desktop app**
4. download the JSON file and save it as `oauth-credentials.json`
5. generate the user token `token.pickle`
6. get the target Google Drive folder ID
7. save that folder ID in the bot settings
8. restart the service and run a test backup

---

<a id="google-cloud-project"></a>
## 5) Step 1. Create a Google Cloud project and enable Drive API

### Where to go
Open:

- [Google Cloud Console](https://console.cloud.google.com/)
- [Google Drive API Quickstart (official)](https://developers.google.com/workspace/drive/api/quickstart/python)

### What to do
1. Sign in with your Google account
2. Create a new project or choose an existing one
3. Open the API enablement flow
4. Enable **Google Drive API**

### Then
Proceed to OAuth setup.

---

<a id="oauth-desktop-app"></a>
## 6) Step 2. Create an OAuth client of type Desktop App

According to the current Google documentation for desktop flows, you need an **OAuth Client ID** with application type **Desktop app**.

### What to do
1. Open **Google Auth Platform**
2. Complete the consent / branding section if Google asks for it
3. Open **Clients**
4. Click **Create Client**
5. Choose:
   - **Application type:** `Desktop app`
6. Give it a name, for example:

```text
G-PANEL BOT Drive Backup
```

7. Save the client
8. Download the JSON credentials file

---

<a id="oauth-json"></a>
## 7) Step 3. Prepare `oauth-credentials.json`

### What it is
This is the OAuth JSON file downloaded from Google Cloud.

### What to do with it
Rename the downloaded file to:

```text
oauth-credentials.json
```

### Where it must be placed
Inside the project directory:

```text
~/server-bot/oauth-credentials.json
```

If your project lives elsewhere, place it at the project root next to:

- `bot.py`
- `vps_data.db`
- `token.pickle`

---

<a id="token-pickle-recommended"></a>
## 8) Step 4. Generate `token.pickle` — recommended workflow

> **Recommended workflow:** generate `token.pickle` on a **local machine with a browser**, then copy it to the server.

### Why this is the recommended path
The current repository includes `auth_manual.py`, but it uses the legacy **OAuth OOB flow**.  
Google no longer supports OOB for new integrations, so that old flow may fail.

### What to use instead
Use the modern desktop OAuth flow with a local callback.

### Prepare your local machine
Create a virtual environment and install the required libraries:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib
```

Make sure this file is present in the same directory:

```text
oauth-credentials.json
```

### Script to generate `token.pickle`
Create `generate_gdrive_token.py` with:

```python
from google_auth_oauthlib.flow import InstalledAppFlow
import pickle

SCOPES = ["https://www.googleapis.com/auth/drive.file"]

flow = InstalledAppFlow.from_client_secrets_file(
    "oauth-credentials.json",
    SCOPES,
)
creds = flow.run_local_server(port=0)

with open("token.pickle", "wb") as f:
    pickle.dump(creds, f)

print("Done: token.pickle created")
```

Run it:

```bash
python3 generate_gdrive_token.py
```

### What will happen
1. Your browser opens
2. Google asks you to sign in
3. You approve access
4. The script writes:

```text
token.pickle
```

### What this token is
It is the user OAuth token the bot will use to upload backup files into your Google Drive.

---

<a id="copy-files-to-server"></a>
## 9) Step 5. Copy the files to the server

After you have both `oauth-credentials.json` and `token.pickle`, copy them into the project.

### Example with `scp`

```bash
scp oauth-credentials.json user@your-server:~/server-bot/
scp token.pickle user@your-server:~/server-bot/
```

### Set secure permissions
On the server, run:

```bash
chmod 600 ~/server-bot/oauth-credentials.json ~/server-bot/token.pickle
```

---

<a id="google-drive-folder-id"></a>
## 10) Step 6. Get `google_drive_folder_id`

### What it is
This is the ID of the Google Drive folder where the bot should upload archives.

### How to create the folder
1. Open [Google Drive](https://drive.google.com/)
2. Create a dedicated folder, for example:

```text
server-bot-backups
```

3. Open that folder in the browser

### Where to find the ID
The URL looks like this:

```text
https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz123456
```

Everything after `/folders/` is your folder ID:

```text
1AbCdEfGhIjKlMnOpQrStUvWxYz123456
```

---

<a id="save-folder-id"></a>
## 11) Step 7. Save `google_drive_folder_id` in the bot

In the current build, the bot already knows how to **show Google Drive status** and **upload an archive** once the folder is configured.  
If your menu does not yet expose a direct input button for the folder ID, the safest method is to write it into SQLite manually.

### Command to save the folder ID
Run this on the server:

```bash
sqlite3 ~/server-bot/vps_data.db \
"INSERT INTO settings(key, value) VALUES('google_drive_folder_id', 'YOUR_FOLDER_ID')
 ON CONFLICT(key) DO UPDATE SET value=excluded.value;"
```

Replace `YOUR_FOLDER_ID` with the real value.

Example:

```bash
sqlite3 ~/server-bot/vps_data.db \
"INSERT INTO settings(key, value) VALUES('google_drive_folder_id', '1AbCdEfGhIjKlMnOpQrStUvWxYz123456')
 ON CONFLICT(key) DO UPDATE SET value=excluded.value;"
```

### Verify it
Check that it was stored:

```bash
sqlite3 ~/server-bot/vps_data.db \
"SELECT key, value FROM settings WHERE key='google_drive_folder_id';"
```

---

<a id="restart-service"></a>
## 12) Restart the service

After placing the OAuth files and saving the folder ID, restart the bot:

```bash
sudo systemctl restart server-bot
```

You can verify the state with:

```bash
sudo systemctl status server-bot
```

---

<a id="verification"></a>
## 13) Verification

### Files that should exist on the server

```text
~/server-bot/oauth-credentials.json
~/server-bot/token.pickle
~/server-bot/vps_data.db
```

### What to check in the bot
Open:

**Backup → Google Drive Settings**

It should show these files as present:

- `oauth-credentials.json`
- `token.pickle`
- `vps_data.db`

### Test workflow
1. Open `/backup`
2. Choose **Basic backup**
3. Confirm
4. Wait for the archive creation message
5. Check whether the archive appears inside the chosen Google Drive folder

---

<a id="common-errors"></a>
## 14) Common errors

### The bot runs, but refuses to answer you
Usually one of these is wrong:

- `ADMIN_ID` is incorrect
- you are not messaging the bot in a **private chat**

### `oauth-credentials.json not found`
The file is in the wrong location.  
It must be in the project root.

### `token.pickle` is missing
Google OAuth was not completed yet, or the token file was not copied to the server.

### Google OAuth through `auth_manual.py` does not work
That is expected with the old OOB flow.  
Use the **recommended local-browser flow with `InstalledAppFlow.run_local_server()`** instead.

### Backups are created locally but not uploaded to Drive
Check these points in order:

1. `oauth-credentials.json` exists
2. `token.pickle` exists
3. `google_drive_folder_id` is stored
4. the token belongs to the expected Google account
5. the service was restarted after setup

---

## Useful official references

- [Telegram: From BotFather to “Hello World”](https://core.telegram.org/bots/tutorial)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Google Drive API Python Quickstart](https://developers.google.com/workspace/drive/api/quickstart/python)
- [Google OAuth OOB Migration Guide](https://developers.google.com/identity/protocols/oauth2/resources/oob-migration)

---

## Short checklist

### Telegram
- [ ] message `@BotFather`
- [ ] run `/newbot`
- [ ] get `BOT_TOKEN`
- [ ] send any message to your bot
- [ ] use `getUpdates` to extract `ADMIN_ID`

### Google Drive
- [ ] create a Google Cloud project
- [ ] enable Google Drive API
- [ ] create an OAuth Client of type **Desktop app**
- [ ] download and rename the file to `oauth-credentials.json`
- [ ] generate `token.pickle` on a local machine
- [ ] copy both files to the server
- [ ] get the Google Drive folder ID
- [ ] save `google_drive_folder_id`
- [ ] restart `server-bot`
- [ ] run a test backup
