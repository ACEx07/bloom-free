# 🌸 BLOOM Lite — Bach Flower Wellness (Free)

> AI-powered emotional healing with 38 Bach Flower Remedies.

**Created by Gautham Mahendran · [GM Collective Labs](https://gmcollectivelabs.com)**

![Version](https://img.shields.io/badge/version-1.0.0-green)
![License](https://img.shields.io/badge/license-proprietary-red)
![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20Android%20%7C%20Web-blue)

---

## Features (Free Tier)

- ✅ 5 mood check-ins per week
- ✅ Basic 5-question archetype quiz
- ✅ Forest theme (Dark + Light)
- ✅ English language
- ✅ Full 38-remedy library
- ✅ 4-7-8 breathing exercises
- ✅ Learn section + FAQ
- ✅ Monthly wellness reports
- 🔒 Deep quiz, AI Analyzer, Zen Garden, all themes, Tamil → Premium

## Tech Stack

- **Frontend:** React 18 + Vite
- **Native:** Capacitor 6 (iOS + Android)
- **Backend:** FastAPI + MongoDB ([bloom-api](https://github.com/YOUR_USERNAME/bloom-api))

## Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/bloom-free.git
cd bloom-free
npm install
npm run dev
# Opens http://localhost:3000
```

## Deploy to Render (Free Static Site)

1. Push this repo to GitHub
2. Go to [render.com](https://render.com) → New → Static Site
3. Connect your `bloom-free` repo
4. Settings:
   - **Build Command:** `npm install && npm run build`
   - **Publish Directory:** `dist`
5. Click "Create Static Site"
6. Live at `https://bloom-free.onrender.com`

## Build for iOS

```bash
npm run build
npx cap add ios
npx cap sync ios
npx cap open ios
# Xcode opens → Set signing team → Cmd+R to test → Archive → Upload
```

## Build for Android

```bash
npm run build
npx cap add android
npx cap sync android
npx cap open android
# Android Studio opens → Build signed AAB → Upload to Play Console
```

## Project Structure

```
bloom-free/
├── index.html           ← Web entry point
├── package.json         ← Dependencies + scripts
├── vite.config.js       ← Build config
├── capacitor.config.json ← iOS/Android config
├── .gitignore
├── src/
│   ├── main.jsx         ← React mount
│   └── App.jsx          ← BLOOM app (1,222 lines)
└── public/
    ├── icon.png          ← 1024×1024 app icon
    ├── icon-192.png      ← PWA icon
    ├── icon-512.png      ← PWA icon
    ├── favicon.png       ← Browser tab
    ├── splash.png        ← Launch screen
    ├── manifest.json     ← PWA manifest
    └── privacy.html      ← Privacy policy
```

## Bundle ID

`com.gmcollectivelabs.bloom.free`

---

© 2026 GM Collective Labs. All rights reserved.
# bloom-free
