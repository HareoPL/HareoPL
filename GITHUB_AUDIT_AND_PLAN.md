# Audyt GitHub (`HareoPL`) i Plan Iteracyjnego Wdrożenia

Data audytu: **2026-12-09** · Źródła: `https://github.com/HareoPL` (12 publicznych repozytoriów), `../monthly_report/cv/cv_PL_v6.1_embedded.html`, `hareo.pl`.

---

## 1. Krytyczne znaleziska (do naprawienia przed publikacją wizytówki)

1. **LINK 404 w CV i planowanej wizytówce — `can_fd_STM32C542RCT6`:** Repozytorium `https://github.com/HareoPL/can_fd_STM32C542RCT6` jest podlinkowane w Twoim najnowszym CV (`cv_PL_v6.1_embedded.html`), ale obecnie zwraca **404** (jest prywatne albo jeszcze nie wypchnięte).
   - **Akcja:** Przed wypchnięciem nowego `HareoPL/README.md` (i przed wysyłką CV!) upublicznij repozytorium (po audycie `gitleaks` i weryfikacji, że nie zawiera własnościowego kodu firmowego) ALBO czasowo usuń link z README.
2. **Pusty Sidebar profilu GitHub:** `bio`, `location`, `email` i `hireable` są obecnie puste. Rekruterzy i Engineering Managerowie widzą pustą lewą kolumnę.
3. **5 z 6 obecnych przypięć zajmuje jedna rodzina (`ot_app*`):** Obecnie przypięte: `ot_app`, `ot_app_stm`, `ot_app_esp`, `ot_app_cp`, `ot_app_br`, `ESP-CAN-RF`. Brakuje **`serial_commander`** (narzędzia PC PyQt6!) oraz **`can_fd_STM32C542RCT6`**.
4. **Systemowe braki higieny w repozytoriach:**
   - **CI/CD:** `0/12` repozytoriów ma GitHub Actions (mimo że `ot_app`, `ot_app_esp` i `serial_commander` już mają katalogi `tests/`!).
   - **Licencja:** tylko `1/12` (`ot_app`) ma plik `LICENSE`, a 4 inne repozytoria (`ot_app_stm`, `ot_app_esp`, `ot_app_cp`, `ESP-CAN-RF`) wyświetlają badge `license-MIT` bez pliku `LICENSE`.
   - **Topics:** tylko `1/12` (`ESP-CAN-RF`) ma ustawione Topics.
   - **Website (Homepage):** `0/12` ma ustawione pole Website — mimo że działają `https://hareo.pl/otapp/` (200 OK) oraz `http://hareo.pl/p/mqtt_analyzer.html` (200 OK).
   - **Język i układ README:** `HareoPL` jest po angielsku, `ot_app*` chowają polską wersję na górze w `<details>` (a angielska jest pod spodem), `serial_commander`, `ESP-CAN-RF` i `AgentPulse` są wyłącznie po polsku, a `cortex_m4_stm32f411_bm`, `STM32G474RE_reg` i `can_bus` **nie mają README wcale**.
   - **Linguist (statystyki języków):** vendor SDK/HAL/TouchGFX zniekształcają paski języków (`ot_app_cp` pokazuje `Ruby`, `ESP-CAN-RF` pokazuje `HTML/Processing/Euphoria`, `cortex_m4_stm32f411_bm` pokazuje głównie `Assembly`).
   - **Bezpieczeństwo (`gitleaks`):** w `ot_app_br` są zacommitowane `sdkconfig` oraz `server_certs/` — koniecznie sprawdź przed zostawieniem jako publiczne; w `serial_commander` w root leżą robocze `GEMINI.md` i `todo_tasks.md`.
   - **Drobny detal na `hareo.pl/`:** strona główna `https://hareo.pl/` ma domyślny tytuł HTML `Home | Grav` (warto zmienić na np. `Jan Łukaszewicz — Embedded Systems & Hardware`).

---

## 2. Konfiguracja paska bocznego (Sidebar — gotowe do wklejenia)

| Pole GitHub | Wartość do wpisania |
| --- | --- |
| **Name** | `Jan Łukaszewicz` |
| **Bio** *(111 / 160 znaków)* | `Embedded C Engineer (STM32, ESP32, FreeRTOS) \| 15+ yrs Hardware Bring-up & Diagnostics \| Embedded Security (CRA)` |
| **Location** | `Warsaw, Poland` |
| **Website** | `https://hareo.pl/otapp/` *(lub `https://hareo.pl` po ustawieniu landing page i poprawieniu `<title>`)* |
| **Social account 1** | `https://linkedin.com/in/jan-luk` |
| **Email (publiczny w profilu — rekrutacja)** | `jlukjob@gmail.com` *(do kontaktu w sprawach projektów i `SECURITY.md` w repozytoriach: `plhareo@gmail.com`)* |
| **Jobs Profile** | Włączyć **Available for hire** |
| **Avatar** | To samo profesjonalne zdjęcie co w `cv_PL_v6.1_embedded.html` i na LinkedIn |

---

## 3. Rekomendacja Pinned Repositories (Highlight Reel)

Zamiast 5 repozytoriów `ot_app*` + `ESP-CAN-RF`, ustaw **5 lub 6 przypiętych repozytoriów** pokazujących pełny przekrój kompetencji:

1. **`ot_app`** — flagowiec architektoniczny (OOP in C, STM32/ESP32, FreeRTOS, TLV, Unity/FFF) + brama do całego ekosystemu (`ot_app_esp`, `ot_app_stm`, `ot_app_cp`, `ot_app_br`).
2. **`can_fd_STM32C542RCT6`** *(po upublicznieniu)* — przemysłowy Dual CAN-FD, bootloader OTA ISO-TP z Anti-Brick, Docker/CMake.
3. **`serial_commander`** — autorskie narzędzie diagnostyczne PC (Python / PyQt6 / CAN-FD & UART bridge + instrukcja PDF + screenshoty).
4. **`ESP-CAN-RF`** — własne PCB, zasilanie pod szpilki GSM SIM800L, izolacja galwaniczna, weryfikacja oscyloskopem.
5. **`ot_app_cp`** *(albo `ot_app_stm`)* — STM32H750 + TouchGFX 1024×600 HMI + QSPI XIP + ESP32-C6 RCP (mocny wizualny wyróżnik Embedded GUI!).
6. *(Opcjonalnie 6. slot)* **`ot_app_stm`** *(jeśli chcesz 100% Embedded: Flash wear-leveling + HW RNG fix na STM32WBA65)* **ALBO** **`AgentPulse`** *(jeśli chcesz podkreślić także Python/Docker/DevOps/CI-gates)*.

---

## 4. Inwentaryzacja i Triage Wszystkich Repozytoriów

| # | Repozytorium | Rola w portfolio | Decyzja widoczności | Proponowany `About` (≤120 zn.) | `Website` | `Topics` | Główne poprawki przy aktualizacji |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **`HareoPL`** | Wizytówka główna | Public (Profile) | — | — | — | Podmienić `README.md` na `github_portfolio/README.md`; usunąć linki do branchy `feature/*` |
| 2 | **`ot_app`** | **PIN #1** (Flagowiec) | Public | `Hardware-independent Embedded C middleware for OpenThread/CoAP IoT (STM32, ESP32, FreeRTOS, TLV, Unity/FFF)` | `https://hareo.pl/otapp/` | `embedded-c, openthread, freertos, stm32, esp32, coap, unit-testing, cmake` | Przepisanie README wg template (EN na górze), Mermaid architektury, dodać CI Unity/FFF, `SECURITY.md` |
| 3 | **`can_fd_STM32C542RCT6`** | **PIN #2** (Flagowiec CAN) | **Upublicznić!** (obecnie 404) | `Dual CAN-FD firmware for STM32C542 (FreeRTOS) with ISO-TP OTA bootloader, Anti-Brick recovery & Docker/CMake` | — | `stm32, can-fd, iso-tp, bootloader, ota, freertos, embedded-c, cmake, docker` | Audyt `gitleaks`/IP, README wg template + diagram OTA state machine, `.gitattributes`, `LICENSE`, `SECURITY.md`, CI |
| 4 | **`serial_commander`** | **PIN #3** (Narzędzie PC) | Public | `Multi-threaded PyQt6 serial & CAN-FD bridge diagnostic terminal with ACK toggles, macros, regex filters & reports` | `https://github.com/HareoPL/serial_commander/blob/main/build_docs/Serial_Commander_Instrukcja.pdf` | `python, pyqt6, pyserial, serial-terminal, can-fd, embedded-tools, diagnostics` | README po angielsku wg template, osadzić 2–3 gotowe screenshoty z `build_docs/` (`zrzut_can_fd_tlv.png`, `zrzut_uart_can_bridge.png`), dodać `LICENSE`, CI `pytest`, posprzątać `GEMINI.md`/`todo_tasks.md` |
| 5 | **`ESP-CAN-RF`** | **PIN #4** (Hardware/PCB) | Public | `Custom 2-layer ESP32 CAN-BUS & RF PCB ecosystem: SIM800L peak-current power rail, 230V AC SSR & isolated PWM` | `https://oshwlab.com/JLUK/esp32_can_nrf_copy` | `esp32, pcb-design, hardware-design, can-bus, easyeda, galvanic-isolation, electronics` | README po angielsku wg wariantu Hardware, zmienić czerwony badge `No Longer Maintained` na `Completed Hardware Reference`, dodać `LICENSE`, poprawić `.gitattributes` (HTML/Processing/Euphoria) |
| 6 | **`ot_app_cp`** | **PIN #5** (Embedded HMI) | Public | `STM32H750 TouchGFX 1024x600 HMI Control Panel for OpenThread IoT (FreeRTOS, QSPI XIP, SDRAM, ESP32-C6 RCP)` | `https://hareo.pl/otapp/` | `stm32, stm32h7, touchgfx, freertos, openthread, embedded-gui, embedded-c` | README po angielsku wg template, dodać 10 s wideo `.mp4` lub zdjęcie panelu, `LICENSE`, `.gitattributes` (wyciąć HAL/TouchGFX/Ruby) |
| 7 | **`ot_app_stm`** | Satelita OTApp *(lub PIN #6)* | Public | `STM32WBA65RI (Cortex-M33) port of OTApp with Flash wear-leveling (4x endurance) & FreeRTOS-debounced HW RNG` | `https://hareo.pl/otapp/` | `stm32, stm32wba, cortex-m33, freertos, openthread, embedded-c, nvm` | README po angielsku wg template (usunąć `todo`!), wyeksponować Wear-Leveling i HW RNG fix w ADR, `LICENSE`, `.gitattributes` (33 MB HAL!) |
| 8 | **`ot_app_esp`** | Satelita OTApp | Public | `ESP32-C6 (RISC-V) ESP-IDF port of OTApp OpenThread middleware — button & WS2812B RGB light nodes with Unity/FFF` | `https://hareo.pl/otapp/` | `esp32, esp32-c6, esp-idf, risc-v, openthread, freertos, embedded-c` | README po angielsku wg template, dodać `LICENSE`, CI Unity/FFF, `.gitattributes` |
| 9 | **`ot_app_br`** | Satelita OTApp | Public *(po skanie sekretów)* | `ESP32-S3 + ESP32-H2 OpenThread Border Router with pre-configured TLV Operational Dataset & auto-start` | `https://hareo.pl/otapp/` | `esp32, esp32-s3, esp32-h2, openthread, border-router, esp-idf, thread` | **PILNE:** sprawdzić `sdkconfig` i `server_certs/` pod kątem haseł Wi-Fi/kluczy! Naprawić martwy link `../../README.md`, dodać `LICENSE`, `.gitattributes` |
| 10 | **`AgentPulse`** | Narzędzie DevOps *(opcjonalny PIN #6)* | Public | `Zero-dependency Python & Docker task orchestrator with Git task fences, DAG daemon, SQLite WAL & Web PTY` | — | `python, docker, sqlite, devops, git-hooks, automation, orchestration` | README po angielsku wg wariantu PC/DevOps, dodać `LICENSE`, krótki diagram Mermaid, screenshot UI |
| 11 | **`cortex_m4_stm32f411_bm`** | Lab bare-metal | **Private** *(albo opisać jako referencję startup/linker)* | `STM32F411 (Cortex-M4) bare-metal startup from scratch: custom linker script, vector table & minimal C runtime` | — | `stm32, cortex-m4, bare-metal, linker-script, arm-assembly, embedded-c` | Obecnie brak README i polskie nazwy `cw1_min_prog` — albo uporządkować i opisać po angielsku, albo ukryć (Private) |
| 12 | **`STM32G474RE_reg`** | Lab rejestrów | **Private** *(lub połączyć z bare-metal)* | `STM32G474RE register-level bare-metal peripherals playground (CMake, CMSIS)` | — | `stm32, stm32g4, bare-metal, cmsis, embedded-c, cmake` | Brak README, 3.3 MB CMSIS w Linguist — ustawić jako Private dopóki nie będzie dopracowanego README |
| 13 | **`can_bus`** | Stary szkic CubeMX | **Private / Archive** | — | — | — | Pusty przykład CubeMX bez README (5.7 MB HAL) — rozwadnia flagowe `can_fd_STM32C542RCT6`; zdecydowanie ustawić **Private** |

---

## 5. Kolejność Iteracyjnych Aktualizacji (Następne Kroki)

1. **Krok 0 (Szybkie ustawienia na GitHubie — 10 min):**
   - Uzupełnić Sidebar (`Bio`, `Location`, `Website`, `LinkedIn`, `Available for hire`).
   - Ustawić jako **Private**: `can_bus` (oraz tymczasowo `STM32G474RE_reg` i `cortex_m4_stm32f411_bm`, jeśli nie planujesz ich teraz opisywać).
   - Zweryfikować `ot_app_br` (`sdkconfig` / `server_certs/`) pod kątem sekretów oraz status publikacji `can_fd_STM32C542RCT6`.
2. **Krok 1:** Wdrożyć nową wizytówkę `README.md` w repozytorium `HareoPL/HareoPL`.
3. **Krok 2 (Iteracja po repozytoriach — po jednym na sesję, wg `REPO_README_TEMPLATE.md`):**
   - `ot_app` (Flagowiec #1 + CI Unity/FFF + Topics/Homepage)
   - `can_fd_STM32C542RCT6` (Flagowiec #2 + publikacja + diagram OTA + Docker/CI)
   - `serial_commander` (Flagowiec #3 + angielskie README + osadzenie screenshotów z `build_docs/` + `LICENSE` + CI `pytest`)
   - `ESP-CAN-RF` (Flagowiec #4 + angielskie README + zmiana statusu z "No Longer Maintained" + `.gitattributes` + `LICENSE`)
   - `ot_app_cp` → `ot_app_stm` → `ot_app_esp` → `ot_app_br` (spójna seria OTApp + `.gitattributes` + `LICENSE`)
   - `AgentPulse` (opcjonalnie angielski README + `LICENSE`)
4. **Krok 3:** Zaktualizować **Pinned Repositories** oraz dodać grafiki **Social Preview (1280×640 px)** dla 4–5 przypiętych repozytoriów.
