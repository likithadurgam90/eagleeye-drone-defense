# EagleEye: Hybrid Drone Defense System 🦅🛰️

**AI-based Hybrid System for Detecting, Tracking, and Classifying Unauthorized Low-Altitude Drones in Restricted Defence Zones.**

---

## 🛰️ The Problem
Current drone detection systems often rely on a single modality (either just Optical or just RF). This leads to:
1. **High False Positives:** Bird or clutter being flagged as drones.
2. **Detection Gaps:** Dark/foggy conditions blinding cameras, or radio-silent drones bypassing RF scanners.

**EagleEye** solves this by using a **Hybrid Detection Logic** that cross-references Visual AI (Computer Vision) with RF Fingerprinting.

## 🚀 Key Features
- **Hybrid Sensor Fusion:** Real-time synchronization of Optical (YOLOv8) and RF Spectrum analysis.
- **AI Threat Matrix:** Automatically classifies drones into brands (DJI, DIY/FPV, State-Actor) and assesses threat levels (Safe/Suspicious/Threat).
- **Interactive Defense Dashboard:** A high-fidelity "Defense-Grade" UI with radar blips, signal graphs, and live telemetry.
- **Simulated Countermeasures:** Integrated controls for "Signal Jamming" and "Smart AI" prioritization.

## 🛠️ Technology Stack
- **Frontend:** React 19, TypeScript, Vite
- **Styling:** Tailwind CSS (Custom Defense Theme)
- **Animations:** Motion (Framer Motion)
- **Data Viz:** Recharts (RF Spectrum Analysis)
- **Icons:** Lucide-React
- **AI Logic:** Simulated Computer Vision & RF Signature Library

## 🏗️ Architecture
1. **Input Layer:** Multi-spectral feed (Visual + RF).
2. **Processing Layer:** 
   - **Visual Processor:** Features extraction & classification.
   - **RF Processor:** Protocol identification & frequency analysis.
3. **Decision Engine:** Cross-verification of visual markers and RF protocols to assign a Threat Score.
4. **Action Layer:** Real-time updates to the Command & Control (C2) Dashboard.

## 📸 Demo Scenarios
1. **Scenario A (Benign):** A DJI Mavic 3 is detected. The system identifies the "OcuSync" protocol and "DJI" visual markers, flagging it as *SUSPICIOUS* but not critical.
2. **Scenario B (Critical):** A custom FPV drone with "crossfire" protocol is detected. The high-speed profile and lack of commercial ID trigger an immediate *THREAT* alert.

---

## 🛠️ Installation & Setup
1. Clone the repository: `git clone <your-repo-url>`
2. Install dependencies: `npm install`
3. Run the development server: `npm run dev`
4. Access the dashboard at `http://localhost:3000`

---
*Developed for Hackathon 2026 - Defense AI Track*
