# Open-Motion
Open Source Alight Motion Alternative For Android Forked from Open-Motion



# Open Motion — Android Edition

An Android APK build of **[Open Motion](https://github.com)**, a lightweight, open-source motion graphics and keyframe animation studio. Packaged with Capacitor and automated via GitHub Actions for seamless mobile use.

<p align="center">
  <a href="../../releases/latest">
    <img src="https://shields.io" alt="Download Latest APK">
  </a>
</p>

---

## 📱 What's New in This Android Build

* **Native Android Packaging:** Wrapped using **Capacitor** to run as a standalone, full-screen Android application without browser clutter.
* **Complete English Localization:** Configured to boot in English by default (`lang="en"`), with a build-time translation pass that converts remaining hardcoded Indonesian UI labels into English.
* **High-Resolution App Icon:** Properly configured Android launcher icons using Open Motion's official `512×512` artwork across all screen densities.
* **Automated CI/CD & Public Releases:** Built and signed automatically via **GitHub Actions** (JDK 21 / Node 22) and published directly to **GitHub Releases** for one-tap downloading.

---

## ✨ Core Features

* **Keyframe Animation Engine:** Animate position, scale, rotation, opacity, and custom properties smoothly over time.
* **Multi-Layer Timeline:** Organize text, shapes, images, and visual elements across stacked layers with precision timing controls.
* **Visual Effects & Compositing:** Apply real-time filters, blending modes, and motion transitions directly on your device.
* **Local Workspace & Portable Projects:** Save your work locally on your device or export/import portable `.om` project bundles.
* **Flexible Exports:** Render your animations as video files or image sequences right from the editor.

---

## 📥 How to Install

1. Open the **[Releases](../../releases/latest)** page on your Android device.
2. Tap **`Open-Motion.apk`** under **Assets** to download the installer.
3. Open the downloaded `.apk` file and tap **Install** *(enable **"Install from unknown sources"** in your browser or file manager settings if prompted)*.

---

## 🛠️ How It's Built

This repository uses a custom GitHub Actions workflow (`.github/workflows/apk.yml`) that:
1. Bundles the web application assets and injects English locale defaults and string replacements.
2. Generates a native Android project using `@capacitor/cli` and `@capacitor/android`.
3. Replaces default launcher mipmaps with the `512×512` Open Motion icon.
4. Compiles the APK via Gradle and attaches it to a new GitHub Release.

---

## 📜 Credits & License

* **Original Web Application:** Created by **[Hada45](https://github.com)**.
* **Android Packaging & Localization:** Maintained by **[mdabdulwahid0](https://github.com)**.
* **License:** Distributed under the **GNU General Public License v3.0 (GPLv3)**. See the [LICENSE](./LICENSE) file for full details.

