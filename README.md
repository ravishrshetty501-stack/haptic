# HapticSight AI — On-Device Spatial Audio & Tactile Navigation

> **A zero-hardware white-cane companion that turns a standard smartphone into an offline spatial-awareness aid—translating live obstacle detection and depth cues into 3D binaural sonar and tactile haptic pulses.**

**Built by Team Skill Issues (`X97WUL`)** — Ravish R Shetty (Lead), Anand M & Khushi Mishra  
**iQOO Builders Cup 2026** • **Track 04: Open Innovation**

---

## 🔗 Quick Links

- **🚀 Live Mobile Web Prototype:** [https://ravishrshetty501-stack.github.io/haptic/](https://ravishrshetty501-stack.github.io/haptic/)
- **📊 Pitch Deck (Google Slides):** [View Presentation](https://docs.google.com/presentation/d/1uUseiBGEOlRbMEAaeln3E73oTvHZGBXm/edit?usp=sharing&ouid=113002085110602241929&rtpof=true&sd=true)
- **💻 GitHub Repository:** [https://github.com/ravishrshetty501-stack/haptic](https://github.com/ravishrshetty501-stack/haptic)

*(Tip: Open the Live Prototype on your phone with wired, Bluetooth, or open-ear bone-conduction headphones for full 3D left/right stereo sonar cues and Android haptic vibration.)*

---

## 🎯 The Problem

Over **338 million people** globally live with blindness (**43M**) or moderate-to-severe vision impairment (**295M**) within **2.2 billion** total vision impairment cases (IAPB / WHO), facing daily barriers to safe, independent mobility:

- **White Cane Blind Spots (`<1 m` Ground Sweep):** Traditional white canes remain essential for ground-plane contact, but they miss head-level hazards (low tree branches, scaffolding, hanging signage, truck mirrors), sudden drop-offs (open drains, broken footpaths, unmarked stairs), and dynamic sidewalk obstacles.
- **Inaccessible Smart Wearables:** AI smart glasses (such as OrCam and Envision) cost **₹1.5L–₹3.5L ($1,500–$4,000+)**, putting them out of reach for most commuters.
- **Cloud Vision Latency & Dead Zones:** Cloud-dependent apps suffer **1.5–3.0s** network lag—too slow at walking speed—and fail inside metros, basements, elevators, and low-connectivity streets.

---

## 💡 The Solution: HapticSight AI

Designed to **complement—not replace—a traditional white cane**, HapticSight AI transforms a chest-lanyard or pocket-clipped smartphone into an active audio-tactile spatial companion running locally on-device with no cloud inference calls:

1. **On-Device Edge Vision AI (`51–65 ms` Measured in Round 1 Web Demo):** Runs TensorFlow.js (`COCO-SSD` / `lite_mobilenet_v2`) directly in mobile Chrome with live latency, FPS, and IMU pitch telemetry.
2. **Depth-Mesh Overlay & 3-Zone Spatial Radar:** Projects a toggleable wireframe depth grid over the viewport and maps hazards onto a live Left / Center / Right proximity arc (`CRITICAL <1.2 m`, `CAUTION 1.2–2.5 m`, `SAFE >2.5 m`). *(Round 1 estimates relative distance from detection geometry; dense metric depth lands in Round 2.)*
3. **3D Stereo Spatial Sonar:** Uses the Web Audio API (`StereoPannerNode`) to pan directional sonar pings left, center, or right, escalating pitch and tempo as obstacles draw closer.
4. **Tactile Haptic Engine:** Encodes proximity urgency into distinct vibration patterns via `navigator.vibrate()`—short pulse for caution, rapid burst for critical proximity, and double-thump for drop-offs—paired with a live on-screen Haptic Intensity Meter.
5. **On-Demand Voice Scene Assistant:** Tap **DESCRIBE SCENE (VOICE)**, double-tap anywhere on the viewport, or use the voice-query mic (*"What is ahead?"*, *"Clear path?"*) for spoken spatial guidance on demand without interrupting walking rhythm.
6. **Interactive 2.5D Demo Simulator (`~13 ms`):** Built-in walkway mode allowing evaluators on any desktop or mobile browser to tap-spawn obstacles and test spatial audio and haptics immediately, even without camera access.

---

## 📱 Mobile Hardware & Architecture

```text
[Phone Camera (30 FPS)] ──► [On-Device AI (TF.js / NPU)] ──► [3-Zone Spatial Risk Engine]
                                                                          │
[IMU / Gyroscope]       ──► [Horizon & Pitch Telemetry] ──────────────────┤
                                                                          ▼
                                                ┌──────────────────────────────────────┐
                                                │   Sensory Substitution Output Hub    │
                                                ├──────────────────────────────────────┤
                                                │ • 3D Binaural / Stereo Spatial Audio │
                                                │ • X-Axis Linear Haptic Pulse Rhythms │
                                                │ • On-Demand Voice Summary & Sign OCR │
                                                └──────────────────────────────────────┘
```

---

## 🛠️ Tech Stack (Round 1 Prototype)

- **Frontend:** Single-file HTML5, Tailwind CSS, HTML5 Canvas AR Overlay
- **On-Device AI:** TensorFlow.js (`@tensorflow/tfjs`) + COCO-SSD (`lite_mobilenet_v2`)
- **Spatial Audio:** Web Audio API (`AudioContext`, `OscillatorNode`, `StereoPannerNode`)
- **Haptics & Sensors:** Web Vibration API (`navigator.vibrate`), `DeviceOrientationEvent` (IMU Pitch)
- **Voice Interface:** Web Speech API (`speechSynthesis` & `SpeechRecognition`)

---

## 🛡️ Safety, Limitations & Validation Plan

- **Known Limitations:** Transparent glass, mirrors, thin poles, and low-light environments can reduce vision reliability; Round 1 uses bounding-box distance heuristics pending Round 2 metric depth.
- **Safety by Design:** Built strictly as a companion layer while the white cane stays primary. Thresholds favor conservative early alerts over missed hazards, and blocked-camera or stalled-inference states trigger immediate user warnings.
- **Validation Before Impact Claims:** Real-world collision reduction, false-alarm rates, latency, and thermal/battery draw will be measured in structured field pilots with blind and low-vision commuters and orientation-and-mobility trainers (including outreach to Bengaluru organizations such as Samarthanam Trust and Mitra Jyothi) before publishing impact figures.

---

## ⚡ Run Locally or Deploy in 30 Seconds

This prototype is a zero-build, single-file web application (`index.html`):

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/ravishrshetty501-stack/haptic.git](https://github.com/ravishrshetty501-stack/haptic.git)
   cd haptic
   ```
2. **Launch over HTTPS:** Serve `index.html` via any local HTTPS server (or deploy directly via **GitHub Settings → Pages → Deploy from branch `main`**).
3. **Test on Mobile or Desktop:** Grant camera and audio permissions on mobile Chrome/Safari, or tap **DEMO SIM** to test obstacle spawning and spatial sonar immediately.

---

## 🗺️ Round 2 Native Android Roadmap

- **Hardware NPU Acceleration (`<30 ms` Target):** Port inference to native Android (`Kotlin` + `CameraX` + `LiteRT` / `ONNX Runtime`) on Snapdragon Hexagon NPU / NNAPI using quantized INT8 `Depth-Anything-V2-Small` + `MobileNet-SSD` (`<35 MB` core navigation stack; `~70 MB` full suite with on-demand `Whisper-tiny`), targeting `~10–15%/hr` estimated active battery usage via IMU-gated `5 FPS` idle throttling.
- **On-Demand Multilingual Voice & OCR:** Integrate on-demand `Whisper-tiny` and ML Kit OCR to read street signs, bus numbers, and shopfronts offline in English, Hindi, and Kannada.
- **Wearable Haptic Sync:** Extend directional vibration cues to Wear OS smartwatches alongside open-ear bone-conduction headphones.

---

## 📄 License

Built for the **iQOO Builders Cup 2026 — Open Innovation Track** by **Team Skill Issues (`X97WUL`)**. Released under the MIT License.
