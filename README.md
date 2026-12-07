<div align="center">
  <img src="./assets/icon-circle.png" alt="Mangalator logo" width="96" height="96" />
  <h1>Mangalator</h1>
  <p>
    <strong>Real-time Android overlay translator for manga, manhwa, manhua, and comics.</strong><br />
    Reads speech bubbles directly on top of Chrome, Firefox, Mihon, Kotatsu, or any reader app using Android 14+ Single-App <code>MediaProjection</code> — with Bring-Your-Own-Key (BYOK) AI, multi-language support, zero Accessibility permissions, and a 3-layer zero-token guard.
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
| **`Mangalator-universal.apk`** | Older/other Android ABIs & x86_64 emulators | 126.3 MB | [**Download APK**](https://github.com/iL0Ki/Mangalator-Showcase/releases/latest/download/Mangalator-universal.apk) |
| **Release Notes & SHA-256** | All builds & `SHA256SUMS.txt` verification checksums | — | [**View Latest Release**](https://github.com/iL0Ki/Mangalator-Showcase/releases/latest) |

---

## What It Does

- **Works Over Any Reader App (No Accessibility Permission Needed):** Uses Android 14+ **Single-App `MediaProjection`** and `TYPE_APPLICATION_OVERLAY` so translated bubbles sit smoothly on top of browsers (Chrome, Firefox, Brave, Kiwi) and comic apps (Mihon, Kotatsu, Webtoon) while scrolling and tap gestures pass straight through — without triggering banking/e-wallet Accessibility blocks (GCash, Maya, BPI, BDO) or Restricted Settings warnings.
- **Auto-Page Mode + 64-Page Cache:** Automatically detects settled page turns (~3–6 s total latency on new pages) and caches the last **64 pages** on-device — swiping back to previous pages is instant and costs **0 tokens**.
- **Snip Mode:** Drag over any specific speech bubble or panel whenever you want on-demand translation.
- **Multi-Language Support:** Supports **Auto-detect**, **Japanese** (Right-to-Left), **Chinese** (Simplified/Traditional), **Korean** (Left-to-Right), **Español**, French, Portuguese, German, Italian, Indonesian, Vietnamese, Thai, Russian, Arabic, and English — translating into **14 target languages** (English, Español, Filipino, Indonesian, Portuguese, French, German, Chinese (Simplified), Chinese (Traditional), Korean, Japanese, Vietnamese, Thai, Russian).
- **Floating Bubble Quick Controls:** A compact floating circle sits unobtrusively on screen with a subtle loading ring while translating. Tap to expand **`Auto | Snip | Auto ▾ | Eye | Stop`** — switch source languages (`Auto · JA · ZH · KO · ES · FR`), hide/show masks with **`Eye`**, or end screen sharing with **`Stop`** without leaving your comic.
- **Built-In Tutorial, Floating Bar Guide & In-App Feedback:** First launch walks new readers through setup step-by-step once. Revisit the tutorial, floating control bar reference, troubleshooting tips, or send feedback directly in-app (no email app needed) anytime from the top-right **Help** button.
- **BYOK Multi-Provider AI & Live Catalog:** Pre-configured for **OpenRouter** (`google/gemini-2.5-flash-lite` default, thinking disabled for fast speed and ~$0.00023–$0.00042/page) plus OpenAI, Google Gemini, Anthropic, and Custom OpenAI-compatible endpoints, with a searchable **400+ live model dropdown**.
- **Single-App Isolation + Offline ML Kit Guard:** Android 14+ **"A single app"** sharing locks capture strictly to your chosen reader app, automatically detaches all overlays whenever you switch away to Home or banking apps (**0 tokens**), and runs an offline on-device ML Kit script/language check before calling your AI provider.
- **Series Glossary & Live Measurements:** Pin character names/terms per series and track pages translated, OCR/AI/Network latency breakdown, cache hit rate, and estimated spend.

---

## Screenshots

*(Captured directly from Android Studio Pixel 8 AVD, Android 17)*

| Live Floating Bar (Over Chrome) | Live Translation | Live Translation (Page 2) | Live Translation (Page 3) |
|---|---|---|---|
| ![Live floating bar overlay](./docs/images/screen-overlay.png) | ![Live Translation](./docs/images/screen-live-translation.jpg) | ![Live Translation Page 2](./docs/images/screen-live-translation-2.jpg) | ![Live Translation Page 3](./docs/images/screen-live-translation-3.jpg) |
| Compact floating bar (`Auto \| Snip \| Auto ▾ \| Eye \| Stop`) over Chrome. | The translation takes about 3s - 6s. | Multi-bubble dialogue translated directly over the manga page. | Auto-Page detects speech bubbles and overlays clean English text. |

| Home & Measurements | Help & Floating Bar Guide | Step-by-Step Tutorial |
|---|---|---|
| ![Home screen](./docs/images/screen-home.png) | ![Help and Floating Bar Guide](./docs/images/screen-help.png) | ![First-launch Tutorial](./docs/images/screen-tutorial.png) |
| Start/stop overlay, language pair, mode toggle, and live spend/latency telemetry. | Replay tutorial, control bar reference (`Auto \| Snip \| Auto ▾ \| Eye \| Stop`), and zero-email in-app feedback. | One-time 5-step walkthrough shown on first launch (re-playable anytime from Help). |

| Options (Providers & Models) | Series Glossary | Setup Guide |
|---|---|---|
| ![Options screen](./docs/images/screen-options.png) | ![Glossary screen](./docs/images/screen-glossary.png) | ![Setup screen](./docs/images/screen-setup.png) |
| Encrypted on-device keys, recommended presets, and searchable 400+ live model catalog. | Pin consistent character & term translations per reading series. | One-time Display over other apps, optional notifications, and API key status. |

---

## How to Install (Android 14+)

1. **Install the APK**
   - Download [`Mangalator-arm64-v8a.apk`](https://github.com/iL0Ki/Mangalator-Showcase/releases/latest/download/Mangalator-arm64-v8a.apk) onto your phone *(enable **Install unknown apps** when prompted, or install via USB with `adb install -r Mangalator-arm64-v8a.apk`)*.
   - *(Note: Switching from an older `v0.1.0` debug build only requires a one-time uninstall; future persistent release updates install in place.)*
2. **Allow Display Over Other Apps**
   - Open Mangalator → **Setup** → tap **Open Display over other apps** and turn **Allow display over other apps** **ON**.
   - *(Optional)* Tap **Allow notifications** so you can tap **Stop** directly from your notification shade while reading.
   - *(No Accessibility permission, Restricted Settings, Advanced Protection changes, or Xiaomi/HyperOS Accessibility countdown prompts are required.)*
   - *(Xiaomi / HyperOS / Oppo / Vivo / Samsung tip):* Under **App info → Battery**, set **No restrictions** (and on Xiaomi/HyperOS enable **Display pop-up windows while running in the background**) so the OS does not suspend the floating bubble.
3. **Add Your AI Provider API Key**
   - Open **Options** → pick your provider (default: **OpenRouter** with **`google/gemini-2.5-flash-lite`**).
   - Create an API key (e.g. at [openrouter.ai/keys](https://openrouter.ai/keys) — setting a `$5` credit cap is a safe way to start).
   - Paste the key → tap **Save key** → tap **Test key** until you see **`Verified ✓`**.
4. **Start Reading**
   - Open **Home** → tap **Start auto overlay**.
   - When Android's **"Share an app"** dialog appears, keep **"A single app"** selected and pick **Chrome**, **Mihon**, **Kotatsu**, or your manga reader app!
   - Tap the floating **`Auto`** bubble anytime to switch **Auto / Snip**, change comic language (**`Auto ▾`**), toggle masks (**`Eye`**), or end screen sharing (**`Stop`**).

---

## How It Works

```mermaid
flowchart LR
    Reader["Selected Reader App\n(Single-App MediaProjection)"] -->|"1. VirtualDisplay + ImageReader\n(220ms Settle Debounce)"| Svc["OverlayProjectionService\n(Android 14+ foregroundServiceType=mediaProjection)"]
    Svc -->|"onCapturedContentVisibilityChanged(false)"| Detach["Remove All TYPE_APPLICATION_OVERLAY Views\n(0 overlays, 0 tokens in GCash/Home)"]
    Svc -->|"Settled Page Bitmap"| Box["Detection Backend\n(/api/v1/detect-boxes)"]
    Box -->|"2. Text Boxes + Insets & Pill Filter\n+ RTL/LTR Order"| Strip["On-Device Bubble Strip Collage"]
    Strip -->|"Offline ML Kit\nLatin OCR + Language ID"| Gate{"UI Chrome or\nAlready Target Lang?"}
    Gate -- "Yes (0 AI tokens)" --> Skip["Skip LLM & Cache Empty"]
    Gate -- "No" --> LLM["Direct HTTPS to Your AI Provider\n(OpenRouter / OpenAI / Gemini / Anthropic / Custom)"]
    LLM -->|"3. Strict JSON {src, out}"| Overlay["TYPE_APPLICATION_OVERLAY Canvas\n(Jost typography, touch pass-through)"]
```

1. **Non-Dropping Settle Detection & Caching:** `ImageReader` delivers rendered frames into a `220 ms` settle debounce loop paired with `AutoPageCoordinator` (`64×128` luma diff `< 1%` + perceptual `dHash`) so the final settled page is never dropped, and caches rendered pages in a 64-entry LRU cache (`(dHash, provider, model, sourceLang, targetLang, seriesId)`).
2. **Box Detection Without Server Keys:** Your phone sends the reader window image to `/api/v1/detect-boxes`, which returns bubble bounding boxes, sampled background fill colors, and SFX vs dialogue classifications.
3. **Reading Order & Single-Strip Vision Call:** Dialogue crops are sorted automatically (**RTL** for Japanese manga, **LTR** for Korean manhwa and Spanish/Western comics, or **auto-detected** from bubble aspect ratios), packed into one numbered JPEG strip, and translated in one structured JSON call directly from your phone to your AI provider.
4. **Single-App Isolation + Offline Zero-Token Guard:**
   - **Single-App Screen Sharing (`MediaProjectionConfig.createConfigForUserChoice()`):** SurfaceFlinger isolates only your selected reader app's window (excluding Mangalator's `TYPE_APPLICATION_OVERLAY` bubbles from captured frames for zero flicker) and fires `onCapturedContentVisibilityChanged(false)` whenever you switch away—immediately removing every overlay view so banking/e-wallet apps remain completely unblocked.
   - **Bubble & System-Bar Insets Filter (`AppWindowFilter`):** Strips status/navigation bars and filters any detected box overlapping the floating pill if "Entire screen" is ever chosen.
   - **Offline ML Kit Gate (`ComicScreenGate`):** Runs on-device ML Kit Latin OCR + Language Identification (~40 ms) to drop Latin UI buttons on CJK/Korean comics or skip whole pages already written in your target language.

---

## Privacy & Security

Mangalator is designed around **local-first credentials and minimal access**:

| Area | How Your Privacy Is Managed |
|---|---|
| **API Keys (`*_API_KEY`)** | Encrypted strictly on your phone inside **Android Keystore** (`expo-secure-store`). Keys are sent **directly from your phone to your chosen AI provider** over HTTPS — **never** sent to the detection server, **never** logged, and redacted from all error strings (`[REDACTED]`). |
| **Zero Accessibility Permission** | Mangalator **never** requests or uses Android `AccessibilityService` (`BIND_ACCESSIBILITY_SERVICE`), never reads accessibility node trees or password fields, and never injects clicks or gestures. |
| **Single-App `MediaProjection` Scope** | Screen sharing starts **only** when you explicitly approve Android's system dialog, stays isolated to the single app you select, shows an active status-bar indicator + notification with a **Stop** button, and tears down completely the instant you tap **Stop**. |
| **Auto-Detach on App Switch** | Whenever you switch away from your shared reader to Home, Messages, or banking apps (like GCash), `onCapturedContentVisibilityChanged(false)` immediately removes all overlay windows from `WindowManager` and pauses capture (**0 screenshots, 0 AI calls**). |
| **Server, Telemetry & Feedback Data** | `/api/v1/detect-boxes` processes page images **in memory only** to find bubble coordinates — screenshots are never written to disk or persistent storage. Usage metrics, custom glossaries, and optional in-app feedback are scoped per anonymous device token (`mgl_dev.*`) and never contain API keys or session tokens. |
