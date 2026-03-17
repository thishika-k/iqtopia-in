# 🌈 Iqtopia — Learn, Play, Grow

<div align="center">

![Made with Love](https://img.shields.io/badge/Made%20with-%E2%9D%A4%EF%B8%8F-ff8c69?style=for-the-badge)
![HTML CSS JS](https://img.shields.io/badge/Built%20with-HTML%20%7C%20CSS%20%7C%20JS-6c63ff?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-4ecdc4?style=for-the-badge)
![License MIT](https://img.shields.io/badge/License-MIT-ffd166?style=for-the-badge)

### *An assistive learning platform for children with speech & hearing difficulties*

[🚀 Live Demo](https://iqtopia.netlify.app) • [📸 Screenshots](#screenshots) • [🎮 Features](#features) • [🛠 Run Locally](#run-locally)

</div>

---

## 🧠 Why Iqtopia exists

> Most educational apps are built for typical learners and then *adapted* for children with disabilities.
> Iqtopia was designed **the other way around.**

Children aged 5–12 with speech or hearing difficulties face a specific set of challenges that generic learning apps ignore — anxiety from harsh feedback, dependence on audio, inconsistent layouts that confuse, and tap targets too small for developing motor skills.

Every single decision in Iqtopia starts with the child, not the screen.

---

## ✨ Features <a name="features"></a>

### 🎮 Games

| Game | For | What happens |
|------|-----|-------------|
| 🔶 **Shape & Sound Safari** | Speech | Hear the shape name, find it. Web Speech API reads every question aloud. Stars for every correct answer. |
| 🔷 **Visual Rhythm Tap** | Hearing | Watch colored circles light up in a pattern. Tap them back in order. Zero audio required. |

### 📚 Courses

| Course | For | What's inside |
|--------|-----|--------------|
| 🗣️ **Vowel Sounds** | Speech | 5 lessons on A E I O U with mouth-position SVG diagrams, word examples, audio playback and mini quiz |
| 🤝 **Sign Language Basics** | Hearing | 5 lessons of ASL signs — animated, visual-only, completable without sound |

### 📊 Progress Tracking

- 🔥 Daily streak calendar
- ⭐ Star system with 4 level tiers
- 🏅 6 achievement badges (earned from real activity)
- 📈 Per-game stats — best score, average, times played
- 📖 Per-course lesson completion tracking

---

## 🎨 Design Philosophy
```
Generic app thinking  →  "Make it colorful for kids"
Iqtopia thinking      →  "Why is this color here and what does it communicate"
```

| Decision | Reason |
|----------|--------|
| 🟡 Yellow wobble for wrong answers (not red) | Red triggers anxiety in children |
| 👁️ Every sound has a visual equivalent | Hearing-impaired children can't rely on audio alone |
| 📐 56px minimum tap targets | Children have imprecise motor control |
| 🗺️ Identical layout across all pages | Cognitive consistency reduces confusion |
| 👄 Mouth-position SVG diagrams | Based on actual speech therapy methodology |
| 🔇 Hearing course is 100% audio-free | Designed for, not adapted for |

---

## 🛠 Run Locally <a name="run-locally"></a>

No build tools. No npm install. No config. Just this:
```bash
git clone https://github.com/yourusername/iqtopia.git
cd iqtopia
open index.html
```

Works in any modern browser. Chrome recommended for best Web Speech API support.

---

## 🗂 Project Structure
```
iqtopia/
│
├── 📄 index.html          ← Onboarding & mode selection
├── 📄 dashboard.html      ← Main hub
├── 📄 progress.html       ← Real progress tracker
├── 🎨 style.css           ← Full design system
├── ⚙️  app.js              ← Shared state, localStorage engine, nav
│
├── 🎮 games/
│   ├── shape-safari.html  ← Speech game (fully working)
│   └── rhythm-tap.html    ← Hearing game (fully working)
│
└── 📚 courses/
    ├── vowel-sounds.html  ← Speech course (5 lessons)
    └── sign-basics.html   ← Hearing course (5 lessons)
```

---

## ⚡ Tech Stack
```
Frontend    →  HTML5 · CSS3 · Vanilla JavaScript
Audio       →  Web Speech API (SpeechSynthesis)
Haptics     →  Vibration API
Storage     →  localStorage (zero backend needed)
Fonts       →  Nunito via Google Fonts
Hosting     →  Netlify (free tier)
```

**Zero npm. Zero frameworks. Zero cost to run.**

---

## 🏅 Achievement System

| Badge | How to earn |
|-------|------------|
| 👣 First Step | Play any game for the first time |
| ⭐ Star Collector | Earn 10 total stars |
| 🔊 Listener | Complete Shape & Sound Safari |
| 🎯 Pattern Master | Reach round 5 in Visual Rhythm Tap |
| 📖 Course Starter | Begin any course |
| 🤝 Sign Speaker | Complete Sign Language Basics |

---

## 🌱 Level System
```
🌱 Seedling      →   0 – 20 stars
⭐ Explorer      →  21 – 60 stars
🚀 Adventurer    →  61 – 120 stars
🏆 Champion      →  121+ stars
```

---

## 💡 Built in

> Conceptualized, designed and built in under 4 hours as a 
> student prototype demonstrating accessible assistive technology.

---

## 📄 License

MIT — free to use, learn from, and build on.

---

<div align="center">

Made with 💛 for every child who learns differently

**[⬆ back to top](#)**

</div>
