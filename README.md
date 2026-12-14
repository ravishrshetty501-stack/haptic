# HapticSight AI — On-Device Spatial Audio & Tactile Navigation

[![iQOO Builders Cup](https://img.shields.io/badge/iQOO_Builders_Cup-Track_04:_Open_Innovation-FFD000?style=for-the-badge&logoColor=black)](#)
[![100% On-Device AI](https://img.shields.io/badge/Inference-100%25_On--Device_Edge_AI-00F0FF?style=for-the-badge)](#)
[![Zero Backend](https://img.shields.io/badge/Cloud_Dependency-Zero_Latency_Offline-10B981?style=for-the-badge)](#)

> **Transforming any standard smartphone into an active, offline sensory-substitution companion for the visually impaired—using on-device vision AI, 3D stereo spatial audio, and tactile haptic pulses.**

---

## 🔗 Quick Links
* **🚀 Live Mobile Web Prototype:** `[Paste your GitHub Pages URL here, e.g., https://<username>.github.io/<repo>/]`
* **🎥 75-Second Demo Video:** `[Paste your Unlisted YouTube Demo Link here]`
* **📊 Pitch Deck:** `[Paste your Google Slides / PDF Link here]`

*(Tip: Open the Live Prototype on your phone with headphones for full 3D left/right stereo sonar cues and Android haptic vibration.)*

---

## 🎯 The Problem
Over **285 million** visually impaired and blind individuals worldwide face daily barriers to safe, independent navigation:
* **White canes have blind spots:** They miss head-level hazards (low tree branches, signage, scaffolding), sudden drop-offs, and fast-approaching obstacles.
* **Existing smart wearables are inaccessible:** Dedicated assistive glasses cost $1,500–$4,000+ and often rely on cloud servers, introducing dangerous network latency, privacy risks, and dead-zone failures.

---

## 💡 The Solution: HapticSight AI
**HapticSight AI** turns a smartphone worn in a chest lanyard or harness into a real-time **audio-tactile virtual guide dog** running **100% locally on the device**:

1. **On-Device Edge Vision AI:** Detects obstacles in real time directly on the phone using TensorFlow.js (`COCO-SSD / Lite MobileNetV2`) with zero cloud calls and sub-30ms inference telemetry.
2. **Monocular Depth-Mesh & Spatial Radar:** Projects a dynamic wireframe depth mesh that warps around detected hazards and maps them onto a live Left / Center / Right proximity radar (`CRITICAL <1.2m`, `CAUTION 1.2m–2.5m`, `SAFE >2.5m`).
3. **3D Stereo Spatial Sonar:** Uses the Web Audio API (`StereoPannerNode`) to pan directional sonar pings left, center, or right, raising pitch and tempo as obstacles get closer.
4. **Tactile Haptic Engine:** Translates obstacle urgency into real-time vibration rhythms (`navigator.vibrate()`) paired with a live on-screen Haptic Intensity Meter.
5. **Hands-Free Voice Scene Assistant:** Tap **DESCRIBE SCENE (VOICE)**, double-tap anywhere on the viewport, or use the voice-query mic (*"What is ahead?"*, *"Clear path?"*) for instant spoken spatial guidance.
6. **Interactive 2.5D Demo Simulation:** Built-in fallback mode allowing judges on any desktop or mobile device to test spatial audio, haptics, and obstacle spawning with a single tap—even without a camera.

---

## 📱 Mobile Hardware & Architecture

```text
[Phone Camera (30 FPS)] ──► [On-Device AI Engine (TF.js / NPU)] ──► [Proximity & Zone Classifier]
                                                                               │
[IMU / Gyroscope]       ──► [Chest-Mount Pitch & Tilt Telemetry] ──────────────┤
                                                                               ▼
                                                     ┌─────────────────────────────────────┐
                                                     │   Sensory Substitution Output Hub   │
                                                     ├─────────────────────────────────────┤
                                                     │ • 3D Binaural / Stereo Spatial Audio│
                                                     │ • Variable-Frequency Haptic Pulses  │
                                                     │ • On-Device Voice Scene Summary     │
                                                     └─────────────────────────────────────┘
```

---

## 🛠️ Tech Stack (Round 1 Prototype)
* **Frontend:** Single-file HTML5, Tailwind CSS, HTML5 Canvas AR Overlay
* **On-Device AI:** TensorFlow.js (`@tensorflow/tfjs`) + `COCO-SSD` (`lite_mobilenet_v2`)
* **Spatial Audio:** Web Audio API (`AudioContext`, `OscillatorNode`, `StereoPannerNode`)
* **Haptics & Sensors:** Web Vibration API (`navigator.vibrate`), `DeviceOrientationEvent` (IMU Pitch)
* **Voice Interface:** Web Speech API (`speechSynthesis` & `SpeechRecognition`)

---

## ⚡ Run Locally or Deploy in 30 Seconds
This prototype is a **zero-build, single-file** web application (`index.html`):
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   ```
2. Open `index.html` via a local HTTPS server (or deploy directly to **GitHub Pages** via `Settings → Pages → Deploy from branch (main)`).
3. Grant camera & audio permissions on mobile Chrome/Safari, or tap **Launch Interactive Demo Sim** for instant testing.

---

## 🗺️ Round 2 Native Android Roadmap
* **Hardware NPU Acceleration:** Port inference to native Android (Kotlin + LiteRT / ONNX Runtime) targeting Snapdragon Hexagon NPU for quantized `Depth-Anything-V2-Small` dense depth maps at 30+ FPS.
* **Offline Voice & OCR:** Integrate `Whisper-Tiny` and on-device OCR for reading street signs, bus numbers, and shopfronts without internet.
* **Wearable Haptic Sync:** Extend directional vibration cues to WearOS smartwatches and bone-conduction headphones.

---

## 📄 License
Built for the **iQOO Builders Cup — Open Innovation Track**. Released under the MIT License.