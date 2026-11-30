# VisionGuide AI – AI-Powered Accessibility Assistant

An experimental, voice-first, AI-powered web application designed to assist visually impaired individuals in understanding their immediate physical environment. Built for a first-year B.Tech CSE project.

---

## 🌟 Key Features

1. **Voice-First User Experience**
   - Introduces itself on first launch with a natural female voice.
   - Explains how the application works and guides the user through initial browser permissions.
   - Hands-free operation via spoken voice commands (*"Start navigation"*, *"Stop scanning"*, *"Describe surroundings"*, *"Repeat"*, *"Where am I?"*, *"Help"*).
   - Audio queue with priority scheduling: urgent hazard warnings preempt ordinary announcements.
   - Large, tactile, high-contrast fallback buttons designed for screen-magnifier and low-vision accessibility.

2. **Real-Time Client-Side Object Detection (No Backend / No Cloud Uploads)**
   - Pretrained model running locally in the browser via **TensorFlow.js COCO-SSD**.
   - Zero camera footage is ever uploaded to external servers — 100% privacy-preserving.
   - Detects people, cars, bicycles, motorcycles, buses, dogs, chairs, backpacks, and more.
   - **Spatial categorization**: Determines whether objects are located on the **Left**, in the **Center Path**, or on the **Right**.
   - **Proximity & Urgency detection**: Large obstacles blocking the center walking path trigger instant priority audio warnings (*"Warning! Chair directly ahead. Please stop or step carefully."*).
   - Intelligent announcement throttling to avoid repeating the same object every frame.

3. **GPS Location Support**
   - Browser Geolocation API integration.
   - Converts coordinates into natural spoken sentences with accuracy radius in meters and reverse geocoded landmark information.

4. **Futuristic, High-Contrast UI for Supervisors & Evaluators**
   - Dark navy palette (`#0a0f1d`) with electric cyan (`#00f2fe`) and neon accents.
   - Animated AI Voice Assistant Orb with pulsing audio reactive waveforms.
   - Real-time bounding box canvas overlay and live detection stream for sighted teachers and examiners.

5. **Safety Disclaimer**
   - Built with safety protocols: VisionGuide AI clearly states it is an experimental prototype and **never** a substitute for a white cane or certified mobility assistance.

---

## 🛠️ Technology Stack

- **Framework**: React 18 + TypeScript + Vite
- **Styling**: Tailwind CSS (Dark Navy & Electric Cyan theme)
- **AI Inference Runtime**: `@tensorflow/tfjs` + `@tensorflow-models/coco-ssd` (Local in-browser)
- **Audio & Voice APIs**: Web Speech API (`SpeechSynthesis` & `SpeechRecognition` / `webkitSpeechRecognition`)
- **Camera API**: `navigator.mediaDevices.getUserMedia` with mobile rear-camera constraints
- **Location API**: `navigator.geolocation`
- **Deployment**: Vercel ready (`vercel.json`)

---

## 🚀 How to Run the Project Locally

1. **Install dependencies** (if not already installed):
   ```bash
   npm install
   ```

2. **Start the local development server**:
   ```bash
   npm run dev
   ```

3. **Open the application**:
   - On Desktop: Open `http://localhost:5173` in Google Chrome, Microsoft Edge, or Safari.
   - On Smartphone (iPhone / Android) on the same Wi-Fi:
     Vite will display a Network URL (e.g., `http://192.168.x.x:5173`).
     *Note: Browsers require HTTPS or localhost for Camera & Microphone permissions. For mobile testing, use Chrome's port forwarding (`chrome://inspect`) or deploy to Vercel.*

4. **Build for Production**:
   ```bash
   npm run build
   ```

---

## 📱 Supported Voice Commands

| Spoken Command | Action Performed |
|---|---|
| **"Start navigation"** / **"Start scanning"** | Activates camera and begins real-time obstacle detection |
| **"Stop scanning"** / **"Stop"** | Halts camera and detection loop to conserve battery |
| **"Describe surroundings"** / **"Look around"** | Speaks a complete breakdown of objects currently in view (left, center, right) |
| **"Repeat"** / **"Say again"** | Re-speaks the last announcement |
| **"Where am I?"** / **"GPS"** | Announces current geographic coordinates and address |
| **"Help"** / **"What can I say"** | Reads out the full list of supported voice commands |
