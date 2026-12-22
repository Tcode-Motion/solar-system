<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,40:0a0a2e,80:000d3d,100:4a90d9&height=200&section=header&text=3D%20Solar%20System&fontSize=55&fontColor=4a90d9&animation=fadeIn&fontAlignY=38&desc=🚀%20Interactive%20Space%20Simulation%20Built%20with%20Three.js&descAlignY=60&descColor=aaaaaa&descSize=16" width="100%"/>

</div>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=4A90D9&center=true&vCenter=true&width=700&lines=🌍+High-Fidelity+3D+Solar+System;🪐+All+8+Planets+%2B+Moons+with+Real+Textures;☀️+Dynamic+Sun+Lighting+%26+Orbital+Paths;🔭+Zoom+%26+Orbit+Interactive+Controls;🚀+Built+with+Three.js+%2B+JavaScript)](https://git.io/typing-svg)

</div>

<div align="center">

![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

</div>

<div align="center">

[![Live Demo](https://img.shields.io/badge/🚀%20Live%20Demo-View%20Now-4a90d9?style=for-the-badge)](https://tcode-motion.github.io/solar-system/)
[![Star](https://img.shields.io/github/stars/Tcode-Motion/solar-system?style=for-the-badge&color=yellow)](https://github.com/Tcode-Motion/solar-system/stargazers)
[![Forks](https://img.shields.io/github/forks/Tcode-Motion/solar-system?style=for-the-badge&color=blue)](https://github.com/Tcode-Motion/solar-system/forks)

</div>

---

<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║  "The cosmos is within us. We are made of star-stuff."           ║
║                                         — Carl Sagan 🌌           ║
╚══════════════════════════════════════════════════════════════════╝
```

</div>

---

## 🌌 About

A **high-fidelity, interactive 3D simulation** of our solar system built using **Three.js**. Featuring realistic planet textures, accurate orbital paths, moons, and celestial mechanics — all running live in the browser.

> 🎯 *Explore the entire solar system — from Mercury to Neptune — right in your browser.*

---

## 🪐 Features

| 🌟 Feature | 📖 Description |
|:---|:---|
| 🎨 **Realistic Textures** | Custom textures for the Sun, all 8 planets, and major moons |
| 🖱️ **Interactive Controls** | Orbit around planets, zoom through space freely |
| ☀️ **Dynamic Lighting** | Central point-light source simulating real Sun illumination |
| 🌍 **Inner Planets** | Mercury, Venus, Earth (Luna), Mars (Phobos & Deimos) |
| 🪐 **Gas Giants** | Jupiter (Galilean moons) and Saturn (Titan, Enceladus + rings) |
| 🌀 **Ice Giants** | Uranus and Neptune with accurate tilt and color |
| 🛸 **Orbital Paths** | Visible elliptical orbit rings for all planets |

---

## 🌍 Celestial Bodies Included

<div align="center">

| ☀️ Body | 🌙 Moons | 📝 Notes |
|:---:|:---:|:---|
| ☀️ Sun | — | Central light source with glow effect |
| 🪨 Mercury | — | Closest to Sun, fast orbit |
| 🌫️ Venus | — | Thick atmosphere, retrograde rotation |
| 🌍 Earth | Luna | Blue marble with cloud layer |
| 🔴 Mars | Phobos, Deimos | Red planet with 2 moons |
| 🟠 Jupiter | Galilean moons | Largest planet + 4 major moons |
| 💫 Saturn | Titan, Enceladus | Iconic ring system |
| 🔵 Uranus | — | Ice giant with axial tilt |
| 🌊 Neptune | — | Farthest planet, deep blue |

</div>

---

## 🛠️ Built With

<div align="center">

| Technology | Purpose |
|:---:|:---|
| [Three.js](https://threejs.org/) | 3D rendering engine — planets, lighting, camera |
| [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Core logic, animations, orbital mechanics |
| [HTML5 / CSS3](https://developer.mozilla.org/en-US/docs/Web/HTML) | Layout, UI, canvas container |

</div>

---

## 🚀 How to Run Locally

The simulation uses ES modules and camera access for hand tracking, so it
must be served over http. Opening the files directly (file://) will not work.

### Option 1 - Clone and serve
```bash
# 1. Clone the repository
git clone https://github.com/Tcode-Motion/solar-system.git

# 2. Navigate into the project
cd solar-system

# 3. Start a local server
python -m http.server 8000

# 4. Open http://localhost:8000 in your browser
```

### Option 2 - Live Server (Recommended)
```bash
# If you have VS Code, install the Live Server extension
# Right-click index.html and choose Open with Live Server
```

### Option 3 - View Live Demo
🔗 **[https://tcode-motion.github.io/solar-system/](https://tcode-motion.github.io/solar-system/)**

The home page is a portal with two cards. V1 and V2 currently run the same
simulation code and textures, so either card opens the same experience.
Allow camera access if you want the hand controls.

---

## 📁 Project Structure

```
solar-system/
├── v1/                  # Simulation: index.html, main.js, src/, textures/
├── v2/                  # Same simulation code and textures as v1 today
├── index.html           # Portal page linking to v1 and v2
├── sw.js                # Service worker (see note below)
└── README.md
```

> Note: sw.js is not active yet. The v1 and v2 pages register ./sw.js from
> inside their own folders, where the file does not exist, so registration
> fails silently in the console. Offline caching is planned, not live.

---

## 🎮 Controls

### Hand controls (camera, MediaPipe Hands)

| ✋ Action | ⚙️ Result |
|:---:|:---|
| **Right hand move** | Rotate the camera |
| **Point** | Hover a planet |
| **Fist** | Go to the hovered planet |
| **Left hand pinch + move up/down** | Zoom in and out |

### Mouse controls

| 🖱️ Action | ⚙️ Result |
|:---:|:---|
| **Click + Drag** | Orbit / rotate around the solar system |
| **Scroll Wheel** | Zoom in and out |
| **Double Click** | Select / focus |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

- ⭐ **Star** the repo if you like it
- 🐛 **Open an issue** for any bugs
- 🔧 **Submit a pull request** for improvements

---

## 👨‍💻 Author

<div align="center">

**Tanmoy — Tcode-Motion**

[![GitHub](https://img.shields.io/badge/GitHub-Tcode--Motion-181717?style=for-the-badge&logo=github)](https://github.com/Tcode-Motion)
[![YouTube](https://img.shields.io/badge/YouTube-Sach%20Ka%20Switch-FF0000?style=for-the-badge&logo=youtube)](https://youtube.com/@sachkaswitch)

*"Predict the future by coding it." ⚡*

</div>

---

## 📄 License


---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4a90d9,50:000d3d,100:0d0d0d&height=120&section=footer&text=🚀%20Explore%20the%20Universe&fontSize=22&fontColor=4a90d9&animation=fadeIn&fontAlignY=65" width="100%"/>

</div>
