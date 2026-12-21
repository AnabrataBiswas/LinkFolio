<div align="center">

<img src="./assets/logo.png" alt="PopWave Pro Logo" width="110" />

# 📂 LinkFolio

**A fast, file-manager-style link, video, and playlist organizer for Android.**  
*Organize the web with nested folders, instant multitasking share popups, true AMOLED themes, offline JSON smart merge, and private Google Sheets sync.*

[![Version](https://img.shields.io/badge/Version-v1.0.0-1565C0?style=for-the-badge)](https://github.com/AnabrataBiswas/LinkFolio/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/AnabrataBiswas/LinkFolio/releases/latest)
[![Storage](https://img.shields.io/badge/Storage-Offline--First%20%2B%20Sheets%20Sync-0F9D58?style=for-the-badge&logo=googlesheets&logoColor=white)](#google-sheets-sync)
[![License](https://img.shields.io/badge/Distribution-Freeware%20APK-6A1B9A?style=for-the-badge)](./LICENSE)

<br />

[📥 **Download Latest APK (v1.0.0)**](https://github.com/AnabrataBiswas/LinkFolio/releases/latest) •
[✨ **Features**](#features) •
[🔄 **A-to-Z Workflow**](#app-flow) •
[☁️ **Google Sheets Sync**](#google-sheets-sync) •
[☕ **Support**](#support)

</div>

---

<a id="screenshots"></a>
## 📸 Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <img src="./screenshots/01-home.png" alt="Home & Folders" width="240" /><br />
        <sub><b>Color-Coded Folder Hierarchy</b></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots/02-video-cards.png" alt="Rich Video Cards" width="240" /><br />
        <sub><b>Rich Metadata & Video Cards</b></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots/03-share-popup.png" alt="Multitasking Share Sheet" width="240" /><br />
        <sub><b>Instant Multitasking Share Popup</b></sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="33%">
        <img src="./screenshots/04-amoled-quick-add.png" alt="AMOLED Dark Mode" width="240" /><br />
        <sub><b>AMOLED Obsidian & Quick Actions</b></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots/05-themes-settings.png" alt="Curated Themes & Fonts" width="240" /><br />
        <sub><b>6 Curated Themes & Custom Fonts</b></sub>
      </td>
      <td align="center" width="33%">
        <img src="./screenshots/06-backup-sync.png" alt="Backup & Sheets Sync" width="240" /><br />
        <sub><b>Smart Merge & Google Sheets Sync</b></sub>
      </td>
    </tr>
  </table>
</div>

---

<a id="features"></a>
## ✨ Key Features

### ⚡ Instant Multitasking Share Popup
* **Save From Any App:** Tap **Share → LinkFolio** inside YouTube, Chrome, Instagram, X, Telegram, or any Android app.
* **Zero App Switching:** A clean floating **Choose Target Folder** modal opens right over your current screen so your video or browsing session stays uninterrupted.
* **Organize On The Fly:** Drill into nested folders, create a `+ New Folder` right inside the popup, or hit **Select Home** to save instantly.

### 🗂️ File-Manager-Style Organization
* **Unlimited Nested Subfolders:** Structure links and videos just like a classic file manager (`Home > Coding & Dev > Android UI`) with interactive breadcrumb navigation.
* **Custom Folder Colors:** Visually color-code folders for instant recognition across study lectures, dev resources, playlists, and watch-later queues.
* **Effortless Arrangement:** Sort items (`Newest`, etc.), toggle views (`List`), and quickly move, rename, edit, or delete links and folders from the three-dot menu.
* **Instant Search & Tagging:** Find any saved video, link, or `#tag` quickly from the top search bar.

### 🎬 Smart Media & Metadata Cards
* **Auto-Fetched Previews:** Pulls thumbnails, titles, descriptions, and source platform badges (e.g., `YouTube`).
* **Video & Playlist Detection:** Distinct visual badges immediately separate standalone videos from full playlists.

### 🎨 Curated Themes & Custom Typography
* **Follow System or Manual Toggle:** Adapt automatically to Android Light/Dark mode or lock your preferred look.
* **6 Hand-Crafted Themes:**

  | Theme | Palette Style |
  | :--- | :--- |
  | **Pure Daylight** | Crisp neutral-white & slate |
  | **AMOLED Obsidian** | True `#000000` OLED black & silver |
  | **Oceanic Cobalt** | Deep marine blue & cyan accents |
  | **Emerald Slate** | Botanical sage & forest tones |
  | **Royal Amethyst** | Velvet indigo & lavender highlights |
  | **Warm Terracotta** | Sandstone cream & burnt sienna |

* **Custom Fonts:** Use your device's system typeface or upload any custom `.ttf` / `.otf` font file directly inside Settings.

### ☁️ Offline Backup, Smart Merge & Google Sheets Sync
* **Local-First & Private:** Your library lives on your device with no mandatory accounts, logins, or tracking servers.
* **JSON Export & UUID-First Smart Merge:** Export your entire library to `.json`. When importing on another device, LinkFolio's **Smart Merge** preserves existing folders and links, merges matching hierarchy paths, deduplicates identical URLs, combines tags atomically, and optionally applies your saved theme.
* **Two-Way Google Sheets Sync:** Sync your links across multiple Android devices in the background using **Google Apps Script** and **WorkManager**—powered by your own private Google Sheet.

---

<a id="app-flow"></a>
## 🔄 A-to-Z App Flow

1. **Install & Launch:** Install the APK and open LinkFolio—no account or sign-up required.
2. **Build Your Structure:** Tap the bottom-right **`+`** button → **Create Folder**, pick a name and color, and nest subfolders as deeply as you need.
3. **Save From Anywhere (Multitasking):** While watching a YouTube video or reading an article, tap **Share → LinkFolio**. Pick any folder (or tap **`+ New Folder`**) in the floating overlay and return immediately to your app.
4. **Paste Manually Anytime:** Tap **`+`** → **Add / Paste Link** inside LinkFolio to fetch metadata, assign `#tags`, and drop links straight into the active folder.
5. **Search & Browse:** Navigate effortlessly via top breadcrumbs (`Home > Folder > Subfolder`), sort by newest, or search by title, URL, or `#tag`.
6. **Personalize:** Open the top-right **Settings (⚙️)** icon to switch between the 6 curated themes, enable true **AMOLED Obsidian**, or load a custom `.ttf` / `.otf` font.
7. **Back Up or Sync:** Export a portable `.json` backup anytime, or connect your private Google Sheet for automatic two-way background sync across devices.

---

<a id="google-sheets-sync"></a>
## ☁️ Google Sheets Sync Setup

Keep your library synced across devices using your own Google account without third-party servers:

1. Open LinkFolio → **Settings (⚙️)** → scroll to **Google Sheets Sync**.
2. Tap **Copy Google Apps Script**.
3. Create a blank spreadsheet in **Google Sheets** → open **Extensions → Apps Script**.
4. Paste the copied script, save it, and select **Deploy → New deployment → Web app**.
5. Set *Execute as* to **Me** and *Who has access* to **Anyone**, then authorize and copy the Web App URL.
6. Return to LinkFolio → tap **Setup**, paste the Web App URL, and tap **Sync Now**. Background two-way sync via WorkManager will handle updates automatically.

---

<a id="installation"></a>
## 📥 Installation

1. Go to the [**Releases**](https://github.com/AnabrataBiswas/LinkFolio/releases/latest) page.
2. Download the latest `LinkFolio-v1.0.0-universal.apk` under **Assets**.
3. Open the downloaded file on your Android device (enable *Install from unknown sources* if prompted).
4. Launch **LinkFolio** and start organizing.

---

## ℹ️ Source Code & Transparency Notice

This repository serves as the **official distribution hub, documentation center, and issue tracker** for LinkFolio.

* **Pre-Built Release Only:** The original local Android Studio project directory for `v1.0.0` was deleted prior to publishing, so the compiled, fully functional APK is distributed here without public source files.
* **Privacy First:** LinkFolio contains no ads, no analytics trackers, and no third-party cloud servers. Data stays stored locally on your device unless you explicitly connect your own Google Sheet.

---

<a id="support"></a>
## ☕ Support the Developer

LinkFolio is free and ad-free. If it helps keep your videos and links organized, consider supporting future projects:

<div align="center">

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/abheroism0s)
[![Instagram](https://img.shields.io/badge/Instagram-@abheroism-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/abheroism)

**Made with ❤️ by Anabrata**

</div>
