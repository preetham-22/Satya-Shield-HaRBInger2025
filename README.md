# 🛡️ Satya-Shield: Unified Trust Infrastructure for Digital Banking
> **HaRBInger 2025 Submission** | *Theme: Enhancing Trust in Digital Financial Services*

## 🚀 Overview
**Satya-Shield** is a privacy-first, edge-computing security layer designed to restore trust in digital finance. It proactively targets three critical threats:
1.  **Deepfake Impersonation:** Real-time on-device detection of AI-generated video/audio.
2.  **Fraudulent Apps:** Instant blocking of fake banking apps via Cryptographic Signature Verification.
3.  **Grievance Redressal:** Automated, policy-aware support using offline RAG (Retrieval-Augmented Generation).

---

## 🏗️ Architecture & Tech Stack

### 1. 🕵️ Deepfake Detection Engine (Edge AI)
* **Visual Analysis:** `TensorFlow Lite` (Mobile-optimized EfficientNet-B0) analyzes video frames for spatial warping and temporal artifacts.
* **Audio Forensics:** `Librosa` + `Yamnet` (Int8 quantized) detects synthetic speech signatures.
* **Privacy:** All inference happens locally within the device's TEE (Trusted Execution Environment). No video data leaves the phone.

### 2. 🚫 Fake App Blocker (Android Security)
* **Mechanism:** Android `AccessibilityService` API.
* **Logic:** Deterministic verification of APK signatures (SHA-256) against an encrypted "Golden Source" allowlist of RBI-regulated entities.
* **Security:** Prevents "Clone Apps" and "Side-loaded Malware" from launching.

### 3. 🤖 Grievance Redressal (Offline RAG)
* **Model:** `Gemini Nano` / `Gemma 2B` (via MediaPipe LLM Inference).
* **Knowledge Base:** Local `SQLite` database with `sqlite-vec` extension storing vectorized banking policies.
* **Function:** Answers user queries instantly without server latency or data exposure.

---

## 🗺️ Project Roadmap (Hackathon Sprint)

- [x] **Phase 1: Architecture Design** (Completed)
- [ ] **Phase 2: Android Service Implementation** (App Blocker Module)
- [ ] **Phase 3: AI Model Optimization** (TFLite Conversion)
- [ ] **Phase 4: RAG Integration** (Grievance Chatbot)
- [ ] **Phase 5: UI/UX & Final Testing**

---

## ⚖️ Compliance & Privacy
This project is engineered to be **Privacy-Native**, strictly adhering to:
* **DPDP Act 2023:** Data minimization principles (Zero Data Leakage).
* **RBI Master Directions:** Enhancing security for digital payment products.

---

### 👨‍💻 Team
* **G Joseph Preetham Reddy** - Lead Architect
* **K Sri Snigdha** - Product Design & UI
* **G Uday Kiran** - Backend Security
* **Srilaskhmi V** - Knowledge Engineering
* **M Hansika** - QA & DataOps

---
*Built for HaRBInger 2025 Hackathon.*
