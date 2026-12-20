# 🗺️ 6-Month Embedded Systems Roadmap (Zero to Job-Ready)

This is a structured **24-week execution plan** designed to take you from an absolute beginner to an interview-ready junior embedded engineer. By committing **12–15 focused hours per week**, you will build the core hardware, firmware, and debugging foundation needed to start applying for roles—and choose your specialization with confidence.

> **The Golden Rule:** Don't just watch tutorials. Every single week must follow this cycle:  
> **Study → Code → Intentionally Break → Debug → Explain → Document**

---

## 🎯 End Goal

By Week 24, you should be able to pick up a sensor datasheet, wire it to a microcontroller, write a clean driver from scratch, handle real-world errors (timeouts, bad data, disconnects), and clearly explain how you debugged it using hardware tools.

## 🧰 Starter Kit (Keep It Simple)

* **One MCU board:** An STM32 Nucleo board with STM32CubeIDE is a great default (or any similar ARM Cortex-M board). *Stick to one board deeply instead of buying five.*
* **Tools:** USB data cable, serial terminal (PuTTY/Tera Term), GCC toolchain, and Git/GitHub.
* **Hardware Test Gear:** A basic digital multimeter from Day 1, and an inexpensive USB logic analyzer once you reach SPI/I²C (Week 12).

---

## Overview at a Glance

| Phase | Weeks | Core Focus |
| :--- | :--- | :--- |
| **Phase 0** | Week 0 | Workspace setup, safety & reading datasheets |
| **Phase 1** | Weeks 1–4 | C programming, pointers, memory & Embedded C |
| **Phase 2** | Weeks 5–6 | Basic electronics & microcontroller architecture |
| **Phase 3** | Weeks 7–10 | Bare-metal peripherals (GPIO, Timers, ADC, DMA) |
| **Phase 4** | Weeks 11–13 | Communication protocols (UART, SPI, I²C) |
| **Phase 5** | Weeks 14–15 | Hardware & software debugging mastery |
| **Phase 6** | Weeks 16–18 | Real-Time Operating Systems (RTOS) |
| **Phase 7** | Weeks 19–21 | Capstone portfolio project |
| **Phase 8** | Weeks 22–24 | Interview prep & picking a specialization |

---

## Phase 0 — Setup & Documentation Habits (Week 0)

Take 2–3 days to set up your environment properly.

* **Understand the landscape:** Learn the difference between Bare-Metal Firmware, RTOS, Embedded Linux, Hardware/PCB design, and FPGA roles.
* **Lab safety:** Electrostatic discharge (ESD) basics, common ground rules, voltage/current limits, and safe oscilloscope/multimeter probing.
* **Read the right docs:** Learn when to open a **Datasheet** vs. **Reference Manual** vs. **Board Schematic** vs. **Application Note** vs. **Errata**.
* **Milestone:** Install your IDE, compiler, serial terminal, and Git. Create your lab notes template (`Hypothesis → Measurement → Result → Fix`).

---

## Phase 1 — C & Embedded C Foundations (Weeks 1–4)

Use these companion guides alongside this phase:
* [C Fundamentals](c-fundamentals.md)
* [Coding Challenges](coding-challenges.md)
* [Interview Q&A](interview-qna.md)

### Weeks 1–2: Core C & Logic
* **Topics:** Data types, fixed-width integers (`uint8_t`, `uint32_t`), signed vs. unsigned traps, type promotions, loops, functions, arrays, strings, scope, and `sizeof`.
* **Mini-builds:** CLI string parser, min/max finder, character frequency counter, custom `strlen`/`strcmp`, and matrix math.
* **Checkpoint:** Write basic C without looking up syntax and explain how signed/unsigned bugs happen.

### Weeks 3–4: Pointers, Memory & Hardware-Level C
* **Topics:** Pointer arithmetic, `void *`, function pointers (callbacks), dangling/wild pointers, `const`, `volatile`, `static`, `extern`, structs, unions, padding/alignment, macros, and memory sections (`.text`, `.rodata`, `.data`, `.bss`, stack, heap).
* **Mini-builds:** Ring buffer, generic swap function, callback dispatch table, CRC calculator, byte-stream parser, and a Finite State Machine (FSM).
* **Checkpoint:** Explain *when* to use `volatile` (and why it does not guarantee atomicity or thread safety). Read a linker `.map` file to locate symbols.

---

## Phase 2 — Electronics & MCU Architecture (Weeks 5–6)

* **Practical Electronics:** Ohm's law, voltage dividers, pull-up/pull-down resistors, RC circuits, diodes/transistors/MOSFETs, open-drain outputs, button debouncing, 3.3V vs. 5V logic compatibility, and reading schematics.
* **MCU Architecture:** Binary/hex/two's complement, registers, ALU, memory map (Flash vs. SRAM), Memory-Mapped I/O (MMIO), clock trees, vector tables, NVIC interrupts, endianness, and ARM Cortex-M basics.
* **Hands-on Labs:**
  * Calculate and measure current through an LED.
  * Test floating vs. pull-up vs. pull-down button behavior.
  * Measure PWM frequency and duty cycle.
* **Checkpoint:** Look at a sensor's voltage specs and safely wire it without damaging your board.

---

## Phase 3 — Bare-Metal Microcontroller Core (Weeks 7–10)

| Week | Topic | What to Build & Prove |
| :--- | :--- | :--- |
| **Week 7** | **GPIO, Clocks & Reset** | Blink an LED using vendor HAL, then redo it by directly writing to registers. Learn PLL, clock gating, and boot modes. |
| **Week 8** | **Timers, PWM & Interrupts** | Use a button interrupt (no blocking delays) to change PWM brightness. Learn prescalers, ISR rules, and priority. |
| **Week 9** | **ADC, Watchdog & Sleep** | Read a potentiometer via ADC to control PWM. Deliberately freeze your code to prove the Watchdog Timer resets it. |
| **Week 10** | **DMA & Fault Handling** | Stream `ADC → DMA → RAM → UART`. Understand HardFaults, stack overflows, and DMA circular buffers. |

---

## Phase 4 — Communication Protocols (Weeks 11–13)

* **Week 11 — UART:** Baud rate, framing, start/stop bits, parity, overrun errors, and ring-buffered RX.
  * *Build:* A serial command shell (`status`, `read`, `led on`, `reset`).
* **Week 12 — SPI:** MOSI/MISO/SCLK/CS, CPOL/CPHA modes, and timing diagrams.
  * *Build:* Interface with an SPI sensor, display, or flash chip and verify the waveform with a logic analyzer.
* **Week 13 — I²C:** Open-drain lines, pull-up resistors, START/STOP, ACK/NACK, repeated START, clock stretching, and bus recovery.
  * *Build:* A modular sensor driver (`init`, `read_reg`, `write_reg`, `read_data`). Deliberately break it (wrong address, missing pull-up, unplugged wire) to see what fails.

---

## Phase 5 — Debugging Like an Engineer (Weeks 14–15)

Master hardware breakpoints, watchpoints, register/memory views, call stacks, SWD/JTAG, GDB, and logic analyzer captures.

Start a **Debug Diary**. Intentionally trigger and fix these 8 classic bugs:
1. Wrong clock or baud rate mismatch
2. Misconfigured pin / alternate function
3. Missing I²C pull-up or wrong 7-bit address
4. Wrong SPI clock mode (CPOL/CPHA)
5. Missing `volatile` on a variable modified in an ISR
6. Stack overflow / HardFault
7. Buffer overflow / parser corruption
8. Unexpected Watchdog reset or ISR storm

---

## Phase 6 — Real-Time Operating Systems (Weeks 16–18)

* **Week 16 (Scheduling):** Tasks, states, preemptive vs. cooperative scheduling, priorities, ticks, jitter, and deadlines.
* **Week 17 (Synchronization):** Queues, binary/counting semaphores, mutexes, event flags, task notifications, and ISR-to-task handoffs.
* **Week 18 (RTOS Failure Modes):** Race conditions, deadlocks, starvation, priority inversion/inheritance, and stack high-water marks.
* **Mini-Project:**
  > `Sensor Task ──► Queue ──► Processing Task ──► UART Task`  
  > `Button ISR  ──► Event / Notification`

Include one mutex-protected resource, one timeout/recovery path, and a documented queue-full policy.

---

## Phase 7 — Capstone Portfolio Project (Weeks 19–21)

Skip tiny copied demos. Build **one reliable, well-documented system**.

### Recommended Build: Multi-Sensor Data Logger
> `I²C/SPI Sensor ──► Acquisition Task ──► Queue ──► Processing`  
> `  ├── SPI Storage / Display`  
> `  └── UART Command & Telemetry`

* **Must include:** Interrupts or DMA, Watchdog, CRC error checking, framed protocol, state machine, timeout/retry logic, and fault counters.
* **Must test:** Disconnected sensor, invalid commands, corrupted frames, full queue, and rapid UART flooding.
* **GitHub Repo Checklist:** Problem statement, block diagram, pinout table, build/flash instructions, measured results, known limitations, and a short demo video/GIF.

---

## Phase 8 — Interviews & Specialization (Weeks 22–24)

Start applying and interviewing before Week 22. Use these final weeks to sharpen your storytelling.

### Weekly Interview Routine
* Answer 5 Embedded C questions out loud.
* Solve 2 timed coding/bit-manipulation exercises.
* Draw 1 system block diagram from memory.
* Practice your project pitch: *Problem → Architecture → Your Code → Hardest Bug → How You Fixed It → Results.*

### Pick ONE Specialization Branch Next
* **MCU / Firmware / RTOS:** Bootloaders, linker scripts, FreeRTOS/Zephyr, low-power design, BLE/USB/CAN/OTA.
* **Embedded Linux / Drivers:** Processes/IPC, cross-compilation, U-Boot, Linux Kernel, Device Tree, Yocto/Buildroot, kernel modules.
* **Hardware / PCB:** Schematic capture, power trees, EMI/EMC, layout return paths, board bring-up.
* **Automotive & Safety:** CAN/CAN FD, LIN, UDS diagnostics, AUTOSAR basics, static analysis, functional safety.
* **FPGA / Digital Design:** Verilog/SystemVerilog, RTL simulation, static timing analysis, BRAM/FIFO.
* **Motor Control / Power:** PWM dead-time, synchronized ADC, PID control loops, low-voltage protection.

---

## 📚 Official Learning References

* **[STMicroelectronics STM32 Step-by-Step](https://wiki.st.com/stm32mcu/wiki/STM32StepByStep%3AGetting_started_with_STM32_%3A_STM32_step_by_step)** — Official hands-on labs for GPIO, timers, ADC, DMA, UART, SPI, and I²C.
* **[STM32 Online Training](https://www.st.com/content/st_com/en/support/learning/stm32-online-training.html)** — Free MOOCs covering CubeMX/HAL, FreeRTOS, security, and low power.
* **[Zephyr Project Docs](https://docs.zephyrproject.org/latest/introduction/index.html)** — Modern RTOS kernel, drivers, and devicetree concepts.
* **[Linux Kernel HOWTO](https://docs.kernel.org/process/howto.html)** — Official newcomer guide for those moving toward Embedded Linux.