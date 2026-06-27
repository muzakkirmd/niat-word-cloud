# 🎯 NIAT Live Word Cloud

> A real-time interactive word cloud application built for **NIAT (NxtWave of Innovation in Advanced Technologies)** live events, orientations, and sessions.

---

## 🌟 What is this?

During NIAT events, students scan a **QR code** on the projected screen, type **one word** that describes their session experience, and that word instantly appears **live on the big screen** — floating around the speaker's photo in real-time.

The more students submit the same word, the **bigger it grows** on screen.

---

## 📸 Preview

| Display Screen | Student Submit Page | Admin Panel |
|---|---|---|
| Live word cloud with speaker photo | Mobile-friendly submit form | Manage sessions & speaker photo |

---

## 🔗 Live Demo

| Page | URL | Purpose |
|------|-----|---------|
| 🖥️ Display | `/display.html` | Projected on big screen / shared on Zoom |
| 📱 Submit | `/submit.html` | Students open via QR scan on phone |
| ⚙️ Admin | `/admin.html` | Host manages session & speaker photo |

---

## ✨ Features

- ✅ **Real-time sync** — words appear instantly across all devices
- ✅ **Live word sizing** — repeated words grow bigger (frequency-based)
- ✅ **QR code built-in** — auto-generates on display screen pointing to submit page
- ✅ **Speaker photo management** — change speaker photo live from admin panel
- ✅ **Single word validation** — rejects phrases, only accepts one word
- ✅ **Pop-in animations** — words animate in with glow effect
- ✅ **Zoom/Google Meet ready** — share display screen, students scan QR from their phone
- ✅ **Admin controls** — reset words between sessions, delete individual words
- ✅ **100% Free** — no paid services required

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **HTML5 / CSS3 / JavaScript** | Pure frontend — no frameworks |
| **Firebase Realtime Database** | Live word sync across all devices |
| **Firebase Storage (base64 in DB)** | Speaker photo stored free in Realtime DB |
| **QRCode.js** | Auto-generates QR code pointing to submit page |
| **Google Fonts (Montserrat)** | Typography |
| **Netlify** | Free hosting & deployment |

---

## 🏗️ How It Works

```
Student scans QR → Opens submit.html on phone
        ↓
Types one word → Hits Submit
        ↓
Word saved to Firebase Realtime Database
        ↓
display.html listening via Firebase → Word appears live on big screen
        ↓
More students submit same word → Word grows bigger
```

---

## 📁 Project Structure

```
niat-word-cloud/
│
├── display.html      # Big screen / projector page
│                     # Shows live word cloud + speaker photo + QR code
│
├── submit.html       # Student mobile page
│                     # Simple form to type and submit one word
│
└── admin.html        # Admin control panel
                      # Upload speaker photo, reset words, view stats
```

---

## 🚀 Setup & Deployment

### 1. Firebase Setup (Free)
1. Go to [console.firebase.google.com](https://console.firebase.google.com)
2. Create a new project
3. Enable **Realtime Database** → Start in test mode
4. Set database rules:
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```
5. Copy your Firebase config and replace in all 3 HTML files

### 2. Deploy to Netlify (Free)
1. Zip all 3 HTML files together
2. Go to [netlify.com](https://netlify.com) → Drag & drop the ZIP
3. Your site is live instantly!

### 3. Use at Events
1. Open `display.html` on projector / share on Zoom
2. Students scan the QR code shown on screen
3. Words appear live as students submit
4. Use `admin.html` to reset between sessions or change speaker photo

---

## 🎨 Customization

| What to change | Where |
|----------------|-------|
| Event title ("HOW'S THE JOSH?") | `display.html` → `.drop-vibe` div |
| Speaker photo | `admin.html` → Upload new photo |
| NIAT branding colors (`#8B1A1A`) | CSS variables in each file |
| Word size tiers | `.tier-xs` to `.tier-xl` classes |

---

## 🔥 Word Size Logic

| Submissions | Size | Tier |
|------------|------|------|
| 1 | Small | `tier-xs` |
| 2 | Medium-small | `tier-sm` |
| 3–5 | Medium | `tier-md` |
| 6–9 | Large | `tier-lg` |
| 10+ | Extra Large | `tier-xl` |

---

## 👨‍💻 Built By

**Mohammad Muzakkir Ahmed**
NIAT — NxtWave of Innovation in Advanced Technologies

---

## 📄 License

This project was built for internal NIAT events. Feel free to fork and adapt for your own events!
