# VetoC22 🛡️

> A privacy toolkit for Canadians — a guided Windows wizard that sets up a fully self-hosted WireGuard VPN on a private server, with one-click PowerShell deployment and no technical experience required.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4?logo=windows)
![Protocol](https://img.shields.io/badge/protocol-WireGuard-88171A?logo=wireguard)
![License](https://img.shields.io/badge/license-MIT-green)
![No logs](https://img.shields.io/badge/logs-zero-brightgreen)
![Five Eyes](https://img.shields.io/badge/hosting-outside%20Five%20Eyes-important)

---

## Table of Contents

- [Why VetoC22 Exists](#why-vetoc22-exists)
- [How It Works](#how-it-works)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Setup Paths in Detail](#setup-paths-in-detail)
  - [Path A — Self-Hosted WireGuard (Recommended)](#path-a--self-hosted-wireguard-recommended)
    - [Step 1 — Choose and Sign Up for a VPS Provider](#step-1--choose-and-sign-up-for-a-vps-provider)
    - [Step 2 — Enter Your Server Details](#step-2--enter-your-server-details)
    - [Step 3 — Download and Run the Setup Script](#step-3--download-and-run-the-setup-script)
    - [Step 4 — Import and Connect in WireGuard](#step-4--import-and-connect-in-wireguard)
  - [Path B — Managed VPN Backup](#path-b--managed-vpn-backup)
    - [Mullvad VPN](#mullvad-vpn)
    - [Proton VPN (Free Tier Available)](#proton-vpn-free-tier-available)
- [VPS Provider Comparison](#vps-provider-comparison)
- [The PowerShell Setup Script Explained](#the-powershell-setup-script-explained)
- [Security Architecture](#security-architecture)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)
- [Disclaimer](#disclaimer)

---

## Why VetoC22 Exists

Bill C-22 — also known as the **Lawful Access Act** — grants Canadian government agencies expanded powers to compel internet service providers and tech companies to retain user data and provide access to it without meaningful oversight. Privacy advocates, legal experts, and cybersecurity researchers have raised serious concerns that this legislation:

- Mandates data retention that creates mass surveillance infrastructure
- Pressures service providers to weaken encryption or introduce systemic vulnerabilities
- Creates production-order mechanisms that can be used to obtain browsing history from commercial VPN providers operating in Canada or with Canadian users
- Undermines Charter rights under Section 8 (unreasonable search and seizure)

**VetoC22 is a practical response.** Rather than relying on a commercial VPN provider that can be served a production order, this project helps you set up your own private VPN server hosted outside Canada and outside the Five Eyes intelligence alliance. When you control the server and it keeps no logs, there is nothing to hand over.

> **This tool does not facilitate illegal activity.** Using a VPN is legal in Canada. Protecting your private communications and browsing data from warrantless collection is a legitimate exercise of your Charter rights.

---

## How It Works

VetoC22 is a **browser-based guided wizard** paired with an auto-generated **PowerShell deployment script**. Here is the full picture:

```
[You open the wizard]
       │
       ▼
[Pick your path: Self-Hosted / Already have VPS / Managed VPN]
       │
       ▼
[Choose a VPS provider — wizard shows step-by-step signup guide]
       │
       ▼
[Enter your server IP, username, and password]
       │
       ▼
[Download setup-vpn.ps1 — generated locally, nothing sent anywhere]
       │
       ▼
[Right-click setup-vpn.ps1 → Run with PowerShell]
       │
       ├── SSH into your server
       ├── Downloads and runs the angristan/wireguard-install script
       ├── WireGuard is installed and configured on the server
       ├── A client config file is generated on the server
       └── SCP copies the .conf file to your Windows Desktop
               │
               ▼
       [You install the WireGuard Windows app]
               │
               ▼
       [Import the .conf file → Click Activate → Done]
```

Your traffic now routes through a server **you own**, hosted in a jurisdiction with strong privacy protections, with **zero logs recorded**.

---

## Features

- **Guided wizard** — step-by-step UI with expandable "Where do I find this?" help panels for every field
- **Three VPS providers supported** — BuyVM (Luxembourg), Njalla (Sweden/Nevis), and 1984 Hosting (Iceland), each with specific signup walkthrough
- **Two managed VPN options** — Mullvad and Proton VPN for users who want a simpler backup
- **Auto-generated PowerShell script** — no manual SSH commands, no copy-pasting; the script handles everything
- **Zero data collection** — the wizard runs entirely in your browser; no form data is transmitted anywhere
- **WireGuard protocol** — under 5,000 lines of audited code, no room for hidden backdoors
- **Windows-native** — uses SSH and SCP tools built into Windows 10/11, no additional software needed to run the script
- **Plain-language explanations** — every technical term is explained in context

---

## Prerequisites

Before you begin, confirm the following:

### On your Windows PC

| Requirement | How to check | How to fix if missing |
|---|---|---|
| Windows 10 or 11 | Start → Settings → System → About | Upgrade Windows |
| OpenSSH Client installed | Open PowerShell and type `ssh` — if it responds, you have it | Settings → System → Optional Features → Add OpenSSH Client |
| PowerShell execution policy | Open PowerShell as Administrator, run `Get-ExecutionPolicy` | If it says `Restricted`, run `Set-ExecutionPolicy RemoteSigned` |

### What you will need to obtain

| Item | Where to get it | Notes |
|---|---|---|
| A VPS (Virtual Private Server) | BuyVM, Njalla, or 1984 Hosting — see [provider guide](#vps-provider-comparison) | ~$3.50–$5/month |
| Server IP address | Your VPS provider's dashboard after creating the server | Looks like `198.51.100.42` |
| Server root password | Set during VPS creation, or emailed by your provider | Not your account login password |

### What you do NOT need

- Linux knowledge
- Command-line experience
- An existing VPN subscription
- Any software beyond what Windows already includes

---

## Quick Start

1. **Open the wizard** — load `index.html` in this repository in any browser, or visit the GitHub Pages link at the top of this page

2. **Choose your path** — for maximum privacy, pick **Self-Hosted VPN**

3. **Pick a provider** — follow the built-in signup guide for BuyVM, Njalla, or 1984 Hosting

4. **Enter your server details** — IP address, username (`root`), and root password

5. **Download `setup-vpn.ps1`** — click the download button in the wizard

6. **Run the script** — right-click `setup-vpn.ps1` → **Run with PowerShell**, enter your password when prompted

7. **Install WireGuard** — the script opens the download automatically; install it

8. **Connect** — open WireGuard → Import tunnel → select `vpn-[yourname].conf` from your Desktop → Activate

---

## Setup Paths in Detail

### Path A — Self-Hosted WireGuard (Recommended)

This path gives you the highest level of privacy. You rent a server, install WireGuard on it, and route your traffic through it. No company has access to your traffic logs because no logs are created.

---

#### Step 1 — Choose and Sign Up for a VPS Provider

A VPS (Virtual Private Server) is a small rented computer that runs 24/7 in a data center. You will install WireGuard on it. The providers below are chosen specifically because they:

- Are located outside Canada and outside the Five Eyes intelligence alliance
- Have strong privacy policies and minimal data retention
- Accept anonymous or cryptocurrency payment

See the full [VPS Provider Comparison](#vps-provider-comparison) table for pricing and details. The wizard includes step-by-step signup instructions for each provider.

> **Important:** After ordering your server, wait for its status to show **Active** (usually 1–5 minutes) before continuing. The server needs to fully boot before you can connect to it.

---

#### Step 2 — Enter Your Server Details

Once your server is active, you need three pieces of information. All three are found in your VPS provider's dashboard:

**Server IP address**
- This is a set of four numbers separated by dots, e.g. `198.51.100.42`
- Found on your server's overview/detail page in the provider dashboard
- May also appear in the welcome email your provider sent after signup

**Username**
- Almost always `root` for a freshly created VPS
- All three recommended providers (BuyVM, Njalla, 1984 Hosting) use `root` by default
- Leave this field as `root` unless your provider explicitly told you otherwise

**Root password**
- This is the password you set **during server creation** — not your VPS account login password
- For BuyVM and Njalla: you set this during checkout
- For 1984 Hosting: it is emailed to you after the server is provisioned
- If you cannot find it, most providers allow you to reset it from their dashboard

**VPN nickname**
- A short label for your config file, e.g. `home`, `canada`, `private`
- Letters and numbers only, no spaces
- You will be asked to type this exact name again during the WireGuard server setup — they must match

> **Security note:** Your password is used only to generate the script on your local machine. It is embedded in the script file itself and never transmitted to any server other than your own VPS via standard SSH.

---

#### Step 3 — Download and Run the Setup Script

Click **Download setup-vpn.ps1** in the wizard. The file will appear in your Downloads folder.

**To run it:**

1. Open your **Downloads** folder
2. **Right-click** `setup-vpn.ps1`
3. Select **Run with PowerShell**
4. If Windows Defender SmartScreen appears, click **More info → Run anyway** (the script is generated locally and contains no malicious code)

**What happens when the script runs:**

```
[1/3] Connecting to server...
      → SSH into your VPS
      → Downloads the WireGuard install script from github.com/angristan
      → Runs the installer interactively

      During this step the installer will ask you:
        - IPv4 or IPv6? → press Enter to accept default
        - Port? → press Enter to accept default (51820)
        - DNS? → press Enter (uses Cloudflare 1.1.1.1 by default, or choose your preference)
        - Client name? → TYPE YOUR NICKNAME EXACTLY (e.g. myvpn)
        - Press Enter to generate

[2/3] Downloading config...
      → SCP copies your .conf file from the server to your Desktop
      → File will be named vpn-[yournickname].conf

[3/3] Opening WireGuard installer...
      → Downloads WireGuard for Windows automatically
```

**Password prompts:** You will be asked to enter your server password **twice** — once for the SSH connection and once for the SCP file transfer. When you type the password, the cursor will not move. This is normal behaviour for security in PowerShell/SSH — just type it and press Enter.

**If the script is blocked by PowerShell's execution policy:**

Open PowerShell as Administrator (right-click the Start button → Windows PowerShell (Admin)) and run:

```powershell
Set-ExecutionPolicy RemoteSigned
```

Type `Y` and press Enter, then try running the script again.

---

#### Step 4 — Import and Connect in WireGuard

1. **Install WireGuard** — the script opens the official installer from `wireguard.com`. Run it and complete the installation.

2. **Open WireGuard** from your Start menu

3. Click **Import tunnel(s) from file**

4. Navigate to your Desktop and select `vpn-[yournickname].conf`

5. Click **Activate**

Your VPN is now active. All traffic from your Windows PC is routed through your private server.

**Recommended settings after connecting:**

- Check **Launch WireGuard on startup** in the WireGuard app so it is always available
- Check **Automatically connect to this tunnel on launch** so you are protected on every boot
- Verify your connection is working by visiting [ipleak.net](https://ipleak.net) — your IP should show your server's location, not your actual location

---

### Path B — Managed VPN Backup

Managed VPNs are simpler to set up — just install an app — but they involve trusting a third-party company. Both options below have independently verified no-log policies and are based outside the Five Eyes alliance. Use these as a backup while your self-hosted setup is running.

---

#### Mullvad VPN

**Why Mullvad:**
- Based in Sweden — outside Five Eyes
- Does **not require an email address** to sign up — you receive an account number only
- Accepts cash sent by mail, Bitcoin, and Monero — maximum payment anonymity
- Open-source client, independently audited
- Flat rate of €5/month with no free tier

**Setup on Windows:**

1. Go to [mullvad.net](https://mullvad.net) and click **Get started**
2. Mullvad generates an **account number** (a 16-digit code) — this is your only credential. Write it down somewhere safe.
3. Add time to your account using your preferred payment method (credit card, PayPal, Bitcoin, Monero, or cash)
4. Download the **Mullvad app for Windows** from the same page
5. Install and open it. Enter your account number when prompted.
6. Click **Connect** — Mullvad auto-selects the fastest server
7. For auto-start: go to **Settings → App → Launch app on startup** and enable **Auto-connect**

> **Privacy tip:** Paying with Monero and using no email gives you an account that cannot be linked to your identity in any way — even if Mullvad were compelled to disclose account information, there would be nothing identifying to disclose.

---

#### Proton VPN (Free Tier Available)

**Why Proton VPN:**
- Based in Switzerland — outside Five Eyes and with some of the world's strongest privacy laws
- Free tier available with **no data cap** — rare for a free VPN
- Open-source client, independently audited, court-verified no-log policy
- Free tier: 3 server locations (Netherlands, Japan, US), no speed throttling
- Paid tier: €4–8/month, 60+ countries, higher speeds

**Setup on Windows:**

1. Go to [protonvpn.com](https://protonvpn.com) and click **Get Proton VPN Free**
2. Create an account (you can use a ProtonMail address for additional privacy)
3. Download the **Proton VPN app for Windows**
4. Install and open it. Log in with your account.
5. Click **Quick Connect** — it picks the best available free server automatically
6. For auto-start: go to **Settings → General** → enable **Launch on Windows startup** and **Auto-connect**

---

## VPS Provider Comparison

| Provider | Location | Price | Anonymous Payment | Privacy Focus | Ease of Setup |
|---|---|---|---|---|---|
| [BuyVM / Frantech](https://buyvm.net) | 🇱🇺 Luxembourg | $3.50/mo | Bitcoin, Litecoin | High | ⭐⭐⭐⭐⭐ Easiest |
| [1984 Hosting](https://1984.hosting) | 🇮🇸 Iceland | ~$5/mo | PayPal, crypto | Very High | ⭐⭐⭐⭐ Easy |
| [Njalla](https://njal.la) | 🇸🇽 Sweden / Nevis | ~$15/mo | Bitcoin, Monero, cash | Maximum | ⭐⭐⭐ Moderate |

**Why these three specifically:**

- **Luxembourg** (BuyVM): EU data protection laws apply, no mass surveillance mandate, outside Five Eyes
- **Iceland** (1984 Hosting): Constitutional protection for privacy, no mass surveillance legislation, extremely privacy-friendly legal environment
- **Sweden / Nevis** (Njalla): Njalla is structured so that even they do not know who owns the servers they provision — maximum legal separation between you and your infrastructure

**Why not a Canadian or US provider:**

A VPS hosted in Canada could be subject to Bill C-22 production orders. A US provider falls under Five Eyes data-sharing agreements. The providers above are specifically chosen to sit outside both of these legal frameworks.

---

## The PowerShell Setup Script Explained

The wizard generates a `setup-vpn.ps1` script customised with your server details. Here is exactly what it does, line by line:

```powershell
# 1. Validates that SSH is installed on your Windows PC
if (-not (Get-Command ssh -ErrorAction SilentlyContinue)) { ... }

# 2. SSH into your server and runs three commands:
ssh user@your-ip @"
  curl -O https://raw.githubusercontent.com/angristan/wireguard-install/master/wireguard-install.sh
  # Downloads the WireGuard installer script from the angristan/wireguard-install GitHub repo
  # This is an open-source, widely audited script with 10,000+ GitHub stars

  chmod +x wireguard-install.sh
  # Makes the script executable

  bash wireguard-install.sh
  # Runs the installer — you answer a few prompts, then WireGuard is installed
"@

# 3. SCP copies your .conf file from the server to your Desktop
scp user@your-ip:/root/wg0-client-[name].conf $env:USERPROFILE\Desktop\vpn-[name].conf

# 4. Opens the WireGuard Windows installer download
Start-Process "https://download.wireguard.com/windows-client/wireguard-installer.exe"
```

**Why the angristan script?**

The [angristan/wireguard-install](https://github.com/angristan/wireguard-install) script is one of the most widely used and audited WireGuard setup scripts available. It:

- Installs WireGuard natively in the Linux kernel (not as a userspace application)
- Configures firewall rules automatically
- Generates cryptographically secure keys for your client
- Does **not** configure any logging — WireGuard by design does not log traffic

**Why WireGuard specifically?**

WireGuard is a modern VPN protocol with a codebase under 5,000 lines. For comparison, OpenVPN has over 100,000 lines of code. A smaller codebase means:

- Easier for independent cryptographers to audit
- Fewer places for vulnerabilities or hidden backdoors to exist
- Faster performance (runs in the Linux kernel, not userspace)
- Proven cryptography: Curve25519, ChaCha20, Poly1305, BLAKE2s

---

## Security Architecture

Understanding the security model helps you make informed decisions:

```
Your Windows PC
      │
      │ Encrypted WireGuard tunnel (ChaCha20-Poly1305)
      │ Your ISP sees: encrypted packets to your VPS IP
      │ Your ISP cannot see: destinations, content, DNS queries
      ▼
Your VPS (Luxembourg / Iceland / Sweden)
      │
      │ Normal HTTPS/HTTP traffic
      │ The websites you visit see: your VPS IP, not your home IP
      ▼
The internet
```

**What this protects against:**

- Your ISP logging your browsing history and being compelled to share it under C-22
- DNS leaks (WireGuard routes all DNS through your server)
- IP-based tracking and geolocation
- Network-level surveillance on public Wi-Fi

**What this does NOT protect against:**

- A compromised browser or malware on your Windows PC — a VPN does not protect against device-level compromise
- Websites that track you via cookies, browser fingerprinting, or account logins
- Your VPS provider seeing your traffic metadata (they see that you have a server, but not your browsing history if you configure no logs)
- Targeted surveillance with physical access to your hardware

**For communications security**, pair this VPN with:

- [Signal](https://signal.org) for messages and calls (end-to-end encrypted, open source)
- [ProtonMail](https://proton.me/mail) for email
- [Firefox](https://firefox.com) with uBlock Origin and Privacy Badger for browsing

---

## Troubleshooting

### PowerShell says "running scripts is disabled on this system"

Open PowerShell as Administrator and run:

```powershell
Set-ExecutionPolicy RemoteSigned
```

Type `Y` and press Enter. Then try running the script again.

---

### SSH says "connection refused" or "connection timed out"

Your server may not have finished booting. Wait 2–5 minutes and try again. If it still fails:

1. Log into your VPS provider's dashboard
2. Confirm the server status shows **Active** or **Running**
3. Check that the IP address you entered is correct — copy it directly from the dashboard, do not type it manually
4. Some providers require you to open port 22 (SSH) in a firewall panel — check your provider's dashboard for a firewall or security group setting

---

### SSH asks "are you sure you want to continue connecting?" and shows a fingerprint

Type `yes` and press Enter. This is normal the first time you connect to a new server. The script includes `-o StrictHostKeyChecking=no` to skip this automatically, but if you see it, it is safe to confirm.

---

### The script finishes but the .conf file is not on my Desktop

This means the client name you entered during WireGuard setup on the server did not match the nickname you entered in the wizard. To recover the file, open PowerShell and run:

```powershell
scp root@YOUR_SERVER_IP:/root/wg0-client-*.conf $env:USERPROFILE\Desktop\
```

Replace `YOUR_SERVER_IP` with your actual server IP. This grabs any client config file regardless of name.

---

### WireGuard says "handshake did not complete"

1. Make sure WireGuard is actually running on your server. SSH in and run:

```bash
sudo systemctl status wg-quick@wg0
```

If it is not running, start it with:

```bash
sudo systemctl start wg-quick@wg0
sudo systemctl enable wg-quick@wg0
```

2. Check that your VPS firewall allows UDP on port 51820 (or whatever port you chose during setup). In your VPS provider's dashboard, look for a firewall or networking panel and add a rule for UDP 51820.

---

### My IP address did not change after connecting

1. Visit [ipleak.net](https://ipleak.net) and check both the IP address and DNS sections
2. Make sure the WireGuard tunnel is activated (the toggle in the WireGuard app should be green)
3. Try deactivating and reactivating the tunnel
4. If DNS still shows your ISP, the .conf file may need a DNS entry — SSH into your server and check `/etc/wireguard/wg0.conf` contains a valid `DNS =` line

---

### I forgot my server root password

Most VPS providers let you reset the root password from their dashboard without needing to know the current one. Look for a **Reset Password**, **Rescue Mode**, or **Console Access** option in your provider's control panel.

---

## FAQ

**Is using a VPN legal in Canada?**

Yes. Using a VPN for privacy is entirely legal in Canada. VetoC22 does not facilitate any illegal activity — it helps you exercise your legal right to private communications.

---

**Can the Canadian government still access my traffic if I use this?**

Your traffic is encrypted between your Windows PC and your VPS. Your ISP only sees encrypted packets going to your VPS IP address. They cannot see your browsing destinations or content. However, if your VPS provider (located in Luxembourg, Iceland, or Sweden) were somehow compelled by a foreign authority, they would find no browsing logs because none are created. WireGuard does not log traffic by default, and the setup script does not configure any logging.

---

**What happens if my VPS goes down?**

Your internet connection will continue to work, but without VPN protection. This is why having Mullvad or Proton VPN as a backup is recommended — you can switch to it while your server is being restored.

---

**Can I use this on my phone too?**

Yes. After running the setup script, SSH into your server and run the WireGuard installer script again to add a second client:

```bash
bash wireguard-install.sh
```

When it asks what you want to do, choose **Add a new client**. Give it a name (e.g. `phone`). The script will display a QR code. Install the WireGuard app on your phone (available on iOS and Android) and scan the QR code.

---

**How do I add more devices?**

Run the installer script on your server again for each new device and give each one a unique name. Repeat the wizard's script-download and import steps for each.

---

**Will this slow down my internet?**

WireGuard is the fastest VPN protocol available — typically 10–20% overhead at most. For most users on a consumer internet connection, the speed difference is not noticeable. The physical distance between you and your VPS has more impact on latency than the VPN protocol itself.

---

**Is my server password stored anywhere?**

Your password is included in the generated `setup-vpn.ps1` file on your computer. After running the script successfully, you should delete `setup-vpn.ps1` or remove the password line from it. For better long-term security, consider setting up SSH key authentication on your server and removing password-based SSH access.

---

**What is the difference between self-hosted and Mullvad/Proton?**

| | Self-Hosted | Mullvad / Proton |
|---|---|---|
| Who controls the server | You | The VPN company |
| Monthly cost | ~$3.50–$5 | €5 / Free–€8 |
| Who could be subpoenaed | Your VPS host (no logs exist) | The VPN company (no logs kept per policy) |
| Setup complexity | Medium (this wizard handles it) | Very easy (install an app) |
| Privacy ceiling | Maximum | High |

---

## Contributing

Contributions are welcome. If you want to improve the wizard, add providers, fix the PowerShell script, or translate the README, please open a pull request.

**Areas that need help:**

- macOS and Linux versions of the setup wizard (the server-side script is identical; only the client connection steps differ)
- Additional privacy-focused VPS providers
- SSH key authentication support in the wizard (currently only password auth is supported)
- Automated verification step that confirms the VPN is working after setup

**To contribute:**

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/your-feature-name`)
3. Commit your changes (`git commit -m 'Add: description of change'`)
4. Push to your fork (`git push origin feature/your-feature-name`)
5. Open a Pull Request against `main`

Please keep pull requests focused on a single change. Large refactors should be discussed in an issue first.

---

## License

MIT License — see `LICENSE` for full text. You are free to use, modify, and distribute this project.

---

## Disclaimer

VetoC22 is an independent privacy tool. It is not affiliated with, endorsed by, or connected to any VPS provider, VPN company, or political organization. The project does not collect any user data — the wizard runs entirely in your browser and generates all files locally.

Using a VPN does not make you anonymous. It reduces your exposure to network-level surveillance and ISP data collection, but it is one layer of a broader privacy practice. For sensitive communications, use end-to-end encrypted tools (Signal, ProtonMail) in addition to a VPN.

The legal information in this README is provided for context only and does not constitute legal advice.

---

*Built in response to Bill C-22 — because privacy is not a crime.*
