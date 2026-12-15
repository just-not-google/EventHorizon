<img src="banner/banner2.png" alt="Preview">

# Event Horizon

![WebGL](https://img.shields.io/badge/WebGL-2-red)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

> Falling into a black hole in real time. A single file, no server, no libraries, no images.

## Overview

**Event Horizon** is an interactive mathematical visualization of a black hole, exploring the extreme behavior of light and spacetime in the presence of strong gravitational fields.

Rather than relying on pre-rendered imagery or visual approximations alone, the simulation uses mathematical models inspired by general relativity to construct the appearance of a black hole and its surrounding universe in real time.

The experience combines relativistic light propagation, gravitational lensing, spacetime curvature, and a procedural cosmic environment into a self-contained browser application.

The goal is to make the geometry of extreme gravity visually accessible through an interactive experience grounded in physics.

## Physical Model

The simulation is based on the **Schwarzschild solution to Einstein's field equations**, describing the spacetime geometry outside a non-rotating, spherically symmetric mass.

The visualization explores the consequences of this geometry through the behavior of light and the distortion of the observable universe near the black hole.

## Features

- **Schwarzschild Geometry** - A mathematical model of spacetime around a non-rotating black hole.
- **Relativistic Light Propagation** - Light trajectories modeled using the geometry of curved spacetime.
- **Gravitational Lensing** - Visual exploration of the extreme deflection of light around massive objects.
- **Event Horizon** - An interactive approach toward the Schwarzschild radius.
- **Relativistic Effects** - Visualization of gravitational redshift, time dilation, and the distortion of the surrounding environment.
- **Procedural Galaxy** - A generated spiral galaxy containing up to 180,000 stars.
- **Real-Time Telemetry** - Distance to the event horizon and descent velocity.
- **Procedural Audio** - A synthesized soundscape generated entirely through the Web Audio API.
- **Interactive Exploration** - Multiple descent speeds and controls for observing the simulation.
- **Self-Contained Architecture** - Rendering, mathematical logic, interface, and audio in a single HTML file.

## Technology

| Component | Technology |
|---|---|
| Structure | HTML5 |
| Interface | CSS3 |
| Simulation | JavaScript |
| Graphics | WebGL / GLSL |
| Physical Model | Schwarzschild Spacetime |
| Light Propagation | Relativistic Geodesics |
| Audio | Web Audio API |
| Environment | Procedural Generation |

## Getting Started

The entire simulation is contained in a single `index.html` file.

### Run locally

```bash
git clone https://github.com/just-not-google/EventHorizon.git
```

Open `index.html` in a modern browser.

No dependencies, build tools, backend, or external assets are required.

## Scientific Scope

EventHorizon is a mathematical visualization based on the Schwarzschild spacetime model and selected relativistic effects.

It is designed to explore the behavior of light and the visual consequences of extreme gravity.

The simulation does not attempt to model every astrophysical process, including black hole rotation, accretion dynamics, or quantum gravitational effects.

Its purpose is to provide an interactive and visually intuitive exploration of the physics of black holes.

## License

The license prohibits commercial use. Distribution is permitted for testing and educational purposes only.

See [LICENSE](LICENSE) for details.
