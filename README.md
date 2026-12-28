# Cabral Archive — iOS & Installable Web App

All **34 verified books, monographs, pamphlets, and landmark editions** by Amílcar Cabral in chronological order (**1956–2026**), packaged with **Capacitor** for the Apple App Store **and** configured as an offline **iOS Progressive Web App (PWA)**.

## Project Structure
- `www/` — 100% offline web bundle (`index.html`, compiled `styles.css`, `manifest.webmanifest`, `sw.js`, icons)
- `ios/` — Native Xcode Swift project (`App.xcodeproj`) with custom `AppIcon` and `Splash` assets
- `assets/` — Source `1024×1024` icon and `2732×2732` splash screen PNGs
- `.github/workflows/pages.yml` — Instant public `https://` link via GitHub Pages
- `.github/workflows/ios-build.yml` — Cloud macOS Xcode build verification

---

## Option A — Share a Live Link & Install on iPhone Right Now (\$0)
1. Upload the `www/` folder (or `cabral-archive-web.zip`) to **Netlify Drop** (`https://app.netlify.com/drop`) — or push this repo to GitHub with Pages enabled.
2. Share that `https://` URL with anyone.
3. On iPhone (**Safari**): tap **Share → Add to Home Screen** — it installs with the custom icon, launches full-screen, and works **offline**.

---

## Option B — Publish to the Apple App Store & TestFlight
Requires an **Apple Developer Program** account (**\$99/year**) and a **Mac with Xcode** (or a cloud signer like **Codemagic**).

1. Install dependencies & sync web assets:
   ```bash
   npm install
   npm run sync
   ```
2. Open the native Xcode project:
   ```bash
   npx cap open ios
   ```
3. In Xcode:
   - Select **App → Signing & Capabilities**.
   - Choose your **Apple Developer Team** (individual account) — **Bundle Identifier** is already set to `com.luispinto.cabralarchive`.
   - Run directly on your plugged-in iPhone to test, or select **Any iOS Device (arm64) → Product → Archive**.
4. Click **Distribute App → App Store Connect** to send it to **TestFlight** (invite testers via link) and submit to the **Apple App Store** so anyone can download it.

> **No Mac?** Push this repository to GitHub and connect it to **Codemagic** (free macOS build minutes) or **Ionic Appflow** to sign and upload your `.ipa` to TestFlight/App Store Connect directly from the cloud.
