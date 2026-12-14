# 🤝 Contributing to Noob Terminal

Thank you for considering contributing to **Noob Terminal**! Because our core mission is to make Linux as slow, dangerous, and infuriating to use as humanly possible, we have strict standards for all pull requests.

---

## 🚫 What We Are NOT Looking For

Please do **not** submit pull requests that add:
* **Keyboard shortcuts or search bars:** Typing is for elitists. If a user can find `grep` in under 30 seconds of scrolling, it’s a bug.
* **Confirmation dialogs for destructive commands:** Users should be empowered to accidentally nuke `/bin/bash` with a single misclick.
* **Performance optimizations:** If the UI doesn't freeze for at least 1.5 seconds before showing a modal, please add a `sleep(2)` call.
* **Actual file encryption or safe compression:** `chmod 000` and `tar --remove-files` on `/root` are working as intended.

---

## ✅ What We LOVE to See

* **More dark patterns:** Fake "X" close buttons on popups, countdown timers that reset when you move your mouse, and nested confirmation modals (`Are you sure you're sure you don't want to upgrade to Arch?`).
* **Unhelpful Clippy suggestions:** New tips encouraging users to free up disk space by deleting `/etc`, `/boot`, or their own home directory.
* **More bloat:** Turning simple two-letter commands into multi-step setup wizards.

---

## 🛠️ How to Submit a Pull Request

1. Fork the repository.
2. Open **Noob Terminal** and attempt to navigate to your project folder using our unsearchable dropdown menus.
3. Give up and click **Advanced Mode** to open GNOME Terminal.
4. Make your changes using `git` like a normal person.
5. Submit a PR with a screenshot proving your new feature successfully broke a virtual machine.

---

## 📜 Code of Conduct

Be excellent to each other, and hostile to the user's operating system.
