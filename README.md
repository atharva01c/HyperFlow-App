# HyperFlow - Android Download Manager

HyperFlow is an Android download manager that combines multiple networks (**Wi-Fi and Cellular**) simultaneously to achieve higher download speeds.

[![Latest Release](https://img.shields.io/github/v/release/atharva01c/HyperFlow-App?style=for-the-badge&color=007AFF&label=Download%20APK)](https://github.com/atharva01c/HyperFlow-App/releases/latest)
[![Android](https://img.shields.io/badge/Platform-Android%2010%2B%20(API%2029%E2%80%9336)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/atharva01c/HyperFlow-App/releases)

---

## Screenshots

<p align="center">
  <img src="assets/screenshots/shot_home.jpg" width="31%" alt="HyperFlow Home Screen" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/shot_detail.jpg" width="33%" alt="Block Matrix & Detail" />
  &nbsp;&nbsp;
  <img src="assets/screenshots/shot_networks.jpg" width="31%" alt="HyperFlow Networks" />
</p>

---

## Key Features

* Multi-Network Aggregation
  * Simultaneously bonds active physical interfaces (Wifi + Mobile Data) for boosting download speeds.
  * Bypasses traditional single-connection OS bottlenecks by routing independent TCP/HTTP streams directly through dedicated socket bindings (`Network.bindSocket`).

* Dynamic Block Matrix & Work-Stealing
  * Automatically splits target files into 4 MiB block ranges.
  * Faster radios continuously steal pending work from slower ones, ensuring 100% capacity utilization across all available links.

* Zero-Loss Live Network Handover
  * Seamlessly adapts when you walk out of Wi-Fi range or toggle networks on/off.
  * Active streams instantly shift to surviving links without stalling, failing, or re-downloading existing progress.

* Built-In Browser & Link Capture
  * Integrated **GeckoView** browser with tab support, bookmarks, ad-blocking, and automatic session cookie syncing for authenticated or protected sites.
  * Quick Download overlay for capturing links directly from `Share`, text selection, and browser file links.

* Multi-Protocol & Stream Support
  * Supports HTTP/HTTPS, **HLS (`.m3u8`) & DASH (`.mpd`)** media streams with local video/audio muxing, plus **FTP**, **WebDAV**, and **Metalink** sources.
  * Batch URL ingestion, speed limiter, scheduled starts, custom headers, and proxy configuration.

* Resilient & Private
  * Resume capabilities utilizing HTTP 206 partial range requests.
  * Automatic clipboard link detection.
  * Files are safely published directly into your public `Downloads/HyperFlow/` folder upon completion.

---

## Requirements

* **Android OS:** Android 10 (API Level 29) or newer.
* **Architecture:** Compatible with `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`.
* **Hardware:** Any Android device with active Wi-Fi and/or Cellular connectivity.

---

## 💬 Feedback & Bug Reports

Found an issue or have a feature suggestion? 
Feel free to open an issue on the **[HyperFlow-App Issue Tracker](https://github.com/atharva01c/HyperFlow-App/issues)**!

---

## 🙏 Acknowledgments

* HyperFlow was inspired by the concept of **[Plexo](https://github.com/anmolkapil/plexo)** by [@anmolkapil](https://github.com/anmolkapil).
* The built-in GeckoView browser is inspired by **[SmartCookieWeb-Preview](https://github.com/CookieJarApps/SmartCookieWeb-Preview)** by CookieJarApps and powered by **[Mozilla GeckoView](https://firefox-source-docs.mozilla.org/mobile/android/geckoview/)** (MPL-2.0).
