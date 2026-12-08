<div align="center">

# 📱 Android Keylogger

**Keystrokes in. Telegram out.**

An accessibility-service keylogger for Android that streams captured input to your own Telegram bot.

[![Platform](https://img.shields.io/badge/platform-Android%205.0%2B-3DDC84?logo=android&logoColor=white)](#requirements)
[![Type](https://img.shields.io/badge/type-Accessibility%20Service-blue)](#how-it-works)
[![Sink](https://img.shields.io/badge/exfil-Telegram%20Bot-26A5E4?logo=telegram&logoColor=white)](#requirements)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](#license)

</div>

> [!WARNING]
> Educational and authorized testing only. A keylogger is spyware by design — deploy it on hardware you own or have written permission to instrument. Unauthorized use may violate privacy law in your jurisdiction.

---

## How it works

`keylogger.apk` is a small, already-instrumented shell app. It registers an `AccessibilityService`, receives every `TYPE_VIEW_TEXT_CHANGED` event the system dispatches, and posts the text to the Telegram Bot API using credentials compiled into its smali.

You do **not** compile anything. There is no Gradle project here. You decompile the shipped APK, edit two string constants, rebuild, and sign. `Apk_Editor.apk` is included purely as the toolchain for that.

**Architecture in one line:** `AccessibilityService` → in-memory buffer → HTTPS `sendMessage` to `api.telegram.org/bot<TOKEN>/`.

---

## Requirements

| Item | Detail |
|---|---|
| Target device | Android 5.0+ |
| Bot | Created via [@BotFather](https://t.me/BotFather) |
| Your chat ID | From [@userinfobot](https://t.me/userinfobot) |
| Patcher | `Apk_Editor.apk` |

Start a conversation with your bot in Telegram **before** deploying. Bots cannot message a user who has never messaged them first, and this is the single most common cause of "it's installed but silent."

---

## Before you start: the two placeholders

The APK contains the literal string `111111` **twice**. They are not interchangeable, and swapping them yields a completely silent failure — no logs, no error, nothing.

| Occurrence | What goes there | Format | Where to get it |
|---|---|---|---|
| 1st (inside the Telegram URL builder) | **Bot token** | `123456789:AAH...` | @BotFather |
| 2nd (the chat argument) | **Chat ID** | `-1001234567890` or `987654321` | @userinfobot |


---

## Build guide

### Step 1 — Open APK Editor, tap **APK File**

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723672/1_ucyafm.jpg" width="300" alt="Step 1 — Open APK Editor and choose APK File">

### Step 2 — Select `keylogger.apk`

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723672/2_iduuzm.jpg" width="300" alt="Step 2 — Select the keylogger APK">

### Step 3 — Choose **Full Edit**

Full Edit is required. "Simple Edit" only touches the manifest and resources — it will not expose smali.

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723672/3_n4nknv.jpg" width="300" alt="Step 3 — Tap Full Edit">

### Step 4 — Tap **Decode All Files**

Wait for the progress indicator to finish. Do not background the app mid-decode.

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723672/4_gsdlnm.jpg" width="300" alt="Step 4 — Decode all files">

### Step 5 — Open the **Files** browser

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723673/5_yj8pdg.jpg" width="300" alt="Step 5 — Open the files browser">

### Step 6 — Enter the **smali** directory

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723673/6_huzcmu.jpg" width="300" alt="Step 6 — Open the smali folder">

### Step 7 — Search for `111111`

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723674/7_sfccad.jpg" width="300" alt="Step 7 — Search the placeholder string">

### Step 8 — Open the **first** result

Confirm the file contains a `const-string` assigned to something Telegram-shaped before editing. If the surrounding code has no `api.telegram.org` or `sendMessage` reference, you have the wrong hit — back out and take the next result.

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723673/8_tdghqu.jpg" width="300" alt="Step 8 — Open the first search result">

### Step 9 — Select the **first** `111111` and replace it with your **bot token**

Paste the full `123456789:AAH...` string, including the colon and everything after it.

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723673/9_qioy59.jpg" width="300" alt="Step 9 — Select the first placeholder">

### Step 10 — Save, then replace the **second** `111111` with your **chat ID**

Save the file first so the buffer is committed, then go back to the remaining occurrence. This one is a number, not a token — no colon, no letters.

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723673/10_wpeor3.jpg" width="300" alt="Step 10 — Replace the second placeholder with the chat ID">

### Step 11 — Save again

Both placeholders must be gone. Re-run the search from Step 7 — a clean `111111` result means you missed one.

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723672/11_euu2wc.jpg" width="300" alt="Step 11 — Save the edit">

### Step 12 — Tap **Build**

The rebuilt, auto-signed APK lands in APK Editor's output folder. It carries a different signature than the original, so this is a fresh install — uninstall any prior copy first.

<img src="https://res.cloudinary.com/datfjlguq/image/upload/v1796723672/12_h4f4u4.jpg" width="300" alt="Step 12 — Build the patched APK">

---

## Activate on the target device

1. Enable **Install unknown apps** for your file manager (Settings → Apps → Special access).
2. Sideload the built APK. If Play Protect blocks it, choose **Install anyway**.
3. Open the app once. Grant any permission prompt.
4. Go to **Settings → Accessibility → Installed Services** → find the app → toggle the service **ON**.
5. Confirm the accessibility shortcut shows as enabled.

The service is inert until step 4. An installed-but-not-enabled keylogger captures nothing.

---

## Verify it's actually working

1. On the target, type into any text field (a browser search box is fine).
2. Wait ~10 seconds.
3. Check the Telegram chat with your bot.
---
