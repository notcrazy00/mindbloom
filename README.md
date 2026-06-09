# 🌱 MindBloom

A mental wellbeing & mood tracker for teenagers, inspired by the **HBSC** (Health Behaviour in School-aged Children) study on youth aged 11–15. Built as a single-page web application with no backend — all data stays private in the user's browser.

**🔗 Live demo:** https://notcrazy00.github.io/mindbloom/

---

## ✨ Features

- **Home** — Log your daily mood (5 levels), set an energy level, and add an optional note. See live stats: total entries, average mood, best day, and a 7-day mood chart.
- **📊 Insights** — Average mood & energy, your most common mood, a 14-day mood trend line chart, and a mood distribution breakdown.
- **📅 Calendar** — A monthly heatmap where each day is colored by your average mood. Tap any day to see its entries.
- **🎯 Goals** — Six daily wellbeing habits drawn from HBSC health themes (sleep, activity, screen time, nutrition, hydration, social connection) with a progress ring and a 7-day completion chart.
- **History** — A scrollable journal of every mood entry with date, time, note, and energy level.
- **🫧 Breathe** — An animated box-breathing exercise (4-4-6-2) plus grounding techniques for managing stress.

---

## 🛠️ Tech stack

- **HTML, CSS, and vanilla JavaScript** — no frameworks, no build step
- **localStorage** — for saving mood entries and goals on the device
- **Inline SVG** — for the mood trend chart and progress ring
- Single self-contained `index.html` file

---

## 🚀 Running locally

Because it's a single static file, you can simply:

1. Download or clone the repo
2. Open `index.html` in any modern browser

```bash
git clone https://github.com/notcrazy00/mindbloom.git
cd mindbloom
# then open index.html
```

No installation, dependencies, or server required.

---

## 🌐 Deployment

This project is hosted with **GitHub Pages**:

1. Push `index.html` to the `main` branch
2. Repo → **Settings** → **Pages** → Source: **Deploy from a branch** → `main` / `/ (root)`
3. The site goes live at `https://<username>.github.io/mindbloom/`

Every push to `main` redeploys automatically.

---

## 🔒 Privacy

MindBloom stores all data locally in the browser using `localStorage`. Nothing is sent to a server, and no account is required. Data is specific to each browser/device.

---

## 📚 About

Created as a digital health solution for the **ПНУВ** (web/internet programming) course assignment, addressing adolescent mental wellbeing — one of the key themes in HBSC research.
