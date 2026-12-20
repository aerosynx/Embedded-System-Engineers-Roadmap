# 🧭 Embedded Systems & Semiconductor Career Roles

Use this guide alongside the [Hiring Companies](hiring-companies.md) directory. Match your resume and projects to the **actual day-to-day work** you want to do—not just the job title or industry name.

---

## 1. Embedded Systems Roles

### Core Firmware, OS & Software

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **Firmware Engineer** | Bare-metal MCU coding, peripheral drivers, register-level control | C, MCU, GPIO, timers, interrupts, UART/SPI/I²C, debugging |
| **Embedded Software Engineer** | C/C++ application logic, system integration, testing | C/C++, RTOS or Linux (product-dependent), unit testing |
| **Embedded Systems Engineer** | Hardware/software integration and lab debugging | C, schematic reading, peripherals, oscilloscope/logic analyzer |
| **Bootloader / BSP Engineer** | Board bring-up, boot sequences, platform configuration | U-Boot, UEFI/OpenSBI, Device Tree, Yocto/Buildroot |
| **Embedded Linux / Driver Engineer** | Kernel-space drivers and hardware interfaces | Linux C, kernel APIs, GPIO/I²C/SPI/USB/PCIe, Device Tree |
| **RTOS Engineer** | Task scheduling, synchronization, real-time drivers | FreeRTOS, Zephyr, QNX, ThreadX, VxWorks, concurrency |
| **Connectivity / Middleware Engineer** | Wireless and wired communication protocol stacks | BLE, Wi-Fi, Matter, Zigbee, LoRa, CAN/LIN, Ethernet/TSN, TCP/IP |
| **Embedded Security Engineer** | Device trust, secure boot, firmware update safety | Secure boot, TrustZone, TEE/OP-TEE, cryptography, OTA |
| **Edge AI / TinyML Engineer** | Deploying ML models on low-power devices | TinyML, NPU/DSP, quantization, OpenCV, ONNX/TensorRT |
| **Embedded Systems Architect** | System partitioning, power/memory trade-offs *(experienced)* | HW/SW architecture, reliability, cross-team technical direction |

### Hardware, PCB Design & Bring-Up

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **Hardware Design Engineer** | Schematics, component selection, power trees, MCU/SoC boards | Schematic capture, datasheets, power design, interfaces |
| **PCB Layout / SI/PI Engineer** | High-speed routing, impedance control, EMI/EMC | PCB CAD, SI/PI, stack-up design, return paths, DFM/DFT |
| **Board Bring-Up / Validation Engineer** | First power-on of new boards/silicon, lab debug | JTAG/SWD, oscilloscope, logic analyzer, power sequencing |
| **Hardware Test / Compliance Engineer** | Thermal, reliability, environmental, and EMC testing | Test plans, lab instrumentation, safety/compliance standards |

### Validation, QA & Automation

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **Embedded Validation Engineer** | Functional, stress, stability, and performance testing | Test design, scripting, log analysis, protocol knowledge |
| **HIL / Test Automation Engineer** | Automated hardware benches and regression rigs | Python, Robot Framework, CAN tools, Hardware-in-the-Loop |
| **Embedded QA / Release Engineer** | Build pipelines, automated checks, firmware releases | CI/CD, Git, automated test suites, release engineering |

### Customer-Facing & Application Roles

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **Field Application Engineer (FAE)** | Pre-sales technical support and customer design-in | MCU/SoC/sensor expertise, demos, debugging, communication |
| **Application Engineer (AE)** | Reference designs, eval kits, sample firmware, POCs | Platform mastery, technical writing, customer troubleshooting |
| **Technical Support Engineer** | Reproducing field bugs and triaging customer issues | Log analysis, root-cause debugging, clear communication |
| **IoT Solutions Architect** | End-to-end device-to-cloud design *(experienced)* | Connectivity, cloud integration, device security |
| **DevRel / Technical Marketing Engineer** | Docs, tutorials, workshops, developer demos | Technical writing, SDKs, application notes, demos |

---

## 2. VLSI & Semiconductor Roles

### Architecture & Front-End Digital Design

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **SoC / Micro-Architect** | Chip specs, bus interconnects, PPA trade-offs | Computer architecture, AMBA/AXI/CHI, power/performance |
| **RTL Design Engineer** | Writing synthesizable RTL for IP blocks and SoCs | Verilog/SystemVerilog/VHDL, synthesis, lint, CDC/RDC |
| **ASIC Design Engineer** | Digital block design through full integration | RTL, synthesis, constraints, CDC/RDC, lint |
| **FPGA Design / Prototyping Engineer** | Mapping RTL to FPGAs for validation/prototyping | Vivado/Quartus, RTL, timing constraints, hardware debug |
| **CPU / GPU / NPU Core Designer** | Pipelines, caches, execution units | Advanced architecture, RTL, verification |
| **Low-Power Design Engineer** | Power intent and low-power architecture | UPF/CPF, clock/power gating, DVFS |

### Verification & Pre-Silicon Emulation

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **Design Verification (DV) Engineer** | UVM testbenches, simulation, coverage closure | SystemVerilog, UVM, assertions, constrained random |
| **SoC Verification Engineer** | Full-chip integration, boot, and low-power checks | SV/UVM, embedded C tests, SoC architecture |
| **Formal Verification Engineer** | Mathematical property and equivalence proofs | Formal methods, SVA, RTL |
| **Emulation Engineer** | Running full SoCs on hardware emulators | HW/SW co-debug, Palladium/ZeBu/Veloce |
| **VIP / Verification Methodology Engineer** | Reusable verification IP and test flows | PCIe/DDR/USB/CXL/Ethernet, SV/UVM |

### DFT, Physical Design & Signoff

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **DFT Engineer** | Scan chains, ATPG, BIST/MBIST, JTAG coverage | DFT theory, scan, ATPG, boundary scan |
| **Silicon Debug / Diagnosis Engineer** | Mapping tester failures back to logic defects | DFT, failure analysis, diagnostics |
| **Synthesis / STA Engineer** | RTL-to-gate netlists, constraints, timing closure | Synthesis, SDC, PrimeTime/Tempus |
| **Physical Design Engineer** | Floorplanning, placement, clock tree, routing | PnR, CTS, IR drop, power integrity, timing closure |
| **Physical Verification Engineer** | DRC, LVS, ERC, and antenna checks | Calibre/ICV, layout, foundry rules |
| **CAD / EDA Flow Engineer** | Automation scripts, PDK setup, tool flows | TCL, Python, EDA tools, Linux |

### Analog, Mixed-Signal, RF & Layout

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **Analog Design Engineer** | Op-amps, PLLs, LDOs, ADCs/DACs, SerDes PHY | Analog circuits, SPICE, Cadence Virtuoso |
| **Mixed-Signal Design / Verification** | Analog and digital RTL co-simulation | Verilog-AMS, real-number modeling |
| **RFIC Design Engineer** | Radios, LNAs, mixers, PAs, transceivers | RF circuits, EM simulation, 5G/Wi-Fi/radar |
| **Analog / Custom Layout Engineer** | Transistor-level layout, matching, parasitics | Layout, EM, parasitics, matching |
| **Standard Cell / Memory Compiler** | SRAM arrays, cell libraries, characterization | Device physics, circuit design, PDKs |

### Post-Silicon, Test & Manufacturing

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **Post-Silicon Validation Engineer** | Testing real silicon across PVT corners | Board bring-up, Python, lab gear, debug |
| **Silicon Characterization Engineer** | Electrical, timing, and power measurements | Test automation, statistics, instrumentation |
| **Product / Yield Engineer** | Yield analysis, binning, reliability, failure analysis | Process basics, statistics, reliability |
| **Test Development Engineer (ATE)** | Automated production test programs | ATE platforms, test code, DFT basics |
| **Packaging / Substrate Engineer** | Chip packaging, thermal, and mechanical design | 2.5D/3D IC, chiplets, package substrates |
| **Process / Integration Engineer** | Foundry process development | Lithography, etch, deposition, device physics |

### Semiconductor Customer-Facing & Support

| Role | Day-to-Day Work | Key Skills & Search Terms |
| :--- | :--- | :--- |
| **AE – VLSI / IP / EDA** | Supporting customers integrating EDA tools or IP | Protocol/IP depth, EDA tools, debugging |
| **FAE – Semiconductor / EDA** | Technical pre-sales for chip/IP/EDA vendors | Technical depth, demos, communication |
| **Customer / Product Support Engineer** | Resolving tool, PDK, or IP issues | Linux, scripting, log triage |
| **Foundry Interface / Solutions Engineer** | Coordinating between fabless teams and foundries | PDKs, process docs, project coordination |

---

## 🎯 How to Pick Your Target Role (5 Steps)

1. **Choose by daily work:** Decide whether you enjoy firmware C, hardware lab work, Linux kernels, RTL design, verification, physical design, or customer engineering.
2. **Shortlist companies:** Pick 15–30 matching companies from [Hiring Companies](hiring-companies.md).
3. **Read job descriptions, not just titles:** Titles vary wildly across companies—always match against the listed skills.
4. **Build 1 proof project:** Create one solid GitHub project or portfolio artifact that directly demonstrates the core skills for that role.
5. **Stay focused:** Keep adjacent roles as backups, but don't dilute your resume by listing five unrelated specializations.