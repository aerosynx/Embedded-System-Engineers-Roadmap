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
```c
const int *p;       // Pointer to a constant int (data is read-only, pointer can move)
int *const p;       // Constant pointer to an int (pointer is fixed, data can change)
const int *const p; // Constant pointer to a constant int (neither can change)