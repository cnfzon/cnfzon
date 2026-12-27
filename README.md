<!-- ============================== HEADER ============================== -->
<p align="center">
  <img src="assets/header.svg" alt="cnfzon" width="100%" />
</p>

<p align="center">
  <img src="assets/typing.svg" alt="typing intro" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/chi-ruei-li-185931374"><img src="assets/badges/linkedin.svg" alt="LinkedIn" /></a>
  <a href="mailto:cnfzon.5@gmail.com"><img src="assets/badges/email.svg" alt="Email" /></a>
  <a href="https://sites.google.com/view/cnfzon"><img src="assets/badges/portfolio.svg" alt="Portfolio" /></a>
  <a href="https://leetcode.com/u/cnfzon/"><img src="assets/badges/leetcode.svg" alt="LeetCode" /></a>
</p>

<p align="center">
  <img src="assets/badges/open-to.svg" alt="Open to Summer 2027 internships" />
</p>

---

## 👋 About me

```python
class Cnfzon:
    handle      = "cnfzon"
    school      = "B.S. Electronic Engineering @ Taipei Tech (NTUT), 2024–2028 (expected)"
    research    = ["false-alarm forensics in surveillance video AI",
                   "resource-aware event scheduling on edge devices"]
    open_source = {"contributed_to": ["Tera Term", "FPGATwin"],
                   "maintains":      ["fsm_editor", "nes-netplay", "mirrorbridge"]}
    in_progress = ["a robot planner on a local language model",
                   "a bird-deterrent patrol robot for solar farms"]
    running     = "a dorm LINE bot used by ~1,000 residents, plus a live hot-water dashboard"
    next_stop   = "Software & firmware test-automation intern @ QNAP, from Jan 2027"
    certified   = ["Level B Digital Electronics Technician",
                   "Level C Industrial Electronics Technician"]
    motto       = "Turn raw sensor data and raw pixels into decisions you can trust."
```

---

## 🌱 Open Source

### Contributions to other projects

| Project | What I changed | Status |
|---|---|---|
| [**Tera Term**](https://github.com/TeraTermProject/teraterm)<br>Windows terminal, C | Fixed two mismatched keys in the Japanese and Italian language files, so the existing translations are actually shown ([#1723](https://github.com/TeraTermProject/teraterm/pull/1723)) | ✅&nbsp;Merged |
| **Tera Term** | SSH key generator: users can now answer *No* when asked to confirm an empty passphrase ([#1724](https://github.com/TeraTermProject/teraterm/pull/1724)) | ✅&nbsp;Merged |
| **Tera Term** | Corrected the row reported by UTF-8 mouse tracking (mode 1005) on tall windows ([#1725](https://github.com/TeraTermProject/teraterm/pull/1725)) | ✅&nbsp;Merged |
| [**FPGATwin**](https://github.com/min4604/FPGATwin)<br>Virtual FPGA board, Python | Picks the top module by matching ports against the pin constraints, so a testbench in the same folder is no longer built as the design; with regression tests ([#7](https://github.com/min4604/FPGATwin/pull/7)) | ✅&nbsp;Merged |

### Projects I maintain

<table>
<tr>
<td width="50%" valign="top">

### 🧩 [FSM Block Editor](https://github.com/cnfzon/fsm_editor)
[![License](assets/badges/license-mit.svg)](https://github.com/cnfzon/fsm_editor/blob/main/LICENSE) [![Try it online](assets/badges/try-online.svg)](https://cnfzon.github.io/fsm_editor/)

<a href="https://cnfzon.github.io/fsm_editor/"><img src="https://raw.githubusercontent.com/cnfzon/fsm_editor/main/docs/images/simulator.png" alt="FSM Block Editor simulating a code lock: state diagram, waveforms and a virtual board" width="100%" /></a>

Draw a state diagram in the browser and get synthesizable Verilog for the Xilinx SP601 board. Includes a simulator with waveforms, VCD export and self-checking testbenches.

`JavaScript` `Verilog` `Icarus Verilog` `GitHub Actions`

</td>
<td width="50%" valign="top">

### 🕹️ [nes-netplay](https://github.com/cnfzon/nes_emulato)
[![License](assets/badges/license-mit.svg)](https://github.com/cnfzon/nes_emulato/blob/main/LICENSE) [![CI](https://github.com/cnfzon/nes_emulato/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/cnfzon/nes_emulato/actions/workflows/ci.yml) ![Rust](assets/badges/rust.svg)

A NES emulator I wrote on my own in Rust: CPU, PPU and five-channel APU with a deterministic core, replay recording, and two-player UDP netplay in lockstep or rollback mode.

Passes nestest and blargg's APU test ROMs. In a simulated network with 10% packet loss and 100 ms one-way delay, rollback averages 59.7 FPS against 23.8 for lockstep.

CI runs formatting, Clippy and tests on Linux and Windows.

`Rust` `egui` `cpal` `UDP` `GitHub Actions`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 📱 [MirrorBridge](https://github.com/cnfzon/mirrorbridge)
[![License](assets/badges/license-mit.svg)](https://github.com/cnfzon/mirrorbridge/blob/main/LICENSE) [![CI](https://github.com/cnfzon/mirrorbridge/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/cnfzon/mirrorbridge/actions/workflows/ci.yml) ![Status](assets/badges/early-stage.svg)

Wireless iPhone mirroring and control for Windows, designed as pluggable streaming and input backends.

**Where it stands:** the specification, architecture decisions, coordinate mapping, control contracts and session logic are in place and tested against a mock. It cannot mirror or control a phone yet.

`Rust` `Property-based tests` `GitHub Actions`

</td>
</tr>
</table>

---

## 🔬 Research

<table>
<tr>
<td width="50%" valign="top">

### 🎥 False-Alarm Forensics in Surveillance Violence Detection
*Undergraduate research with Prof. Lih-Jen Kau · NTUT · manuscript in preparation*

Where does a reported false-positive rate actually come from? I trace a SlowFast model's false alarms through three stages:

- **Implementation** — an audit of the training and evaluation pipeline for silent defects
- **Label definition** — a pre-registered, blind two-annotator audit of RWF-2000 labels
- **Model internals** — controlled interventions on the connections between its two pathways

Cross-dataset checks on RLVS and SCVD.

`PyTorch` `PySlowFast` `OpenCV` `Linux GPU server`

</td>
<td width="50%" valign="top">

### ⚡ Resource-Aware Event Scheduling on Edge Devices
*Independent study with Prof. Lih-Jen Kau · NTUT · ongoing*

A CoDel-inspired scheduler that decides which video events an edge device should process when compute and queue capacity are scarce.

- MobileNetV3 backbone, video events as queued work items
- Experiments run on Raspberry Pi 4; cross-platform validation on Raspberry Pi 5 and Jetson AGX Xavier comes next

`Python` `MobileNetV3` `Raspberry Pi`

### 🌤️ Fisheye All-Sky Camera Calibration
*Summer research intern · National Central University · 2026*

Kannala–Brandt intrinsic calibration with ChArUco boards for a Raspberry Pi camera network used in cloud-base-height estimation; progressive calibration that rejects ill-conditioned frames automatically, bootstrap uncertainty analysis, and a pre-shoot health check.

`OpenCV` `Raspberry Pi` `pytest`

</td>
</tr>
</table>

> Code and results for ongoing research will be released after publication.

---

## 🛠️ In Progress

*Private repositories for now.*

<table>
<tr>
<td width="50%" valign="top">

### 🤖 State-Aware Robot Agent
*Edge AI · robotics*

A robot task planner built on a small language model, designed to run on the robot itself without the cloud. It plans from the robot's current state, such as location and battery, and a scheduler switches to lighter models when resources run low.

**Now:** model distillation, quantization and scheduling experiments on a PC. The target board, a Jetson Orin NX, comes next.

`Qwen3` `LoRA distillation` `INT4 quantization` `SegFormer` `TensorRT`

</td>
<td width="50%" valign="top">

### ☀️ PV Patrol
*For an inter-university engineering capstone competition*

On-board software for a patrol robot that keeps birds off solar farms: bird tracking, aiming, safety interlocks and mission logic. A local language model turns plain-language instructions into patrol tasks and has no access to the actuators.

**Now:** tested in simulated scenarios. Real cameras, the trained models and the vehicle come next.

`Python` `Object tracking` `Safety interlocks` `Qwen3`

</td>
</tr>
</table>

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

LINE bot for dorm registration, repair requests, FAQs and package tracking. A monitor reads the water-heater vendor's screen, which has no API, and feeds a public dashboard with live temperatures and trends. I built v1 (May 2026) and maintain the system as a campus work-study role.

`TypeScript` `Node.js` `LINE API` `Firebase` `Docker` `OpenCV` · [live dashboard](https://cnfzon.github.io/dorm-hotwater/) · [dashboard repo](https://github.com/cnfzon/dorm-hotwater)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛰️ SRS — Reusable Container Station
🏅 **Best Design Award · 2026 TVE Cup Hackathon (技職盃), Northern Region**

A smart pickup station for reusable containers: real-time inventory, station map, QR-code reservations and a remote-control page for a gripper robot with live video. I built the web stack in a three-person team.

**Where it stands:** `main` is the hackathon prototype. A reworked version, with stock-safe reservations, QR redemption and operator-only robot control, is in testing and has not run on the physical robot yet.

`Next.js` `Firebase` `WebRTC` `Leaflet` `Three.js` · [repo](https://github.com/cnfzon/srs)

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
🎯 **Advanced to the finals · mmWave Radar AI Creative Application Competition**

Non-contact sleep and abnormal vital-sign monitoring from mmWave radar: DCT feature extraction on a Teensy, RF/LSTM models and a Next.js monitoring dashboard.

`mmWave` `Teensy` `LSTM` `Next.js` `Firebase`

</td>
<td width="50%" valign="top">

### 🏎️ DriveSync — Racing Wheel Dashboard
🎮 **Four-person course project · played Forza Horizon 5 with it**

STM32 racing-wheel controller with a custom UART protocol, a pygame dashboard and virtual Xbox controller output.

`STM32` `C` `Python` `pygame` · [repo](https://github.com/cnfzon/drivesync)

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br>

- **[CertVote](https://github.com/yorukot/cert-vote)** — blockchain anonymous voting (team repo). I worked on the blockchain design and the pitch.
- **[LexLoop](https://github.com/Nat1anWasTaken/google-devjam)** — Gemini-powered language-learning app from DevJam TW 2025 (team repo).

</details>

---

## 💼 Experience

| When | Role |
|---|---|
| **2027.01 – 2027.06** | Software & Firmware Test Automation Intern · **QNAP Systems** |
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
<summary><b>More competitions (~20 in total)</b></summary>
<br>

- Upcoming — EBiM-SN 2027, Embodied Bimanual Manipulation Robot Competition
- Upcoming — Northern Taiwan inter-university engineering capstone competition (北區專題製作競賽), PV Patrol
- Finalist — Taipei–New Taipei Coding Festival (雙北程式設計節): Spring 2025, Autumn 2025, 2026
- Finalist — 2025 Bio Open Data Hackathon (生物開放資料數據松)
- Finals (withdrew before the final round) — mmWave Radar AI Creative Application Competition (AIDAR)
- Participant — DevJam TW 2025 (GDG on Campus), Gemini API track (LexLoop)
- Also competed in: 2025 FPGA Innovation Contest, Information Application Service Competition, and several city hackathons

</details>

---

## 🧰 Tech Stack

<p align="center">
  <img src="assets/skills-languages.svg" alt="Python, C, C++, TypeScript, JavaScript, Rust" /><br><br>
  <img src="assets/skills-ai-embedded.svg" alt="PyTorch, OpenCV, MATLAB, Arduino, Raspberry Pi, Linux" /><br><br>
  <img src="assets/skills-web.svg" alt="Node.js, Next.js, Three.js, Firebase, MongoDB, Tailwind CSS" /><br><br>
  <img src="assets/skills-devops.svg" alt="Docker, Cloudflare, Vercel, Git, GitHub Actions, Bash" />
</p>

<p align="center">
  <img src="assets/badges/stm32.svg" alt="STM32" />
  <img src="assets/badges/jetson.svg" alt="Jetson" />
  <img src="assets/badges/verilog.svg" alt="Verilog on Xilinx SP601" />
  <img src="assets/badges/kicad.svg" alt="KiCad" />
  <img src="assets/badges/cadence.svg" alt="Cadence Virtuoso" />
  <img src="assets/badges/synopsys.svg" alt="Synopsys DFT" />
  <img src="assets/badges/sensors.svg" alt="I2C UART" />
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
  <img src="assets/footer.svg" alt="" width="100%" />
</p>
