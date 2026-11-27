# 📷 AI Camera — Fan Edition

An AI-powered camera app that looks at the world for you — and describes it out loud.

Built for the **DEV Weekend Challenge: Passion Edition**. Point your phone's camera at something and get an instant spoken description, powered by Google's Gemini vision model. Originally built as an assistive tool for blind and low-vision users, this edition adds a **Fan Mode** 🏆 that turns your camera into a hyped-up sports commentator for jerseys, scarves, flags, and match-day gear — perfect for World Cup season.

> 📱 **This app is designed mobile-first.** It uses your phone's rear camera and text-to-speech, and it's meant to be held up and pointed at things in the real world — not used on a desktop. For the best experience, open it on your phone.

## 🔴 Try it live

**[Open on your phone → demirajvazi10-max.github.io/ai-camera-fan-edition](https://demirajvazi10-max.github.io/ai-camera-fan-edition/)**

You'll need a free Gemini API key (see below) — it's entered directly in the app and never leaves your device.

## ✨ Modes

| Mode | What it does |
|---|---|
| 🔍 General | Describes everything in view — objects, colors, people, text, room |
| 🏷️ For Sale | Describes an item like a marketplace listing (condition, details, flaws) |
| 🧍 Person | Describes people in frame — clothing, hair, general appearance |
| 📄 Read Text | Reads any visible text aloud, word for word |
| 🏆 **Fan Mode** | Hypes up jerseys, scarves, flags, and fan gear like a stadium commentator |

## 🖍️ Mark objects, share, and open from gallery

These features turn AI Camera from "describe it to me" into "show it to someone else":

- **🖼️ Open photo from gallery** — analyze any photo already on your phone (or computer), not just a new camera shot. Works even when no camera is available.
- **🖍️ Mark objects** — after a photo is taken or loaded, type or *say* (🎤 button) what should be marked, for example *"the water taps"*. Gemini finds every matching object, and the app draws a thick, **numbered** box around each one (numbered left to right). The app then tells you where each one is: *"1. left, blue tap for cold water. 2. right, red tap for hot water."*
- **✅ Self-check** — because a blind user can't see whether a box landed in the right place, the app sends the *marked* photo back to Gemini and asks it to verify each box and point out anything missed, before you share it.
- **📤 Share** — share the marked photo or the original straight to Viber, WhatsApp, email, or any app via the phone's share menu (Web Share API). On browsers without a share menu, the photo is saved instead.
- **💾 Save photo** and **👁️ Show original / Show marked** toggle.
- **🎨 Marking color** setting — yellow (default), red, green, pink, or light blue. Every box also has a dark outline so it's visible on any background.

Real-life example this was built for: photographing a water dispenser, marking its taps, and sending the marked photo to a seller of child-safety taps.

## 🛠 How it works

- Pure HTML/CSS/JS, no build step, no backend server required
- Camera access via `getUserMedia` (rear camera preferred)
- Photos can also be loaded from the gallery with a standard file picker (`<input type="file" accept="image/*">`)
- Images are downscaled to max 1600 px on the longest side before being sent, to keep requests fast
- Each photo is sent straight from the browser to the **Gemini API** (`gemini-flash-latest`) with a mode-specific prompt
- **Marking** uses Gemini's object detection: it returns `box_2d` coordinates (normalized 0–1000) as JSON, and the boxes are drawn on a `<canvas>` with a small safety margin. A second Gemini call checks the marked image.
- **Voice input** for "what to mark" uses the browser's Speech Recognition (Chrome on Android supports it); typing always works too
- **Sharing** uses the Web Share API with image files; there's a download fallback
- The **Speech language** setting also sets the language Gemini answers in (English, Serbian in Latin script, or Croatian)
- The response is read aloud using the browser's built-in **Web Speech API** — free, no extra API needed
- Your Gemini API key and settings are stored only in your browser's `localStorage` — the key is never sent anywhere except Google's API

## ♿ Accessibility

Built to be fully usable by blind users (TalkBack, JAWS, NVDA, VoiceOver) and sighted users alike:

- Every button has a clear text label; status messages are announced through a live region and spoken aloud
- Marking results are given as a numbered, spoken list of positions — no need to see the photo
- The marked photo's alt text says what was marked and in which color
- Visible focus outlines for keyboard users; high-contrast boxes with dark outlines for sighted users

## 🔑 Get a free Gemini API key

1. Go to [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in and create a free key
3. Paste it into the app when prompted

New keys start with `AQ.` — since May 2026 Google AI Studio makes only this kind. Older keys that start with `AIza` are being switched off by Google; if yours stops working, create a new one and enter it again (⚙️ Settings → Change API key). The app sends the key in the `x-goog-api-key` header, so both kinds work for as long as Google accepts them.

## 🚀 Run it yourself

### Option 1 — Deploy to GitHub Pages (recommended, works on any phone)
1. Fork or clone this repo
2. In repo Settings → Pages, set the source to the `main` branch (root)
3. Open the generated `https://<username>.github.io/<repo>/` link on your phone
4. Camera access requires HTTPS — GitHub Pages gives you that for free

### Option 2 — Run locally and test over WiFi
```bash
python3 run-server.py
```
This starts a local server and prints a `http://<your-ip>:8080` address. Open that address on a phone connected to the **same WiFi network**.

> ⚠️ Note: some mobile browsers block camera access on plain `http://` unless it's `localhost`. If your phone refuses camera permission over WiFi, use Option 1 (GitHub Pages) instead — it's the more reliable path for real device testing.

## 🎯 Why this fits "Passion"

Passion isn't just fandom — it's also the obsession that makes you build something useful at 2am. This app started as a way to help people who can't see describe the world around them. Fan Mode takes that same engine and turns it toward pure, loud, unfiltered team spirit — because sometimes passion is quiet devotion, and sometimes it's screaming about a jersey.

## 🏗 Built with

- [Google Gemini API](https://ai.google.dev/) — image understanding
- Vanilla JS, HTML, CSS — no frameworks, no dependencies
- Web Speech API — text-to-speech

## Supporting the project

AI Camera is free and will stay free. If you'd like to support its development:

- **By card on [Ko-fi](https://ko-fi.com/ultracreativesuite)** — no account needed: type an amount, press *Donate* and pay with a Visa or Mastercard (credit or debit) or PayPal. The easiest way from abroad.
- **[GitHub Sponsors](https://github.com/sponsors/demirajvazi10-max)** — monthly or one-time, paid with an ordinary payment card (no PayPal needed); needs a free GitHub account.
- **Bank transfer from Serbia** — recipient Demir Ajvazi, account `265-0000006185877-28`, Raiffeisen banka, purpose *Donacija za Ultra programe*. Meant for domestic transfers; from abroad, Ko-fi costs far less in fees.

## 📄 License

MIT — feel free to fork, remix, and build your own mode.
