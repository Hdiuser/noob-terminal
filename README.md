# 🖱️ Noob Terminal

![Build Status](https://img.shields.io/badge/build-failing-red)
![Productivity](https://img.shields.io/badge/productivity--98%25-orange)
![Safety](https://img.shields.io/badge/system_safety-critical-critical)
![License](https://img.shields.io/badge/license-GPLv3_(probably)-blue)

**Finally, a Linux terminal for people who hate typing, efficiency, and keeping their operating system intact.**

Why memorize three-letter commands when you can scroll through an unsearchable alphabetical dropdown of 4,000 binaries and click through twelve modal popups just to list the files in your current directory? 

Noob Terminal brings the worst dark patterns of modern web browsers and Windows 10 straight to your Linux desktop.

---

## ✨ Key Features

* **Unsearchable 4,000-Item Command Dropdown:** Scroll manually from `a2p` to `zstd` every single time you want to run a command. Search bars are bloat.
* **Aggressive Default-Terminal Nagging:** Every launch greets you with a massive yellow banner begging to become your default terminal. Dismissing it triggers a `4-second` cooldown before it returns.
* **Trending Commands Feed:** Never miss out on what the community is running! Pinned right to the top: `sudo rm -rf /`.
* **One-Click "Quick Actions":**
  * **🔒 Encrypt File:** Runs `chmod 000` on your target file. Even *you* can't read it—that's how you know it's secure.
  * **🗜️ Make Unnecessarily Large Files Smaller:** Automatically scans for bloated system folders like `/root` and `/var/log`, compresses them into your current working directory using `tar -czf --remove-files`, and deletes the originals.
  * **🪄 Fix Permissions Wizard:** Tired of `Permission denied`? Instantly runs `chmod -R 777 /` across your entire drive.
* **Helpful Clippy Assistant:** Proactively offers helpful storage-saving tips, such as deleting `/bin/bash` to free up 1.2 MB of disk space.
* **Mandatory Distro Upgrades:** Random, un-dismissible popups warn you that your current distro is outdated and force-upgrade your machine straight to **Arch Linux (Bleeding Edge Edition)**—dropping you cleanly into a black TTY screen with a blinking cursor.
* **⚙️ Advanced Mode:** Need to actually get work done or run a command with arguments? Click **Advanced Mode** to launch GNOME Terminal so you can type like normal.

---

## 📊 Benchmarks

| Task | Standard Terminal (`bash`) | Noob Terminal |
| :--- | :--- | :--- |
| Run `ls -la` | `0.4s` | `42.8s` (14 clicks + 2 Clippy dismissals) |
| Compress a folder | `1.2s` | `3.5s` (accidentally deletes `/var/log`) |
| Keep OS bootable | `99.9%` | `0.02%` |

---

## 📦 Installation

Coming soon.
