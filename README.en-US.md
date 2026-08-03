# 🕒 RenewHelper - Sequence Guardian (Service Lifecycle Manager)

[English](./README_EN.md) | **Chinese**

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-orange?logo=cloudflare)
![Vue.js](https://img.shields.io/badge/Frontend-Vue3%20%2B%20ElementPlus-42b883?logo=vue.js)
![License](https://img.shields.io/badge/License-MIT-blue)

**RenewHelper - Sequence Guardian** is a full-stack service lifecycle reminder and management tool based on **Cloudflare Workers**. It is designed for managing periodic subscriptions, domain renewals, server expirations, and other similar scenarios. No server required, zero-cost hosting, featuring a beautiful mecha-style (Mecha-style) UI, powerful lunar/gregorian calendar calculation engine, multi-channel notification push capabilities, and iCal calendar synchronization. **v1.3.5+ now supports both Worker-based deployment and Docker-based deployment.**

<div align="center">
  <img src="./assets/mainUI_lightCN_shot.png" alt="RenewHelper UI Preview" width="800">
  <img src="./assets/mainUI_darkEN_shot.png" alt="RenewHelper UI Preview" width="800">
</div>

## ✨ Core Features

- **⚡️ Serverless Architecture**: Fully running on Cloudflare Workers, utilizing KV storage for data, no need to purchase a VPS, free tier usually sufficient for personal use. v1.3.5+ now supports single-machine Docker deployment.
- **📅 Intelligent Cycle Management**:
  - Supports both **Gregorian** and **Lunar** cycle calculations. Built-in high-precision lunar algorithm (1900-2100), supports Gregorian cycles (e.g., monthly/yearly subscriptions) and lunar cycles (e.g., birthdays, traditional festivals).
  - Supports automatic calculation by day, month, and year cycles.
  - Provides two modes: "Circular Subscription" and "Expiration Reset".
- **🔔 Multi-channel Notifications**:
  - Built-in support for **Telegram, Bark, PushPlus, NotifyX, Resend (Email), Webhook**.
  - Supports custom advance reminder days and daily push times.
- **🤖 Automated Management**:
  - **Auto-renewal**: Automatically updates the next reminder time upon expiration.
  - **Auto-disable**: Automatically marks services as disabled if they expire and are not handled for too long.
  - **Cron Trigger**: Supports daily scheduled checks via Cloudflare Cron Triggers.
- **📆 ICS Calendar Subscription**: Provides standard `.ics` subscription links, perfectly integrating with iOS Calendar, Google Calendar, or Outlook, supporting accurate reminders based on time zones and synchronizing to your mobile calendars.
- **🛡️ Secure and Reliable**:
  - JWT identity verification, supports high-strength key auto-generation.
  - Hybrid rate limiting strategy (memory + KV), preventing brute-force attacks.
  - Data stored only in your private Cloudflare KV.
  - Double confirmation for sensitive operations (delete, reset).
- **🎨 Modern UI**:
  - Single-file frontend built with Vue 3 + Element Plus.
  - Supports dark/light mode toggle.
  - Responsive design, perfectly adapted for both mobile and desktop.
  - Bilingual interface (Chinese and English).
  - Supports data import/export backup.

---

## 🚀 Deployment Guide

### Method 1: One-Click Auto Deployment (Recommended)

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/ieax/renewhelper)

1.  Click the button above.
2.  Authorize Cloudflare to access your GitHub account (for forking the repository).
3.  Follow the prompts to complete deployment. Cloudflare will automatically create a Worker and KV namespace for you.
4.  **Important**: After deployment, go to Cloudflare Dashboard -> Workers & Pages -> Your project -> **Settings** -> **Variables**.
    - Add environment variable: `AUTH_PASSWORD`, set the value to the login password you want (default is `admin`).
    - Bind KV namespace: Ensure the variable name is `RENEW_KV` (cannot be changed!!).

### Method 2: Web-based Manual Deployment (Recommended for beginners)

If you don't have GitHub, you can deploy directly through the Cloudflare web backend.

#### Step 1: Create KV Bucket

1.  Log in to [Cloudflare Dashboard](https://dash.cloudflare.com/).
2.  Click **Workers & Pages** -> **KV** in the left menu.
3.  Click **Create a namespace**.
4.  Enter the name: `RENEW_KV` or any arbitrary name (uppercase recommended for identification), click **Add**.

#### Step 2: Create Worker Service

1.  Return to **Workers & Pages** -> **Overview** page.
2.  Click **Create application** -> **Create Worker**.
3.  Give the Worker a name, e.g., `renewhelper`, click **Deploy**.
4.  After deployment succeeds, click **Edit code** to enter the code editor.

#### Step 3: Paste Code

1.  In the file list on the left side of the code editor, select `worker.js`.
2.  **Select all and delete** all the default code inside it.
3.  Copy and paste the complete code provided by this project into `worker.js`.
4.  Click the **Deploy** button in the top right corner to save the code.

#### Step 4: Bind KV Database (Critical)

1.  Click the arrow in the top left to return to the Worker detail page (or click the Worker name at the top).
2.  Click **Settings** (Settings) -> **Variables** (Variables).
3.  Scroll down to find **KV Namespace Bindings** (KV Namespace Bindings).
4.  Click **Add binding**:
    - **Variable name (Variable name)**: Must be filled with `RENEW_KV` (cannot be changed!!).
    - **KV Namespace (Namespace)**: Select the storage bucket you created in the first step from the dropdown.
5.  Click **Save and deploy**.

#### Step 5: Set Login Password

1.  Still on the **Variables** page, scroll up to find **Environment Variables** (Environment Variables).
2.  Click **Add variable**:
    - **Variable name**: `AUTH_PASSWORD`
    - **Value**: Enter the login password you want to set (if not set, the default is `admin`).
3.  Click **Save and deploy**.

#### Step 6: Set Scheduled Tasks (Cron)

To enable the auto-renewal feature, **a cron trigger must be configured**.

1.  Click the **Triggers** (Triggers) tab at the top of the page.
2.  Scroll down to find **Cron Triggers**.
3.  Click **Add Cron Trigger**.
4.  **Cron schedule**: Accurately enter `0,30 * * * *` (representing UTC time for checks at every half hour, cannot be changed!!).
5.  Click **Add Trigger**.

### Method 3: GitHub Actions Deployment (Advanced Recommended)

This method is suitable for users who want **automatic synchronization of updates** and are concerned about **privacy security**. You don't need to authorize third-party applications, and all keys are stored in your own GitHub repository.

1.  **Fork the project**: Click the **Fork** button in the top right corner of this project to copy the repository to your GitHub account.
2.  **Prepare Cloudflare Keys**:
    - **Account ID**: Log in to Cloudflare Workers homepage to get it from the right side.
    - **API Token**: [My Profile](https://dash.cloudflare.com/profile/api-tokens) -> API Tokens -> Create Token -> Choose the **Edit Cloudflare Workers** template -> Generate and copy.
3.  **Create KV Database**:
    - Create a KV namespace in Cloudflare backend (e.g., `RENEW_KV`).
    - Copy the **ID** of this KV.

4.  **Configure GitHub Secrets**:
    - Enter your Forked repository -> **Settings** -> **Secrets and variables** -> **Actions**.
    - Click **New repository secret**, add 4 variables in turn:
        - `CF_API_TOKEN`: Fill in your API Token.
        - `CF_ACCOUNT_ID`: Fill in your Account ID.
        - `CF_KV_ID`: Fill in the KV ID you just copied (Actions will inject it automatically).
        - `AUTH_PASSWORD`: Fill in your login password (after setting, even if synchronizing code, your password setting will not be overwritten).

5.  **Enable and Deploy**:
    - Enter the **Actions** tab page, click the green button **I understand my workflows...** to enable.
    - Select **Deploy to Cloudflare Workers** on the left, click the green **Run workflow** button on the right to manually trigger the first deployment.
    - **Subsequent updates**: When the original author releases a new version, you only need to click Sync Fork on GitHub. Actions will automatically deploy the latest code (with new features) to your Worker, while preserving your password settings.

### Method 4: Docker Deployment

RenewHelper supports one-click private deployment via Docker. This solution uses Miniflare to simulate the Cloudflare Workers environment locally, combined with Node-cron to achieve stable scheduled tasks, ensuring that data is completely controlled by you.

#### Prerequisites

- Server must have Docker and Docker Compose installed.

#### Quick Start

1.  Create a folder on the VPS (e.g., `renewhelper`).
2.  Create a file named `docker-compose.yml` in the folder, fill in the following content:

```yaml
services:
  renew-helper:
    # Official image address
    image: ieax/renewhelper:latest
    container_name: renew-helper
    restart: unless-stopped
    ports:
      - "9787:9787" # Map the container's internal 9787 port to the host's 9787
    volumes:
      # Data persistence: mount the host's ./data directory into the container to prevent data loss on restart
      - ./data:/data
    environment:
      # --- Core Configuration ---
      
      # 1. Login password (Required)
      - AUTH_PASSWORD=your-access-password
      
      # 2. Scheduled task frequency (Critical configuration)
      # Recommended: Set to run every 30 minutes, do not modify!!
      # Syntax: "0,30 * * * *" means triggering at minute 0 and 30 of every hour.
      - CRON_SCHEDULE=0,30 * * * *
      
      # 3. Container timezone
      # Determines when Cron "wakes up" to execute checks, recommended to set to your region
      - TZ=Asia/Shanghai
```

3.  Start the service:

    ```bash
    docker compose up -d
    ```

4.  Open the browser and visit: `http://your-server-IP:9787`. For secure internet access to RenewHelper (e.g., `https://renew.example.com`), it is recommended to configure a reverse proxy.

---

<details>
<summary><strong>🔒 Advanced Configuration: Click to Expand Caddy Reverse Proxy Setup Guide</strong></summary>

#### 1\. Modify `docker-compose.yml`

Please modify your file according to the configuration below, adding the Caddy service.

```yaml
services:
  renew-helper:
    image: ieax/renewhelper:latest
    container_name: renew-helper
    restart: unless-stopped
    # Remove ports mapping, only expose the port to Caddy, more secure
    expose:
      - "9787"
    volumes:
      - ./data:/data
    environment:
      - AUTH_PASSWORD=admin
      - CRON_SCHEDULE=0,30 * * * *
      - TZ=Asia/Shanghai

  caddy:
    image: caddy:alpine
    container_name: caddy-proxy
    restart: unless-stopped
    ports:
      - "80:80"   # HTTP
      - "443:443" # HTTPS
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - renew-helper

volumes:
  caddy_data:
  caddy_config:
```

#### 2\. Create `Caddyfile`

Create a file named `Caddyfile` in the project root directory (note: no file extension):

```caddy
# Please replace this with the domain name you have resolved
your-domain.com {
    encode gzip
    # renew-helper is the docker service name, 9787 is the container's internal port
    reverse_proxy renew-helper:9787
}
```

#### 3\. Start the Service

```bash
docker compose up -d
```

> After startup, Caddy will automatically apply for an SSL certificate. You can safely access the service via `https://your-domain.com`.
</details>

#### ⚠️ Important Note: Timezone Setting

To ensure accurate notification times, please ensure the following two places are set consistently:

1.  **Docker Environment Variable (`TZ`)**: Determines when RenewHelper **wakes up** to execute checks.
2.  **Web End -> System Settings -> Preferred Timezone**: Determines what time RenewHelper **thinks it is** after waking up.

#### 💾 Data Backup and Migration

  * **Data Location**: All data (subscription list, system configuration, logs) is saved in the `./data` folder at the same level as the `docker-compose.yml` file.
  * **Backup**: Simply copy or compress the `./data` folder.
  * **Migration**: When deploying a new instance via Docker, place the backed up `./data` folder in the directory, start it, and the data will be automatically restored.

#### 🔄 Update Version

When the project releases a new version, execute the following commands to update:

```bash
# 1. Pull the latest image
docker compose pull

# 2. Recreate and restart containers
docker compose up -d
```

### 🎉 Deployment Complete!

---

## ⚙️ Settings and Configuration

After deployment, access your Worker domain name or your custom domain name (e.g., `https://renewhelper.your-name.workers.dev` or `https://renewhelper.your-domain.com`).

1.  **First login**: Unlock using the `AUTH_PASSWORD` you set (default `admin`).
2.  **System settings**: Click the **SETTINGS** button in the top right corner of the console.
    - **Timezone setting**: This is very important! Please select the timezone you are in (e.g., `Asia/Shanghai`), this determines the accuracy of reminders and calendars.
    - **Notification master switch**: Turn it on to configure specific push channels.

<div align="center">
  <img src="./assets/configUIhelp_darkCN_shot.png" alt="RenewHelper UI Preview" width="800">
</div>

### 📢 Push Channel Configuration Instructions

Fill in the following in "System Settings" -> "Notification Configuration":

| Channel              | Parameter Description                                                           | Getting/Configuration Method                                                                                                                                                                                                               |
| :------------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Telegram**         | **Token**: Bot token<br>**Chat ID**: Your user ID or group ID                 | 1. Use [@BotFather](https://t.me/BotFather) to create a bot and obtain the Token. Use `userinfobot` to get UserID.<br>2. Or browser access `https://api.telegram.org/bot<YourToken>/getUpdates` <br>3. Add your bot as a friend, and send any message to the bot.<br>4. Refresh the URL you opened above to get Chat ID. |
| **Bark** (iOS)       | **Server**: Server address<br>**Device Key**: Device key                       | 1. Download the Bark app from App Store.<br>2. Copy the server address and Key displayed inside the app.                                                                                                                                   |
| **PushPlus**         | **Token**: User token                                                        | 1. Access [PushPlus Official Website](https://www.pushplus.plus/).<br>2. Scan QR code to log in with WeChat and obtain the Token.                                                                                                                                                                    |
| **NotifyX**          | **API Key**: Key                                                             | 1. Access [NotifyX Official Website](https://www.notifyx.cn/). <br>2. Scan QR code to log in with WeChat and obtain the API Key.                                                                                                                                                                      |
| **Resend** (Email)   | **API Key**: Resend key<br>**From**: Sender address<br>**To**: Recipient address | 1. Register [Resend](https://resend.com/).<br>2. Bind domain and obtain API Key.<br>3. `From` must be an email address verified with your domain (e.g., `alert@yourdomain.com`). If you don't have a domain email, you can use `onboarding@resend.dev`, sending to the email address registered with resend.              |
| **Webhook**          | **URL**: POST address                                                        | Suitable for custom development. The system sends a POST request to this URL: `{ "title": "...", "content": "..." }`. [WEBHOOK Configuration Tutorial](./webhook_guide_zh.md)                                                                                                                            |

---

## 🛠 Usage Instructions

### Add Service

- **Name**: Name of the service (e.g., "Netflix 4K", "Google Voice - 8888").
- **Tags**: Used for classification (e.g., `Media`, `Server`, `Domain`, `PhoneNumber`), supports multiple selections.
- **Mode**:
  - 📅 **Circular Subscription**: Various items that expire after a fixed cycle (e.g., monthly subscription, yearly VPS renewal, etc.).
  - ⏳ **Expiration Reset**: Various items that require manual or automatic handling after expiration, with validity extended accordingly (e.g., eSIM charge extension for 180 days validity, signing in to extend service time, etc.).
- **Lunar Calendar Switch**: Enable to calculate cycles using the lunar calendar (suitable for lunar calendar birthdays, traditional festival reminders).
- **Automation Strategy**:
  - **Auto-renewal**: Automatically advances the next expiration date by one cycle after expiration.
  - **Auto-disable**: Automatically marks as disabled if expired for more than a specified number of days without processing.

<div align="center">
  <img src="./assets/AddUI_darkCN_shot.png" alt="RenewHelper UI Preview" width="600">
</div>

### View Logs

Click the **RUNNING LOG (LOGS)** button on the main interface to view all automated task history records, push results, and operation audits.

### ICS Calendar Subscription

Find the **Calendar Subscription** area in "System Settings".

1.  Copy the subscription link.
2.  **iOS**: Settings -> Mail -> Accounts -> Add Account -> Other -> Add subscribed calendar.
3.  **Google Calendar**: Add Calendar -> From URL or download file from subscription link and import.
4.  **Outlook**: File -> Add Calendar -> From WEB or download file from subscription link and import.
5.  **Phone native Calendar APP**: Add CalDAV service provider, add subscription link information for calendar synchronization, or download from subscription link and import in calendar software.
6.  **Note**: The link contains a security Token, please do not disclose. If leaked, click "Reset Token".

---

## ⚠️ Important Notes

1.  **Data Security**: All data is stored in your Cloudflare KV. It is recommended to manually export JSON backups on a regular basis.
2.  **Free Tier Limitations**: (Docker method is not subject to this limitation)
    - Cloudflare Workers free tier limits to 100,000 requests per day.
    - KV write limit is 1,000 times per day.

---

## 🤝 Contribution and Support

If you find bugs or have new feature suggestions, please submit Issues or Pull Requests.

### 💖 Donations (Donation)

If you find RenewHelper helpful, you're welcome to treat the author to a cup of coffee ☕️. Your support is the author's motivation for continuous updates!

**Cryptocurrency** - International Users

| Currency | Network (Network) | Address (Click to Copy) |
| :--- | :--- | :--- |
| **USDT** | **BSC (BEP20)** / Polygon / ETH | `0x0de4d19673cbdf954cfb83c0a48abb5ce8f6bf58` |

> ⚠️ Note: This address only supports EVM-compatible chains (Ethereum/Binance Chain/Polygon etc.), do not send TRC20 (TRON) assets!!

**Ai Fa Ding** - Mainland China Users

[![Ai Fa Ding](https://img.shields.io/badge/Ai Fa Ding-Afdian-946ce6?style=for-the-badge&logo=github&logoColor=white)](https://afdian.com/a/lostfree)

---

**License**: MIT
Copyright (c) 2025 LOSTFREE
