# ◈ ECLIPSE SANCTUM — 3D Fantasy Boss Rush

<p align="center">
  <img src="assets/banner.png" alt="3D-ARENA Banner" width="100%">
</p>

<p align="center">
  A browser-based 3D fantasy boss rush featuring intense combat, multi-phase bosses, and a gothic arena beneath an eclipse.
</p>

<p align="center">
  <a href="https://isbandurahuman-r.github.io/3D-ARENA/">
    <img src="https://img.shields.io/badge/PLAY-LIVE_GAME-DC143C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Play Eclipse Sanctum">
  </a>
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/3D-ARENA/actions/workflows/ci.yml">
    <img src="https://github.com/ISBANDURAHUMAN-R/3D-ARENA/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
  <img src="https://img.shields.io/badge/Three.js-r128-black?style=for-the-badge&logo=threedotjs" alt="Three.js">
  <img src="https://img.shields.io/badge/WebGL-Graphics-990000?style=for-the-badge" alt="WebGL">
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Web_Audio-API-DC143C?style=for-the-badge" alt="Web Audio API">
</p> 

---

## ✴︎ About

Eclipse Sanctum is a real-time third-person 3D action boss rush game built entirely in the browser using Three.js and WebGL. Players control an armored knight in a suspended gothic arena beneath an eclipse, facing three multi-phase boss adversaries.

The experience combines skill-based combat, procedural animation, atmospheric visual effects, and synthesized audio to create an immersive fantasy action game.

## ❖ Key Features

- **Procedural 3D Models:** Character and creature models built with articulated procedural skeletal animation.
- **Action Combat System:** 3-hit combos, charged heavy attacks, directional dodge rolls with invulnerability frames, timed parries, and spellcasting.
- **Multi-Phase Boss Battles:** Three unique bosses with distinct attack telegraphs, weak points, and second-phase transformations.
- **Procedural Audio:** Web Audio API synthesis for metal impacts, dragon roars, and atmospheric sound effects.
- **Dual Input Support:** Keyboard and mouse controls alongside a mobile touchscreen virtual analog stick.

## ➴ System Architecture

```mermaid
flowchart TD
    A["User Input"] --> B["Input Manager"]
    B --> C["Input Action State"]
    C --> D["Combat State Machine"]
    D --> E["Player Controller"]
    D --> F["Combat Actions"]
    F --> G["Combos, Dodge, Parry & Spells"]

    H["Three.js Clock"] --> I["Game Update Loop"]
    I --> D
    I --> J["Boss Controllers"]
    I --> K["Particle Systems & Lighting"]

    J --> L["Boss AI & Attack Phases"]
    L --> M["Boss Encounters"]

    E --> N["Three.js Scene Graph"]
    M --> N
    K --> N
    N --> O["WebGL Renderer"]

    D --> P["Procedural Audio Engine"]
    J --> P
    P --> Q["Oscillator & Noise Synthesis"]
    Q --> R["Gain & Reverb"]
    R --> S["Web Audio Output"]
```

## ⬢ Technologies Used

- **Three.js (r128)** — 3D rendering and scene management
- **WebGL & GLSL Shaders** — Hardware-accelerated graphics
- **HTML5 Canvas** — Browser rendering surface
- **Tailwind CSS** — Interface styling
- **Web Audio API** — Procedural sound synthesis
- **JavaScript ES6+** — Game logic and interaction

## ⟡ Requirements

- Modern web browser with WebGL support
- Python 3 or Node.js for local development server
- Keyboard and mouse for desktop controls
- Touchscreen for mobile controls

## ▲ Installation

**1. Clone the repository**

```bash
git clone https://github.com/ISBANDURAHUMAN-R/3D-ARENA.git
cd 3D-ARENA
```

**2. Start a local server**

Using Python:

```bash
python -m http.server 3000
```

Or using Node.js:

```bash
npx serve .
```

**3. Open the game**

Visit `http://localhost:3000` in your browser.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

Eclipse Sanctum is an independently developed browser-based 3D fantasy action game featuring procedural combat, boss encounters, and immersive audiovisual effects.
