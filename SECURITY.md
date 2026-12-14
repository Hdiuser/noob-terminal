# 🛡️ Security Policy

At **Noob Terminal**, we take security seriously—specifically by making sure your system has none of it.

---

## 📋 Supported Versions

| Version | Supported | Status |
| :--- | :--- | :--- |
| `v0.0.1-alpha` | ❌ | Deleted itself during testing |
| `main` | ⚠️ | Actively hostile to your filesystem |

---

## ✅ Known "Features" (Do Not Report)

The following behaviors are **working as intended** and will be closed as `wontfix`:

* **Global `777` Permissions (`Fix Permissions Wizard`):** Read, write, and execute permissions for every user and process on the machine eliminates `Permission denied` errors permanently. Sharing is caring.
* **Zero-Access "Encryption" (`chmod 000`):** If neither attackers nor the file owner can open the file, your data is 100% safe from unauthorized viewing.
* **Destructive Compression (`tar -czf --remove-files` on `/root` and `/var/log`):** Removing system logs prevents hackers from reading your audit trails, and compressing `/root` into your Downloads folder keeps everything neatly in one place.
* **Clippy Deletion Prompts:** Offering to delete `/bin/bash` eliminates the attack surface of shell-based exploits entirely.
* **Unauthenticated Root Execution:** Prompting for a password ruins the seamless point-and-click flow.

---

## 🚨 Reporting a Vulnerability

Please **only** report a security vulnerability if you discover a way for a user to:
* Safely undo an action.
* Prevent an involuntary upgrade to Arch Linux.
* Recover a file after clicking **Encrypt File**.
* Exit the application without opening GNOME Terminal first.

If you find any of these severe flaws, please open a public GitHub Issue immediately so we can patch them out and restore your system's vulnerability.
