# 🤖 PhonAgent — Android Automation App

**PhonAgent** lets you build smart agents on your Android phone — no coding needed.
Set a trigger (time, location, WiFi, battery…), attach an action (SMS, Telegram, notification, torch…), and your phone does the rest — silently, in the background, for free.

💚 Free Forever

All features — including SMS actions, geofencing, Telegram, and all triggers — are completely free with no limits. No Pro tier, no paywall, no ads. Pro badge is dead UI code, please ignore it.

---

## 📲 Download

[![Download APK](https://img.shields.io/badge/Download%20APK-Latest%20Release-brightgreen?style=for-the-badge&logo=android)](https://github.com/wild-coder-ux/PhonAgent/releases/latest)

> **Installation:** Settings → Security → enable **Install from unknown sources** → open the APK.

---

## ✨ What It Does

Create an **agent** = one trigger + one action.

| Trigger | Action |
|---|---|
| ⏰ Specific time | 📩 Send SMS |
| 📅 Day of week | 📨 Send Telegram message |
| 📍 Enter/exit a location | 🔔 Show notification |
| 📶 WiFi connected/disconnected | 🗣️ Speak text (TTS) |
| 🔋 Battery low | 🔦 Torch on/off |
| 🔌 Charger connected | 📳 Vibrate |
| 📱 Phone boot | 🔕 Silent mode |
| | 📋 Copy to clipboard |
| | 🌐 Webhook call |

**Examples:**
- *Silence at bedtime* — every night at 10 PM → enable silent mode
- *Notify family on arrival* — enter home geofence → send SMS "I'm home"
- *Low battery warning* — battery < 20% → send Telegram message to yourself
- *Office alert* — connect to work WiFi → send Telegram to group chat
- *Morning torch* — every day at 6 AM → torch on for 5 seconds

---

## 🔒 Privacy & Security

- **Zero data collection** — no analytics, no crash reporting, no telemetry
- **100% offline** — no account, no sign-in, no cloud sync required
- **Encrypted storage** — SMS numbers and webhook URLs are stored with AES-256-GCM via Android Keystore
- **HTTPS only** — all network traffic (webhooks) is HTTPS; plain HTTP is blocked at the OS level
- **R8 obfuscation** — release build is fully minified and obfuscated
- **No backup** — `allowBackup=false` prevents app data appearing in Google backups

---

## 🌍 22 Languages Supported

PhonAgent automatically uses your phone's system language. No in-app switching needed.

Arabic · Bengali · Chinese (Simplified) · Chinese (Traditional) · English · French · German · Hindi · Indonesian · Italian · Japanese · Korean · Malay · Portuguese · Russian · Spanish · Swahili · Tamil · Thai · Turkish · Urdu · Vietnamese

---

## 📋 Requirements

- Android 5.0+ (API 21)
- For location/geofence triggers: Google Play Services required
- For SMS action: SEND_SMS permission (prompted on first use)
- For background triggers: grant **Battery optimization exemption** (the app will guide you)

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Database | Room (SQLite) |
| Background | Foreground Service + AlarmManager |
| Geofencing | Google Play Services Geofencing API |
| Security | EncryptedSharedPreferences + Android Keystore |
| Build | Gradle + R8 (minified release) |
| Networking | Webhook via HTTPS only |


## 🐛 Bug Reports & Feedback

Found a bug or have a feature request?
👉 [Open an issue](https://github.com/YOUR_USERNAME/YOUR_REPO/issues)

Please include:
- Android version and device model
- Steps to reproduce
- What you expected vs what happened

---

## 📄 License

This project is released as freeware. The APK is free to download and use.
Source code is provided for transparency. See [LICENSE](LICENSE) for details.

---

## 👤 Developer

Built by **wildtrain** — a solo developer project.
Started Feb 2026 · Built across 15+ sessions · Shipped with ❤️
