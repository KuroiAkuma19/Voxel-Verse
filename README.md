# Voxel-Verse

An exploration-heavy **3D voxel sandbox game** built with **Three.js** and **Vite**, featuring infinite procedural terrain generation, chunked mesh optimization, player physics, crafting recipes, and a Minecraft-inspired interface—playable directly in the browser.

<p>
  <a href="https://kuroiakuma19.github.io/Voxel-Verse/">
    <img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-0.178-000000?style=flat-square&logo=three.js&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 7" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

**Play Live:** [kuroiakuma19.github.io/Voxel-Verse](https://kuroiakuma19.github.io/Voxel-Verse/)

---

## Features

- **Infinite Procedural Terrain:** Deterministic world generation using a seeded PRNG (`scripts/rng.js`) and dynamic chunk streaming (`scripts/world.js`, `scripts/worldChunk.js`).
- **Optimized Mesh Generation:** Chunk-based geometry updates keep exploration smooth in the browser.
- **Blocks, Tools & Crafting:** Configurable block types (`scripts/blocks.js`), tools (`scripts/tool.js`), and crafting recipes (`scripts/recipes.js`).
- **Player Controller & Physics:** Dedicated movement, collision detection, and physics simulation (`scripts/player.js`, `scripts/physics.js`).
- **Custom Model Loading & State Store:** Asset loader (`scripts/modelLoader.js`) and persistent world data handling (`scripts/dataStore.js`).
- **Retro Blocky UI:** Custom title screen and HUD styled with pixelated aesthetics (`index.html`, `style.css`).

---

## Tech Stack

- **[Three.js](https://threejs.org/)** (`^0.178.0`) — WebGL 3D rendering engine
- **[Vite](https://vite.dev/)** (`^7.0.4`) — Dev server and production bundler
- **Vanilla JavaScript (ES Modules)** — Game loop, world gen, physics, and UI
- **GitHub Pages** (`gh-pages`) — Static hosting

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v18 or higher
- npm

### Run Locally

```bash
git clone https://github.com/KuroiAkuma19/Voxel-Verse.git
cd Voxel-Verse

npm install
npm run dev
```

Open the local URL printed in your terminal (typically `http://localhost:5173`).

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the local Vite dev server |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run deploy` | Build (`predeploy`) and deploy `dist/` to GitHub Pages |

---

## Project Structure

```text
Voxel-Verse/
├── public/                 # Static assets & textures
├── scripts/
│   ├── blocks.js           # Block definitions & properties
│   ├── dataStore.js        # World modifications & state store
│   ├── main.js             # Entry point & render loop
│   ├── modelLoader.js      # 3D model / asset loader
│   ├── physics.js          # Collision & gravity physics
│   ├── player.js           # First-person player controller
│   ├── recipes.js          # Crafting recipes
│   ├── rng.js              # Seeded random number generator
│   ├── tool.js             # Player tools & interactions
│   ├── ui.js               # HUD & menu interactions
│   ├── world.js            # Infinite chunk manager
│   └── worldChunk.js       # Procedural chunk & mesh builder
├── src/
│   └── style.css
├── index.html              # Title screen & canvas mount
├── style.css
├── package.json
└── vite.config.js
```

---

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Arnold Wilson Fernandes** ([@KuroiAkuma19](https://github.com/KuroiAkuma19))
