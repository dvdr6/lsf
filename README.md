# ✂️ Shrinkly

**Shrinkly** is a lightweight, privacy-focused URL shortener that works instantly in the browser — no accounts, no tracking, no backend required.

> ⚡ Fast. 🔒 Private. ♾️ Forever.

---

## 🌐 Live Concept

Shrinkly allows users to:
- Shorten long URLs instantly
- Copy and share shortened links
- Generate QR codes for easy mobile access
- Redirect using encoded local links (fallback system)

---

## 🚀 Features

### 🔗 URL Shortening
- Uses multiple public APIs:
  - `is.gd` (primary)
  - `v.gd` (fallback)
  - `tinyurl.com` (final fallback)
- Automatically retries across providers for reliability

---

### 🧠 Smart Fallback System
If all APIs fail:
- The app encodes the URL using Base64
- Stores it in the `#hash` part of the URL
- Handles redirection **entirely client-side**

✔️ This ensures:
- The app **never breaks**
- Links still work **without any external service**

---

### 📱 QR Code Generation
- QR codes are generated **locally in-browser** using:
  - `qrcode-generator` library
- Fallback to external API:
  - `api.qrserver.com`

✔️ No data is sent externally unless fallback is needed

---

### 📋 Clipboard Integration
- Uses modern `navigator.clipboard` API
- Includes fallback for older browsers (`execCommand`)

---

### 🎨 Modern UI/UX
- Responsive design (mobile-first)
- Smooth animations & transitions
- Toast notifications for feedback
- Accessible and minimal interface

---

## 🔒 Privacy & Safety

Shrinkly is built with privacy as a core principle:

- ❌ No user accounts
- ❌ No analytics or tracking
- ❌ No cookies
- ❌ No data storage

### ✅ Client-Side Only Logic
- All logic runs in the browser
- No backend server required
- No user data is stored or logged

### ⚠️ External APIs
The only external communication happens when:
- Shortening links via public APIs (`is.gd`, etc.)
- Generating QR via fallback API

These services may log requests independently.

---

## 🧩 How It Works

### 1. Input Validation
- Ensures valid `http/https` URLs
- Auto-prefixes `https://` if missing

### 2. API Shortening Flow

### 3. Local Encoding (Fallback)
- URL is encoded using Base64
- Stored in URL hash (`#`)
- Decoded on page load
- Redirect happens automatically

---

## 🔁 Redirect System

When opening a Shrinkly link:
- The app checks for a `#hash`
- Decodes the original URL
- Shows a short loading screen
- Redirects using `window.location.replace()`

✔️ Prevents back-button issues  
✔️ Fully client-side  

---

## 📦 Technologies Used

- HTML5
- CSS3 (custom properties, responsive design)
- Vanilla JavaScript (no frameworks)
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator)

---

## ⚠️ Limitations

- Depends on third-party shortening APIs
- No link analytics or tracking
- No custom aliases
- Local fallback links are longer than API-generated ones
- External APIs may have rate limits

---

## 💡 Design Philosophy

Shrinkly focuses on:
- Simplicity over complexity
- Privacy over data collection
- Reliability via redundancy
- Zero backend dependency

---

## 📸 Screens & UX Highlights

- Instant feedback with toast notifications
- Animated UI interactions
- Built-in QR code preview & download
- Clean, distraction-free interface

---

## 🛠️ Future Improvements (Ideas)

- Custom short links (if backend added)
- Link expiration options
- Offline-first PWA support
- Drag & drop URL input
- History stored locally (optional)

---

## ❤️ Credits

Built with love as a minimal, privacy-first tool.
