# ⚙️ C & Embedded C Fundamentals

A concepts-first study guide built for embedded systems and firmware interviews. 

> **How to use this guide:** This is **not** a list of interview questions. Learn the underlying rules here first, then test yourself using [Coding Challenges](coding-challenges.md) and [Interview Q&A](interview-qna.md).

---

## 🗺️ Study Priority Map

### Stage 1: Core Essentials (Learn These First)
1. [Core C & Fixed-Width Types](#1-core-c--fixed-width-types)
2. [Pointers & Memory Addresses](#2-pointers--memory-addresses)
3. [Arrays, Strings & Buffers](#3-arrays-strings--buffers)
4. [`const`, `volatile` & `static`](#4-const-volatile--static)
5. [Memory Layout & Dynamic Allocation](#5-memory-layout--dynamic-allocation)
6. [Structs, Unions & Alignment](#6-structs-unions--alignment)
7. [Bit Manipulation](#7-bit-manipulation)
8. [Functions & Callbacks](#8-functions--callbacks)
9. [Scope, Linkage & Preprocessor](#9-scope-linkage--preprocessor)
10. [Memory-Mapped Registers (MMIO)](#10-memory-mapped-registers-mmio)

### Stage 2: Firmware & Interview Depth (Next Level)
11. [Endianness & Integer Pitfalls](#11-endianness--integer-pitfalls)
12. [`sizeof` & Complex Declarations](#12-sizeof--complex-declarations)
13. [Undefined & Implementation-Defined Behavior](#13-undefined--implementation-defined-behavior)
14. [Build Pipeline: Compiler, Linker & Startup](#14-build-pipeline-compiler-linker--startup)
15. [Compiler Optimizations](#15-compiler-optimizations)
16. [Interrupt-Safe C](#16-interrupt-safe-c)
17. [Reentrancy & Thread Safety](#17-reentrancy--thread-safety)
18. [Defensive Coding & Standards](#18-defensive-coding--standards)

---

## 1. Core C & Fixed-Width Types
Understand standard types (`char`, `short`, `int`, `long`), signed vs. unsigned behavior, type casting, integer promotions, overflow/underflow, operator precedence, control flow, and scope vs. lifetime.

* **Firmware focus:** Standard `int` sizes can change between microcontrollers (8-bit vs. 32-bit). Always prefer `<stdint.h>` fixed-width types like `uint8_t`, `int16_t`, and `uint32_t` when working with hardware registers and communication protocols.

## 2. Pointers & Memory Addresses
Master addresses (`&`), dereferencing (`*`), pointer arithmetic, pointer-to-pointer (`**`), generic `void *`, and handling `NULL`, dangling, and wild pointers.

You should be able to read these three declarations instantly:
> `const int *p;` — Pointer to a constant int (data is read-only, pointer can move)  
> `int *const p;` — Constant pointer to an int (pointer is fixed, data can change)  
> `const int *const p;` — Constant pointer to a constant int (neither can change)

## 3. Arrays, Strings & Buffers
Learn 1D/2D array layouts, array-to-pointer decay when passing arrays to functions, and why `sizeof(array)` differs from `sizeof(pointer)`.

For strings and memory, understand null termination (`'\0'`) and the safe vs. risky uses of `strlen`, `strcpy`, `strncpy`, `strcmp`, `memcpy`, `memmove`, `memset`, and `strcat`.

Know the critical difference when attempting to modify these:
> `char a[] = "hello";` — Mutable copy stored on the stack (safe to edit)  
> `char *p = "hello";` — Pointer to a string literal in Flash/RODATA (editing is UB!)

## 4. `const`, `volatile` & `static`

| Keyword | What It Tells the Compiler | Classic Embedded Use Case |
| :--- | :--- | :--- |
| **`volatile`** | "This value can change outside normal code flow—do not optimize reads/writes away." | Hardware register addresses, flags shared with an Interrupt Service Routine (ISR). *(Note: It does **not** make access atomic or thread-safe!)* |
| **`const`** | "This data should not be modified through this variable/pointer." | Lookup tables stored in Flash (ROM), read-only function parameters. |
| **`static`** | Extends lifetime (inside a function) or limits visibility to the current `.c` file (global/function). | Preserving state between function calls; hiding private helper functions inside a driver. |

## 5. Memory Layout & Dynamic Allocation
Know the standard regions of a C program and what lives in each:
* **`.text`** — Executable machine instructions (Flash)
* **`.rodata`** — Constants and string literals (Flash)
* **`.data`** — Initialized global and `static` variables (RAM, copied from Flash at boot)
* **`.bss`** — Uninitialized or zero-initialized global and `static` variables (RAM)
* **Stack** — Local variables, function parameters, and call frames
* **Heap** — Dynamically allocated memory (`malloc`, `calloc`, `realloc`, `free`)

* **Firmware focus:** Dynamic memory (`malloc`/`free`) is frequently avoided in embedded systems due to **limited RAM**, **heap fragmentation**, **non-deterministic timing**, and the risk of leaks, double-frees, or dangling pointers.

## 6. Structs, Unions & Alignment
Understand member access (`.` vs. `->`), nested structs, arrays of structs, and how a **union** shares the same memory location across its members (and why type-punning can be non-portable).

Learn how compilers insert **padding bytes** for natural CPU alignment, what `__attribute__((packed))` does, and why blind packing can trigger slow or faulting unaligned memory accesses on some MCUs.

## 7. Bit Manipulation
Be completely fluent with `&`, `|`, `^`, `~`, `<<`, and `>>`. Practice these daily operations until they are second nature:
* Setting, clearing, toggling, and reading individual bits
* Modifying multi-bit fields without disturbing neighboring bits
* Counting set bits and checking powers of two
* Extracting bytes and nibbles from 16-bit/32-bit words

## 8. Functions & Callbacks
Know pass-by-value vs. passing pointers to modify caller data, `inline` functions, recursion risks (stack overflow), and **function pointers**. Callbacks and dispatch tables are the backbone of event-driven drivers, HALs, and Finite State Machines (FSMs).

## 9. Scope, Linkage & Preprocessor
Understand storage classes (`auto`, `static`, `extern`, `register`), internal vs. external linkage, definitions vs. declarations, and sharing symbols across `.c`/`.h` files.

For the preprocessor, master `#define`, wrapping function-like macros in parentheses to prevent precedence bugs and side effects, `#if`/`#ifdef`/`#ifndef`, include guards, stringification (`#`), and token pasting (`##`).

## 10. Memory-Mapped Registers (MMIO)
This is where standard C meets real silicon. Learn how raw hex addresses are cast to `volatile` pointers to configure peripherals using masks and read-modify-write sequences:
> `volatile uint32_t *reg = (volatile uint32_t *)0x40020000U;`  
> `*reg |= (1U << 5); // Set bit 5 without disturbing other bits`

Also know how read-only (RO), write-only (WO), and write-1-to-clear (W1C) hardware registers behave.

## 11. Endianness & Integer Pitfalls
Understand **Little-Endian** vs. **Big-Endian** byte order, byte swapping, network byte order, and reading raw hex memory dumps. Watch out for signed/unsigned comparison bugs, integer truncation, sign extension, `size_t`, and undefined behavior when shifting signed integers.

## 12. `sizeof` & Complex Declarations
Know how `sizeof` evaluates on arrays, pointers, structs, unions, string literals, and expressions. Remember that `sizeof` is evaluated at compile time (except VLAs) and that once an array is passed to a function, it decays into a pointer and loses its original size.

## 13. Undefined & Implementation-Defined Behavior
Distinguish between **Undefined Behavior (UB)**, **Implementation-Defined**, and **Unspecified** behavior. Common traps include uninitialized variables, signed integer overflow, out-of-bounds array indexing, invalid shifts, use-after-free, writing to string literals, and strict aliasing violations.

## 14. Build Pipeline: Compiler, Linker & Startup
Trace how source code becomes firmware running on your chip:
> `Source (.c/.h) ──► Preprocessor ──► Compiler ──► Assembler ──► Object (.o) ──► Linker ──► Firmware (.elf/.bin)`

Know the difference between compiler errors and linker errors, what static libraries, linker scripts, and `.map` files do, and how startup code initializes `.data` and clears `.bss` **before `main()` executes**.

## 15. Compiler Optimizations
Understand how optimization flags (`-O0` vs. `-O2`/`-Os`) transform code via dead-code elimination, loop unrolling, register caching, and inlining. Know why code that "works at `-O0`" can suddenly break at `-O2` if `volatile` is missing.

## 16. Interrupt-Safe C
When data is shared between `main()` and an ISR, you must understand atomicity, race conditions, critical sections (briefly disabling interrupts), and why blocking calls (like delays or `printf`) do not belong inside an ISR.

## 17. Reentrancy & Thread Safety
Know what makes a function **reentrant** (safe to be interrupted and called again before finishing) versus non-reentrant (relies on shared static/global variables or non-atomic hardware state). Understand race conditions across main loops, ISRs, and RTOS tasks.

## 18. Defensive Coding & Standards
For automotive, medical, and industrial firmware, understand the role of **MISRA C**, static analysis tools, enabling strict compiler warnings (`-Wall -Wextra -Werror`), explicit initialization, and bounds checking.

---

## 📚 Further Reading
* **[Barr Group Embedded C Coding Standard](https://barrgroup.com/sites/default/files/barr_c_coding_standard_2018.pdf)** — Industry-standard practices for reliable, bug-free firmware.
* **[Barr Group: How to Use `volatile`](https://info.barrgroup.com/embedded-systems/how-to/c-volatile-keyword)** — The classic explanation of `volatile` in C.
* **[Embedded Artistry: Bad C Analysis](https://embeddedartistry.com/blog/2017/06/05/interview-question-breakdown-bad-c-analysis/)** — Real-world breakdown of common C interview traps.

---
**Next Step:** Put these concepts to work in [Coding Challenges](coding-challenges.md) and [Interview Q&A](interview-qna.md).