# Saturn – Hand-Controlled Point Cloud

An interactive 3D visualization of Saturn rendered as a point cloud, controllable in real-time using hand gestures via your webcam.

![Saturn Point Cloud](https://img.shields.io/badge/3D-Point%20Cloud-blueviolet) ![Three.js](https://img.shields.io/badge/Three.js-0.160.0-green) ![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-orange)

## 🪐 Overview

This project renders a stylized Saturn (planet + rings) entirely made of particles using **Three.js**, and allows the user to interact with the 3D model through hand tracking powered by **MediaPipe Hands**.

## ✨ Features

- **Point Cloud Saturn** – Planet sphere (~35,000 points) and ring system (~25,000 points)
- **Real-time hand tracking** – Uses your webcam via MediaPipe Hands
- **Pinch-to-zoom** – Move thumb and index finger closer/apart to zoom in/out
- **Hand rotation** – Move your hand across the frame to rotate the model
- **Smooth interpolation** – All transformations are lerped for fluid motion
- **Autonomous rotation** – Saturn slowly rotates on its own for a living feel

## 🎮 Controls

| Gesture | Action |
|---------|--------|
| 👌 Pinch (thumb + index) | Zoom in/out based on finger distance |
| ✋ Move hand left/right | Rotate Saturn on Y-axis |
| ✋ Move hand up/down | Rotate Saturn on X-axis |

## 🚀 Getting Started

### Prerequisites

- A modern web browser with WebGL support
- A webcam (for hand tracking)
- Internet connection (for CDN-hosted libraries)

### Quick Start (No Install)

1 - Clone the repository 

2 - Simply open index.html directly in your browser. 

3 - Allow camera access when prompted.
Note: some browsers may require a local server for webcam access.

## Tech Stack

- **Three.js** v0.160.0 - 3D rendering and point cloud generation
- **MediaPipe Hands** - Real-time hand landmark detection
- **MediaPipe Camera Utils** - Webcam stream management

## Configuration

You can tweak the following parameters directly in index.html:

- **Planet radius** - Default: 30 - Size of the Saturn sphere
- **Planet point count** - Default: 35,000 - Number of particles for the planet
- **Ring inner radius** - Default: 38 - Inner edge of the ring system
- **Ring outer radius** - Default: 65 - Outer edge of the ring system
- **Ring point count** - Default: 25,000 - Number of particles for the rings
- **Zoom range** - Default: 0.6 to 2.5 - Min/max scale via pinch gesture
- **Auto-rotation speed** - Default: 0.0015 - Continuous Y-axis rotation speed

## Browser Compatibility

- Google Chrome (recommended)
- Microsoft Edge
- Firefox
- Safari (macOS)

## License

This project is licensed under the MIT License.

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (git checkout -b feature/amazing-feature)
3. Commit your changes (git commit -m 'Add amazing feature')
4. Push to the branch (git push origin feature/amazing-feature)
5. Open a Pull Request