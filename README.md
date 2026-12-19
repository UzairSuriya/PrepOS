<div align="center">

# ⚡ PrepOS 2027
### Personal Exam & Entry-Test Countdown Tracker PWA

**An offline-first, ultra-lightweight Progressive Web App built for self-study students targeting BIEK HSC Part-II (CS Group), FAST-NUCES Karachi, and IBA Karachi Round 2.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-Offline--First-4f46e5?style=for-the-badge)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-10b981?style=for-the-badge)

</div>

---

## 📑 Table of Contents
- [✨ Overview](#-overview)
- [🚀 Key Features](#-key-features)
  - [1. Smart Dashboard & Live Countdowns](#1-smart-dashboard--live-countdowns)
  - [2. Three Separate Editable Syllabi](#2-three-separate-editable-syllabi)
  - [3. Focus Timer, Logging & Heatmap](#3-focus-timer-logging--heatmap)
  - [4. Live Score & Aggregate Calculators](#4-live-score--aggregate-calculators)
  - [5. Badges & Progress Wrapped](#5-badges--progress-wrapped)
  - [6. 6 Themes × Light & Dark Mode](#6-6-themes--light--dark-mode)
- [📁 Project Structure](#-project-structure)
- [🛠️ Quick Start & Deployment](#️-quick-start--deployment)
  - [Option A: Run Locally](#option-a-run-locally)
  - [Option B: Deploy to Netlify Drop (Fastest)](#option-b-deploy-to-netlify-drop-fastest)
  - [Option C: Deploy to GitHub Pages](#option-c-deploy-to-github-pages)
- [📱 Install as a Mobile App (Android / iOS)](#-install-as-a-mobile-app-android--ios)
- [💾 Data Persistence & Backup](#-data-persistence--backup)
- [⚙️ Default Settings & Targets](#️-default-settings--targets)
- [🎨 Available Themes](#-available-themes)
- [📄 License & Author](#-license--author)

---

## ✨ Overview

**PrepOS 2027** is designed to run smoothly on low-RAM Android devices (like the Redmi A3) as well as desktop browsers—with **zero external libraries**, **no tracking**, and **100% client-side storage** using `localStorage`.

Whether you are in **Entry-Test Focus** (preparing for FAST-NUCES & IBA Karachi Round 2) or **BIEK Board Focus** (HSC Part-II Computer Science group: Mathematics, Statistics, and Computer Science), PrepOS automatically organizes your daily priorities, tracks your study streaks, and visualizes your distance to target scores.

---

## 🚀 Key Features

### 1. Smart Dashboard & Live Countdowns
- **Live Countdown Clocks** to:
  - **BIEK HSC Part-II Board Exams** (`May 15, 2027` — editable)
  - **FAST-NUCES Karachi Entry Test** (`July 5, 2027` — editable)
  - **IBA Karachi Round 2 Entry Test** (`July 15, 2027` — editable)
- **Automatic Exam Phase Switching:** Highlights **BIEK Board Focus** once you enter your editable prep window (`April 1, 2027`), or lets you toggle manually between `Auto`, `Entry`, and `BIEK`.
- **Visual SVG Progress Rings:** Real-time rings for overall syllabus completion and today's study target (`Vacation Mode: 4h` vs. `College Mode: 2.5h`).
- **Today's Smart Plan:** Auto-picks high-priority chapters (`Weak` → `In Progress` → `Not Started`) with duration, free resource, practice method, and a one-tap **Complete Remaining** button (with Undo toast).
- **Daily Discipline Quotes:** Rotates through **61+ practical, self-study motivational lines** daily, plus a `↻ Next` button.

### 2. Three Separate Editable Syllabi
Pre-loaded, searchable, and filterable syllabi with full **Add / Edit / Delete** support:
- **FAST-NUCES Karachi:** Advanced Math (Trigonometry, Calculus, Conic Sections, Vectors/Matrices, Algebra/P&C), Basic Math, Analytical/IQ, and English.
- **IBA Karachi Round 2:** Mathematics (`/180`) and English (`/180`) tailored to sectional cut-offs.
- **BIEK HSC Part-II (CS Group):** Mathematics (Ch. 1–7), Statistics, and Computer Science *(no Physics)*.
- Every chapter includes **subtopics**, **suggested daily time**, **free resources** (e.g., Sir Hashim Zia, Mathflix, CodeWithHarry, PTB/PECTAA PDFs), **how to practice**, **status tags** (`Not Started` / `In Progress` / `Weak` / `Strong` / `Done`), and **quick notes**.

### 3. Focus Timer, Logging & Heatmap
- **Built-in Pomodoro / Focus Timer:** Presets for `25/5`, `45/10`, `50/10`, or custom durations. Completed focus blocks auto-log straight into your daily total and streak.
- **Quick Manual Logging:** One-tap `+15m`, `+30m`, `+1h`, and custom minute entry.
- **12-Week GitHub-Style Consistency Heatmap:**
  - **Minimum floor:** `60 minutes` keeps your streak alive.
  - **Full target:** Hitting `100%` of your active mode's daily target unlocks the darkest shade.
  - **Late-Night Rollover:** Defaults to **4:00 AM** (editable `0–6 AM`) so late-night vacation sessions count toward the right study day.

### 4. Live Score & Aggregate Calculators
Instant auto-updating calculators (no "Calculate" button required):
- **FAST-NUCES Karachi Calculator:**
  - Auto-pulls your saved Matric (`65.55%`) and HSC Part-I (`66.18%`) percentages with editable weightages.
  - Raw-to-net score with **`-0.25` negative marking** for wrong MCQs.
  - Live distance-to-target bars for **BSCS (~78%)**, **BSAI (~73%)**, and **BSDS (~72%)**.
- **IBA Karachi Round 2 Calculator:**
  - Separate **Math (`/180`)** and **English (`/180`)** inputs updating total (`/360`) live.
  - Dual sectional cut-off indicators (**88/180 min**, **104+/180 safe**) and total score markers (**204/360 direct**, **228–236/360 safe BSCS**).
- **Mock Test History:** Save and compare mocks directly from either calculator.

### 5. Badges & Progress Wrapped
- **12 Gamified Achievement Badges** across **Bronze → Silver → Gold → Platinum** tiers (streaks, hours logged, Weak→Strong chapters flipped, mocks logged, target scores beaten, and syllabus milestones) with lightweight canvas confetti on unlock.
- **Month-Wise Wrapped:** Inspect any month's hours logged, active 60m+ days, and mocks completed.
- **Final Full-Prep Wrapped:** Full summary of your entire Day-1-to-Exam-Day journey.
- **Print / Save PDF:** Clean built-in `@media print` stylesheet—zero external PDF libraries.

### 6. 6 Themes × Light & Dark Mode
Switch between **12 polished visual combinations** instantly inside **Settings** (⚙️), powered purely by CSS custom properties.

---

## 📁 Project Structure

```text
prepos-2027/
├── index.html      # Complete self-contained app (HTML5, CSS3, ES6+ JS)
├── manifest.json   # PWA manifest with inline SVG app icons
├── sw.js           # Service worker for offline caching (cache-first)
└── README.md       # Project documentation
```

---

## 🛠️ Quick Start & Deployment

### Option A: Run Locally
Simply open `index.html` in any modern browser.
> **Note:** For full offline Service Worker registration (`sw.js`), serve the folder over `http://localhost` (e.g., VS Code Live Server or `python -m http.server 8000`).

### Option B: Deploy to Netlify Drop (Fastest)
1. Go to [Netlify Drop](https://app.netlify.com/drop).
2. Drag and drop your `prepos-2027` folder containing `index.html`, `manifest.json`, and `sw.js`.
3. Open the generated `https://...netlify.app` link on your phone!

### Option C: Deploy to GitHub Pages
1. Create a new repository on [GitHub](https://github.com/new) (e.g., `prepos-2027`).
2. Upload `index.html`, `manifest.json`, and `sw.js` to the root of the repository.
3. Navigate to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
5. Wait ~1 minute and visit `https://<your-username>.github.io/prepos-2027/`.

---

## 📱 Install as a Mobile App (Android / iOS)

- **Android (Chrome):** Open your deployed link → tap the **⋮ menu** → **Add to Home screen** / **Install app**.
- **iOS (Safari):** Open your deployed link → tap the **Share icon** → **Add to Home Screen**.

Once installed, **PrepOS 2027** launches full-screen without browser chrome and works completely **offline**.

---

## 💾 Data Persistence & Backup

- All progress is saved automatically in your browser's `localStorage` under the key `exampulse_2027_v1`.
- To protect your data when switching devices or clearing browser history:
  1. Open **Settings (⚙️)**.
  2. Tap **⬇ Export JSON** to download a dated backup (`prepos-backup-YYYY-MM-DD.json`).
  3. Use **⬆ Import JSON** anytime to restore everything instantly.

---

## ⚙️ Default Settings & Targets

All of these can be customized inside **Settings (⚙️)**:

| Setting | Default Value |
| :--- | :--- |
| **BIEK Prep Start Date** | `2027-04-01` |
| **BIEK HSC-II Exam Date** | `2027-05-15` |
| **FAST-NUCES Karachi Date** | `2027-07-05` |
| **IBA Round 2 Date** | `2027-07-15` |
| **Matric Percentage** | `65.55%` (Weight: `10%`) |
| **HSC Part-I Percentage** | `66.18%` (Weight: `40%`) |
| **Vacation Daily Target** | `240 min` (4h) |
| **College Daily Target** | `150 min` (2h 30m) |
| **Day Rollover Hour** | `4` (4:00 AM) |

---

## 🎨 Available Themes

Every theme supports both **Light Mode** and **Dark Mode**:

1. **Electric Indigo** — Indigo, Emerald & Coral *(Default)*
2. **Ocean Sunset** — Teal, Royal Blue & Sunset Orange
3. **Forest Mint** — Emerald, Sage & Warm Amber
4. **Berry Pop** — Magenta/Rose, Plum & Sky Cyan
5. **Solar Citrus** — Golden Amber, Deep Slate & Lime
6. **Sakura Breeze** — Soft Coral/Pink, Lavender & Mint

---

## 📄 License & Author

Built for **Muhammad Uzair** — Karachi, Pakistan (`Fall 2027 BSCS / BS Data Science & AI` prep).
Free to use, customize, and adapt for personal academic tracking.

<div align="center">
  <br />
  <a href="#-prepos-2027">⬆️ Back to Top</a>
</div>
