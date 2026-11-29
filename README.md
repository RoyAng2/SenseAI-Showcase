<div align="center">

<img src="logo.png" alt="SenseAI Logo" width="150" style="border-radius: 50%; box-shadow: 0 0 30px rgba(56, 189, 248, 0.5);" />

# SenseAI `v1.0.0`
### Smart Mood Tracker & Lie Detector
**AI + IoT for Student Well-Being — Real-Time Stress Detection from Face + Pulse**

Developed by **RoyAng (ΛRCHIXROBOTICS)**

[![Release](https://img.shields.io/badge/Release-v1.0.0-00F5A0?style=for-the-badge)](https://github.com/RoyAng2/SenseAI-Showcase/releases/tag/v1.0.0)
[![Presentation PDF](https://img.shields.io/badge/Overview%20PDF-SenseAI__Presentation.pdf-38BDF8?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](SenseAI_Presentation.pdf)
[![Official Website](https://img.shields.io/badge/Website-archixrobotics.com-A855F7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://archixrobotics.com)
[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)

<br/>

<img src="bannerAI.png" alt="SenseAI Banner" width="100%" style="border-radius: 12px;" />

</div>

---

## 📊 Official Project Overview & Demo

📄 **[View / Download Custom Project Overview PDF (`SenseAI_Presentation.pdf`)](SenseAI_Presentation.pdf)**  
🎥 **[Watch Official Project Demo on YouTube](https://youtu.be/tpWXPbilZe4)**  
🌐 **[Explore Further Information at archixrobotics.com](https://archixrobotics.com)**

---

## 📌 What is SenseAI?

**SenseAI (Smart Mood Tracker & Lie Detector)** is a non-invasive **AI + IoT student well-being system** engineered by **RoyAng (ΛRCHIXROBOTICS)**. Powered by a **Raspberry Pi 5**, SenseAI fuses real-time computer vision (**468-point facial landmark tracking**) with biometric photoplethysmography (**BPM heart rate & $\text{SpO}_2$ blood oxygen pulse sensing**) to detect student stress and emotional states in real time.

---

## ⚠️ The Problem We Solve

1. **1 : 30+ Classroom Ratio** — Teachers cannot manually observe every student's emotional well-being at the same time.
2. **Invisible Stress** — Most students experiencing stress or academic burnout stay silent.
3. **Slow Manual Checks** — Traditional surveys and manual check-ins are slow and inconsistent.
   > **Key Impact:** *Late detection means late support.*

---

## 🎯 Project Objectives

- **AI Monitoring** — Build an automated, non-invasive student well-being monitoring system.
- **Dual-Sensor Fusion** — Detect stress accurately by combining facial micro-expressions and pulse telemetry.
- **Real-Time Tracking** — Deliver instant live emotional monitoring (`LOW` / `MOD` / `HIGH` stress levels).
- **Early Intervention** — Alert educators early before student burnout escalates.
- **Healthy Classrooms** — Support student mental wellness and emotional honesty.
- **Practical Edge AI + IoT** — Low-cost, portable, and edge-ready for schools.

---

## 🌍 Aligned with 3 UN Sustainable Development Goals (SDGs)

| UN SDG | Goal | SenseAI Impact |
| :--- | :--- | :--- |
| **SDG 3** | **Good Health & Well-Being** | Early student stress detection and mental health support |
| **SDG 4** | **Quality Education** | Healthier classroom focus and a safer learning environment |
| **SDG 9** | **Industry, Innovation & Infrastructure** | Practical Edge AI + IoT infrastructure built for schools |

---

## 💡 Our Solution & Hardware Overview

SenseAI combines dual biometric sensors with on-device Edge AI to produce an instant stress verdict:

| Stage | Component | Role |
| :--- | :--- | :--- |
| **Input 01: Vision & Emotion** | **Pi Camera Module 3** | Tracks 468-point facial landmarks, micro-expressions, and gaze |
| **Input 02: Biometric Pulse** | **MAX30102 Pulse Sensor** | Measures Heart Rate (**BPM**) and Blood Oxygen (**$\text{SpO}_2$**) |
| **Edge AI Brain** | **Raspberry Pi 5** | Runs the local Python ML model 100% on-device |
| **Output: AI Verdict** | **Live Web Dashboard** | Displays real-time stress level (**LOW** / **MOD** / **HIGH**) & alerts |

### System Workflow
`1. Pi Camera 3 (Face Detection)` $\rightarrow$ `2. MAX30102 (BPM + SpO₂)` $\rightarrow$ `3. On-Device AI Model (Raspberry Pi 5)` $\rightarrow$ `4. Real-Time Wi-Fi Link` $\rightarrow$ `5. Live Educator Dashboard & Alerts`

---

## 🏫 Verified School Impact & Ethics

- **Real Classroom Validation**: Evaluated with **16 verified student & educator telemetry feedback entries** collected at **SMK Dato' Penggawa Timur**.
- **Privacy First**: Designed as a safe, non-invasive support tool for educators under teacher supervision—not a medical diagnostic instrument.

---

## 👨‍💻 Developer

- **RoyAng** — Lead Developer & System Architect (**ΛRCHIXROBOTICS**)

---

## 🌐 Further Information

To view live demonstrations, full platform capabilities, and official inquiries, visit:

👉 **[https://archixrobotics.com](https://archixrobotics.com)**

---

## 📄 Copyright & Intellectual Property Notice

**Copyright © 2026 RoyAng (ΛRCHIXROBOTICS). All Rights Reserved.**

All software, source code, machine learning models, hardware designs, documentation, and visual assets are the exclusive proprietary intellectual property of **RoyAng (ΛRCHIXROBOTICS)**. No part of this repository or project may be copied, reproduced, modified, or redistributed without explicit prior written permission. See the [LICENSE](LICENSE) file for full details.
