# Voyage — A Journey Through the Solar System

Voyage is a premium, highly interactive single-page web experience that takes users on an immersive journey through our solar system. Designed with modern web aesthetics, it features scroll-driven 3D animations, a live orbital lab simulation, historical milestones, and dynamic telemetry.

🌐 **Live Demo:** [space-x-red-three.vercel.app](https://space-x-red-three.vercel.app/)

---

## 🚀 Key Features

* **Scroll-Driven 3D Solar System Flight**: Seamlessly travel from Mercury to the outer reaches of Neptune. Camera angles, lighting, and planetary telemetry respond dynamically to the user's scroll depth.
* **Interactive Orbital Lab**: A custom, interactive 2D canvas simulation of planetary orbits. Adjust simulation speed, toggle orbital tracks, and click or select planets to inspect their live telemetry and scientific facts.
* **Flight Log (Timeline)**: A beautiful, scroll-animated history of humanity's key space exploration milestones—from Sputnik 1 (1957) and Apollo 11 (1969) to the James Webb Space Telescope and the Artemis program.
* **Dynamic HUD & Telemetry**: A persistent telemetry HUD tracking mission time, location scale, and astronomical units (AU) in real-time.
* **Space-Age Dashboard Stats**: Animated counters showcasing incredible metrics, such as Voyager 1's distance from Earth and the orbital speed of the International Space Station (ISS).
* **Stunning Dark Glassmorphic Design**: Curated color palette (cyan, violet, gold) utilizing modern typography (*Space Grotesk*, *Inter*, *JetBrains Mono*) and smooth animations for a premium user experience.

---

## 🛠️ Built With

* **Core**: HTML5, Vanilla CSS3 (modern HSL palette, custom layout properties)
* **Graphics**: [Three.js](https://threejs.org/) (for WebGL-powered 3D rendering), 2D HTML5 Canvas API (for particle starfield background & the orbital lab simulation)
* **Animations**: Native intersection observers and requestAnimationFrame (rAF) loops for high-performance visual effects

---

## 📥 Getting Started

Since Voyage is built entirely with client-side vanilla technologies, it runs directly in your browser without any build tools or complex backend configuration!

### Option 1: Direct Launch
Simply double-click the `space-exploration.html` file (or open it with your browser of choice) to launch the flight experience immediately.

### Option 2: Live Local Server
For the best experience, you can serve the file using a simple HTTP server (such as Python's built-in module or Node's `serve`/`live-server`):

**Using Python:**
```bash
python -m http.server 8000
```
Then navigate to `http://localhost:8000/space-exploration.html` in your web browser.

**Using Node.js (npm):**
```bash
npx serve .
```
Then navigate to the local link shown in your terminal.

---

## 🌌 Folder Structure

```
Space/
├── .git/                      # Git repository files
├── space-exploration.html     # Main interactive web application
└── README.md                  # Project documentation (this file)
```

---

## 📝 License

This project is open-source and free to use, modify, and distribute. Developed as a portfolio piece exploring scroll-driven WebGL storytelling.
