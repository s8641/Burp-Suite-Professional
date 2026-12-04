<p align="center">
  <img src="https://github.com/user-attachments/assets/873ef98a-48e0-445b-b5dc-eb5959ad5b34](https://github.com/s8641/RESOURCES/blob/main/Screenshot%202026-12-04%20152752.png" width="800" />
</p>

<h1 align="center">💥 Burp Suite Professional v2026 - Automated Installer</h1>

<p align="center">
  A complete, cross-platform installer for <b>Burp Suite Professional</b> with CLI, GUI (VNC), and loader support.<br>
  Designed for Pentesters, Bug Bounty Hunters, and Ethical Hackers who want a fast setup ⚡<br><br>
  <a href="https://portswigger.net/burp/pro">🔗 Official Website</a> • 
  <a href="https://github.com/KIRAN-KUMAR-K3/BurpPro-Installer](https://github.com/s8641/Burp-Suite-Professional.git">🌐 GitHub Repo</a>
</p>

---

## 📌 Features

- 🔓 One-click installer for Windows
- 🔁 Auto-updater script
- 🧪 Supports manual license activation (loader support)
- 🧩 Java version selector
- 🧙 XFCE launcher creation
- 🎯 VBS shortcut support for Windows
- ❌ No root required (except on Linux for install scripts)

---

## 📥 Installation



<details>
  <summary><strong>☕ Java Version Selector</strong></summary>

```bash
sudo update-alternatives --config java
```

</details>

---

## 🔐 Manual License Activation (Loader)

> After launching Burp, go to **Manual Activation** → Copy the request key into `loader.jar` → Paste response key back into Burp.



## 🪟 Windows Installation

1. Create a folder: `C:\Burp`
2. [Download ZIP](https://github.com/s8641/RESOURCES/blob/main/Burp%20Suite%20Professional.rar) and extract to `C:\Burp`
3. Open PowerShell (Admin) and run:

```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
cd (your burp file location)
./install.ps1
```

4. Set the icon: Right-click `Burp-Suite-Pro.vbs` → Properties → Shortcut tab → Change Icon → `burp-suite.ico`
5. (Optional) Move shortcut to:

```txt
C:\ProgramData\Microsoft\Windows\Start Menu\Programs\
```

<p align="center">
  <img src="https://user-images.githubusercontent.com/29830064/230825172-16c9cfba-4bca-46a4-86df-b352a4330b12.png" width="700">
</p>

---

## 📁 Project Structure

```
Burp Suite Professional/
├── install.sh
├── update.sh
├── install.ps1
├── loader.jar
├── Burp Installer.exe
├── Burp Loader.exe
├── Burp-Suite-Pro.vbs
├── default.nix
├── flake.lock
├── flake.nix
├── README.md
└── Launcher.jpg
```

---

## 🤝 Credits

<details>
<summary>Click to Expand</summary>

* Loader by: [h3110w0r1d-y](https://github.com/h3110w0r1d-y/BurpLoaderKeygen)
* Base script by: [cyb3rzest](https://github.com/s8641)

</details>

---

## 📜 License

This project is licensed under the **MIT License**.

> ⚠️ **Disclaimer:** This repository is for educational & research purposes only. Do not use on unauthorized systems.

---

<p align="center">
  Made with ❤️ by <a href="[https://github.com/s8641)">Kiran Kumar K</a>
</p>
