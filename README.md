# 🚀 IDM Fast Downloader (دانلود سریع با اینترنت دانلود منیجر)

<p align="center">
  <img src="extension/icons/icon-128.png" alt="IDM Fast Downloader Logo" width="100" height="100" style="border-radius: 20px;">
</p>

<p align="center">
  <b>A blazing-fast, intelligent native bridge and browser extension connecting all web browsers directly to Internet Download Manager (IDM).</b><br>
  <i>پل ارتباطی مدرن، هوشمند و فوق‌العاده سریع بین تمام مرورگرها و نرم‌افزار محبوب Internet Download Manager (IDM)</i>
</p>

<p align="center">
  <a href="https://github.com/MahdiHpg/idm-fast-downloader-extension-tool/releases/latest"><img src="https://img.shields.io/badge/version-1.8.16-emerald?style=flat-square" alt="Version 1.8.16"></a>
  <img src="https://img.shields.io/badge/Manifest-V3-blue?style=flat-square" alt="Manifest V3">
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square" alt="Platform Windows">
  <img src="https://img.shields.io/badge/Languages-English%20%7C%20Persian-purple?style=flat-square" alt="Bilingual">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License MIT">
</p>

<p align="center">
  <a href="https://github.com/MahdiHpg/idm-fast-downloader-extension-tool/releases/latest"><b>⬇️ Download Setup.exe &amp; Extension Packages (Releases)</b></a> •
  <a href="#-فارسی-persian"><b>🇮🇷 مستندات فارسی</b></a>
</p>

---

## 📌 Table of Contents | فهرست مطالب
- [English](#-english)
  - [Key Features (v1.8.16)](#-key-features-v1816)
  - [Quick Installation (Two Methods)](#-quick-installation-two-methods)
- [فارسی (Persian)](#-فارسی-persian)
  - [ویژگی‌های کلیدی (نسخه ۱.۸.۱۶)](#-ویژگی‌های-کلیدی-نسخه-۱۸۱۶)
  - [راهنمای نصب سریع و آسان](#-راهنمای-نصب-سریع-و-آسان)
- [Author | توسعه‌دهنده](#-author--توسعه‌دهنده)
- [License | لایسنس](#-license--لایسنس)

---

<div dir="ltr">

# 🇬🇧 English

Anyone who relies on Internet Download Manager (IDM) knows the frustration:
Whenever the main IDM desktop app updates, its official browser integration often breaks or behaves erratically, official store extensions take weeks to update, and downloading multi-part archives or series forces endless tab juggling and manual URL copying.

**IDM Fast Downloader** is a standalone **C# Native Messaging** bridge and **Manifest V3** browser extension that connects Chromium browsers and Firefox directly to IDM with batch link extraction, HLS stream downloading, subtitle syncing, and one-click setup.

---

### ✨ Key Features (v1.8.16)

- **⚡ Zero Background Tab Overhead (Lazy Tab Scanning):** Background tabs remain idle to prevent CPU spikes; scanning starts only when you focus the tab.
- **📝 Persian Subtitles Only Filter:** One-click filter in the batch dialog to isolate subtitles and queue them directly for IDM or export as `.txt`.
- **⚡ Instant Download Hand-off:** Left-click on supported file links to trigger IDM's native save dialog immediately.
- **⚡ Direct HLS Stream Downloader & Custom Folder Picker:** Multi-threaded `.m3u8` segment downloading and automatic merging into a single video file in your chosen Windows folder.
- **🎬 Smart Movie & Series Batch Extractor:** Automatically extracts single movies or multi-season series, lists qualities (4K, 1080p, 720p, 480p), filters dubbed vs. original audio, auto-syncs `.srt` filenames, and sets clean filenames via IDM's `/f` switch.
- **📺 Floating Player Bar:** Hover/play bar on web video players for one-click IDM capture.
- **📊 File Size Preview:** Fetches file sizes asynchronously and calculates total batch download size.
- **⚡ Instant Action Hotkey:** Hold `Ctrl` while clicking any link to silently push it directly to IDM's queue.
- **🖱️ Freely Draggable Modal & Dismissible Widgets:** Unobtrusive UI with instant `✕` dismiss controls.
- **🚫 Domain Exclusion Blocklist:** One-click toggle in the popup to let the browser handle downloads on specific domains.
- **📥 Intelligent Batch Floating Toolbar:** Highlight/select links or tables on any page to batch-download with IDM, copy URLs, or export `.txt`.
- **🌐 Full Bilingual Support (EN / FA):** Instant UI language toggle between English and Persian.
- **🖱️ Right-Click Context Menu:** Send any link, image, audio, or video directly to IDM.

---

### 🛠️ Quick Installation (Two Methods)

#### 🌟 Method 1: Automated GUI Installer `Setup.exe` (Recommended)
1. Download **`Setup.exe`** (and `extension.crx` if needed) from the **[Latest Release](https://github.com/MahdiHpg/idm-fast-downloader-extension-tool/releases/latest)**.
2. Run **`Setup.exe`** — it automatically detects installed browsers (Chrome, Edge, Brave, Firefox, Opera, Vivaldi) and IDM.
3. Click the one-click install button to deploy the native host bridge to `%LOCALAPPDATA%\IDMFastDownloader` and register manifests across your browsers.
4. Click your browser button in the launcher, enable **Developer mode**, click **Load unpacked**, and press **Ctrl + V** + **Enter**.

#### 💻 Method 2: Command-Line Script (`install.bat`)
1. Clone or download the repository and run **`install.bat`**.
2. Open your browser's extensions page (`chrome://extensions`, `edge://extensions`, or `about:debugging#/runtime/this-firefox`) and load the `extension` or `extension-firefox` folder.

</div>

---

<details>
<summary><b>🇮🇷 مستندات و آموزش کامل فارسی (برای باز کردن کلیک کنید)</b></summary>

<div dir="rtl">

# 🇮🇷 فارسی (Persian)

اگر اهل دانلود فایل و بازی‌های چند پارته با اینترنت دانلود منیجر باشید، می‌دانید با هر آپدیت IDM، افزونه رسمی مرورگر اغلب دچار مشکل می‌شود و در دانلود پارت‌های متعدد هم باید تک‌تک لینک‌ها را کپی کنید.

**IDM Fast Downloader** یک پل ارتباطی بومی (**C# Native Messaging**) و افزونه مستقل (**Manifest V3**) است که بدون وابستگی به افزونه رسمی، لینک‌ها را با یک کلیک به IDM می‌فرستد و امکان دانلود دسته‌ای، استریم‌های HLS، هماهنگ‌سازی زیرنویس و خروجی `.txt` را دارد.

### ✨ ویژگی‌های کلیدی (نسخه ۱.۸.۱۶)
- **⚡ مصرف بهینه CPU در تب‌های پس‌زمینه (Lazy Tab Scanning)**
- **📝 فیلتر اختصاصی دانلود زیرنویس فارسی**
- **⚡ رهگیری فوری کلیک و دانلود مستقیم استریم‌های HLS (`.m3u8`) به پوشه دلخواه**
- **🎬 استخراج هوشمند فیلم‌ها و سریال‌ها** همراه تفکیک کیفیت (4K تا 480p)، دوبله/زبان اصلی و هم‌نام‌سازی خودکار `.srt`
- **📺 نوار شناور روی پلیرهای ویدیو** و **پیش‌نمایش حجم فایل‌ها**
- **📥 نوار ابزار دانلود دسته‌ای** با انتخاب متن/لینک‌ها + خروجی `.txt` و کپی یکجا
- **🌐 دوزبانه (فارسی / English)** + **لیست استثنای سایت‌ها**

### 🛠️ راهنمای نصب سریع
1. فایل **`Setup.exe`** را از بخش **[Releases](https://github.com/MahdiHpg/idm-fast-downloader-extension-tool/releases/latest)** دانلود و اجرا کنید.
2. روی دکمه نصب یک‌کلیکی بزنید تا پل ارتباطی و رجیستری مرورگرها ثبت شود.
3. از دکمه مرورگر خودتان صفحه اکستنشن‌ها را باز کرده و با `Ctrl + V` پوشه افزونه را لود کنید.

*(روش جایگزین: اجرای `install.bat` و بارگذاری دستی پوشه `extension` یا `extension-firefox`.)*

</div>

</details>

---

## 👨‍💻 Author | توسعه‌دهنده

**Mahdi Heydarpour (مهدی حیدرپور)**
- 🌐 Website: [https://mahdi-hp.ir/](https://mahdi-hp.ir/)
- 🐙 GitHub: [https://github.com/MahdiHpg](https://github.com/MahdiHpg)
- 💼 LinkedIn: [https://linkedin.com/in/mahdi-heydarpour](https://linkedin.com/in/mahdi-heydarpour)

If this project saved you time, please consider giving it a ⭐ **Star**!

## 📜 License | لایسنس

Released under the [MIT License](LICENSE).
