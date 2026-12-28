<div align="center">

<img width="1376" height="768" alt="Font Generator · Cyberpunk Terminal" src="https://raw.githubusercontent.com/AyhanMansur/Font-Generator-CyberpunkTerminal/refs/heads/main/termux-font-generator/assets/Screenshot%202026-04-30%20053620.png" />

<a href="https://github.com/AyhanMansur/Font-Generator-CyberpunkTerminal">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=00FF41&center=true&vCenter=true&width=700&lines=Font+Generator+%C2%B7+Cyberpunk+Terminal;Double-Struck+Unicode+Text;Zero+Dependencies+%7C+Pure+Vanilla+JS;Copy+and+paste+anywhere" alt="Typing animation"/>
</a>

<br/>

[![Status](https://img.shields.io/badge/Status-Active-00FF41?logo=github)](https://github.com/AyhanMansur/Font-Generator-CyberpunkTerminal)
[![Live Demo](https://img.shields.io/badge/Live-Demo-0B0D0E?logo=githubpages)](https://ayhanmansur.github.io/Font-Generator-CyberpunkTerminal/)
[![Platform](https://img.shields.io/badge/Platform-Chrome%20%7C%20Firefox%20%7C%20Safari-blue)](https://github.com/AyhanMansur/Font-Generator-CyberpunkTerminal)
[![Dependencies](https://img.shields.io/badge/Dependencies-0-brightgreen)](https://github.com/AyhanMansur/Font-Generator-CyberpunkTerminal)
[![Star](https://img.shields.io/github/stars/AyhanMansur/Font-Generator-CyberpunkTerminal?style=social)](https://github.com/AyhanMansur/Font-Generator-CyberpunkTerminal/)
[![Fork](https://img.shields.io/github/forks/AyhanMansur/Font-Generator-CyberpunkTerminal?style=social)](https://github.com/AyhanMansur/Font-Generator-CyberpunkTerminal/)

</div>

---

## 🌟 About

**Font Generator · Cyberpunk Terminal** turns plain text into Unicode double-struck characters such as `𝔸𝕓𝟙`, in a green CRT-style terminal UI. It is a **static, client-side web app**: everything runs in the browser, with no API calls, no server, and no install step.

> 💡 **Why this way?** Unicode characters are plain text, so the output pastes into Discord, Steam, Instagram, TikTok and Termux prompts without any extra tooling.

Good for:
- 🐧 **Termux / Linux users** who want styled names
- 🎮 **Gamers** picking Discord or Steam names
- 📱 **Social media** profiles on Instagram and TikTok
- 🎨 **Designers** who need quick Unicode references

---

## 🔥 Features

| | Feature | Details |
|:-:|---|---|
| 🌧️ | **Matrix rain** | Canvas background with falling `0` and `1` characters and a fading trail |
| 📺 | **CRT overlay** | Scanlines, curvature and flicker |
| ⌨️ | **Typing effect** | Output appears one character at a time |
| 📋 | **Smart copy** | Clipboard API with a fallback, including iOS |
| 📱 | **Responsive** | `vmin` units for phones, tablets and large screens |
| 💚 | **Neon theme** | Classic `#00ff00` green with glow and glitch effects |
| ⚡ | **Zero dependencies** | Vanilla HTML, CSS and JavaScript only |

---

## ⚡ Quick Start

### Option 1: Use it online

Open the [live demo](https://ayhanmansur.github.io/Font-Generator-CyberpunkTerminal/) and start typing.

### Option 2: Run it locally

```bash
git clone https://github.com/AyhanMansur/Font-Generator-CyberpunkTerminal.git
cd Font-Generator-CyberpunkTerminal
```

Open `termux-font-generator/index.html` in your browser. No server is needed.

---

## 🧠 How It Works

```mermaid
flowchart LR
    I[⌨️ Your text] --> M[🔠 Unicode mapping]
    M --> T[⚡ Typing effect]
    T --> O[📋 Output]
    O --> C[✅ Copy and paste]
```

### 1️⃣ The Unicode mapping

Each letter and digit is replaced with its double-struck counterpart from the Unicode Mathematical Alphanumeric Symbols block. Characters with no equivalent, such as `@`, pass through unchanged.

| Input | Output | Code point |
|:---:|:---:|:---|
| `A` | `𝔸` | `U+1D538` |
| `b` | `𝕓` | `U+1D553` |
| `1` | `𝟙` | `U+1D7D9` |
| `@` | `@` | `U+0040` (unchanged) |

> ⚠️ **Note:** seven double-struck capitals (C, H, N, P, Q, R, Z) are in the Letterlike Symbols block instead: ℂ ℍ ℕ ℙ ℚ ℝ ℤ.

### 2️⃣ Matrix rain

A lightweight Canvas script runs in the background and draws the falling characters.

### 3️⃣ Typing effect

`setInterval` appends the output to the page one character at a time.

---

## 🧰 Tech Stack

| Technology | Usage |
|:---|:---|
| **HTML5** | Semantic structure, Canvas for the matrix rain |
| **CSS3** | Flexbox, Grid, keyframe animations, custom properties |
| **JavaScript (ES6)** | DOM updates, Unicode mapping, Clipboard API |

---

## 📂 Project Structure

```text
termux-font-generator/
├── index.html          # 🧱 Page structure
├── style.css           # 🎨 Theme, CRT effects, animations
├── script.js           # ⚙️ Mapping, matrix rain, copy, typing
├── README.md
└── assets/
    ├── preview.gif     # 🎬 Tool in action
    └── matrix-bg.gif   # 🌧️ Background animation
```

---

## 🛠️ Troubleshooting

<details>
<summary><b>Copy does nothing on iOS</b></summary>

<br/>

Tap the on-screen **Copy** button rather than using Ctrl+C. Load the page over HTTPS or from `file://`.

</details>

<details>
<summary><b>Some capitals look unconverted</b></summary>

<br/>

Check that the mapping covers the Letterlike Symbols characters listed above.

</details>

<details>
<summary><b>Animations are slow on an old device</b></summary>

<br/>

Lower the browser zoom or close other tabs. The CRT overlay is the heaviest effect.

</details>

---

## 🤝 Contributing

* Open an **Issue** for bugs or ideas
* Send a **Pull Request** for fixes
* Give it a **Star** ⭐ if you find it useful

---

## 📜 License

<!-- FILL: license name and link to LICENSE -->

---

<p align="center">
  <b>Made with 💚 by Ayhan Mansur</b><br/>
  <sub>No server, no install, just text and a little hacking ✨</sub>
</p>
