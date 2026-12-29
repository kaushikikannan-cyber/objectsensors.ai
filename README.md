# ObjectMind AI — Working Model for "AI Memory for Physical Objects"

A complete, **100% offline**, zero-install software + hardware/IoT prototype built for school/college exhibitions, live demos, and everyday personal tracking.

---

## Easiest Option: Single-File Standalone HTML

You can run, share, or host the entire app using **one single self-contained file** (all HTML, CSS, computer vision, and offline NLP built inside — zero external links or dependencies!):

- **File:** `objectmind-ai-standalone.html` (~100 KB)
- **How to use:** Double-click it to open in **Microsoft Edge** or **Google Chrome** on any Windows/Mac/Linux PC — no server, no Python, no Node.js, and no internet needed!
- **How to share:** Send just `objectmind-ai-standalone.html` via USB drive, Google Drive, email, or upload it to any static host (Netlify Drop, GitHub Pages, Cloudflare Pages, Vercel).

### What Works Inside the Single HTML File
- **Spatial Memory Map** — Interactive 4-zone room floorplan with live object pins & search highlights
- **Offline NLP Assistant + Voice** — Ask *"Where are my keys?"*, *"What am I missing?"*, *"Did anything move?"*, or log directly with *"I moved my wallet to the entryway hook"*
- **Live Vision Scanner** — Few-shot "Teach & Recognize" using webcam or uploaded photos (112-dim HSV + spatial RGB + Sobel edge fingerprinting) + Zone Change Watch motion heatmap
- **Object Registry** — Search, filter, verify, flag missing, locate, or add/delete objects (persisted locally in browser `localStorage`)
- **IoT Hardware Lab** — Connect a real Arduino/ESP32 + MFRC522 NFC reader directly via **USB Web Serial** (Chrome/Edge), or use the built-in **Virtual IoT Event Simulator**
- **Hardware Blueprint** — Bill of Materials (INR), ESP32/Arduino pinouts, and 60-second exhibition pitch script
- **Export Backup** — Download your full memory database as a `.json` file anytime

---

## Other Launch Modes (Full Project Folder)

### 1. Local IoT Hub Mode (For Wireless Wi-Fi ESP32 Nodes + Disk Persistence)
- Double-click **`start_server.bat`** (runs the built-in Windows PowerShell HTTP server `server.ps1` at `http://localhost:8080/`).
- Saves memory to `data/memory.json` and real JPEG snapshots to `data/snapshots/`.
- Exposes `POST /api/iot/event` for **ESP32-CAM** and **ESP32 + MFRC522** Wi-Fi nodes.

### 2. Multi-File Static Deploy Bundle
- Folder: `deploy/` (ready for Netlify Drop, GitHub Pages, Vercel, or Cloudflare Pages)
- ZIP: `objectmind-ai-deploy.zip` (excludes private `data/memory.json` and `server.ps1`)

---

## Project Files

| File / Folder | Purpose |
|---|---|
| `objectmind-ai-standalone.html` | **All-in-one single HTML file** (HTML + CSS + CV + NLP + App bundled together) |
| `README.md` | This quick-start guide |
| `index.html`, `styles.css`, `app.js` | Multi-file exhibition web dashboard source |
| `cv-engine.js` | Pure-JS offline visual fingerprinting & frame-diff motion detector |
| `nlp-engine.js` | Pure-JS offline natural language query & command parser |
| `manifest.json` | Web app manifest for static HTTPS deployment |
| `deploy/` & `objectmind-ai-deploy.zip` | Clean public upload bundle for static web hosting |
| `server.ps1` & `start_server.bat` | Zero-install Windows PowerShell HTTP IoT Hub & JSON/snapshot server |
| `firmware/esp32_nfc_node.ino` | ESP32 + MFRC522 firmware (dual USB Serial & Wi-Fi HTTP POST) |
| `firmware/esp32_cam_node.ino` | AI-Thinker ESP32-CAM QVGA snapshot node |
| `firmware/arduino_nfc_serial.ino` | Budget Arduino Uno/Nano + MFRC522 plug-and-play USB Serial sketch |
| `docs/HARDWARE_BUILD_GUIDE.md` | Bill of Materials (INR), wiring tables (⚠️ MFRC522 is 3.3V only!), board setup & judge Q&A |

---

## Quick Note on Browser Permissions
- **Webcam, Microphone, and USB Web Serial** work on `http://localhost:8080/`, `https://` hosted websites, and `file://` in desktop **Google Chrome / Microsoft Edge** (Chrome/Edge may ask once for permission).
- In **standalone HTML** or static-hosted mode, memory is saved privately in each browser's `localStorage`. Use **Export** to back up or transfer data between devices.
