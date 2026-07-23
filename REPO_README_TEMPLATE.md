# Unified Repository README Template (`HareoPL` Standard — v2)

> **Purpose:** Single, consistent, reproducible engineering documentation standard across all public repositories under `github.com/HareoPL` (Embedded Firmware/RTOS, Bare-Metal, Hardware/PCB, and PC Diagnostic Tooling).
> **Dual Audience Design:**
> 1. **90-second scan (Senior Engineer / Engineering Manager):** Title → About → Demo & Operation (visual + flow) → Tech Stack → Mermaid Architecture → QA/Tests → Roadmap.
> 2. **Hands-on reproducibility (Engineer cloning the repo):** Explicit Prerequisites + copy-paste Installation, Build, Test & Flash steps so anyone can clone and build from scratch.
> **Language & Visual Policy:** Primary README is always concise technical **English** visible immediately above the fold. Maximum **4–5 functional badges** (no unbacked CI/license badges, no stat widgets). Always dark-mode safe (`mermaid` or `#gh-dark-mode-only` / `#gh-light-mode-only`).

---

## Section Order & Rationale

| # | Section | Goal |
| --- | --- | --- |
| 1 | **Header + Value Prop + Quick Links** | Instant positioning & zero-friction links (Docs, Live Demo, Ecosystem) |
| 2 | **About the Project** | 2–4 crisp sentences: real problem solved, scope, and why it matters |
| 3 | **Demo & Operation** | *Highest visual impact:* hardware/UI photo or `<10 MB` `.mp4` + message/data sequence diagram or bus log |
| 4 | **Technologies & Platform Overview** | Scannable spec table (Target MCU, RTOS/SDK, Protocols, Build System, Verification, Status) |
| 5 | **Key Features** | 5–7 concrete, measurable technical capabilities |
| 6 | **System Architecture & Design Decisions** | Native **Mermaid** layer/boot diagram + **Design Patterns & Trade-offs** table (the senior differentiator) |
| 7 | **Code Quality & Testing (QA)** | Test framework (Unity/FFF or pytest), suite counts, mocking approach, and host test commands |
| 8 | **Installation, Build & Setup** | Explicit **Prerequisites** (exact SDK/toolchain/hardware) + copy-paste **Clone → Configure → Build → Flash/Run** |
| 9 | **Repository Structure** | Clean directory tree with 1-line responsibility per folder |
| 10 | **Hardware Details / Footprint (`<details>`)** | Progressive disclosure for dense reference data (Pinout, Memory Map, Flash/RAM footprint, Lab captures) |
| 11 | **Roadmap** | Completed milestones (`[x]`) + known technical debt / planned improvements (`[ ]`) |
| 12 | **Related Repositories + Security, License & Contact** | Ecosystem navigation, `SECURITY.md`, `LICENSE`, project contact (`plhareo@gmail.com`) |

---

## Master Template (Copy & Adapt per Repository)

````markdown
# <Project Name>

**<One-sentence engineering summary: problem solved, target platform/runtime, and key architectural capability.>**

<!-- Max 4–5 functional badges. Only include CI/License badges when the corresponding files actually exist. -->
[![CI](https://github.com/HareoPL/<REPO>/actions/workflows/ci.yml/badge.svg)](https://github.com/HareoPL/<REPO>/actions/workflows/ci.yml)
![Platform](https://img.shields.io/badge/platform-<STM32%20%7C%20ESP32%20%7C%20Python>-03234B?style=flat)
![Language](https://img.shields.io/badge/language-<Embedded%20C%20%7C%20Python>-00599C?style=flat)
[![Docs](https://img.shields.io/badge/docs-<Doxygen%20%7C%20PDF%20Manual>-0284c7?style=flat)](<DOCS_OR_DEMO_URL>)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat)](LICENSE)

📚 [**Documentation / Manual**](<DOCS_URL>) &nbsp;·&nbsp; 🌐 [**Live Demo / Schematic**](<DEMO_URL>) &nbsp;·&nbsp; 🧩 [**Parent Ecosystem**](https://github.com/HareoPL/<RELATED_REPO>)

---

## About the Project

<2–4 concrete sentences: what engineering problem this repository solves, how it fits into the broader system, and what makes the implementation production-minded (e.g., hardware decoupling, fail-safe recovery, zero-copy memory, oscilloscope-verified power stage).>

---

## Demo & Operation

<!--
  HIGHEST-IMPACT SECTION (Above the Fold):
  - Firmware/Hardware: real assembled PCB photo, oscilloscope/logic-analyzer capture, or 10-sec native GitHub MP4 clip (<10 MB).
  - PC Tooling: annotated GUI screenshot or short MP4 clip showing real UART/CAN-FD traffic.
  - For custom SVG/PNG diagrams, use GitHub theme fragments so dark mode stays readable:
      ![System overview](docs/assets/overview-dark.svg#gh-dark-mode-only)
      ![System overview](docs/assets/overview-light.svg#gh-light-mode-only)
-->

<div align="center">
  <img src="docs/assets/hero.jpg" alt="<Project Name> hardware or interface in action" width="760">
  <p><em>Caption: What is shown, what hardware/bus is active, and what behavior or measurement it proves.</em></p>
</div>

<!-- Optional: include a concise Mermaid sequenceDiagram or short console/bus trace showing real runtime data flow. -->

```mermaid
sequenceDiagram
    autonumber
    participant Actor as Operator / Trigger
    participant NodeA as Controller / Host
    participant NodeB as Target Device

    Actor->>NodeA: Action / Command
    NodeA->>NodeB: Protocol Frame (TLV / ISO-TP / CoAP)
    NodeB-->>NodeA: ACK + Updated State
```

---

## Technologies & Platform Overview

| Attribute | Specification |
| --- | --- |
| **Target / Runtime** | `<e.g., STM32C542RC (Cortex-M33, 144 MHz) / ESP32-C6 (RISC-V) / Python 3.12 + PyQt6>` |
| **OS / Framework** | `<e.g., FreeRTOS (CMSIS-OS2) / ESP-IDF v5.4.1 / Bare-Metal / PySerial>` |
| **Protocols & Buses** | `<e.g., CAN-FD, ISO-TP (ISO 15765-2), OpenThread / CoAP, UART, SPI>` |
| **Build & Toolchain** | `<e.g., CMake + Ninja, arm-none-eabi-gcc, Docker>` |
| **Verification** | `<e.g., Host TDD (Unity + FFF), Hardware-in-the-Loop, Oscilloscope verification>` |
| **Status** | `<Active Development | Release vX.Y.Z | Completed Hardware Reference>` |

---

## Key Features

* **<Feature 1>:** `<Concrete technical capability + measurable benefit (e.g., RAM/Flash/FPS/endurance).>`
* **<Feature 2>:** `<Concrete protocol / driver / hardware offload capability.>`
* **<Feature 3>:** `<Concrete resilience / persistence / recovery mechanism.>`
* **<Feature 4>:** `<Concrete modularity / multi-platform / automation capability.>`
* **<Feature 5>:** `<Concrete diagnostics / tooling / observability capability.>`

---

## System Architecture & Design Decisions

```mermaid
flowchart TB
    subgraph APP["Application / Domain Layer (Hardware-Independent)"]
        Core["Core Logic / State Machine"]
        Proto["Protocol Codec (TLV / ISO-TP / CoAP)"]
    end

    subgraph PORTS["Port Interfaces (Dependency Inversion)"]
        PortBus["Bus Port Interface"]
        PortNvm["NVM / Storage Port"]
    end

    subgraph BSP["BSP / HAL / Drivers"]
        Hal["STM32 HAL / ESP-IDF Drivers"]
        Hw["Target Silicon & Peripherals"]
    end

    Core --> Proto
    Core --> PortBus
    Core --> PortNvm
    PortBus --> Hal
    PortNvm --> Hal
    Hal --> Hw
```

### Design Patterns & Engineering Decisions

| Pattern / Decision | Problem Solved | Trade-off / Rationale |
| --- | --- | --- |
| **Strategy / Port Abstraction (OOP in C)** | Sharing core logic across STM32, ESP32, and x86 host tests without `#ifdef` sprawl. | Small function-pointer indirection (`vtable`); eliminates HAL coupling and enables 100% host TDD. |
| **<e.g., Anti-Brick OTA / Wear-Leveling / ACK Toggle>** | `<Concrete failure mode prevented (power loss mid-flash, Flash wear, unconfirmed command).>` | `<Memory/latency cost accepted and why it pays off.>` |
| **<e.g., Producer-Consumer / Zero-Copy Buffers>** | `<Non-blocking ISR/network callbacks and deterministic RAM usage without heap fragmentation.>` | `<Fixed buffer sizing and explicit mutex/queue boundaries.>` |

---

## Code Quality & Testing (QA)

<!-- For firmware/PC repos: detail test framework, mocking strategy, suite coverage, and exact host-test commands.
     For pure hardware/PCB repos: rename to "Hardware Verification & Lab Testing" (oscilloscope, load tests, isolation checks). -->

* **Framework & Mocking:** `[Unity](https://www.throwtheswitch.org/unity)` + `[FFF (Fake Function Framework)](https://github.com/meekrosoft/fff)` *(or `pytest` for Python tools)* — hardware peripherals and SDK calls are mocked so core logic runs deterministically on an x86 host.
* **Test Coverage:** `<e.g., 5 host test suites (227+ assertions): pairing rules, CoAP observers, TLV codec, thread-safe buffers, device naming.>`
* **Static / Hygiene Checks:** `<e.g., -Wall -Wextra, clean .gitattributes, gitleaks secrets scan.>`

```bash
# Run all host unit tests (no target hardware required)
cmake -DCMAKE_BUILD_TYPE=Debug -S ./tests/unit_test -B ./build/unit_test -G Ninja
cmake --build ./build/unit_test
ctest --test-dir ./build/unit_test --output-on-failure -V
```

---

## Installation, Build & Setup

### Prerequisites

* **Hardware:** `<e.g., Target dev board (NUCLEO-xxx / ESP32-C6), ST-LINK / USB-UART adapter>`
* **Toolchain / SDK:** `<e.g., ESP-IDF v5.4.1 / STM32CubeIDE / GNU Arm Embedded Toolchain / Python 3.12+>`
* **Build Tools:** `<e.g., Git, CMake >= 3.22, Ninja, Docker (optional)>`

### 1. Clone (with Submodules)

```bash
git clone --recursive https://github.com/HareoPL/<REPO>.git
cd <REPO>
```

### 2. Configure Target / Project

```bash
# Exact configuration step (e.g., idf.py set-target / Kconfig / venv / CMake preset)
<CONFIGURE_COMMAND>
```

### 3. Build

```bash
# Exact reproducible build command
<BUILD_COMMAND>
```

### 4. Flash & Run / Monitor

```bash
# Exact flash/launch command
<FLASH_OR_RUN_COMMAND>
```

---

## Repository Structure

```text
<REPO>/
├── app/               # Hardware-independent domain logic & state machines
├── bsp/               # Board Support Package & MCU-specific port implementations
├── tests/             # Host unit tests (Unity / FFF or pytest)
├── docs/              # Architecture notes, schematics, lab captures, manuals
├── .github/workflows/ # Automated CI build & test pipelines
├── CMakeLists.txt     # Build configuration
├── SECURITY.md        # Responsible vulnerability disclosure policy
└── LICENSE            # License text
```

---

<details>
<summary><b>🔬 Hardware Pinout, Memory Footprint & Verification Notes</b></summary>
<br>

### Pinout / Interface Mapping

| Signal | Pin / Header | Peripheral / Role | Notes |
| --- | --- | --- | --- |
| `<SIGNAL_A>` | `<PIN>` | `<PERIPHERAL>` | `<Notes>` |

### Memory Footprint / Lab Measurements

* **Flash:** `<XX KB / YYY KB>`
* **RAM:** `<XX KB / YYY KB>`
* **Lab Evidence:** `<Oscilloscope / logic analyzer / bus-load test results>`

</details>

---

## Roadmap

### Delivered
* [x] `<Completed milestone 1 (e.g., v2.0.0 Zero-Copy + Binary TLV)>`
* [x] `<Completed milestone 2>`

### Planned / Known Technical Debt
* [ ] `<Next planned feature or architectural refactoring 1>`
* [ ] `<Next planned feature or architectural refactoring 2>`
* [ ] `<CI / automation / release optimization item>`

---

## Related Repositories

| Repository | Role | Target / Stack |
| --- | --- | --- |
| [`<repo-1>`](https://github.com/HareoPL/<repo-1>) | `<Short role>` | `<MCU / Stack>` |
| [`<repo-2>`](https://github.com/HareoPL/<repo-2>) | `<Short role>` | `<MCU / Stack>` |

---

## Security, License & Contact

* **Security:** Please report vulnerabilities privately — see [SECURITY.md](SECURITY.md) for disclosure guidelines.
* **License:** Distributed under the **MIT License** — see [LICENSE](LICENSE) for details.
* **Author & Project Contact:** Jan Łukaszewicz · [plhareo@gmail.com](mailto:plhareo@gmail.com) · [GitHub](https://github.com/HareoPL) · [LinkedIn](https://linkedin.com/in/jan-luk) · [hareo.pl](https://hareo.pl/)
````

---

## Variant Adaptation Guide (One Brand Across 3 Project Types)

Keep the **same 12-section rhythm** across all repositories, adapting only the domain-specific internals:

| Repo Type | Applies To | Adapt `Demo & Operation` | Adapt `Code Quality & Testing` | Adapt `Installation, Build & Setup` |
| --- | --- | --- | --- | --- |
| **A. Embedded Firmware / RTOS / Bare-Metal** | `ot_app`, `can_fd_STM32C542RCT6`, `ot_app_stm`, `ot_app_esp`, `ot_app_cp`, `ot_app_br`, `cortex_m4_stm32f411_bm` | Board photo, TouchGFX `.mp4` clip, logic analyzer/CAN trace + sequence diagram | Host Unity/FFF suites, mocking strategy, CTest commands | SDK/toolchain prerequisites → Clone `--recursive` → Configure → Build → Flash/Debug |
| **B. Hardware / Custom PCB** | `ESP-CAN-RF` | Top/bottom assembled PCB photos + oscilloscope ripple/isolation capture | Rename to **`Hardware Verification & Lab Testing`** (oscilloscope load tests, GSM current spikes, 230 V AC isolation) | Rename to **`Design Files & Manufacturing`** (OSHWLab/KiCad links, Gerbers, BOM, layer stackup, assembly notes) |
| **C. PC Diagnostic Tool / DevOps** | `serial_commander`, `AgentPulse` | Annotated GUI screenshot (CAN-FD/UART mode) or 10-sec `.mp4` clip | `pytest` suites, thread-safety / contract verification, lint/quality gates | Python/Docker prerequisites → Clone → `venv` & `pip install` (or Docker) → Launch |

---

## Repository Hygiene Kit (Apply During Every Repo Update)

### 1. `.gitattributes` — Fix GitHub Linguist Language Stats

Vendor SDKs (STM32 HAL, CMSIS, FreeRTOS, TouchGFX, ESP-IDF `managed_components`, PlatformIO libs, generated HTML docs) distort language bars and hide your C/Python code:

```gitattributes
# --- STM32CubeMX / HAL / CMSIS / TouchGFX ---
Drivers/** linguist-vendored
Middlewares/** linguist-vendored
Utilities/** linguist-vendored
STM32_WPAN/** linguist-vendored
TouchGFX/generated/** linguist-generated
*.ioc linguist-generated
*.svd linguist-vendored

# --- ESP-IDF ---
managed_components/** linguist-vendored
sdkconfig linguist-generated

# --- Docs / Generated Assets ---
docs/html/** linguist-documentation
build_docs/** linguist-documentation
PCB_PDF/** linguist-documentation
*.html linguist-documentation
```

### 2. Minimal GitHub Actions CI Starter (`.github/workflows/ci.yml`)

For **Embedded C repos with CMake + Unity/FFF host tests** (`ot_app`, `ot_app_esp`, `can_fd_STM32C542RCT6`):

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  host-unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Install build tools
        run: sudo apt-get update && sudo apt-get install -y cmake ninja-build gcc

      - name: Configure & build host tests
        run: cmake -DCMAKE_BUILD_TYPE=Debug -S ./tests/unit_test -B ./build/unit_test -G Ninja && cmake --build ./build/unit_test

      - name: Run Unity/FFF tests
        run: ctest --test-dir ./build/unit_test --output-on-failure -V
```

For **Python tooling repos** (`serial_commander`, `AgentPulse`):

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  pytest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          pip install pytest
      - name: Run tests
        run: pytest -q
```

### 3. Standard `SECURITY.md` Template (Embedded Security / CRA Mindset)

```markdown
# Security Policy

## Supported Versions

Security fixes are applied to the latest release and the default branch (`main`).

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub Issues.

If you discover a security issue (e.g., buffer overflow, unsafe TLV/CoAP/ISO-TP parsing, bootloader integrity bypass, or accidental credential exposure), report it privately via email:

- **Contact:** plhareo@gmail.com
- **Subject:** `[SECURITY] <Repository Name> - <Short Summary>`

Please include:
1. Affected repository, branch/commit, or release version.
2. Steps to reproduce or a minimal proof-of-concept.
3. Potential impact (e.g., DoS, memory corruption, unauthorized control).

You can expect an acknowledgment within **72 hours** and coordinated disclosure once a fix is ready.
```

### 4. Pre-Release Checklist per Repository

- [ ] **About (Description):** ≤ 120 chars, starts with key technology/domain.
- [ ] **Website (Homepage):** Direct link to live demo, Doxygen docs, PDF manual, or OSHWLab schematics.
- [ ] **Topics:** 5–8 lowercase, hyphenated tags (`stm32`, `embedded-c`, `freertos`, `can-fd`, `unit-testing`, `cmake`).
- [ ] **Social Preview (1280×640 px):** Set in *Settings → General → Social preview* (board photo / GUI screenshot + title).
- [ ] **`LICENSE` + `SECURITY.md`:** Both files present in root and linked properly from `README.md`.
- [ ] **`.gitattributes`:** Excludes vendor HAL/CMSIS/generated files from Linguist.
- [ ] **Secrets scan (`gitleaks`):** Run `gitleaks detect --source .` across full git history before publishing.
- [ ] **Clean default branch:** Point all profile links to default branch (`main`), never temporary `feature/*` branches.
