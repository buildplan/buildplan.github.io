---
layout: default
title: du_setup
nav_order: 3
parent: Home
last_modified_date: 2026-11-29T13:00:00+00:00
---

# Debian & Ubuntu Server Setup & Hardening Script

**Repository:** [buildplan/du_setup](https://github.com/buildplan/du_setup) | **Releases:** [Latest Release](https://github.com/buildplan/du_setup/releases/latest) | **Checksum:** [`du_setup.sh.sha256`](https://github.com/buildplan/du_setup/blob/main/du_setup.sh.sha256)

---

## Table of Contents

1. [Overview & Goals](#overview--goals)
2. [Compatibility & Requirements](#compatibility--requirements)
3. [Feature Summary](#feature-summary)
4. [Installation & Usage](#installation--usage)
5. [Unattended Automation (Config and Quiet Mode)](#unattended-automation-config-and-quiet-mode)
6. [Detailed Feature Explanations](#detailed-feature-explanations)
7. [End-to-End Interactive Walkthrough](#end-to-end-interactive-walkthrough)
8. [Security Architecture & Defense in Depth](#security-architecture--defense-in-depth)
9. [Logging, Reports & Backups](#logging-reports--backups)
10. [Post-Installation Verification](#post-installation-verification)
11. [Advanced Configuration](#advanced-configuration)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Best Practices](#best-practices)
14. [FAQ](#faq)
15. [Additional Resources](#additional-resources)

---

## Overview & Goals

`du_setup.sh` automates the initial provisioning and security hardening of fresh Debian and Ubuntu servers. It is built around **idempotence**, **lockout prevention**, and **audit-ready logging**, taking a clean VPS, VM, or bare-metal host to a hardened production baseline in minutes.

It handles non-root admin user provisioning, SSH hardening (with optional TOTP 2FA and automatic rollback), UFW firewalling (including optional Docker `DOCKER-USER` protection), selectable intrusion prevention (**Fail2Ban** with native `nftables` or **CrowdSec**), encrypted DNS-over-TLS (`systemd-resolved`), kernel hardening (`sysctl`), NTP time synchronization (`chrony`), optional **Docker Engine** (+ `skopeo` & `dtop`), **Tailscale** and/or **NetBird** mesh VPNs, automated **rsync-over-SSH** backups, swap tuning, **Lynis** / **debsecan** auditing, and cloud provider package/user cleanup.

It runs interactively by default and also supports safe, repeatable unattended provisioning via `--config <file>` + `--quiet` using the repository's [`du_setup.env.example`](https://github.com/buildplan/du_setup/blob/main/du_setup.env.example) template.

### Core Principles

- **Idempotent**: Re-running the script safely detects existing users, keys, firewall rules, `sysctl` configs, and services without clobbering working setups.
- **Lockout-Resistant**: Pre-flight validation in `--quiet` mode, OpenSSH `StrictModes` + `sshd -T -C` verification, mandatory interactive SSH test gates, and automatic SSH/2FA rollback routines prevent accidental lockouts.
- **Safety First**: Critical configuration files (and a copy of the script itself) are backed up to `/root/setup_harden_backup_<timestamp>/` before modification.
- **Minimal-Server Ready**: Automatically normalizes root `PATH` (`/usr/local/sbin`, `/usr/sbin`, `/sbin`) at startup and installs core missing dependencies (`curl`, `ca-certificates`, `sudo`, `gpg`, `passwd`, `adduser`, `iproute2`, `procps`) before running checks.
- **Interactive & Automation-Friendly**: Guided prompts for interactive builds, or deterministic config-driven automation via `--config` + `--quiet`.

### Key Benefits

- **Time Savings**: Reduces full server hardening from hours of manual work to a single repeatable run.
- **Consistency**: Standardizes SSH, firewall, IDS, DNS, kernel, and container security across fleets using reusable `DU_*` environment files.
- **Defense in Depth**: Combines network rate limiting, native `nftables` or collaborative CrowdSec blocking, key-only SSH (with optional 2FA), encrypted DNS, and Docker firewall guards.
- **Auditability**: Produces a complete execution log, a structured post-install summary report, and timestamped pre-change backups.

---

## Compatibility & Requirements

### Supported Operating Systems

| OS | Version | Status | Notes |
| :-- | :-- | :-- | :-- |
| Debian | 12 (Bookworm) | ✅ Full support | Extensively tested |
| Debian | 13 (Trixie) | ✅ Full support | Tested including `/tmp` tmpfs awareness |
| Ubuntu LTS | 20.04 (Focal) | ✅ Full support | Long-term support |
| Ubuntu LTS | 22.04 (Jammy) | ✅ Full support | Long-term support |
| Ubuntu LTS | 24.04 (Noble) | ✅ Full support | Full `ssh.socket` override support |
| Ubuntu LTS | 26.04 (Resolute) | ✅ Full support | Verified end-to-end on cloud VPS |
| Ubuntu | 26.10 | ✅ Full support | OpenSSH 10.4+ case-insensitive `sshd -T` compatibility |
| Ubuntu | 24.10, 25.04, 25.10 | ⚠️ Experimental | Non-LTS interim releases |

Other Debian/Ubuntu versions trigger a warning with an interactive confirmation prompt before continuing.

### Cloud Provider & Environment Support

The script automatically detects its execution environment (`commercial-cloud`, `bare-metal`, `personal-vm`, `uncertain-kvm`, `uncertain-xen`, or container) and adjusts SSH connection hints, swap handling, and provider cleanup recommendations accordingly.

Extensively tested on:

- **Hetzner** — Cloud VPS & Dedicated Servers (plus Storage Box for backups)
- **Vultr** — Cloud VPS
- **DigitalOcean** — Droplets
- **Oracle Cloud** — Compute Instances
- **OVH Cloud** — VPS
- **Netcup** — VPS
- **Local & Private Hypervisors** — Proxmox/KVM, VMware, VirtualBox

> **Minimal Server & Container Notes:**
>
> - **Minimal Debian/Ubuntu images** (netinst, slim VPS templates, or root shells opened with plain `su`) are supported out of the box: `du_setup.sh` normalizes `PATH` to include `/usr/local/sbin`, `/usr/sbin`, and `/sbin` and installs missing core tools automatically.
> - **Containers** (Docker, LXC, Kubernetes pods detected via `/proc/1/cgroup`) automatically skip swap file creation.

### System Requirements

| Requirement | Specification | Notes |
| :-- | :-- | :-- |
| **Privileges** | Root or `sudo` access | Must run as `EUID 0` (`sudo -i`, `su -`, or `sudo -E ./du_setup.sh`) |
| **Internet** | Stable IPv4 and/or IPv6 connectivity | Supports IPv6-only servers; required for APT and optional repos |
| **Disk Space** | Minimum 2 GB free | More recommended for swap files, Docker images, and logs |
| **Memory** | 512 MB+ RAM | 2 GB+ recommended when running Docker or CrowdSec |
| **Architecture** | `x86_64` (`amd64`) primary | Most components also work on `arm64`, subject to upstream package availability |

### Prerequisites for Optional Features

| Feature | Requirement |
| :-- | :-- |
| **Unattended Mode (`--quiet`)** | `DU_USERNAME` + `DU_SSH_PUBLIC_KEY` (via `--config <file>` or env vars), unless the existing user already has a valid `authorized_keys` file |
| **SSH 2FA (TOTP)** | Authenticator app (Google Authenticator, Aegis, Authy, 1Password, etc.); interactive mode only |
| **CrowdSec** | Optional CrowdSec Console enrollment key if linking to the web console |
| **Docker Engine** | 2 GB+ RAM recommended |
| **Tailscale** | Pre-auth key (`tskey-auth-...`) from [Tailscale Admin](https://login.tailscale.com/admin) or a self-hosted Headscale URL + key |
| **NetBird** | Setup key from [NetBird](https://app.netbird.io/setup-keys) or a self-hosted management URL + key |
| **Remote Backups** | SSH-accessible destination (e.g., Hetzner Storage Box on port `23` or any rsync-over-SSH host); interactive mode only |
| **Swap Configuration** | Non-container host with sufficient free disk space |

---

## Feature Summary

### Core Provisioning & Hardening Components

| Component | Description | Mode Behavior |
| :-- | :-- | :-- |
| **PATH & Dependency Bootstrap** | Normalizes system `PATH` (`/usr/sbin`, `/sbin`) and installs missing core tools (`curl`, `ca-certificates`, `sudo`, `gpg`, `passwd`, `adduser`, `iproute2`, `procps`) | Always applied |
| **System & Environment Checks** | Verifies root privileges, OS support, SSH unit type, IPv4/IPv6 connectivity, `/var/log` and `/etc/shadow` permissions, virtualization/cloud provider, and script updates | Always applied |
| **Package Baseline** | Updates/upgrades packages and installs core admin/security utilities (`ufw`, `unattended-upgrades`, `chrony`, `rsync`, `openssh-server`, `netcat-openbsd`, `htop`, `ncdu`, `jq`, `git`, etc.) | Always applied |
| **User & Sudo Management** | Creates or reuses a non-root login user, enforces SSH key validation & `StrictModes`, configures sudo password policy (explicit, auto-generated 24-char password, or opt-in `NOPASSWD`), and adds user to `sudo` | Always applied |
| **System Configuration** | Sets timezone, static & pretty hostname, `/etc/hosts` (plus `cloud-init` override/template patching), and optional interactive locale setup | Always applied (locales interactive) |
| **UFW Firewall** | Default deny incoming / allow outgoing, rate-limited SSH (`ufw limit`), automatic IPv6 enablement, optional HTTP/HTTPS/Tailscale/custom ports, safe port-transition rules | Always applied |
| **SSH Hardening** | Low-lexical drop-in (`/etc/ssh/sshd_config.d/10-hardening.conf`), systemd socket/service port overrides, root & password login disabled, `sshd -T -C` effective config verification, rollback on failure | Always applied |
| **Time Sync (`chrony`)** | Enables and verifies `chrony` NTP synchronization | Always applied |

### Optional & Selectable Enhancements

| Component | Description | Available in `--quiet`? |
| :-- | :-- | :-- |
| **Custom `.bashrc`** | Feature-rich bash environment with Git prompt, `sysinfo`, `netsum`, Docker helpers, `nano` default editor, and `bashhelp` | Yes (`DU_INSTALL_CUSTOM_BASHRC`) |
| **IDS: Fail2Ban or CrowdSec** | Choose **Fail2Ban** (native `nftables-allports`, `systemd` backend, IP whitelisting, optional `ufw-probes`) or **CrowdSec** (agent + firewall bouncer + hub collections + console enrollment), or skip | Yes (`DU_IDS`, defaults to `fail2ban`) |
| **SSH 2FA (TOTP)** | Google Authenticator PAM + terminal QR code + emergency scratch codes + `95-2fa-<user>.conf` with verification gate and rollback | Interactive only (skipped in `--quiet`) |
| **Automatic Security Updates** | Non-interactive `unattended-upgrades` setup via `debconf` | Yes (`DU_ENABLE_AUTO_UPDATES`) |
| **Encrypted DNS (DoT)** | `systemd-resolved` with Quad9 primary + Cloudflare fallback (IPv4/IPv6), `DNSOverTLS=opportunistic`, `Domains=~.`, mDNS/LLMNR disabled | Yes (`DU_ENABLE_SECURE_DNS`) |
| **Kernel Hardening (`sysctl`)** | `/etc/sysctl.d/99-du-hardening.conf` (rp_filter, SYN cookies, redirects, martians, ASLR, `kptr_restrict`, `yama.ptrace_scope`, link protections, Docker IPv6 SLAAC `accept_ra=2`) | Yes (`DU_ENABLE_KERNEL_HARDENING`) |
| **Docker + UFW Guard + `dtop`** | Official Docker Engine, Compose plugin, `skopeo`, hardened `/etc/docker/daemon.json`, optional `DOCKER-USER` UFW chain rules, and optional `dtop` TUI | Yes (`DU_INSTALL_DOCKER`, `DU_DOCKER_UFW_HARDEN`, `DU_INSTALL_DTOP`) |
| **Mesh VPN (Tailscale / NetBird)** | Install and connect **Tailscale** (standard or Headscale), **NetBird** (cloud or self-hosted), **Both**, or skip | Yes (`DU_VPN` + provider vars) |
| **Automated Remote Backups** | Root Ed25519 key, `/root/run_backup.sh` (`flock`, 10 MB log rotation, `ntfy`/Discord alerts), `/root/rsync_exclude.txt`, test backup, and cron job | Interactive only (skipped in `--quiet`) |
| **Swap File & Tuning** | Detects partitions vs files, creates/resizes `/swapfile` (`fallocate` with `dd` fallback), persists in `/etc/fstab`, tunes `vm.swappiness` and `vm.vfs_cache_pressure` | Yes (`DU_CONFIGURE_SWAP`, `DU_SWAP_SIZE`, etc.) |
| **Security Auditing** | **Lynis** quick audit (hardening index + top suggestions) and optional **debsecan** CVE scan (Debian only) | Yes (`DU_RUN_SECURITY_AUDIT`, `DU_RUN_DEBSECAN`) |
| **Provider Package Cleanup** | Audits/disables `cloud-init`, reviews provider agents, default users, and `/root/.ssh/authorized_keys` (supports `--cleanup-preview`, `--cleanup-only`, `--skip-cleanup`) | Interactive only (skipped in `--quiet`) |

---

## Installation & Usage

### 1. Download & Prepare

```bash
# Download the script
wget https://raw.githubusercontent.com/buildplan/du_setup/refs/heads/main/du_setup.sh
chmod +x du_setup.sh

# Optional: download the example config template for unattended (--quiet) or pre-filled runs
wget https://raw.githubusercontent.com/buildplan/du_setup/refs/heads/main/du_setup.env.example
```

### 2. Verify Script Integrity (Highly Recommended)

Always verify the script's SHA256 checksum against the matching `du_setup.sh.sha256` file from the repository before executing it as root.

#### Option A: Automatic Verification (Latest `main`)

```bash
# Download the official checksum file matching the latest script
wget https://raw.githubusercontent.com/buildplan/du_setup/refs/heads/main/du_setup.sh.sha256

# Verify (expected output: du_setup.sh: OK)
sha256sum -c du_setup.sh.sha256
```

#### Option B: Download & Verify a Specific Release Tag

To pin a specific version (check [Releases](https://github.com/buildplan/du_setup/releases) for available tags), download both the script and its matching checksum from that tag:

```bash
# Set TAG to any release tag (e.g., vX.Y.Z)
TAG="<release-tag>"

wget "https://raw.githubusercontent.com/buildplan/du_setup/refs/tags/${TAG}/du_setup.sh"
wget "https://raw.githubusercontent.com/buildplan/du_setup/refs/tags/${TAG}/du_setup.sh.sha256"
sha256sum -c du_setup.sh.sha256
chmod +x du_setup.sh
```

#### Option C: Manual Comparison

```bash
# Print your local hash and compare it against the official du_setup.sh.sha256 on GitHub
sha256sum du_setup.sh
curl -fsSL https://raw.githubusercontent.com/buildplan/du_setup/refs/heads/main/du_setup.sh.sha256
```

### 3. CLI Options & Operational Modes

| Flag | Description |
| :-- | :-- |
| `--config <file>` / `--config=<file>` | Load `DU_*` automation/pre-fill variables safely from an environment file (no `eval`/`source`). |
| `--quiet` | Suppress interactive prompts and execute unattended using `--config` / exported `DU_*` variables and safe defaults. Requires valid `DU_USERNAME` + SSH key(s). |
| `--cleanup-preview` | Run only environment detection and provider cleanup in **dry-run preview mode** (makes no system changes). |
| `--cleanup-only` | Run only the interactive provider package/user cleanup workflow (useful on existing servers or after rebooting out of a default `SUDO_USER` session). |
| `--skip-cleanup` | Run the full provisioning setup while skipping the provider cleanup stage at the end. |
| `-h`, `--help` | Display usage, flags, and examples, then exit. |

### 4. Execution Methods

#### Interactive Mode (Recommended for First-Time Builds)

```bash
# Switch to root with a full login PATH (recommended)
sudo -i
./du_setup.sh

# Or run directly via sudo -E (preserves exported DU_* env vars)
sudo -E ./du_setup.sh
```

> **Minimal Server Note:** Even if you switched to root using plain `su` (without `-`) on a minimal Debian server where `/usr/sbin` is omitted from `PATH`, `du_setup.sh` automatically restores `/usr/local/sbin`, `/usr/sbin`, and `/sbin` at startup. Using `sudo -i` or `su -` is still recommended so manual follow-up commands also have the full root `PATH`.

#### Pre-Filled Interactive Mode (Config + Prompts)

Supply `--config` **without** `--quiet` to pre-fill values you care about while still interacting with any unset prompts (such as 2FA, backups, or provider cleanup):

```bash
sudo -E ./du_setup.sh --config ./du_setup.env
```

#### Unattended / Automated Mode (`--config` + `--quiet`)

```bash
cp du_setup.env.example du_setup.env
chmod 600 du_setup.env
nano du_setup.env   # Set DU_USERNAME, DU_SSH_PUBLIC_KEY, and desired options

sudo -E ./du_setup.sh --config ./du_setup.env --quiet
```

See [Unattended Automation (Config and Quiet Mode)](#unattended-automation-config-and-quiet-mode) below for the full pre-flight rules and variable reference.

#### Provider Cleanup Operational Modes

```bash
# Preview which provider packages, services, users, and root SSH keys would be flagged
sudo -E ./du_setup.sh --cleanup-preview

# Run only provider cleanup on an already-provisioned server
sudo -E ./du_setup.sh --cleanup-only

# Run full setup but skip provider cleanup
sudo -E ./du_setup.sh --skip-cleanup
```

### 5. Execution Flow

1. **Startup & Pre-Flight** — `ensure_system_path`, CLI arg & `--config` parsing, root check, temp dir & log init, and (in `--quiet` mode) strict `validate_quiet_mode_config` before any mutating command runs.
2. **Dependency, System & Update Checks** — `check_dependencies` → `check_system` → `run_update_check` → `detect_environment`.
3. **Configuration & Packages** — `collect_config` (user, hostname, SSH port, IPv4/IPv6 detection) → `install_packages` (APT upgrade + essential package baseline).
4. **User & System Base** — `setup_user` (account, password/sudo policy, SSH keys, optional custom `.bashrc`, `sudo` group) → `configure_system` (timezone, optional locales, hostname, `/etc/hosts` & `cloud-init` templates).
5. **Network & Access Hardening** — `configure_firewall` (UFW) → IDS selection (**Fail2Ban** / **CrowdSec** / Skip) → `configure_ssh` (`10-hardening.conf` + verification + rollback) → `configure_2fa` (interactive).
6. **OS Hardening & Services** — `configure_auto_updates` → `configure_time_sync` (`chrony`) → `configure_secure_dns` (DoT) → `configure_kernel_hardening` (`sysctl`).
7. **Optional Platform & Operations** — `install_docker` (+ `DOCKER-USER` UFW guard + `dtop`) → `configure_mesh_vpn` (Tailscale / NetBird / Both) → `setup_backup` → `configure_swap` → `configure_security_audit` (Lynis / debsecan).
8. **Cleanup & Reporting** — `cleanup_provider_packages` (unless `--skip-cleanup` or `--quiet`) → `final_cleanup` (`dist-upgrade`, `autoremove`, `autoclean`, `daemon-reload`) → `generate_summary` (report file + reboot prompt/auto-reboot).

---

## Unattended Automation (Config and Quiet Mode)

`--quiet` mode is designed to be **fail-closed and lockout-safe**. Running `du_setup.sh --quiet` without valid user and SSH key configuration will intentionally abort during pre-flight validation before modifying any packages or system files.

### Quick Start

```bash
# 1. Copy the example config from the repository and lock down permissions
cp du_setup.env.example du_setup.env
chmod 600 du_setup.env

# 2. Edit at minimum DU_USERNAME and DU_SSH_PUBLIC_KEY
nano du_setup.env

# 3. Execute unattended provisioning
sudo -E ./du_setup.sh --config ./du_setup.env --quiet
```

You can also override individual settings from the command line without editing the file (exported environment variables always take precedence over values in `--config`):

```bash
DU_HOSTNAME="prod-web-01" DU_AUTO_REBOOT="true" \
  sudo -E ./du_setup.sh --config ./du_setup.env --quiet
```

### How `--config` Parsing & Pre-Flight Validation Work

- **Safe Line-by-Line Parser (`load_config_file`)**:
  - Does **not** use `source` or `eval` (preventing arbitrary shell execution from config files).
  - Accepts **only** `DU_[A-Z0-9_]+` variable names; any other key aborts immediately with a syntax error.
  - Supports optional leading `export`, single/double-quoted values, and `#` comments.
  - Preserves any `DU_*` variables already set in the environment.
- **Strict Pre-Flight Gate (`validate_quiet_mode_config`)**:
  - Runs **before** `check_dependencies()` or any `apt-get` call so invalid configs leave the server untouched.
  - Requires a valid non-root `DU_USERNAME` (rejects `root`, UID `0`, and existing users whose login shell is `nologin`, `false`, `sync`, `halt`, `shutdown`, `/dev/null`, or non-executable).
  - Respects `DU_USE_EXISTING_USER="false"` (aborts if `DU_USERNAME` already exists).
  - Requires at least one valid SSH public key in `DU_SSH_PUBLIC_KEY` (multiple keys may be separated with `|`) **unless** the existing user already has a valid `~/.ssh/authorized_keys` file.
  - Validates SSH keys (including OpenSSH `authorized_keys` options such as `from="..."`, `restrict`, `expiry-time="..."`, `command="..."`) via `ssh-keygen -lf` when available, or via strict **RFC 4253 binary wire-format decoding** on minimal hosts where `openssh-client` has not been installed yet. Placeholder strings like `PASTE_YOUR_SSH_PUBLIC_KEY_HERE` are rejected immediately.
  - Validates `DU_HOSTNAME`, `DU_TIMEZONE` (verifies `/usr/share/zoneinfo/<tz>`), and `DU_SSH_PORT` (`1024–65535`, or the currently active SSH port such as `22`).

### Sudo Password Behavior in `--quiet` Mode

| Configuration | Behavior |
| :-- | :-- |
| `DU_USER_PASSWORD` set | Applies the specified password via `chpasswd` (for new or existing users) and removes any old `.du_initial_sudo_password` file. |
| `DU_USER_PASSWORD` empty & `DU_PASSWORDLESS_SUDO="true"` | Writes `/etc/sudoers.d/99-<username>-nopasswd` (`0440`, symlink-protected) enabling `NOPASSWD: ALL`. |
| `DU_USER_PASSWORD` empty & `DU_GENERATE_RANDOM_PASSWORD="true"` *(default)* | For new users (or existing key-only/cloud-init accounts with no active password), generates a 24-character alphanumeric password, saves it (`0600`, owned by `<username>`) to `/home/<username>/.du_initial_sudo_password`, and installs a self-clearing login notice at `/etc/profile.d/du-setup-pass-notice.sh` reminding you to save it and run `shred -u ~/.du_initial_sudo_password`. Existing accounts that already have an active password retain it unchanged. |
| All three empty/`false` | Account has no sudo password configured (SSH key access works, `sudo` will not authenticate unless external sudoers rules exist). |

### Steps Skipped or Defaulted in `--quiet` Mode

- **Skipped automatically (interactive-only):** SSH 2FA (TOTP), interactive locale reconfiguration, remote backup wizard, and provider package cleanup.
- **Safe defaults when unset:** `DU_HOSTNAME` keeps current short hostname, `DU_TIMEZONE` defaults to `Etc/UTC`, `DU_SSH_PORT` keeps the current SSH port or `2222`, `DU_IDS` defaults to `fail2ban`, `DU_VPN` defaults to `none`, and `DU_AUTO_REBOOT` defaults to `false`.

### Complete `DU_*` Configuration Reference

All boolean flags accept `true`/`false`, `yes`/`no`, `y`/`n`, `1`/`0`, or `on`/`off` (case-insensitive).

#### Admin User, SSH Keys & Shell

| Variable | Example / Default (`du_setup.env.example`) | Description |
| :-- | :-- | :-- |
| `DU_USERNAME` | `"deploy"` | **Required in `--quiet`.** Non-root admin username (`[a-z_][a-z0-9_-]*`, max 32 chars). |
| `DU_SSH_PUBLIC_KEY` | `"ssh-ed25519 AAAA..."` | **Required in `--quiet`** for new users or existing users without valid `authorized_keys`. Separate multiple keys with `\|`. |
| `DU_USE_EXISTING_USER` | `"true"` | Reuse `DU_USERNAME` if the account already exists (`false` aborts in `--quiet`). |
| `DU_USER_PASSWORD` | `""` | Explicit sudo password to set via `chpasswd`. Leave empty to auto-generate or retain existing password. |
| `DU_GENERATE_RANDOM_PASSWORD` | `"true"` | Auto-generate a 24-char initial sudo password saved at `~/.du_initial_sudo_password` when no password is set. |
| `DU_PASSWORDLESS_SUDO` | `"false"` | Grant `NOPASSWD: ALL` via `/etc/sudoers.d/99-<user>-nopasswd` (use only when explicitly required). |
| `DU_INSTALL_CUSTOM_BASHRC` | `"false"` | Install the script's enhanced custom `.bashrc` for `DU_USERNAME`. |

#### System Identity & SSH Port

| Variable | Example / Default | Description |
| :-- | :-- | :-- |
| `DU_HOSTNAME` | `""` | Static hostname; empty keeps current short hostname in `--quiet`. |
| `DU_PRETTY_HOSTNAME` | `""` | Pretty hostname; defaults to `DU_HOSTNAME`. |
| `DU_SSH_PORT` | `"2222"` | Target SSH port (`1024–65535`, or the current active SSH port). |
| `DU_TIMEZONE` | `"Etc/UTC"` | Valid `/usr/share/zoneinfo/` timezone (e.g., `Europe/London`, `America/New_York`). |

#### Firewall (UFW)

| Variable | Example / Default | Description |
| :-- | :-- | :-- |
| `DU_ALLOW_HTTP` | `"false"` | Open `80/tcp` in UFW. |
| `DU_ALLOW_HTTPS` | `"false"` | Open `443/tcp` in UFW. |
| `DU_ALLOW_TAILSCALE_UDP` | `"false"` | Open `41641/udp` in UFW for direct Tailscale connections. |
| `DU_CUSTOM_UFW_PORTS` | `""` | Space-separated extra UFW ports (e.g., `"8080/tcp 8443/tcp 51820/udp"`). |

#### Intrusion Detection / Prevention (`DU_IDS`)

| Variable | Example / Default | Description |
| :-- | :-- | :-- |
| `DU_IDS` | `"fail2ban"` | Choose `fail2ban`, `crowdsec`, or `none` (also accepts `1`/`2`/`3`/`skip`). |
| `DU_FAIL2BAN_WHITELIST_CURRENT_IP` | `"false"` | Auto-add the detected active SSH client IP to Fail2Ban `ignoreip`. |
| `DU_FAIL2BAN_IGNORE_IPS` | `""` | Space-separated IPs/CIDRs to whitelist in Fail2Ban (e.g., `"100.64.0.0/10 192.168.1.0/24"`). |
| `DU_FAIL2BAN_UFW_PROBES` | `"false"` | Enable optional Fail2Ban `ufw-probes` TCP SYN port-scan jail (whitelist admin IPs first if enabling). |
| `DU_CROWDSEC_COLLECTIONS` | `""` | Space-separated additional CrowdSec hub collections (e.g., `"crowdsecurity/nginx crowdsecurity/http-cve"`). |
| `DU_CROWDSEC_ENROLL_KEY` | `""` | Optional CrowdSec Console enrollment key. |

#### OS Hardening, DNS & Docker

| Variable | Example / Default | Description |
| :-- | :-- | :-- |
| `DU_ENABLE_AUTO_UPDATES` | `"true"` | Enable `unattended-upgrades` automatic security updates. |
| `DU_ENABLE_SECURE_DNS` | `"false"` | Configure `systemd-resolved` with Quad9 + Cloudflare DNS-over-TLS (`DoT`). |
| `DU_ENABLE_KERNEL_HARDENING` | `"true"` | Apply `/etc/sysctl.d/99-du-hardening.conf`. |
| `DU_INSTALL_DOCKER` | `"false"` | Install Docker Engine, Compose plugin, Buildx, and `skopeo` with hardened `daemon.json`. |
| `DU_DOCKER_UFW_HARDEN` | `"true"` | Inject managed IPv4/IPv6 `DOCKER-USER` conntrack DNAT rules into UFW `after.rules`/`after6.rules`. |
| `DU_INSTALL_DTOP` | `"false"` | Install `dtop` Docker TUI into `/home/<username>/.local/bin/dtop`. |

#### Mesh VPN (`DU_VPN`)

| Variable | Example / Default | Description |
| :-- | :-- | :-- |
| `DU_VPN` | `"none"` | Choose `none`, `tailscale`, `netbird`, or `both` (also accepts `1`/`2`/`3`/`4`/`skip`). |
| `DU_TAILSCALE_AUTH_KEY` | `""` | Tailscale pre-auth key (`tskey-auth-...` for standard Tailscale, or custom server key). |
| `DU_TAILSCALE_LOGIN_SERVER` | `""` | Optional custom coordination/Headscale `https://` URL. |
| `DU_TAILSCALE_FLAGS` | `""` | Space-separated flags from `--ssh`, `--advertise-exit-node`, `--accept-dns`, `--accept-routes`. |
| `DU_NETBIRD_SETUP_KEY` | `""` | NetBird setup key for non-interactive registration. |
| `DU_NETBIRD_MANAGEMENT_URL` | `""` | Optional self-hosted NetBird management URL (e.g., `"https://netbird.example.com:33073"`). |

#### Swap, Auditing & Reboot

| Variable | Example / Default | Description |
| :-- | :-- | :-- |
| `DU_CONFIGURE_SWAP` | `"false"` | Create or resize `/swapfile` (skipped in containers). |
| `DU_SWAP_SIZE` | `"2G"` | Swap size in `M` or `G` (minimum `128M`, checked against free disk space). |
| `DU_SWAPPINESS` | `"10"` | `vm.swappiness` value (`0–100`). |
| `DU_VFS_CACHE_PRESSURE` | `"50"` | `vm.vfs_cache_pressure` value (`1–1000`). |
| `DU_RUN_SECURITY_AUDIT` | `"false"` | Install and run `lynis audit system --quick`. |
| `DU_RUN_DEBSECAN` | `"false"` | Also install and run `debsecan` CVE audit (Debian only, requires `DU_RUN_SECURITY_AUDIT="true"`). |
| `DU_AUTO_REBOOT` | `"false"` | Automatically reboot at the end of the run (`false` leaves reboot manual). |

### Example Unattended `du_setup.env`

```ini
DU_USERNAME="deploy"
DU_SSH_PUBLIC_KEY="ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... admin@workstation"
DU_USE_EXISTING_USER="true"

DU_HOSTNAME="app-prod-01"
DU_PRETTY_HOSTNAME="Production App Server 01"
DU_SSH_PORT="2222"
DU_TIMEZONE="Etc/UTC"

DU_GENERATE_RANDOM_PASSWORD="true"
DU_PASSWORDLESS_SUDO="false"
DU_INSTALL_CUSTOM_BASHRC="true"

DU_ALLOW_HTTP="true"
DU_ALLOW_HTTPS="true"
DU_ALLOW_TAILSCALE_UDP="true"

DU_IDS="fail2ban"
DU_FAIL2BAN_IGNORE_IPS="100.64.0.0/10"
DU_FAIL2BAN_UFW_PROBES="false"

DU_ENABLE_AUTO_UPDATES="true"
DU_ENABLE_SECURE_DNS="true"
DU_ENABLE_KERNEL_HARDENING="true"

DU_INSTALL_DOCKER="true"
DU_DOCKER_UFW_HARDEN="true"
DU_INSTALL_DTOP="true"

DU_VPN="tailscale"
DU_TAILSCALE_AUTH_KEY="tskey-auth-xxxxxxxxxxxxxxxx"
DU_TAILSCALE_FLAGS="--accept-dns --accept-routes"

DU_CONFIGURE_SWAP="true"
DU_SWAP_SIZE="2G"
DU_RUN_SECURITY_AUDIT="true"
DU_AUTO_REBOOT="false"
```

---

## Detailed Feature Explanations

### Startup `PATH` Normalization & Minimal-Server Dependencies

Right after `set -euo pipefail`, `ensure_system_path()` appends any missing standard directories (`/usr/local/sbin`, `/usr/sbin`, `/sbin`, `/usr/local/bin`, `/usr/bin`, `/bin`) while preserving existing prefix entries. This prevents `command not found` failures (such as `usermod`, `adduser`, `ufw`, `sshd`, `sysctl`, or `swapon`) when invoked under minimal root shells like Debian `su` without `-`, `sudo su`, or non-login SSH.

Before system checks run, `check_dependencies()` verifies and installs any missing core dependencies required on minimal netinst/VPS images:

- `curl`, `ca-certificates`, `sudo`, `gpg`
- `passwd` (`usermod`, `chpasswd`, `groupadd`, `userdel`) and `adduser`
- `iproute2` (`ip`, `ss`) and `procps` (`ps`, `pgrep`, `pkill`, `sysctl`, `free`)

After installing packages in both `check_dependencies()` and `install_packages()`, the script runs `hash -r` so Bash refreshes its executable lookup cache immediately.

### System Checks, Environment Detection & Self-Update

- **Compatibility & Sanity (`check_system`)**: Confirms root execution, detects containers (`/proc/1/cgroup`), checks `/etc/os-release` against Debian 12–13 and Ubuntu 20.04–26.10, checks preliminary SSH service state (`ssh.service`, `sshd.service`, or `pgrep sshd`), confirms internet reachability (with guarded `wget` fallback), validates `/var/log` writability, and fixes `/etc/shadow` permissions to `640 root:shadow` if altered.
- **Self-Update (`run_update_check`)**: Fetches the latest `CURRENT_VERSION` from GitHub, compares versions with `sort -V`, downloads the script and `.sha256` file into a secure temporary directory, verifies the SHA256 checksum and `bash -n` syntax, and replaces the script safely if confirmed.
- **Environment Detection (`detect_environment`)**: Inspects `systemd-detect-virt`, `dmidecode`, `/sys/class/dmi/id/*`, and `/etc/cloud/cloud.cfg.d/` to classify the host (`bare-metal`, `commercial-cloud`, `personal-vm`, `uncertain-kvm`, `uncertain-xen`) and identify major cloud providers (DigitalOcean, Hetzner, Vultr, Linode/Akamai, OVH, AWS, GCP, Azure).
- **Resilient IP Detection (`collect_config`)**: Uses explicit IPv4/IPv6 route probes (`ip -4/-6 route get`) and short-timeout multi-endpoint lookups (`icanhazip.com`, `ifconfig.me`, `ip.me`, `ip.wiredalter.com`) so IPv6-only servers or local VMs never hang or abort.

### User Management, Sudo Policy & Custom `.bashrc`

- **Account Creation or Reuse (`setup_user`)**: Validates username syntax and rejects `root`/UID `0` or non-login shells. If a group with the chosen username already exists (common with `admin` on Ubuntu), attaches the new user with `adduser --ingroup`.
- **SSH Key Validation & StrictModes**: Validates provided keys via `ssh-keygen -lf` (or RFC 4253 binary validation before `openssh-client` is installed), deduplicates entries atomically as the target user without following symlinks, and verifies OpenSSH `StrictModes` ownership/permissions all the way up the canonical parent directory tree. If no local key is provided interactively, generates dedicated Ed25519 user and server keys and displays the private key once for download.
- **Sudo Password Safety**: Supports explicit passwords, secure 24-character auto-generated passwords saved to `/home/<user>/.du_initial_sudo_password` (`0600`) with a self-clearing `/etc/profile.d/du-setup-pass-notice.sh` reminder, or opt-in `NOPASSWD` sudoers (`/etc/sudoers.d/99-<user>-nopasswd`). Pre-existing external `NOPASSWD` rules under `/etc/sudoers.d/` are detected and surfaced in the final report.
- **Optional Custom `.bashrc`**: Replaces (backing up any non-default `.bashrc` and never overwriting symlinks) with a performance-tuned shell config featuring Git branch prompts, `nano` as default editor, `sysinfo`, `netsum`, `checkupdates`, `diskcheck`, `psgrep`, `localip`, Docker shortcuts (`dsh`, `dcstatus`, `dfollow`, `dip`, `dbinds`, `dcupdate`), and a built-in `bashhelp` (`bh`) command reference.

### System Configuration

- Backs up the script itself plus `/etc/hosts`, `/etc/fstab`, and `/etc/sysctl.conf` into `/root/setup_harden_backup_<timestamp>/`.
- Validates timezones directly against `/usr/share/zoneinfo/<tz>` (file check) and applies changes via `timedatectl`.
- Interactive locale setup automatically installs the `locales` package on-demand if missing on minimal servers, runs `dpkg-reconfigure locales`, and reloads `/etc/default/locale` into the active session.
- Updates static and pretty hostnames via `hostnamectl`, patches `/etc/hosts` (`127.0.1.1`), disables `cloud-init` hostname/hosts overwriting (`/etc/cloud/cloud.cfg.d/99-du-setup-hosts.cfg`), and patches `/etc/cloud/templates/hosts.*.tmpl` when present.

### Firewall Configuration (UFW)

- Configures default policies: `deny incoming`, `allow outgoing`.
- Applies native brute-force rate limiting for SSH using **`ufw limit "$SSH_PORT"/tcp`** (instead of plain `allow`).
- Automatically detects IPv6 kernel support (`/proc/net/if_inet6`) and enforces `IPV6=yes` in `/etc/default/ufw`.
- Offers optional rules for HTTP (`80/tcp`), HTTPS (`443/tcp`), Tailscale (`41641/udp`), and validated custom ports (`<port>[/tcp|/udp]`) with audit comments.
- When changing SSH ports, adds a temporary `ufw limit` rule for the previous port during transition and removes it only after SSH on the new port is verified.

### Intrusion Detection & Prevention (Fail2Ban vs CrowdSec)

During setup (or via `DU_IDS`), you choose between **Fail2Ban**, **CrowdSec**, or **None**:

#### Option 1: Fail2Ban (Default)

- Installs `fail2ban`, `nftables`, and `python3-systemd`.
- Uses native **`banaction = nftables-allports`** with `blocktype = drop` via `/etc/fail2ban/action.d/nftables-allports.local` (high-performance kernel-level drops across all protocols).
- Auto-detects your current SSH connection IP (from `SSH_CONNECTION`, `who -m`, or `ss`) and offers to whitelist it alongside custom IPv4/IPv6 addresses or CIDR ranges (deduplicated into `ignoreip`).
- Configures `[sshd]` using `backend = systemd` (works natively on modern Debian/Ubuntu systems without `/var/log/auth.log`).
- Keeps `[ufw-probes]` **disabled by default** to prevent spoofed pre-handshake TCP SYN packets from banning legitimate IPs; when opted in, its filter (`/etc/fail2ban/filter.d/ufw-probes.conf`) strictly matches `PROTO=TCP ... SYN` (ignoring spoofable stateless UDP probes) and initializes `/var/log/ufw.log` with `rsyslog`-compatible ownership.

Generated `/etc/fail2ban/jail.local`:

```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 <whitelisted_ips>
bantime = 1d
findtime = 10m
maxretry = 5
banaction = nftables-allports

[sshd]
enabled = true
port = <custom_port>
backend = systemd

[ufw-probes]
enabled = false
port = all
filter = ufw-probes
logpath = /var/log/ufw.log
maxretry = 3
```

#### Option 2: CrowdSec

- Sets up the official CrowdSec repository and installs `crowdsec` plus `crowdsec-firewall-bouncer-iptables`.
- Installs core collections (`crowdsecurity/linux`, `crowdsecurity/iptables`) and configures `/var/log/ufw.log` acquisition in `/etc/crowdsec/acquis.d/ufw.yaml`.
- Supports installing additional hub collections (e.g., `crowdsecurity/nginx`, `crowdsecurity/http-cve`) with interactive log acquisition generation or via `DU_CROWDSEC_COLLECTIONS`.
- Supports optional CrowdSec Console enrollment (`cscli console enroll`) interactively or via `DU_CROWDSEC_ENROLL_KEY`.

### SSH Hardening & Automatic Rollback

- Detects `ssh.socket`, `ssh.service`, or `sshd.service` automatically and writes systemd drop-in overrides (`/etc/systemd/system/ssh.socket.d/override.conf` or `/etc/systemd/system/<service>.d/override.conf`).
- Writes hardening directives to a **low-lexical-order drop-in** (`/etc/ssh/sshd_config.d/10-hardening.conf`) so OpenSSH's first-match-wins evaluation takes precedence over cloud-provider drop-ins (such as `50-cloud-init.conf`):

```sshconfig
# /etc/ssh/sshd_config.d/10-hardening.conf
Port <custom_port>
PermitRootLogin no
PasswordAuthentication no
PermitEmptyPasswords no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
PrintMotd no
Banner /etc/issue.net
```

- **Effective Config Verification (`verify_sshd_effective_pubkey_config`)**: Before restarting SSH, queries `sshd -t` and `sshd -T -C ...` (case-insensitive for OpenSSH 10.4+ / Ubuntu 26.10) across client/LAN/VPN/Match contexts to prove `PubkeyAuthentication` resolves to `yes` and `AuthorizedKeysFile` actually resolves to the admin user's verified `authorized_keys`.
- **Context-Aware Connection Instructions & Rollback**: Displays reachable public, internal LAN, IPv6, Tailscale, and NetBird SSH commands, confirms root login is rejected, verifies the new port is listening, and triggers `rollback_ssh_changes()` automatically on ERR, disconnect, or failed verification (restoring original `sshd_config`, removing overrides, and rolling back UFW rules).

### Two-Factor Authentication (2FA / TOTP for SSH)

- Available in interactive mode (`configure_2fa`, skipped in `--quiet`).
- Installs `libpam-google-authenticator` and `qrencode`, generates a TOTP secret for the admin user, displays an ANSI QR code, secret key, and 8-digit emergency scratch codes in the terminal.
- Backs up `/etc/pam.d/sshd`, inserts `auth required pam_google_authenticator.so nullok`, and comments out `@include common-auth` so key-only users are prompted strictly for **SSH Key + TOTP code** (avoiding `pam_unix` password lockouts).
- Creates `/etc/ssh/sshd_config.d/95-2fa-<username>.conf` enforcing `AuthenticationMethods publickey,keyboard-interactive` for that user while keeping `AuthenticationMethods publickey` globally in `10-hardening.conf`.
- Validates with `sshd -t`, restarts SSH, and requires live confirmation from a second terminal—automatically reverting PAM and SSH configs if verification fails or times out.

### Automatic Security Updates & Time Sync

- **Unattended Upgrades (`configure_auto_updates`)**: Enables `unattended-upgrades` non-interactively via `debconf-set-selections` and `dpkg-reconfigure`.
- **Chrony (`configure_time_sync`)**: Enables and starts `chrony`, verifies active status, and logs `chronyc tracking`.

### Secure Encrypted DNS (DNS-over-TLS)

- Optional (`configure_secure_dns` / `DU_ENABLE_SECURE_DNS`).
- Installs `systemd-resolved` if missing and writes `/etc/systemd/resolved.conf.d/99-secure-dns.conf`:
  - **Primary DNS**: Quad9 IPv4 & IPv6 (`dns.quad9.net`)
  - **Fallback DNS**: Cloudflare IPv4 & IPv6 (`cloudflare-dns.com`)
  - **`Domains=~.`**: Globally overrides DHCP-assigned resolvers
  - **`DNSOverTLS=opportunistic`**, **`DNSSEC=allow-downgrade`**, **`MulticastDNS=no`**, **`LLMNR=no`**
- Safely attempts `chattr -i /etc/resolv.conf` before symlinking `/etc/resolv.conf` to `/run/systemd/resolve/stub-resolv.conf`, warning gracefully rather than aborting if a VPS provider locks `/etc/resolv.conf`.

### Kernel Security Hardening (`sysctl`)

- Writes `/etc/sysctl.d/99-du-hardening.conf` (idempotent `cmp -s` check) and loads it immediately with `sysctl -p`:
  - **IPv4**: `rp_filter=1`, `tcp_syncookies=1`, `accept_redirects=0`, `secure_redirects=1`, `accept_source_route=0`, `log_martians=1`.
  - **IPv6 & Docker SLAAC**: `accept_redirects=0`, `accept_source_route=0`, plus `net.ipv6.conf.{all,default,<MAIN_IFACE>}.accept_ra=2` so IPv6 SLAAC keeps working when Docker enables forwarding.
  - **Kernel & Filesystem**: `kernel.randomize_va_space=2`, `kernel.kptr_restrict=2`, `kernel.dmesg_restrict=1`, `kernel.yama.ptrace_scope=1`, `fs.protected_hardlinks=1`, `fs.protected_symlinks=1`.

### Docker Engine, UFW `DOCKER-USER` Guard & `dtop`

- Installs official Docker Engine (`docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`) and **`skopeo`**, adds the admin user to the `docker` group, and gracefully warns instead of aborting if installation fails.
- Writes a hardened `/etc/docker/daemon.json` with compressed JSON log rotation (`10m` × 5), `live-restore: true`, native IPv6 + `ip6tables`, private pools (`172.20.0.0/16`, `fd00::/80`), `userland-proxy: false`, `nofile` ulimit (`64000`), BuildKit enabled, and Quad9/Cloudflare DNS.
- **Docker + UFW `DOCKER-USER` Hardening (`configure_docker_ufw_hardening`)**:
  - By default on Linux, `docker run -p 8080:8080` writes directly to `iptables`/`ip6tables` and **bypasses UFW** incoming rules.
  - `du_setup.sh` injects a managed IPv4 & IPv6 `DOCKER-USER` block (matching `conntrack --ctstate DNAT`) into `/etc/ufw/after.rules` and `/etc/ufw/after6.rules` (backed up and auto-reverted if `ufw reload` fails) **before** running the `hello-world` smoke test.
  - Once enabled, published container ports are blocked from external networks by default unless bound to `127.0.0.1` behind a reverse proxy or explicitly permitted via `sudo ufw route allow proto tcp from any to any port <INTERNAL_CONTAINER_PORT>`.
- **Optional `dtop`**: Offers to install the [dtop](https://github.com/amir20/dtop) Docker container monitoring TUI into `/home/<username>/.local/bin/dtop` and adds `~/.local/bin` to `.bashrc`.

### Mesh VPN (Tailscale & NetBird)

Choose **Tailscale**, **NetBird**, **Both**, or **Skip** (or set `DU_VPN`):

- **Tailscale**: Installs via the official installer, supports standard Tailscale or custom Headscale (`--login-server`), redacts `--auth-key` from all logs and console output, applies optional flags (`--ssh`, `--advertise-exit-node`, `--accept-dns`, `--accept-routes`), uses `tailscale set` idempotently on already-connected nodes, and verifies IP assignment with retries.
- **NetBird**: Adds the official `pkgs.netbird.io` APT repository and GPG key, supports NetBird Cloud or self-hosted management servers (`--management-url`), connects via `--setup-key` (redacted in logs), and verifies the `wt0` interface IP.

### Automated Backup System (Optional, Interactive)

- Generates a dedicated root Ed25519 key (`/root/.ssh/id_ed25519`) and supports any rsync-over-SSH target including **Hetzner Storage Box** (port `23` + `ssh-copy-id -s` mode).
- Offers automated key copying via `sshpass` or manual `ssh-copy-id` instructions, plus an immediate SSH/SFTP connectivity test.
- Prompts for custom backup source directories (default `/home/<username>/`), builds `/root/rsync_exclude.txt`, configures cron schedule (default `5 3 * * *`), and supports **ntfy.sh** (with optional Bearer token) or **Discord** webhook alerts.
- Generates `/root/run_backup.sh` (`chmod 700`) with dependency checks, `flock` concurrency locking, 10 MB log rotation on `/var/log/backup_rsync.log`, human-readable transfer stats via `numfmt`, and runs an optional single-file **test backup** before installing root's crontab entry.

### Swap File Configuration

- Automatically skipped in containers (`IS_CONTAINER=true`).
- Detects active **swap partitions** vs **swap files**: avoids running `fallocate` on physical partitions and offers to keep the partition or disable it (commenting out both device and UUID entries in `/etc/fstab`) before creating `/swapfile`.
- Validates requested size (`>= 128M`) against free disk space (suggesting an 80% safe maximum if space is tight), tries `fallocate` with `dd` fallback, sets `chmod 600`, persists in `/etc/fstab`, and tunes `vm.swappiness` (default `10`) and `vm.vfs_cache_pressure` (default `50`) in `/etc/sysctl.d/99-swap.conf`.
- Swap creation failures warn and continue gracefully rather than aborting the entire provisioning run.

### Security Auditing Suite

- **Lynis**: Installs `lynis`, runs `lynis audit system --quick`, logs full output to `/var/log/setup_harden_security_audit_<timestamp>.log`, and surfaces the hardening index plus the top 5 Lynis suggestions in the summary report.
- **debsecan (Debian only)**: Optionally installs and runs `debsecan --suite <VERSION_CODENAME>` to count and log known package CVEs.

### Provider Package & User Cleanup

- Runs interactively at the end of setup (unless `--skip-cleanup` or `--quiet`) or standalone via `--cleanup-preview` / `--cleanup-only`.
- Uses environment detection to recommend cleanup on commercial cloud VPS hosts while advising caution on personal VMs and skipping bare metal.
- Scans for common cloud/guest packages (`cloud-init`, `qemu-guest-agent`, `open-vm-tools`, provider monitoring agents), default provisioning users (`ubuntu`, `debian`, `admin`, `cloud-user`, `ec2-user`, `linuxuser`), and `/root/.ssh/authorized_keys`.
- **Built-in Safeguards**:
  - Recommends **disabling** `cloud-init` (`/etc/cloud/cloud-init.disabled` + stopping/disabling units) instead of purging it.
  - Requires double confirmation with explicit risk warnings before removing `qemu-guest-agent`.
  - Excludes your newly configured/managed admin user and **skips removing the active `SUDO_USER`** mid-run so your live session is never disconnected.
  - Audits `/root/.ssh/authorized_keys` with an automatic backup and a safe editor fallback (`$EDITOR`, `nano`, `vim`, `vi`).

---

## End-to-End Interactive Walkthrough

This walkthrough reflects the interactive execution flow on a fresh **Ubuntu 24.04 / 26.04 LTS** or **Debian 12 / 13** cloud VPS.

### 1. Preparation & Integrity Check

```bash
wget https://raw.githubusercontent.com/buildplan/du_setup/refs/heads/main/du_setup.sh
wget https://raw.githubusercontent.com/buildplan/du_setup/refs/heads/main/du_setup.sh.sha256
sha256sum -c du_setup.sh.sha256
chmod +x du_setup.sh
sudo -i
./du_setup.sh
```

At startup, the script executes `ensure_system_path`, confirms `EUID == 0`, creates a private temp directory (`/tmp/du_setup.XXXXXX`, mode `700`), and initializes `/var/log/du_setup_<timestamp>.log` (`chmod 600`).

### 2. Dependencies, Compatibility & Environment Detection

- **`check_dependencies`**: Verifies `curl`, `ca-certificates`, `sudo`, `gpg`, `passwd` tools, `adduser`, `iproute2`, and `procps`, installs any missing packages, and refreshes the shell hash cache (`hash -r`).
- **`check_system`**: Confirms OS compatibility, detects SSH unit (`ssh.socket` on Ubuntu 24.04+/26.04 or `ssh.service` on Debian), checks connectivity, `/var/log`, and `/etc/shadow` (`640`).
- **`run_update_check`**: Compares the local `CURRENT_VERSION` against GitHub and offers a checksum-verified self-update if a newer release exists.
- **`detect_environment`**: Classifies the host (e.g., `commercial-cloud` / `Hetzner Cloud` or `Vultr`).

### 3. Configuration Collection & Essential Packages

- **`collect_config`**: Prompts for admin username (e.g., `adminuser`), hostname (`myserver`), pretty hostname (`My Server`), and SSH port (defaults to active port or `2222`). Detects public IPv4/IPv6 and local LAN IP, then displays a summary for confirmation.
- **`install_packages`**: Runs `apt-get update` and non-interactive `apt-get upgrade`, then installs missing baseline packages (`ufw`, `unattended-upgrades`, `chrony`, `rsync`, `wget`, `vim`, `htop`, `iotop`, `nethogs`, `netcat-openbsd`, `ncdu`, `tree`, `rsyslog`, `cron`, `jq`, `gawk`, `coreutils`, `perl`, `git`, `apt-listchanges`, `ca-certificates`, `gnupg`, `logrotate`, `make`, `ssh`, `openssh-client`, `openssh-server`).

### 4. User Management & System Config

- **`setup_user`**: Creates `adminuser` (or reuses an existing account), sets or auto-generates a sudo password, validates and writes SSH keys to `/home/adminuser/.ssh/authorized_keys` (`0600`), optionally installs the custom `.bashrc`, and confirms `sudo` group membership via `usermod -aG sudo` and `getent group sudo`.
- **`configure_system`**: Backs up script + `/etc/hosts`, `/etc/fstab`, `/etc/sysctl.conf` into `/root/setup_harden_backup_<timestamp>/`, sets timezone, offers interactive locale setup (installing `locales` if absent), applies static/pretty hostname, updates `/etc/hosts`, and locks down `cloud-init` host overrides.

### 5. Firewall (UFW) & Intrusion Prevention (Fail2Ban / CrowdSec)

- **`configure_firewall`**: Sets default deny incoming / allow outgoing, adds `ufw limit 2222/tcp`, optionally opens HTTP (`80`), HTTPS (`443`), Tailscale (`41641/udp`), or custom ports, auto-enables `IPV6=yes` when IPv6 is present, adds a temporary rule for the previous SSH port (`22/tcp`) during transition, and enables UFW.
- **IDS Selection**: Prompts for `1) Fail2Ban`, `2) CrowdSec`, or `3) Skip`.
  - Choosing **Fail2Ban** installs `fail2ban`, `nftables`, and `python3-systemd`, offers to whitelist your detected SSH IP and extra CIDRs, asks whether to enable optional `ufw-probes`, configures `banaction = nftables-allports` + `backend = systemd`, and verifies `fail2ban-client status`.
  - Choosing **CrowdSec** installs the CrowdSec agent, firewall bouncer, Linux/iptables collections, UFW log acquisition, and optional hub collections/console enrollment.

### 6. SSH Hardening & Optional 2FA

- **`configure_ssh`**: Backs up `/etc/ssh/sshd_config`, verifies `StrictModes`, prompts you to confirm SSH key login on the current port in a second terminal, writes systemd overrides + `/etc/ssh/sshd_config.d/10-hardening.conf` + `/etc/issue.net`, validates syntax with `sshd -t` and effective key lookup via `sshd -T -C`, restarts SSH, confirms `root@localhost` is rejected, and waits for your confirmation on port `2222` before removing the temporary UFW rule for port `22`.
- **`configure_2fa`**: Optionally sets up Google Authenticator TOTP, prints the QR code and emergency codes, updates `/etc/pam.d/sshd` and `/etc/ssh/sshd_config.d/95-2fa-adminuser.conf`, and verifies login in a second terminal with automatic rollback on failure.

### 7. Updates, Time, Secure DNS & Kernel Hardening

- **`configure_auto_updates`**: Enables `unattended-upgrades`.
- **`configure_time_sync`**: Enables `chrony` and logs `chronyc tracking`.
- **`configure_secure_dns`**: Optionally configures `systemd-resolved` with Quad9 + Cloudflare DoT.
- **`configure_kernel_hardening`**: Optionally writes and applies `/etc/sysctl.d/99-du-hardening.conf`.

### 8. Optional Stack: Docker, Mesh VPN, Backups, Swap & Audit

- **`install_docker`**: Installs Docker Engine + Compose + `skopeo`, applies hardened `/etc/docker/daemon.json`, offers `DOCKER-USER` UFW hardening, runs `hello-world`, and offers `dtop`.
- **`configure_mesh_vpn`**: Offers `1) Tailscale`, `2) NetBird`, `3) Both`, or `4) Skip`.
- **`setup_backup`**: Optionally configures `/root/run_backup.sh`, `/root/rsync_exclude.txt`, test backup, notifications, and root cron.
- **`configure_swap`**: Detects partitions/files, creates or resizes `/swapfile`, and tunes `sysctl` swap parameters.
- **`configure_security_audit`**: Optionally runs `lynis` and (on Debian) `debsecan`.

### 9. Provider Cleanup, Final Upgrade & Summary Report

- **`cleanup_provider_packages`**: Reviews `cloud-init`, provider packages, default users, and root SSH keys.
- **`final_cleanup`**: Runs `apt-get update`, non-interactive `dist-upgrade` (preserving configs), `autoremove --purge`, `autoclean`, and `systemctl daemon-reload`.
- **`generate_summary`**: Checks service health (`ssh`/`ssh.socket`, `chrony`, `fail2ban`/`crowdsec`, `ufw`, `docker`, `tailscaled`, `netbird`), prints tailored SSH & verification commands, flags any warnings (failed services, `~/.du_initial_sudo_password`, external `NOPASSWD` sudoers), saves everything to `/var/log/du_setup_report_<timestamp>.txt`, and prompts to reboot.

---

## Security Architecture & Defense in Depth

### Layer 1: Access & Identity Control

- **Root Login Blocked**: `PermitRootLogin no` verified automatically after restart.
- **Key-Only SSH (+ Optional TOTP 2FA)**: `PasswordAuthentication no`, `PermitEmptyPasswords no`, `MaxAuthTries 3`, `10-hardening.conf` first-match precedence, `StrictModes` ancestor checks, and optional `publickey,keyboard-interactive` TOTP MFA.
- **Safe Sudo Provisioning**: Avoids passwordless sudo by default; auto-generated initial sudo passwords are stored `0600` with self-clearing reminders to `shred -u`.

### Layer 2: Network & Container Perimeter

- **UFW Stateful Firewall**: Default deny incoming, rate-limited SSH (`ufw limit`), automatic IPv6 parity.
- **Docker `DOCKER-USER` Guard**: Blocks external traffic to published Docker ports (`-p`) via `conntrack --ctstate DNAT` until explicitly opened via `ufw route allow`.
- **Intrusion Prevention**: Native `nftables-allports` Fail2Ban drops (with spoof-resistant optional `ufw-probes`) or CrowdSec collaborative firewall bouncer.
- **Encrypted DNS (Optional)**: DNS-over-TLS via Quad9 + Cloudflare with mDNS and LLMNR disabled.

### Layer 3: Kernel & Host Hardening

- **Network & Process Sysctls**: Spoofing protection (`rp_filter`), SYN cookies, disabled redirects/source routing, ASLR, `kptr_restrict=2`, `dmesg_restrict=1`, `yama.ptrace_scope=1`, and hardlink/symlink TOCTOU protection.
- **Symlink & Parser Safety**: Config files are parsed without `eval`/`source`; `.ssh`, `authorized_keys`, `.bashrc`, and sudoers writes explicitly reject symlinks.
- **Attack Surface Reduction**: Optional cloud provider agent/user cleanup and root SSH key audit.

### Layer 4: Patching, Visibility & Recovery

- **Automated Patching**: `unattended-upgrades` for timely security updates.
- **Continuous Visibility**: Lynis & debsecan audits, structured summary reports, and complete execution logs.
- **Fail-Safe Rollbacks**: Pre-change configuration backups and automated SSH/2FA/UFW rollback paths.

---

## Logging, Reports & Backups

### Primary Log & Report Files

| File | Permissions | Purpose | Rotation |
| :-- | :-- | :-- | :-- |
| `/var/log/du_setup_<timestamp>.log` | `0600` | Full script execution log (secrets redacted) | Per-run |
| `/var/log/du_setup_report_<timestamp>.txt` | `0600` | Final service status, configuration summary, and post-reboot commands | Per-run |
| `/var/log/backup_rsync.log` | `0600` | Automated and test backup results | Auto-rotated at 10 MB (`.1`) |
| `/var/log/setup_harden_security_audit_<timestamp>.log` | `0600` | Lynis & debsecan audit outputs | Per-run |

### Configuration Backups

**Backup Directory**: `/root/setup_harden_backup_<timestamp>/` (`chmod 700`)

Depending on which modules you run, the directory stores pre-change copies of:

- `du_setup_v<version>.sh` (audit copy of the executed script)
- `hosts.backup`, `fstab.backup`, `sysctl.conf.backup`, and patched cloud-init `hosts.*.tmpl.backup`
- `sshd_config.backup_<timestamp>` (and `sshd_config.2fa_backup_<timestamp>` if fallback mode used)
- `pam_sshd.backup_<timestamp>` (when 2FA is enabled)
- `resolved.conf.backup` (when Secure DNS is enabled)
- `ufw_after.rules.backup_<timestamp>` and `ufw_after6.rules.backup_<timestamp>` (when Docker UFW hardening updates rules)
- `root_authorized_keys.backup.<timestamp>` (when auditing root SSH keys)

---

## Post-Installation Verification

### 1. SSH Access & Initial Sudo Password

```bash
# Test SSH login on the configured port (with 2FA code if enabled)
ssh -p <custom_port> <username>@<server_ip>

# If an initial random sudo password was generated, save it and shred the file immediately:
cat ~/.du_initial_sudo_password
shred -u ~/.du_initial_sudo_password

# Confirm sudo works
sudo -v
```

### 2. Firewall & Intrusion Prevention

```bash
# UFW rules (expect LIMIT on SSH port and IPv6 rules if IPv6 is available)
sudo ufw status verbose

# If Fail2Ban is installed:
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo nft list table inet f2b-table

# If CrowdSec is installed:
sudo cscli metrics
sudo cscli decisions list
sudo cscli bouncers list
sudo cscli collections list
```

### 3. Time Sync, Encrypted DNS, Kernel & Swap

```bash
# Time sync
chronyc tracking

# Hostname
hostnamectl status

# Secure DNS (if enabled)
resolvectl status

# Kernel hardening (if enabled)
sudo sysctl fs.protected_hardlinks kernel.yama.ptrace_scope net.ipv4.tcp_syncookies

# Swap (if enabled)
sudo swapon --show && free -h
```

### 4. Docker & UFW `DOCKER-USER` Guard (If Installed)

```bash
# Verify Docker daemon & group membership (after logging out and back in)
sudo systemctl status docker
groups "$USER" | grep docker
docker ps

# Verify DOCKER-USER chain rules (if hardened)
sudo iptables -L DOCKER-USER -n -v

# Launch dtop TUI (if installed)
dtop
```

### 5. Mesh VPN (If Installed)

```bash
# Tailscale
tailscale status
tailscale ip

# NetBird
netbird status
ip -4 addr show wt0
```

### 6. Backup System (If Configured)

```bash
sudo cat /root/.ssh/id_ed25519.pub
sudo /root/run_backup.sh
sudo less /var/log/backup_rsync.log
sudo crontab -l | grep run_backup.sh
```

---

## Advanced Configuration

### Exposing Docker Container Ports with `DOCKER-USER` Hardening

When Docker UFW hardening (`DU_DOCKER_UFW_HARDEN="true"`) is enabled, published container ports are blocked externally by default.

- **Best Practice (Internal Services Behind a Reverse Proxy):** Bind directly to localhost:

  ```bash
  docker run -p 127.0.0.1:8080:8080 my-app
  ```

- **Publicly Exposed Container Ports:** Allow routed traffic using the **internal container destination port** (for example, if you map `-p 80:8080`, the container destination port is `8080`):

  ```bash
  sudo ufw route allow proto tcp from any to any port 8080 comment 'My Container App'
  ```

### Additional OpenSSH Hardening & Key Options

If you want extra directives beyond `/etc/ssh/sshd_config.d/10-hardening.conf`, place them in a separate drop-in (e.g., `/etc/ssh/sshd_config.d/20-custom.conf`) and test with `sudo sshd -t` before restarting:

```sshconfig
# Modern OpenSSH optional directives (/etc/ssh/sshd_config.d/20-custom.conf)
Compression no
UseDNS no
GSSAPIAuthentication no
KerberosAuthentication no
StrictModes yes
IgnoreRhosts yes
HostbasedAuthentication no
AllowAgentForwarding no
```

Restricting an individual SSH key in `~/.ssh/authorized_keys` (supported by `du_setup.sh`'s key validator):

```text
from="192.168.1.0/24",restrict,command="/usr/bin/rsync --server ..." ssh-ed25519 AAAAC3Nza... backup-key
```

### Managing Fail2Ban `ignoreip` & Optional `ufw-probes`

To whitelist additional admin or VPN IPs later:

```bash
sudo nano /etc/fail2ban/jail.local
# Update under [DEFAULT]:
# ignoreip = 127.0.0.1/8 ::1 100.64.0.0/10 YOUR_STATIC_IP

sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

If you want to enable `ufw-probes` after whitelisting your admin/VPN IPs, change `enabled = false` to `enabled = true` under `[ufw-probes]` in `/etc/fail2ban/jail.local` and restart Fail2Ban.

### Managing CrowdSec Collections & Custom Acquisitions

```bash
# Update hub and install additional service parsers/scenarios
sudo cscli hub update
sudo cscli collections install crowdsecurity/nginx crowdsecurity/http-cve
sudo systemctl reload crowdsec

# Check active alerts and decisions
sudo cscli alerts list
sudo cscli decisions list
```

### Customizing Backup Schedule & Rsync Options

- **Change backup schedule:** Update root's crontab directly (the schedule is managed in crontab, not inside `/root/run_backup.sh`):

  ```bash
  sudo crontab -e
  ```

- **Add exclusions:** Edit `/root/rsync_exclude.txt`.
- **Add bandwidth limits:** Edit the `rsync` line in `/root/run_backup.sh` (e.g., add `--bwlimit=5000` for ~5 MB/s).

### Tailscale Exit Node & Custom Servers

```bash
# Enable IP forwarding for exit node usage
cat <<'EOF' | sudo tee /etc/sysctl.d/99-tailscale.conf
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf

# Apply options idempotently on a connected node
sudo tailscale set --advertise-exit-node
```

---

## Troubleshooting Guide

### SSH or 2FA Lockout Recovery

If you lose SSH access, open your provider's out-of-band console and run:

```bash
# 1. Remove hardening/2FA drop-ins and systemd port overrides
sudo rm -f /etc/ssh/sshd_config.d/10-hardening.conf /etc/ssh/sshd_config.d/95-2fa-*.conf
sudo rm -rf /etc/systemd/system/ssh.socket.d /etc/systemd/system/ssh.service.d /etc/systemd/system/sshd.service.d
sudo systemctl daemon-reload

# 2. Restore original sshd_config (and PAM if 2FA was enabled)
LATEST_BACKUP=$(ls -td /root/setup_harden_backup_* | head -1)
sudo cp "$(ls -t "$LATEST_BACKUP"/sshd_config.backup_* | head -1)" /etc/ssh/sshd_config
ls "$LATEST_BACKUP"/pam_sshd.backup_* >/dev/null 2>&1 && \
  sudo cp "$(ls -t "$LATEST_BACKUP"/pam_sshd.backup_* | head -1)" /etc/pam.d/sshd

# 3. Validate config, allow restored port(s) in UFW, and restart SSH
sudo /usr/sbin/sshd -t
sudo /usr/sbin/sshd -T | awk 'tolower($1) == "port" { print $2 }' | while read -r port; do
    sudo ufw allow "$port/tcp"
done
sudo systemctl restart ssh.socket 2>/dev/null || true
sudo systemctl restart ssh 2>/dev/null || sudo systemctl restart sshd
```

### `--quiet` Mode Aborts Before Installing Anything

This is intentional pre-flight lockout protection (`validate_quiet_mode_config`). Common causes:

- **`DU_SSH_PUBLIC_KEY` still contains placeholder text** or is malformed — replace it with a real `ssh-ed25519`, `ecdsa-*`, or `ssh-rsa` public key.
- **`DU_USERNAME` is `root` or has a non-login shell** (`nologin`/`false`) — pick a standard login-capable username.
- **`DU_SSH_PORT` is `< 1024` and not the currently active SSH port** — use `1024–65535` (e.g., `2222`) or your active port.
- **Unsupported variable in `--config`** — every non-comment line in `--config` must define a `DU_*` variable.

### Published Docker Port Is Unreachable Externally

If `DOCKER-USER` UFW hardening is enabled, Docker's `-p` flag no longer bypasses UFW:

1. Check the container's **internal** port (`docker ps` shows `0.0.0.0:80->8080/tcp` → internal port is `8080`).
2. Add a UFW route rule for that internal port:

   ```bash
   sudo ufw route allow proto tcp from any to any port 8080
   ```

3. Also verify your cloud provider's external network firewall allows the host port (`80/tcp`).

### Fail2Ban or CrowdSec Issues

```bash
# Fail2Ban: verify systemd journal backend and nftables table
sudo fail2ban-client status sshd
sudo journalctl -u fail2ban -n 50 --no-pager
sudo nft list table inet f2b-table

# CrowdSec: verify agent and firewall bouncer
sudo systemctl status crowdsec crowdsec-firewall-bouncer
sudo cscli bouncers list
sudo journalctl -u crowdsec -n 50 --no-pager
```

### Secure DNS / Locked `/etc/resolv.conf`

Some VPS providers set `/etc/resolv.conf` immutable or manage it via host mounts. Check its state:

```bash
ls -la /etc/resolv.conf
lsattr /etc/resolv.conf 2>/dev/null || true
resolvectl status
```

If `/etc/resolv.conf` is not symlinked to `/run/systemd/resolve/stub-resolv.conf`, unlock it (`sudo chattr -i /etc/resolv.conf`) or configure DNS at the VPS provider control panel.

### Backup System Issues

```bash
# Verify key permissions & remote connectivity
sudo ls -la /root/.ssh/id_ed25519*
sudo ssh -p <backup_port> -i /root/.ssh/id_ed25519 <user>@<host> true

# For Hetzner Storage Box, ensure ~/.ssh exists remotely:
sudo ssh -p 23 <user>@<host> "mkdir -p ~/.ssh && chmod 700 ~/.ssh"

# Run manually and inspect logs
sudo /root/run_backup.sh
sudo tail -n 50 /var/log/backup_rsync.log
```

### Tailscale & NetBird Issues

```bash
# Tailscale
sudo systemctl status tailscaled
sudo journalctl -u tailscaled -n 50 --no-pager
tailscale status
sudo ufw status | grep 41641

# NetBird
sudo systemctl status netbird
sudo journalctl -u netbird -n 50 --no-pager
netbird status
```

### Docker Permission or Daemon Issues

```bash
# Ensure user is in docker group (re-login required after adding)
sudo usermod -aG docker "$USER"
newgrp docker
groups "$USER"

# Inspect daemon status and JSON config validity
sudo jq . /etc/docker/daemon.json
sudo systemctl status docker
sudo journalctl -u docker -n 50 --no-pager
```

---

## Best Practices

### Pre-Installation

1. **Start Clean**: Run on a fresh Debian or Ubuntu image whenever possible.
2. **Keep Console Access Ready**: Verify out-of-band console access in your VPS dashboard before changing SSH settings.
3. **Prepare SSH Keys Ahead of Time**: Use your own Ed25519 key pair rather than relying on server-generated keys.
4. **Check Provider Edge Firewalls**: Ensure your cloud firewall permits your custom SSH port (and UDP `41641` if using Tailscale).

### Post-Installation

1. **Save & Shred Auto-Generated Passwords**: If `~/.du_initial_sudo_password` was created, save it to your password manager (or change it with `passwd`) and run `shred -u ~/.du_initial_sudo_password`.
2. **Review External `NOPASSWD` Sudoers**: If the summary report flags a pre-existing cloud-init `NOPASSWD` file in `/etc/sudoers.d/`, review or remove it if you want `sudo` to require a password.
3. **Reboot Cleanly**: Reboot to apply kernel updates, `sysctl` settings, and service transitions cleanly.
4. **Remove Deferred Default Users**: If provider cleanup skipped removing your active `SUDO_USER` (e.g., `ubuntu` or `debian`), log back in as your new admin user after reboot and run `sudo -E ./du_setup.sh --cleanup-only`.

### Ongoing Maintenance

```bash
# Routine health check
sudo ufw status
sudo systemctl status ssh chrony
sudo fail2ban-client status 2>/dev/null || sudo cscli metrics 2>/dev/null

# Periodic security audits
sudo lynis audit system --quick
# Debian only:
sudo debsecan --suite "$(. /etc/os-release && echo "$VERSION_CODENAME")"
```

---

## FAQ

**Is this script safe to run on production servers?**  
Yes—it is designed for production baselines with pre-change backups, `sshd -T -C` verification, automatic SSH/2FA rollback, and strict pre-flight checks. Always test your `du_setup.env` on a staging VM first.

**Why did `--quiet` fail when I didn't pass `--config`?**  
`--quiet` requires `DU_USERNAME` and a valid `DU_SSH_PUBLIC_KEY` (unless the existing user already has valid `authorized_keys`) via `--config <file>` or exported `DU_*` environment variables. This guarantees unattended runs cannot lock you out of SSH.

**Can I run the script multiple times?**  
Yes. The script is idempotent—it checks for existing users, keys, UFW rules, `sysctl` files, Fail2Ban configs, Docker `daemon.json`, `DOCKER-USER` blocks, and Tailscale connections before making changes.

**Should I choose Fail2Ban or CrowdSec?**  
Choose **Fail2Ban** for a lightweight, self-contained setup using native `nftables` drops with minimal RAM overhead. Choose **CrowdSec** if you want collaborative IP threat intelligence, richer application parsers (Nginx/HTTP-CVE), or central console visibility.

**Can I use both Tailscale and NetBird?**  
Yes—both interactive mode and `DU_VPN="both"` support installing and configuring Tailscale and NetBird together.

**Will enabling SSH 2FA lock out key-only users who don't have a Unix password?**  
No. `configure_2fa()` comments out `@include common-auth` in `/etc/pam.d/sshd` and enforces `AuthenticationMethods publickey,keyboard-interactive`, so login requires strictly your SSH key plus your TOTP code.

**Why doesn't the script break on minimal Debian servers when I use `su`?**  
`du_setup.sh` runs `ensure_system_path()` at startup to ensure `/usr/local/sbin`, `/usr/sbin`, and `/sbin` are always in `PATH` (preventing `usermod: command not found` and similar errors) and installs missing core packages (`passwd`, `adduser`, `iproute2`, `procps`, `ca-certificates`) automatically.

**How do I modify the automated backup schedule?**  
Run `sudo crontab -e` and adjust the cron line pointing to `/root/run_backup.sh`.

---

## Additional Resources

### Project Links

- **GitHub Repository**: [https://github.com/buildplan/du_setup](https://github.com/buildplan/du_setup)
- **Example Automation Config**: [`du_setup.env.example`](https://github.com/buildplan/du_setup/blob/main/du_setup.env.example)
- **Issue Tracker**: [https://github.com/buildplan/du_setup/issues](https://github.com/buildplan/du_setup/issues)

### External References

- **Debian Administrator's Handbook**: [https://debian-handbook.info/](https://debian-handbook.info/)
- **Ubuntu Server Documentation**: [https://ubuntu.com/server/docs](https://ubuntu.com/server/docs)
- **SSH Hardening Guide**: [https://www.sshaudit.com/hardening_guides.html](https://www.sshaudit.com/hardening_guides.html)
- **UFW Documentation**: [https://help.ubuntu.com/community/UFW](https://help.ubuntu.com/community/UFW)
- **Fail2Ban Documentation**: [https://www.fail2ban.org/wiki/index.php/Main_Page](https://www.fail2ban.org/wiki/index.php/Main_Page)
- **CrowdSec Documentation**: [https://docs.crowdsec.net/](https://docs.crowdsec.net/)
- **Debian `unattended-upgrades`**: [https://wiki.debian.org/UnattendedUpgrades](https://wiki.debian.org/UnattendedUpgrades)
- **`sysctl` Manual**: [https://manpages.debian.org/trixie/procps/sysctl.8.en.html](https://manpages.debian.org/trixie/procps/sysctl.8.en.html)
- **Docker Documentation**: [https://docs.docker.com/manuals/](https://docs.docker.com/manuals/)
- **`dtop` (Docker Container TUI)**: [https://github.com/amir20/dtop](https://github.com/amir20/dtop)
- **Tailscale Documentation**: [https://tailscale.com/kb](https://tailscale.com/kb)
- **NetBird Documentation**: [https://docs.netbird.io/](https://docs.netbird.io/)
- **`rsync` Manual**: [https://man.archlinux.org/man/rsync.1](https://man.archlinux.org/man/rsync.1)
- **`swapon` Manual**: [https://man.archlinux.org/man/swapon.8](https://man.archlinux.org/man/swapon.8)
- **`debsecan` Manual**: [https://manpages.debian.org/trixie/debsecan/debsecan.1.en.html](https://manpages.debian.org/trixie/debsecan/debsecan.1.en.html)
- **Lynis Documentation**: [https://cisofy.com/lynis/](https://cisofy.com/lynis/)

---

*This documentation is maintained alongside the `du_setup` script. For the most current release and checksum, always refer to the [GitHub repository](https://github.com/buildplan/du_setup).*

**License**: [MIT License](https://github.com/buildplan/du_setup/blob/main/LICENSE)

**Disclaimer**: This script is provided "as is" without warranty. Use at your own risk and always test in non-production environments first.
