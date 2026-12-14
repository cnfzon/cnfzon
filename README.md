<!-- ============================== HEADER ============================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,55:0EA5E9,100:22D3EE&height=210&section=header&text=cnfzon&fontSize=70&fontColor=FFFFFF&fontAlignY=34&desc=Computer%20Vision%20%C2%B7%20Edge%20AI%20%C2%B7%20Embedded%20Systems&descSize=17&descAlignY=56&animation=fadeIn" alt="cnfzon" width="100%" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=3200&pause=900&color=0EA5E9&center=true&vCenter=true&width=660&lines=Auditing+false+alarms+in+surveillance+video+AI;Edge+AI+on+Raspberry+Pi%2C+Jetson+and+STM32;Sensor+%E2%86%92+model+%E2%86%92+server+%E2%86%92+dashboard;Incoming+QNAP+intern+%E2%80%94+Jan+2027" alt="typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/chi-ruei-li-185931374"><img src="https://img.shields.io/badge/LinkedIn-cnfzon-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:cnfzon.5@gmail.com"><img src="https://img.shields.io/badge/Email-cnfzon.5%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://sites.google.com/view/cnfzon"><img src="https://img.shields.io/badge/Portfolio-Google%20Sites-34A853?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://leetcode.com/u/cnfzon/"><img src="https://img.shields.io/badge/LeetCode-cnfzon-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-Summer%202027%20internships%20%C2%B7%20CV%20%2F%20Edge%20AI%20%2F%20Embedded-22C55E?style=flat-square" alt="Open to Summer 2027 internships" />
</p>

---

## 👋 About me

```python
class Cnfzon:
    handle    = "cnfzon"
    school    = "B.S. Electronic Engineering @ National Taipei University of Technology, 2024–2028 (expected)"
    research  = ["false-alarm forensics in surveillance video AI",
                 "resource-aware event scheduling on edge devices"]
    building  = ["dorm LINE bot serving ~1,000 residents", "an NES emulator in Rust"]
    next_stop = "Software & firmware test-automation intern @ QNAP, Jan 2027"
    certified = ["Level B Digital Electronics Technician", "Level C Industrial Electronics Technician"]
    motto     = "Turn raw sensor data and raw pixels into decisions you can trust."
```

---

## 🔬 Research

<table>
<tr>
<td width="50%" valign="top">

### 🎥 False-Alarm Forensics in Surveillance Violence Detection
*Undergraduate research · NTUT · manuscript in preparation*

Where does a reported false-positive rate actually come from? I attribute a SlowFast model's false alarms to three sources:

- **Implementation** — an audit of the training/evaluation pipeline for silent defects
- **Label definition** — a pre-registered, blind two-annotator audit of RWF-2000 labels
- **Architecture** — controlled interventions on the model's internal fusion pathways

Validated across RWF-2000, RLVS and SCVD.

`PyTorch` `PySlowFast` `OpenCV` `Linux GPU server`

</td>
<td width="50%" valign="top">

### ⚡ Resource-Aware Event Scheduling on Edge Devices
*Independent study with Prof. Li-Jen Kao · NTUT · ongoing*

A CoDel-inspired scheduler that decides which video events an edge device should process when compute and queue capacity are scarce.

- MobileNetV3 backbone, video events as queued work items
- Benchmarked on Raspberry Pi 4, Raspberry Pi 5 and Jetson AGX Xavier

`Python` `PyTorch` `Raspberry Pi` `Jetson`

### 🌤️ Fisheye All-Sky Camera Calibration
*Summer research intern · National Central University · 2026*

Kannala–Brandt intrinsic calibration with ChArUco boards for a Raspberry Pi camera network used in cloud-base-height estimation; progressive calibration that rejects ill-conditioned frames automatically, bootstrap uncertainty analysis, and a pre-shoot health check.

`OpenCV` `Raspberry Pi` `pytest`

</td>
</tr>
</table>

> Code and results for ongoing research will be released after publication.

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 💧 Water NoLeak
🥈 **2nd Place · 9th Innovation Tech Challenge, IEEE SPS Taipei Chapter (2025)**

Non-invasive pipe-leak detection from IMU vibration. DCT features and a Random Forest run on the MCU; data flows UART → ESP8266 → Firebase into a live dashboard with threshold alerts.

`STM32H5` `Random Forest` `ESP8266` `Firebase`

</td>
<td width="50%" valign="top">

### 🏠 East Campus Dorm Assistant
🟢 **Live · used by ~1,000 residents**

LINE bot for dorm registration, repair requests, FAQs and package tracking, plus a water-heater monitor that OCRs a vendor screen with no API. I built v1 (May 2026) and maintain it as a campus work-study role.

`TypeScript` `Node.js` `LINE API` `Firebase` `Docker` `Cloudflare Tunnel` `OpenCV`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛰️ SRS — Smart Resilience Ops
🏅 **Best Design Award · 2026 TVE Cup Hackathon (技職盃), Northern Region**

Disaster-area resource station: real-time supply dashboard, QR-code dispatch flow and a Three.js ASCII telemetry view.

`Next.js` `Firebase` `Three.js` `Vercel` · [repo](https://github.com/cnfzon/srs)

</td>
<td width="50%" valign="top">

### ♻️ ReBox — Circular Lunchbox Platform
🏁 **National Finalist · 2026 TVE Cup Hackathon (技職盃)**

RFID-tracked reusable lunchboxes with a Web NFC claim flow, role-based access and map integration. I led system architecture, the web stack and all pitches.

`Next.js` `Firebase` `Jetson` `Arduino` `RFID / Web NFC`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📡 AIDAR — Contactless Vital-Sign Radar
🎯 **Finalist · mmWave Radar AI Creative Application Competition**

Non-contact sleep and abnormal vital-sign monitoring from mmWave radar: DCT feature extraction on a Teensy, RF/LSTM models and a Next.js monitoring dashboard.

`mmWave` `Teensy` `LSTM` `Next.js` `Firebase`

</td>
<td width="50%" valign="top">

### 🏎️ DriveSync — Racing Wheel Dashboard
🎮 **Course project · played Forza Horizon 5 with it**

STM32 racing-wheel controller with an encrypted serial protocol, decoded in real time (RPM / gear / speed) into a pygame virtual dashboard.

`STM32` `C` `Python` `pygame`

</td>
</tr>
</table>

---

## 💼 Experience

| When | Role |
|---|---|
| **2027.01 – 2027.06** | Software & Firmware Test Automation Intern (incoming) · **QNAP Systems** |
| **Summer 2026** | Research Intern, fisheye all-sky camera calibration · **National Central University** |
| **2026 – present** | Campus work-study: dorm LINE bot & water-heater monitoring server · **NTUT** |
| **2025.08 – 2026.07** | Vice President · **NTUT Dormitory Committee** |
| **2025 – 2026** | Freelance full-stack developer: teaching website for an NTUT faculty project; full-stack website for a non-profit foundation |
| **2024.09 – 2025.07** | Founding member · **HackIt** student tech community |

---

## 🏆 Honors

- 🥈 **2nd Place** — 9th Innovation Tech Challenge, IEEE Signal Processing Society Taipei Chapter (2025)
- 🏅 **Best Design Award** — 2026 TVE Cup Hackathon (技職盃), Northern Region
- 🏁 **National Finalist** — 2026 TVE Cup Hackathon (技職盃)
- 🎖️ **Judges' Special Award** — 2025 Maker-thon Business Competition, SDGs × Blockchain track (CertVote)

<details>
<summary><b>More competitions (~20 hackathons in total)</b></summary>
<br>

- Finalist — Taipei–New Taipei Coding Festival (雙北程式設計節): Spring 2025, Autumn 2025, 2026
- Finalist — 2025 Bio Open Data Hackathon (生物開放資料數據松)
- Finalist — mmWave Radar AI Creative Application Competition (AIDAR)
- Participant — DevJam TW 2025 (GDG on Campus), Gemini API track
- Also competed in: 2025 FPGA Innovation Contest, Information Application Service Competition, and several city hackathons

</details>

---

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,c,cpp,ts,js,rust&perline=6" alt="Languages" /><br><br>
  <img src="https://skillicons.dev/icons?i=pytorch,opencv,matlab,arduino,raspberrypi,linux&perline=6" alt="AI and embedded" /><br><br>
  <img src="https://skillicons.dev/icons?i=nodejs,nextjs,threejs,firebase,mongodb,tailwind&perline=6" alt="Web" /><br><br>
  <img src="https://skillicons.dev/icons?i=docker,cloudflare,vercel,git,githubactions,bash&perline=6" alt="DevOps" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STM32-CubeIDE-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32" />
  <img src="https://img.shields.io/badge/NVIDIA-Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Jetson" />
  <img src="https://img.shields.io/badge/KiCad-PCB-314CB0?style=flat-square&logo=kicad&logoColor=white" alt="KiCad" />
  <img src="https://img.shields.io/badge/Cadence-Virtuoso-A61E22?style=flat-square" alt="Cadence Virtuoso" />
  <img src="https://img.shields.io/badge/Synopsys-DFT%20%2F%20TetraMAX-5A2D82?style=flat-square" alt="Synopsys DFT" />
  <img src="https://img.shields.io/badge/I2C%20%C2%B7%20UART-sensors-64748B?style=flat-square" alt="I2C UART" />
</p>

---

## 📈 GitHub Activity

<!-- streak.svg and snake*.svg are generated daily by .github/workflows/profile-assets.yml into the "output" branch -->
<p align="center">
  <img src="https://raw.githubusercontent.com/cnfzon/cnfzon/output/streak.svg" alt="GitHub contribution streak" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cnfzon/cnfzon/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cnfzon/cnfzon/output/snake.svg" />
    <img src="https://raw.githubusercontent.com/cnfzon/cnfzon/output/snake.svg" alt="Contribution snake" />
  </picture>
</p>

<!-- ============================== FOOTER ============================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:22D3EE,45:0EA5E9,100:0F172A&height=110&section=footer" alt="" width="100%" />
</p>
