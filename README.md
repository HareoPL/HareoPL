<div align="center">

<!-- Push both README.md and the assets/ directory to github.com/HareoPL/HareoPL. -->
<a href="https://linkedin.com/in/jan-luk">
  <img src="assets/header-banner.svg" alt="Jan Łukaszewicz — Embedded C Engineer, Hardware Bring-up, Diagnostics &amp; Embedded Security (CRA)" width="100%">
</a>

<br>

📍 Warsaw, PL *(Hybrid / Remote)* &nbsp;·&nbsp; 📧 [**jlukjob@gmail.com**](mailto:jlukjob@gmail.com) &nbsp;·&nbsp; 🔗 [**LinkedIn**](https://linkedin.com/in/jan-luk) &nbsp;·&nbsp; 🌐 [**MQTT Explorer**](http://hareo.pl/p/mqtt_analyzer.html) &nbsp;·&nbsp; 📚 [**Doxygen Docs**](https://hareo.pl/otapp/)

</div>

---

I bridge the gap between **schematics, oscilloscopes, and production Embedded C firmware**. Combining **15+ years of component-level electronics diagnostics** with R&D firmware engineering (STM32, ESP32, FreeRTOS/ThreadX), I build hardware-decoupled RTOS systems, host-tested with Unity/FFF and backed by Docker/CMake toolchains.

> *"I don't stop at the compiler — if a bus misbehaves, I grab the oscilloscope; if a driver is flaky, I prove the fix in host tests."*

---

## Verify in 60 Seconds — Pick Your Track

| What are you evaluating? | Best Starting Point |
| --- | --- |
| **Firmware Architecture & Host Unit Tests** | [**`ot_app`** — OOP in C, Zero-Copy TLV & 227+ Unity/FFF host tests →](https://github.com/HareoPL/ot_app) |
| **Industrial CAN-FD & OTA Resilience** | [**`can_fd_STM32C542RCT6`** — Dual CAN-FD + ISO-TP Anti-Brick bootloader →](https://github.com/HareoPL/can_fd_STM32C542RCT6) |
| **Hardware Bring-up & Custom PCB** | [**`ESP-CAN-RF`** — Hand-assembled 2-layer PCB, GSM power rail & 230 V SSR →](https://github.com/HareoPL/ESP-CAN-RF) |
| **R&D Bench Tooling & Automation** | [**`serial_commander`** — Multi-threaded PyQt6 CAN-FD/UART suite + PDF manual →](https://github.com/HareoPL/serial_commander) |
| **Zero-Friction Demo (No Board Required)** | [**Live MQTT 3.1.1 Bit-Level Frame Explorer** (runs in browser) →](http://hareo.pl/p/mqtt_analyzer.html) |

---

## Featured Engineering Work

### 1. [OpenThread IoT Ecosystem (`ot_app`) →](https://github.com/HareoPL/ot_app)

* **The Challenge:** Running identical C firmware across **ESP32-C6 (RISC-V)**, **STM32WBA65 (Cortex-M33)**, and a **128 KB Flash STM32H750** driving a 1024×600 TouchGFX HMI — without `#ifdef` sprawl or factory SDK hangs.
* **What's Inside:** Zero-copy buffers (RAM cut from 8 KB to **< 5 KB**), binary TLV CoAP Observe, **227+ Unity/FFF host tests**, custom 4× STM32 Flash wear-leveling, and a FreeRTOS-debounced HW RNG Clock-Error fix.
* **Stack:** `Embedded C (OOP)` `FreeRTOS` `OpenThread` `CoAP` `TouchGFX` `Unity/FFF` `CMake`
* **Links:** [**Core & Tests →**](https://github.com/HareoPL/ot_app) · [**Doxygen API →**](https://hareo.pl/otapp/) · [**Live MQTT Explorer →**](http://hareo.pl/p/mqtt_analyzer.html)
* **Hardware Ports:** [`ot_app_esp`](https://github.com/HareoPL/ot_app_esp) (ESP32-C6 RMT) · [`ot_app_stm`](https://github.com/HareoPL/ot_app_stm) (STM32WBA65 NVM/RNG) · [`ot_app_cp`](https://github.com/HareoPL/ot_app_cp) (STM32H750 QSPI XIP HMI) · [`ot_app_br`](https://github.com/HareoPL/ot_app_br) (Border Router)

<div align="center">
  <a href="https://github.com/HareoPL/ot_app">
    <img src="assets/otapp-preview-dark.svg" alt="OTApp v2.0 Multi-MCU OpenThread Architecture" width="100%">
  </a>
</div>

---

### 2. [Dual CAN-FD & ISO-TP OTA Bootloader (`can_fd_STM32C542RCT6`) →](https://github.com/HareoPL/can_fd_STM32C542RCT6)

* **The Challenge:** Guaranteeing industrial telematics units never brick on power loss mid-update over CAN-FD — while emulating dual buses up to **8 Mbps BRS** (`16/16 PASS`, 0 protocol errors) for production bring-up.
* **What's Inside:** Hardware-decoupled FreeRTOS firmware on **STM32C542RC (Cortex-M33, 144 MHz)**, **ISO 15765-2 (ISO-TP)** bare-metal bootloader (`< 2 ms` Fast-Boot) with Deferred Vector Commit, silent *Anti-Brick* crash-loop recovery (`SHARED_RAM` CRC32), remote bootloader self-update, built-in **PyQt6 CAN OTA Studio**, and reproducible **Docker + CMake/Ninja** builds.
* **Stack:** `Embedded C` `STM32C542` `FreeRTOS` `CAN-FD 8 Mbps` `ISO-TP` `Docker` `CMake`
* **Links:** [**CAN-FD & Bootloader →**](https://github.com/HareoPL/can_fd_STM32C542RCT6) · [**CAN-FD 8 Mbps Test Report →**](https://github.com/HareoPL/can_fd_STM32C542RCT6/blob/main/docs/can_bus/can_fd_test_report_can2.md) · [**PC Bridge Tool →**](https://github.com/HareoPL/serial_commander)

<div align="center">
  <a href="https://github.com/HareoPL/can_fd_STM32C542RCT6">
    <img src="assets/canfd-preview-dark.svg" alt="Dual CAN-FD STM32C542 and ISO-TP Anti-Brick Bootloader Architecture" width="100%">
  </a>
</div>

---

### 3. [ESP32 CAN & RF Custom Hardware (`ESP-CAN-RF`) →](https://github.com/HareoPL/ESP-CAN-RF)

* **The Challenge:** Designing a 2-layer PCB ecosystem (`Rev v5.2.2`, 216 SMT placements) that survives **2 A SIM800L GSM current bursts** without MCU brown-out and safely switches **230 V AC** with zero leakage.
* **What's Inside:** Full schematics, PCB layout, Gerbers, BOM/CPL, and hand-assembled SMD prototypes — featuring a dedicated **4.128 V GSM buck rail (`TPS5410DR`)**, dual-MOSFET 230 V AC SSR driven by photovoltaic **VOM1271T**, and oscilloscope-verified **25 kHz TLP250** galvanically isolated PWM channels.
* **Stack:** `EasyEDA PCB v5.2.2` `ESP32` `CAN-BUS` `SIM800L GSM` `VOM1271T / TLP250` `Oscilloscope`
* **Links:** [**Hardware Docs, Schematics & Gerbers →**](https://github.com/HareoPL/ESP-CAN-RF) · [**Interactive PCB (OSHWLab) →**](https://oshwlab.com/JLUK/esp32_can_nrf_copy)

<div align="center">
  <a href="https://github.com/HareoPL/ESP-CAN-RF">
    <img src="https://raw.githubusercontent.com/HareoPL/ESP-CAN-RF/master/IMG/all_modules.jpg" alt="Complete hand-assembled ESP-CAN-RF custom PCB hardware ecosystem" width="92%">
  </a>
</div>

---

### 4. [Serial Commander (`serial_commander`) →](https://github.com/HareoPL/serial_commander)

* **The Challenge:** Generic serial terminals slow down hardware bring-up when testing multi-board setups, binary TLV/CAN-FD frames, and repetitive regression sequences.
* **What's Inside:** Multi-threaded **Python / PyQt6** diagnostic suite (`v1.10.0`) with independent COM/CAN tabs, split view, Live Watch (`Δ ms`), native **CAN FD + `ot_app_msg_tlv`** visual builder, **UART → CAN Bridge**, **7 action button modes** (including ACK-verified toggles, `Query` timeouts & rolling `{CNT}` triggers), regex/fnmatch RX filters, and HTML/Markdown report export.
* **Stack:** `Python` `PyQt6` `PySerial` `python-can` `CAN-FD / TLV` `JSON Presets`
* **Links:** [**Source & Headless Tests →**](https://github.com/HareoPL/serial_commander) · [**User Manual (PDF) →**](https://github.com/HareoPL/serial_commander/blob/main/build_docs/Serial_Commander_Instrukcja.pdf)

<div align="center">
  <a href="https://github.com/HareoPL/serial_commander">
    <img src="https://raw.githubusercontent.com/HareoPL/serial_commander/main/build_docs/zrzut_can_fd_tlv.png" alt="Serial Commander PyQt6 CAN-FD and binary TLV diagnostic interface" width="88%">
  </a>
</div>

> **R&D DevOps Tooling:** I also build [**AgentPulse**](https://github.com/HareoPL/AgentPulse) — a zero-external-dependency Python & Docker Linux appliance orchestrating Git-fenced AI-agent workflows, `pre-commit`/`commit-msg`/`pre-push` quality gates, SQLite WAL state tracking, and an `xterm.js` Web PTY grid.

---

## Core Technical Stack & Evidence Map

| Domain | Technologies & Practices | Verified In |
| --- | --- | --- |
| **MCU & RTOS** | Embedded C (Bare-Metal, HAL/LL, OOP in C), STM32 (Cortex-M4/M7/M33), ESP32 (RISC-V / Xtensa), FreeRTOS, ESP-IDF, Azure RTOS (ThreadX), TouchGFX, Linker Scripts, Fail-Safe NVM / SPI Flash | [`ot_app`](https://github.com/HareoPL/ot_app), [`ot_app_stm`](https://github.com/HareoPL/ot_app_stm), [`ot_app_cp`](https://github.com/HareoPL/ot_app_cp), [`can_fd_STM32C542RCT6`](https://github.com/HareoPL/can_fd_STM32C542RCT6) |
| **Protocols & Buses** | CAN / CAN-FD, ISO-TP (ISO 15765-2), OpenThread (Mesh / IPv6), CoAP, MQTT 3.1.1, RS-485, Modbus-RTU, UART, SPI, I2C / SMBus, 1-Wire | [`can_fd_STM32C542RCT6`](https://github.com/HareoPL/can_fd_STM32C542RCT6), [`ot_app`](https://github.com/HareoPL/ot_app), [MQTT Explorer](http://hareo.pl/p/mqtt_analyzer.html) |
| **Quality, Build & PC Tools** | Host Unit Testing (Unity & FFF), CMake, Ninja, GNU Arm Embedded (`arm-none-eabi-gcc`), Docker, Git Hooks, GDB / OpenOCD / JTAG / SWD. | [`ot_app`](https://github.com/HareoPL/ot_app), [`serial_commander`](https://github.com/HareoPL/serial_commander), [`AgentPulse`](https://github.com/HareoPL/AgentPulse) |
| **Hardware & Lab** | Hardware Bring-up, Schematic Analysis & Reverse Engineering, PCB Design (KiCad 10, EasyEDA), Power Stages (DC-DC, GSM peak loads), Galvanic Isolation, Oscilloscope & Logic Analyzer, BGA / SMD / THT Rework, BIOS / KBC / EC Programming | [`ESP-CAN-RF`](https://github.com/HareoPL/ESP-CAN-RF), [`ot_app_cp`](https://github.com/HareoPL/ot_app_cp) |

---

## Currently Focused On & Home Lab

* **Industrial Firmware & Bootloader Security:** Hardening Dual CAN-FD / ISO-TP OTA workflows with fail-safe NVM, cryptographic image signing (ECDSA/Ed25519 + TrustZone), and Anti-Brick recovery on Cortex-M33.
* **EU Cyber Resilience Act (CRA) & Embedded Security:** Applying Security-by-Design, responsible disclosure (`SECURITY.md`), and secrets hygiene across open-source firmware.
* **BSc in Computer Science (Cybersecurity):** Uniwersytet Vizja in Warsaw — deepening low-level systems security, secure boot, and hardware-assisted protection *(2025 – 2028, in progress)*.
* **Home Lab Bench:** Oscilloscope, logic analyzer, programmable lab PSU, signal generator, JTAG/SWD debug probes, and full SMD/BGA rework station.

<details>
<summary><b>📚 Click to expand — Experience Snapshot & Selected Technical Training (5 programs)</b></summary>
<br>

* **Experience:** R&D Embedded C Engineer (STM32, FreeRTOS/ThreadX, CAN-FD OTA bootloader, hardware bring-up) backed by **15+ years** of component-level electronics diagnostics, multi-phase DC-DC repair, reverse engineering, and BIOS/KBC/EC programming.
* **Selected Technical Training:**
  * *STMicroelectronics / Masters:* Cyber Resilience Act (CRA) & Embedded Security *(in progress)*
  * *InterTechAcademy:* ARM Cortex-M & RTOS *(in progress)*; Electronic Circuit & PCB Design
  * *ucgosu.pl:* TDD in Embedded Systems (Unity/FFF) & Git; Advanced C & Linker Scripts
  * *msalamon.pl:* STM32 Register-Level Programming, FreeRTOS & Embedded C
  * *kursyautomotive.pl:* CAN Bus Protocol & Diagnostics

</details>

---

## Let's Connect

Open to **Embedded Software Engineer**, **Firmware R&D**, and **Hardware Bring-up** opportunities *(Warsaw / Hybrid / Remote)*.

* **Email (Recruitment):** [jlukjob@gmail.com](mailto:jlukjob@gmail.com)
* **Email (Projects & Open-Source):** [plhareo@gmail.com](mailto:plhareo@gmail.com)
* **LinkedIn:** [linkedin.com/in/jan-luk](https://linkedin.com/in/jan-luk)
* **Technical Docs & Live Tools:** [hareo.pl/otapp](https://hareo.pl/otapp/) · [MQTT 3.1.1 Frame Explorer](http://hareo.pl/p/mqtt_analyzer.html)
