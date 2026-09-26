<div align="center">

# Hi 👋 I'm cnfzon

**Computer Vision × Edge AI × Embedded Systems**
B.S. Electronic Engineering, National Taipei University of Technology (NTUT), 2024 – 2028 (expected)

</div>

---

## About
- 🔬 Undergraduate researcher working on **reliability of video-based violence detection** for surveillance: where false alarms come from, and how training/evaluation pipelines affect them.
- 🌤️ Summer 2026 research intern at **National Central University**: fisheye all-sky camera calibration for cloud-base height estimation.
- 🛠️ I like building the whole chain: sensor → on-device model → server → dashboard.
- 📜 Certified: 乙級數位電子技術士 (Level B Digital Electronics Technician), 丙級工業電子技術士.
- 🔎 Open to **CV / Edge AI internships** — Winter 2027 and Summer 2027 (full-time).

---

## Focus
- **Computer Vision** — video action recognition, surveillance analytics, camera calibration (OpenCV, PyTorch)
- **Edge AI / On-Chip ML** — feature engineering (DCT, statistical features), Random Forest and lightweight models on memory-constrained MCUs
- **Embedded Systems / IoT** — STM32 (CubeIDE), I2C / UART, IMU and mmWave sensor integration, Raspberry Pi, Jetson
- **System Integration** — Next.js, Node.js, Firebase / MongoDB, Docker, Linux servers

---

## Research (ongoing — code and results will be released after publication)

### False-Alarm Analysis in Surveillance Violence Detection
- Auditing the training and evaluation pipeline of a SlowFast video model to trace where false positives come from
- Cross-dataset validation and a blind, two-annotator labeling study on label-definition ambiguity
- **Tech**: Python · PyTorch · PySlowFast · OpenCV · Linux GPU server

### Fisheye All-Sky Camera Calibration (NCU summer research)
- Fisheye intrinsic calibration (Kannala–Brandt model, ChArUco boards) for a Raspberry Pi camera network
- Progressive calibration to reject bad frames automatically; uncertainty analysis of cloud-height estimates
- **Tech**: Python · OpenCV · Raspberry Pi · pytest

---

## Featured Projects

### Water NoLeak — Non-Invasive Smart Leak Detection
🥈 **2nd Place, 2025 9th Innovation Tech Challenge, IEEE Signal Processing Society Taipei Chapter**
- **Overview**: Detects pipe leakage from IMU vibration signals with on-device feature extraction and ML inference
- **Tech**: STM32H5 · DCT / PCA-like Features · Random Forest · ESP8266 · Firebase
- **Highlights**:
  - Real-time feature computation and inference on the MCU
  - UART → ESP8266 → cloud data flow
  - Live monitoring dashboard with threshold-based leak alerts

---

### AIDAR — Abnormal Incident Detection & Alerting Radar
- **Overview**: Detects fighting events in surveillance footage using feature engineering and CNN-based temporal models
- **Tech**: Feature Extraction · CNN / LSTM · Edge Pipeline · Next.js · MongoDB
- **Highlights**:
  - Event segmentation and naming scheme
  - Media / Events / Analysis dashboard
  - Edge inference integrated with the full system

---

### ReBox — Circular Lunchbox Platform
🏁 **National Finalist, 2026 技職盃**
- **Overview**: RFID-tracked reusable lunchboxes with a Web NFC claim flow
- **Tech**: Next.js · Firebase · Jetson · Arduino · RFID / Web NFC

---

### DriveSync — Racing Wheel Virtual Dashboard
- **Overview**: Parses real-time serial data (RPM / Gear / Speed) from an STM32 racing controller into a virtual dashboard
- **Tech**: Python · pygame · Custom Serial Protocol
- **Highlights**:
  - Data decoding and synchronization
  - Real-time display and UI design
  - Debugging and test tooling

---

## Languages & Tools

<p align="left">
  <img src="https://skillicons.dev/icons?i=python,c,cpp,ts,js,rust" />
</p>
<p align="left">
  <img src="https://skillicons.dev/icons?i=pytorch,opencv,matlab" />
</p>
<p align="left">
  <img src="https://skillicons.dev/icons?i=arduino,raspberrypi,linux,docker" />
</p>
<p align="left">
  <img src="https://skillicons.dev/icons?i=nodejs,nextjs,firebase,mongodb,tailwind" />
</p>
<p align="left">
  <img src="https://skillicons.dev/icons?i=git,bash,postman" />
</p>

---

## 📫 Contact & Links
- 📧 Email: cnfzon.5@gmail.com
- 🌐 Portfolio: https://sites.google.com/view/cnfzon
- 🔗 LinkedIn: https://www.linkedin.com/in/li-chi-185931374/
- 🧠 LeetCode: cnfzon

---

> I enjoy turning raw sensor data — and raw pixels — into decisions you can trust.