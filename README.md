# MotionRush
An interactive 3D avoidance game using full-body pose detection, for OpenSportSense.

## Play
Enable GitHub Pages under Settings → Pages → Deploy from a branch → main / root. Open the HTTPS site in Chrome or Edge, enable the camera, stand with your entire body visible and calibrate. Clear a safe area around you before playing. Practice mode allows low-impact movements.

## Features
- Three.js 3D arena and articulated avatar; Rapier capsule/box collision queries.
- MediaPipe Pose Lite in a worker, latest-frame processing, adaptive smoothing, tracking-loss pause.
- Jump, duck, left/right dodge, star opening and narrow passage.
- Classic, Endless and Practice; four difficulty levels; 30–120 second timed sessions.
- Fullscreen, mirrored camera overlay, pose FPS, local high scores, per-obstacle results and JSON export.

## Prototype limitations
The scene uses calibrated image-plane coordinates, not metric depth. Calibration assumes a front-facing player at roughly constant camera distance. Obstacle fit and timing require playtesting. Export includes obstacle outcomes and collision body parts, not continuous pose data or validated physical measurements. CDN assets require internet access initially. No camera footage is uploaded by this application. Browser performance has not been tested on target hardware.

## Local development
Serve the directory with python3 -m http.server 8000 and open http://localhost:8000. Webcam access requires localhost or HTTPS.
