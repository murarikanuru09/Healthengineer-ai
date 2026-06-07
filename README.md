# ⚕️ HealthEngineer AI

<div align="center">

![Hackathon](https://img.shields.io/badge/Hackathon-Open%20Source%20Hackathon%202026-orange?style=for-the-badge)
![Powered By](https://img.shields.io/badge/Powered%20By-Anthropic%20Claude-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=for-the-badge)

**AI-powered intelligent symptom diagnosis platform — built with Anthropic Claude.**

*Engineering Precision Diagnosis · Available 24/7 · Free to Use*

[🌐 Live Demo](#-live-demo) · [🚀 Setup](#-setup--installation) · [✨ Features](#-features)

</div>

---

## 📌 Project Description

**HealthEngineer AI** is an open-source, browser-based health diagnosis tool that uses the **Anthropic Claude AI API** to analyze patient symptoms and generate a detailed clinical report — instantly.

Users enter their name, age, gender, symptoms, and medical history. The AI then produces:
- A primary **disease diagnosis** with confidence score
- **Body weaknesses & organ impact** analysis
- A list of **recommended medicines** (OTC, Prescription, Supplement)
- **Specialist referral** suggestion
- **Lifestyle & home care** advice
- **Lab tests** to consider
- An **emergency alert** if symptoms indicate critical risk

Built as a single self-contained HTML file — no frameworks, no build tools, no backend required. Just open and use.

> ⚕️ **Disclaimer:** HealthEngineer AI is for educational and informational purposes only. It is not a substitute for licensed medical advice.

---

## ✨ Features

- 🧠 **Claude-Powered Diagnosis** — Real AI analysis using Anthropic Claude (claude-sonnet)
- 🔬 **Symptom Tag System** — Add custom symptoms or pick from 25 quick-add options
- 📋 **Patient Profile** — Name, age, gender, duration, severity, medical history
- 📊 **Confidence Score** — Animated confidence bar showing AI certainty
- 💊 **Medicine List** — OTC, Prescription & Supplement recommendations with dosage
- 🧪 **Lab Test Suggestions** — Relevant diagnostic tests recommended
- 📳 **Mobile Notifications** — Animated push-style notifications on diagnosis ready
- 🚨 **Emergency Alerts** — Urgent flag for critical symptoms
- 🌐 **Zero Dependencies** — Pure HTML + CSS + JS, single file
- 📱 **Fully Responsive** — Works on mobile, tablet, and desktop
- 🎨 **Futuristic UI** — Animated particle background, neon glow, Orbitron font

---

## 🌐 Live Demo

> Hosted for free via GitHub Pages:

**👉 [https://YOUR-USERNAME.github.io/healthengineer-ai](https://YOUR-USERNAME.github.io/healthengineer-ai)**

*(Replace `YOUR-USERNAME` with your actual GitHub username after enabling GitHub Pages — see setup below)*

---

## 🚀 Setup / Installation

### Option 1 — Run Locally (Easiest)

No installation needed. Just:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR-USERNAME/healthengineer-ai.git
   cd healthengineer-ai
   ```

2. **Open the file in your browser:**
   ```bash
   # On Windows
   start index.html

   # On Mac
   open index.html

   # On Linux
   xdg-open index.html
   ```

3. The app runs entirely in your browser — no server needed.

---

### Option 2 — GitHub Pages (Free Live Hosting)

Deploy it as a live website in a few steps:

1. Go to your GitHub repository
2. Click **Settings** → scroll down to **Pages**
3. Under **Source**, select **Deploy from a branch** → choose `main` branch → `/ (root)` → click **Save**
4. Wait ~60 seconds, then visit:
   ```
   https://YOUR-USERNAME.github.io/healthengineer-ai
   ```

That's your free live demo link! ✅

---

### Option 3 — Download & Open

1. Go to the repository
2. Click the green **Code** button → **Download ZIP**
3. Extract the ZIP
4. Open `index.html` in any modern browser (Chrome, Firefox, Edge)

---

## 🔑 API Note

This project uses the **Anthropic Claude API** via browser fetch. The API endpoint used:
```
https://api.anthropic.com/v1/messages
```

The app is pre-configured to call Claude directly from the browser. For production deployment, it is recommended to route API calls through a secure backend proxy.

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling, animations, responsive layout |
| Vanilla JavaScript | Logic, API calls, DOM manipulation |
| Anthropic Claude API | AI diagnosis engine |
| Google Fonts (Orbitron, Exo 2) | Typography |
| Canvas API | Animated particle background |

---

## 📁 Project Structure

```
healthengineer-ai/
│
├── index.html      # Main application (entire app in one file)
└── README.md       # This file
```

---

## 👨‍💻 Developer

**Kanuru Murari**
- 🎓 B.Tech AI & ML — RGUKT Srikakulam, Andhra Pradesh
- 🏆 Submitted for: **Open Source Hackathon 2026** by Elite Coders
- 🐙 GitHub: [@YOUR-USERNAME](https://github.com/YOUR-USERNAME)

---

## 📄 License

This project is open source under the [MIT License](LICENSE).

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

<div align="center">

Built with ❤️ by **Kanuru Murari** · Powered by **Anthropic Claude** · Open Source Hackathon 2026

</div>
