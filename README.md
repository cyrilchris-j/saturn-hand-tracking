# Saturn Hand Tracking

An interactive 3D Saturn visualization with hand gesture controls using MediaPipe and Three.js.

## Features

- **Real-time Hand Tracking**: Uses MediaPipe to detect hand movements
- **3D Saturn Visualization**: Blue Saturn made of particles with cyan rings
- **Gesture Controls**:
  - **Fist**: Rotate Saturn by moving hand
  - **Open Hand**: Particles explode and follow hand movement
  - **Thumb-Index Pinch**: Zoom in/out
- **Hand Skeleton Visualization**: Shows 21 hand landmarks with connections

## Demo

Live demo: https://saturn-hand-tracking.vercel.app/

## Getting Started

1. Clone this repository
2. Open `index.html` in a web browser
3. Allow camera access when prompted
4. Show your hand to start interacting

## Requirements

- Modern web browser with WebGL support
- Camera access for hand tracking
- HTTPS required for camera access (except localhost)

## Technologies Used

- [Three.js](https://threejs.org/) - 3D graphics
- [MediaPipe](https://mediapipe.dev/) - Hand tracking
- HTML5 Canvas - Rendering

## Hand Gestures

| Gesture | Effect |
|---------|--------|
| Make a fist | Rotate Saturn when moving hand |
| Open hand | Particles follow hand movement |
| Thumb-index pinch | Zoom in/out |

## License

MIT License
