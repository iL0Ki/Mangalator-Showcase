<div align="center">
  <img src="./assets/icon-circle.png" alt="Mangalator logo" width="96" height="96" />
  <h1>Mangalator</h1>
  <p>
    <strong>Real-time Android Accessibility overlay translator for manga, manhwa, manhua, and comics.</strong><br />
    Reads speech bubbles directly on top of Chrome, Firefox, Mihon, Kotatsu, or any reader app — with Bring-Your-Own-Key (BYOK) AI, multi-language support, and a 3-layer zero-token guard.
  </p>
  <p>
    <a href="https://github.com/iL0Ki/Mangalator-Showcase/releases/latest">
      <img src="https://img.shields.io/github/v/release/iL0Ki/Mangalator-Showcase?label=Download%20APK&color=D8B4DA&labelColor=2E2230" alt="Latest Release APK" />
    </a>
    <img src="https://img.shields.io/badge/Android-14%2B%20(minSdk%2034)-5B3F5E?labelColor=2E2230" alt="Android 14+" />
    <img src="https://img.shields.io/badge/Default%20AI-gemini--2.5--flash--lite-5B3F5E?labelColor=2E2230" alt="Default AI model" />
  </p>
</div>

---

## Download APK

Mangalator is distributed as a standalone Android APK (`minSdk 34` / Android 14+). No account or subscription is required — you connect your own AI provider key directly on your device.

| Build | Best For | Size | Download |
|---|---|---|---|
| **`Mangalator-arm64-v8a.apk`** | Modern Android phones *(recommended, smaller download)* | 47.0 MB | [**Download APK**](https://github.com/iL0Ki/Mangalator-Showcase/releases/latest/download/Mangalator-arm64-v8a.apk) |
| **`Mangalator-universal.apk`** | Older/other Android ABIs & x86_64 emulators | 76.8 MB | [**Download APK**](https://github.com/iL0Ki/Mangalator-Showcase/releases/latest/download/Mangalator-universal.apk) |
| **Release Notes & SHA-256** | All builds & `SHA256SUMS.txt` verification checksums | — | [**View Latest Release**](https://github.com/iL0Ki/Mangalator-Showcase/releases/latest) |

---

## What It Does

- **Works Over Any Reader App:** Uses Android's `TYPE_ACCESSIBILITY_OVERLAY` window so translated bubbles sit smoothly on top of browsers (Chrome, Firefox, Brave, Kiwi) and comic apps (Mihon, Kotatsu, Webtoon) while scrolling and tap gestures pass straight through.
- **Auto-Page Mode + 64-Page Cache:** Automatically detects page turns (scroll, tap/swipe, or canvas changes), translates once, and caches the last **64 pages** on-device — swiping back to previous pages is instant and costs **0 tokens**.
- **Snip Mode:** Drag over any specific speech bubble or panel whenever you want on-demand translation.
- **Multi-Language Support:** Supports **Auto-detect**, **Japanese** (Right-to-Left), **Chinese** (Simplified/Traditional), **Korean** (Left-to-Right), **Español**, French, Portuguese, German, Italian, Indonesian, Vietnamese, Thai, Russian, Arabic, and English — translating into **14 target languages** (English, Español, Filipino, Indonesian, Portuguese, French, German, Chinese, Korean, Japanese, Vietnamese, Thai, Russian).
- **Floating Bubble Quick Controls:** A compact floating circle sits unobtrusively on screen with a subtle loading ring while translating. Tap to expand **`Auto | Snip | Pin | Auto ▾ | Eye | Stop`** — switch languages (`Auto · JA · ZH · KO · ES · FR`) or **`Pin`** to your current reader app without leaving your comic.
- **Built-In Tutorial, Floating Bar Guide & In-App Feedback:** First launch walks new readers through setup step-by-step once. Revisit the tutorial, floating control bar reference, troubleshooting tips, or send feedback directly in-app (with no email app needed) anytime from the top-right **Help** button.
- **BYOK Multi-Provider AI & Live Catalog:** Pre-configured for **OpenRouter** (`google/gemini-2.5-flash-lite` default, thinking disabled for ~2–3 s speed and ~$0.00023–$0.00042/page) plus OpenAI, Google Gemini, Anthropic, and Custom OpenAI-compatible endpoints, with a searchable **400+ live model dropdown**.
- **3-Layer Zero-Token Non-Manga Guard:** Automatically pauses on the Android Home Screen and system apps, supports 1-tap reader **`Pin`**, and runs an offline on-device ML Kit script/language check before calling your AI provider.
- **Series Glossary & Live Measurements:** Pin character names/terms per series and track pages translated, OCR/AI/Network latency breakdown, cache hit rate, and estimated spend.

---

## Screenshots

*(Captured directly from Android Studio Pixel 8 AVD, Android 17)*

| Live Floating Bar (Over Chrome) | Live Translation | Live Translation (Page 2) | Live Translation (Page 3) |
|---|---|---|---|
| ![Live floating bar overlay](./docs/images/screen-overlay.png) | ![Live Translation](./docs/images/screen-live-translation.jpg) | ![Live Translation Page 2](./docs/images/screen-live-translation-2.jpg) | ![Live Translation Page 3](./docs/images/screen-live-translation-3.jpg) |
| Expanded `Auto \| Snip \| Pin \| Auto ▾ \| Eye \| Stop` control bar floating over Chrome. | The translation takes about 3s - 6s. | Multi-bubble dialogue translated directly over the manga page. | Auto-Page detects speech bubbles and overlays clean English text. |

| Home & Measurements | Help & Floating Bar Guide | Step-by-Step Tutorial |
|---|---|---|
| ![Home screen](./docs/images/screen-home.png) | ![Help and Floating Bar Guide](./docs/images/screen-help.png) | ![First-launch Tutorial](./docs/images/screen-tutorial.png) |
| Start/stop overlay, language pair, mode toggle, and live spend/latency telemetry. | Replay tutorial, control bar reference, setup tips, and zero-email in-app feedback. | One-time 5-step walkthrough shown on first launch (re-playable anytime from Help). |

| Options (Providers & Models) | Series Glossary | Setup Guide |
|---|---|---|
| ![Options screen](./docs/images/screen-options.png) | ![Glossary screen](./docs/images/screen-glossary.png) | ![Setup screen](./docs/images/screen-setup.png) |
| Encrypted on-device keys, recommended presets, and searchable 400+ live model catalog. | Pin consistent character & term translations per reading series. | Step-by-step sideload restricted settings and live Accessibility connection status. |

---

## How to Install (Android 14+)

1. **Install the APK**
   - Download [`Mangalator-arm64-v8a.apk`](https://github.com/iL0Ki/Mangalator-Showcase/releases/latest/download/Mangalator-arm64-v8a.apk) onto your phone *(enable **Install unknown apps** when prompted)*.
   - **If Google Play Protect says `"App blocked to protect your device"`:**
     - Google Play Protect's *Enhanced Fraud Protection* automatically flags sideloaded APKs downloaded from a browser or file manager whenever an app uses an Android `AccessibilityService`.
     - **Quick path (when shown):** Tap **More details** → **Install anyway**.
     - **When only `"Got it"` is shown or it says `"Restricted by Advanced Protection"`:**
       1. Open phone **Settings** → search **`Advanced Protection`** (or **Security & privacy → Advanced Protection**) → turn **Device protection** **OFF** *(Samsung users: also turn off **Settings → Security and privacy → Auto Blocker**; if the toggle is locked by your Google Account, check [myaccount.google.com/security](https://myaccount.google.com/security) → **Advanced Protection Program**)*.
       2. Open **Google Play Store** → tap your **profile picture** (top-right) → **Play Protect** → **Settings gear** (top-right) → toggle **Scan apps with Play Protect** **OFF** briefly for the install.
       3. *(First time switching from an older debug build only):* Uninstall any older Mangalator build so the persistent release signature can install, then tap **`Mangalator-arm64-v8a.apk`** in your **Files / Downloads** app → **Install**.
       4. Go back to **Google Play Store → Profile → Play Protect → Settings gear** and toggle **Scan apps with Play Protect** back **ON**. *(Keep **Advanced Protection** off while using Mangalator, as Android re-restricts sideloaded Accessibility services if turned back on.)*
     - **Alternative (PC over USB):** With **USB debugging** enabled on your phone, run `adb install -r Mangalator-arm64-v8a.apk` — USB installs bypass browser/file-manager Play Protect blocking cleanly.
2. **Allow Restricted Settings *(required by Android 13–17 for sideloaded Accessibility apps)***
   - Open Mangalator → **Setup** → tap **Open App info** (or open phone **Settings → Apps → Mangalator**).
   - Tap the **`⋮`** menu in the top-right corner → **Allow restricted settings** (confirm with PIN/fingerprint).
3. **Enable the Accessibility Overlay**
   - In **Setup**, tap **Open Accessibility settings** → **Mangalator Auto-Translation Overlay** → turn **Use Mangalator Auto-Translation Overlay** **ON** → tap **Allow**.
   - Return to Mangalator → **Setup** and verify Step 2 reads **`Connected ✓`**.
   - *(Tip after updating the APK):* If Android shows the toggle visually ON but Setup says **`Toggle OFF & ON`**, toggle Mangalator **OFF and back ON** in Accessibility settings once so Android re-binds the updated service.
   - *(Xiaomi / HyperOS / Oppo / Vivo / Samsung):* Under **App info → Battery**, set **No restrictions** (and on Xiaomi/MIUI/HyperOS enable **Display pop-up windows while running in the background**) so the OS does not suspend the floating bubble.
4. **Add Your AI Provider API Key**
   - Open **Options** → pick your provider (default: **OpenRouter** with **`google/gemini-2.5-flash-lite`**).
   - Create an API key (e.g. at [openrouter.ai/keys](https://openrouter.ai/keys) — setting a `$5` credit cap is a safe way to start).
   - Paste the key → tap **Save key** → tap **Test key** until you see **`Verified ✓`**.
5. **Start Reading**
   - Open **Home** → tap **Start auto overlay** → switch to your browser or manga reader app!
   - Tap the floating **`Auto`** bubble anytime to switch **Auto / Snip**, **`Pin`** (lock Auto-Page to that app), switch comic language (**`Auto ▾`**), toggle masks (**`Eye`**), or **`Stop`**.

---

## How It Works

```mermaid
flowchart LR
    Reader["Manga Reader / Browser"] -->|"1. Scroll / Tap / Watchdog"| Svc["TranslatorAccessibilityService\n(Android 14+ Kotlin)"]
    Svc -->|"Layer 1 & 2:\nLauncher / System / Pin Check"| Guard1{"Blocked or\nOutside Pin?"}
    Guard1 -- "Yes" --> Pause["Auto-Pause & Clear\n(0 screenshots, 0 tokens)"]
    Guard1 -- "No" --> Cap["takeScreenshotOfWindow()\n(excludes overlay, respects FLAG_SECURE)"]
    Cap -->|"2. WebP Screenshot"| Box["Detection Backend\n(/api/v1/detect-boxes)"]
    Box -->|"3. Text Boxes + Insets Filter\n+ RTL/LTR Order"| Strip["On-Device Bubble Strip Collage"]
    Strip -->|"Layer 3: Offline ML Kit\nLatin OCR + Language ID"| Gate{"UI Chrome or\nAlready Target Lang?"}
    Gate -- "Yes (0 AI tokens)" --> Skip["Skip LLM & Cache Empty"]
    Gate -- "No" --> LLM["Direct HTTPS to Your AI Provider\n(OpenRouter / OpenAI / Gemini / Anthropic / Custom)"]
    LLM -->|"4. Strict JSON {src, out}"| Overlay["TYPE_ACCESSIBILITY_OVERLAY Canvas\n(Jost typography, touch pass-through)"]
```

1. **Page-Turn Detection & Settle:** Rather than spamming captures while you scroll, `AutoPageCoordinator` waits for two matching visual frames (64×128 luma diff `< 1%`) + perceptual `dHash` before requesting detection, and caches rendered pages in a 64-entry LRU cache (`(dHash, provider, model, sourceLang, targetLang, seriesId)`).
2. **Box Detection Without Server Keys:** Your phone sends the reader window image to `/api/v1/detect-boxes`, which returns bubble bounding boxes, sampled background fill colors, and SFX vs dialogue classifications.
3. **Reading Order & Single-Strip Vision Call:** Dialogue crops are sorted automatically (**RTL** for Japanese manga, **LTR** for Korean manhwa and Spanish/Western comics, or **auto-detected** from bubble aspect ratios), packed into one numbered JPEG strip, and translated in one structured JSON call directly from your phone to your AI provider.
4. **3-Layer Zero-Token Guard:**
   - **Layer 1 (`AppWindowFilter`):** Dynamically discovers installed Android Home Launchers (`CATEGORY_HOME`) and ignores Settings, SystemUI, Play Store, keyboards, and system status/navigation bars (**0 screenshots, 0 OCR, 0 tokens**).
   - **Layer 2 (`Pin`):** One tap locks Auto-Page strictly to your current manga app; opening Gmail, YouTube, or Messages pauses automatically (**0 tokens**) and resumes on return.
   - **Layer 3 (`ComicScreenGate`):** Runs offline ML Kit Latin OCR + Language Identification (~40 ms on-device) to drop Latin UI buttons on CJK/Korean comics or skip whole pages already written in your target language.

---

## Privacy & Security

Mangalator is designed around **local-first credentials and minimal access**:

| Area | How Your Privacy Is Managed |
|---|---|
| **API Keys (`*_API_KEY`)** | Encrypted strictly on your phone inside **Android Keystore** (`expo-secure-store`). Keys are sent **directly from your phone to your chosen AI provider** over HTTPS — **never** sent to the detection server, **never** logged, and redacted from all error strings (`[REDACTED]`). |
| **Accessibility Service Scope** | Completely **idle** whenever the overlay is stopped (`active == false`). Never injects clicks, gestures, or keystrokes (`performGlobalAction` and `dispatchGesture` are never called) and never reads accessibility node text or password fields (`rootInActiveWindow` text is never accessed). |
| **Android `FLAG_SECURE` Respect** | Uses standard `AccessibilityService.takeScreenshotOfWindow()`. Android automatically blocks screenshots on secure windows (banking apps, password managers, DRM screens, incognito tabs), and Mangalator immediately pauses on those windows (`This app blocks capture`). |
| **Non-Manga App Protection** | Automatically clears overlays and pauses with **0 screenshots and 0 AI calls** when you switch to the Home Launcher, Settings, Play Store, or any app outside your **`Pin`**-locked reader. |
| **Server, Telemetry & Feedback Data** | `/api/v1/detect-boxes` processes page images **in memory only** to find bubble coordinates — screenshots are never written to disk or persistent storage. Usage metrics, custom glossaries, and optional in-app feedback are scoped cleanly and never contain API keys or session tokens. |
| **Recommended Habit** | Tap **Stop** in the floating bubble (or toggle **Pin** on your manga app) before switching to unencrypted private chats, email, or personal apps. |
