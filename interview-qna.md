# 🎤 150 Embedded C Interview Questions & Solutions

Practice answering each question **out loud** before clicking **See Solution**.

> **Companion guides:** Review the theory in [C Fundamentals](c-fundamentals.md) and write code in [Coding Challenges](coding-challenges.md).

---

## 1. C Fundamentals & Data Types (1–10)

**1. What are the fundamental C data types, and what determines their actual sizes on a platform?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Fundamental types include `char`, `short`, `int`, `long`, `long long`, `float`, and `double`. Their exact sizes are **not fixed by the C standard**—they are determined by the target CPU architecture (8-bit, 16-bit, 32-bit, 64-bit), the compiler, and the platform's ABI (Application Binary Interface).
</details>

---

**2. What is the difference among `signed`, `unsigned`, and plain integer types?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- `signed`: Represents both negative and positive values (usually two's complement).
- `unsigned`: Represents only zero and positive values, doubling the positive range.
- Plain `int`/`short`/`long` default to `signed`. However, plain `char` is **implementation-defined**—it may be signed or unsigned depending on the compiler.
</details>

---

**3. Why are `uint8_t`, `uint16_t`, and `uint32_t` common in embedded software?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because hardware registers, communication packets, and sensor data formats have exact bit widths. Using fixed-width types from `<stdint.h>` guarantees identical size and portability across 8-bit, 16-bit, and 32-bit microcontrollers.
</details>

---

**4. What are integer promotions and the usual arithmetic conversions?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Integer promotions:** Small types (`char`, `short`, bit-fields) are automatically promoted to `int` (or `unsigned int`) before arithmetic operations.
- **Usual arithmetic conversions:** When an operator has two different types, the compiler converts the "smaller" or lower-rank operand to match the type of the other operand before performing the operation.
</details>

---

**5. What happens when a negative signed integer is compared with an unsigned integer?**
<details><summary><code><b>💡 See Solution</b></code></summary>

The signed integer is implicitly converted to `unsigned`. A negative value like `-1` wraps around to a huge unsigned number (e.g., `0xFFFFFFFF`), causing comparisons like `-1 < 1U` to evaluate to **false**!
</details>

---

**6. What is the difference between implicit conversion and explicit casting?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Implicit conversion:** Done automatically by the compiler (e.g., assigning an `int` to a `float` or promoting `uint8_t` to `int`).
- **Explicit cast:** Written deliberately by the programmer, e.g., `(uint32_t)x`, to force a conversion and make intent clear.
</details>

---

**7. What happens when an oversized value is converted to an unsigned destination type?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It wraps around cleanly using modulo arithmetic ($2^N$, where $N$ is the bit width of the unsigned type). For example, assigning `256` to a `uint8_t` yields `0`.
</details>

---

**8. Why can signed overflow be more dangerous than unsigned wraparound?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Unsigned wraparound is **well-defined** by the C standard. Signed integer overflow is **Undefined Behavior (UB)**—the compiler can assume it never happens and optimize away safety checks, leading to unpredictable bugs.
</details>

---

**9. What is the difference among declaration, definition, and initialization?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Declaration:** Introduces a name and type to the compiler without allocating storage (e.g., `extern int count;`).
- **Definition:** Allocates storage for the variable or body for a function (e.g., `int count;`).
- **Initialization:** Assigns an initial value at the time of definition (e.g., `int count = 0;`).
</details>

---

**10. Explain scope, storage duration, and linkage. Why are they distinct concepts?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Scope:** *Where* the name is visible in source code (block, file).
- **Storage duration:** *How long* the object stays alive in memory (automatic/stack, static, dynamic/heap).
- **Linkage:** *Whether* the same name in different `.c` files refers to the same object (internal, external, none).
For example, a `static` local variable has **block scope** (only visible inside the function) but **static storage duration** (lives for the entire program).
</details>

---

---

## 2. Pointers (11–30)

**11. What does a pointer variable store?**
<details><summary><code><b>💡 See Solution</b></code></summary>

A pointer stores the **memory address** of another variable, array, function, or hardware register.
</details>

---

**12. Explain the difference among `&p`, `p`, and `*p`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- `&p`: The memory address where the pointer variable `p` itself is stored.
- `p`: The address stored *inside* `p` (pointing to the target data).
- `*p`: The value located at the address stored in `p` (dereferencing).
</details>

---

**13. What is pointer arithmetic, and why does `p + 1` depend on the pointed-to type?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`p + 1` advances the address by `sizeof(*p)` bytes—not 1 byte. For a `uint8_t *`, it advances by 1 byte; for a `uint32_t *`, it advances by 4 bytes so it points to the next element.
</details>

---

**14. Distinguish NULL, dangling, and uninitialized/wild pointers.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **NULL pointer:** Explicitly points to nothing (`NULL` / `0`).
- **Dangling pointer:** Still holds the address of memory that has already been freed or gone out of scope.
- **Wild/uninitialized pointer:** Contains random garbage memory because it was never initialized.
</details>

---

**15. What is `void *`, and when is it useful?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`void *` is a generic pointer that can hold the address of any data type. It is useful for generic APIs like `memcpy()`, `malloc()`, or callback context pointers (`void *user_data`).
</details>

---

**16. Why can `void *` convert to/from object pointers in C, but not be portably dereferenced directly?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because the compiler does not know the size or type of the data at a `void *` address, it cannot read/write the right number of bytes or do standard pointer arithmetic until you cast it to a concrete type.
</details>

---

**17. Explain `const int *p`, `int *const p`, and `const int *const p`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

Read right-to-left:
- `const int *p`: Pointer to a constant `int` (data cannot change via `p`, `p` can point elsewhere).
- `int *const p`: Constant pointer to an `int` (`p` cannot change, data can change).
- `const int *const p`: Constant pointer to a constant `int` (neither can change).
</details>

---

**18. What is a pointer to a pointer? Give a practical use case.**
<details><summary><code><b>💡 See Solution</b></code></summary>

A pointer that stores the address of another pointer (`int **pp`). Commonly used when a function needs to allocate memory or change which address a caller's pointer points to (e.g., `allocate_buf(&buf)`).
</details>

---

**19. Explain the difference between `int *p[10]` and `int (*p)[10]`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- `int *p[10]`: An **array of 10 pointers** to `int`.
- `int (*p)[10]`: A **single pointer to an array** of 10 `int`s.
</details>

---

**20. How do you pass a pointer when a function must modify the caller’s pointer?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Pass the address of the pointer using a double pointer (`T **ptr`), because C passes all arguments by value.
</details>

---

**21. What is a function pointer?**
<details><summary><code><b>💡 See Solution</b></code></summary>

A pointer that stores the starting memory address of a function's executable code so it can be called indirectly.
</details>

---

**22. Declare a function pointer taking two `int` values and returning an `int`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

`int (*fn_ptr)(int, int);`
</details>

---

**23. Where are function pointers useful in embedded systems?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Callbacks (e.g., UART RX complete), Interrupt Vector Tables, Finite State Machine (FSM) dispatch tables, and hardware abstraction layers (HALs) / driver vtables.
</details>

---

**24. How would you implement callbacks with function pointers?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Store a `static` function pointer inside the driver, expose a `register_callback(cb_t cb)` function to assign it, and call `if (cb != NULL) { cb(); }` when the hardware event occurs.
</details>

---

**25. What can happen after dereferencing a NULL pointer?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It is Undefined Behavior. On Linux/PC it causes a segmentation fault; on a bare-metal microcontroller it may trigger a HardFault/BusFault—or worse, silently read the Vector Table at address `0x00000000`.
</details>

---

**26. What can happen when returning the address of a local automatic variable?**
<details><summary><code><b>💡 See Solution</b></code></summary>

The variable lives on the stack and is destroyed when the function returns, leaving a **dangling pointer**. Subsequent function calls will overwrite that memory, causing silent data corruption or crashes.
</details>

---

**27. What is pointer aliasing?**
<details><summary><code><b>💡 See Solution</b></code></summary>

When two or more pointers refer to the same memory location. Compilers must be careful with optimizations when pointers may alias each other.
</details>

---

**28. What alignment problems can pointer casts introduce?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Casting a byte pointer (`uint8_t *`) at an odd address to a `uint32_t *` can create an unaligned pointer. On architectures like ARM Cortex-M0, dereferencing it triggers a **HardFault**.
</details>

---

**29. Why might embedded code cast a hardware address integer to a pointer, and what portability risks arise?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Hardware peripherals are memory-mapped at fixed datasheet addresses (e.g., `0x40020000U`). Casting them allows direct register access, though the exact addresses and bus widths are chip-specific and non-portable across different MCUs.
</details>

---

**30. How do you systematically read a complex pointer declaration?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Use the **Right-Left / Spiral Rule**: start at the variable name, look right until a closing parenthesis, then look left, respecting that `[]` and `()` bind tighter than `*`.
</details>

---
---

## 3. Arrays & Strings (31–42)

**31. What is the difference between an array and a pointer?**
<details><summary><code><b>💡 See Solution</b></code></summary>

An **array** is a contiguous block of memory allocated for multiple elements of the same type; its name represents the whole array and cannot be reassigned. A **pointer** is a single variable holding a memory address, which can be reassigned to point elsewhere.
</details>

---

**32. When does an array expression decay into a pointer, and what are the exceptions?**
<details><summary><code><b>💡 See Solution</b></code></summary>

In most expressions (like passing an array to a function), the array name decays into a pointer to its first element (`&arr[0]`). The three main exceptions are:
- When used with `sizeof(arr)`
- When used with the address-of operator `&arr`
- When initializing a `char` array with a string literal (`char a[] = "hi";`)
</details>

---

**33. Why can `sizeof(array)` and `sizeof(pointer)` differ?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`sizeof(array)` returns the total number of bytes occupied by *all* elements in the array. `sizeof(pointer)` returns only the size of the pointer variable itself (typically 4 bytes on a 32-bit MCU, or 8 bytes on a 64-bit CPU).
</details>

---

**34. What happens to an array parameter in a function declaration?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It automatically decays into a pointer. `void func(int arr[10])` is treated by the compiler identically to `void func(int *arr)`, so `sizeof(arr)` inside the function gives the size of a pointer, not the array.
</details>

---

**35. How are multidimensional arrays laid out in memory?**
<details><summary><code><b>💡 See Solution</b></code></summary>

C stores multidimensional arrays in **row-major order**: all elements of row 0 are placed contiguously in memory, followed immediately by row 1, then row 2, and so on.
</details>

---

**36. Explain the difference between `char a[] = "hello";` and `char *p = "hello";`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- `char a[] = "hello";` creates a mutable array on the stack (or data section) initialized with a copy of `"hello"`. You can safely modify `a[0] = 'H';`.
- `char *p = "hello";` points directly to a read-only string literal (usually in Flash/`.rodata`). Attempting `p[0] = 'H';` is Undefined Behavior and may crash or fault.
</details>

---

**37. Why must a C string end in `\0`?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because C does not store string lengths separately. Library functions (`strlen`, `strcpy`, `printf`) read byte by byte until they encounter the null terminator `'\0'` to know where the string ends.
</details>

---

**38. Compare `strlen()` and `sizeof()` for a string array.**
<details><summary><code><b>💡 See Solution</b></code></summary>

For `char s[] = "abc";`:
- `strlen(s)` returns `3` (counts characters up to, not including, `'\0'`).
- `sizeof(s)` returns `4` (total bytes allocated, including `'\0'`).
</details>

---

**39. What are the risks of `strcpy()` and `strcat()`?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Neither function checks the size of the destination buffer. If the source string is too long, they write past the end of the buffer, causing a **buffer overflow** (memory corruption or security vulnerabilities).
</details>

---

**40. What is the difference between `memcpy()` and `memmove()`?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Both copy `N` bytes between memory regions, but `memcpy()` assumes the source and destination **do not overlap** (Undefined Behavior if they do). `memmove()` safely handles overlapping regions by copying from the appropriate direction.
</details>

---

**41. Why is overlapping source/destination memory a problem for `memcpy()`?**
<details><summary><code><b>💡 See Solution</b></code></summary>

If `memcpy()` copies forward byte by byte while the destination starts inside the source region, it overwrites source bytes before they have been read, corrupting the copied data.
</details>

---

**42. How would you reverse a string in place without another array?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Use two indices/pointers: one at the start (`left = 0`) and one at the end (`right = len - 1`). Swap the characters at `left` and `right`, move them toward each other (`left++`, `right--`), and stop when `left >= right`.
</details>

---

---

## 4. `const`, `volatile`, `static`, & `extern` (43–57)

**43. What does `const` mean in C?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It tells the compiler that the object (or data accessed through a pointer) is read-only and should not be modified through that identifier.
</details>

---

**44. Does `const` guarantee physically read-only memory?**
<details><summary><code><b>💡 See Solution</b></code></summary>

No. It is primarily a compile-time contract. While embedded linkers often place global `const` data in Flash (ROM), a local `const` variable lives on the stack (RAM) and can still be modified (though doing so via casting away `const` is Undefined Behavior).
</details>

---

**45. Explain pointer-to-const versus const-pointer.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Pointer-to-const** (`const int *p`): The pointer can point to different addresses, but you cannot modify the value it points to via `*p`.
- **Const-pointer** (`int *const p`): The pointer is locked to one address forever, but you can modify the value stored at that address.
</details>

---

**46. What does `volatile` tell the compiler?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It tells the compiler that a variable's value can change at any time outside the current code's normal execution flow, so the compiler **must not optimize away, cache in a CPU register, or reorder** reads and writes to that variable.
</details>

---

**47. Name three embedded situations where `volatile` may be required.**
<details><summary><code><b>💡 See Solution</b></code></summary>

1. Memory-mapped hardware registers (status, data, control).
2. Global flags/variables modified inside an Interrupt Service Routine (ISR) and read in `main()`.
3. Variables modified by another thread/task or DMA controller in shared memory (when not using higher-level atomic/OS primitives).
</details>

---

**48. Why are memory-mapped hardware registers commonly `volatile`?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because hardware can change a register value independently of the CPU (e.g., a UART status flag setting when a byte arrives). Without `volatile`, the compiler might read the register once and reuse the stale cached value in an infinite loop.
</details>

---

**49. Why might an ISR-modified variable need `volatile`?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because the compiler cannot see when an asynchronous interrupt will fire. Without `volatile`, a loop like `while (!flag) {}` in `main()` can be optimized into an infinite loop `while (1) {}`.
</details>

---

**50. Does `volatile` make an operation atomic?**
<details><summary><code><b>💡 See Solution</b></code></summary>

**No.** A `volatile` read-modify-write operation like `counter++` still compiles into separate load, increment, and store instructions. An interrupt can still strike in between and corrupt the value.
</details>

---

**51. Does `volatile` make code thread-safe?**
<details><summary><code><b>💡 See Solution</b></code></summary>

**No.** Thread safety requires synchronization primitives (mutexes, semaphores, critical sections, or hardware atomics) to prevent race conditions and ensure memory ordering across tasks/cores.
</details>

---

**52. Can an object be both `const` and `volatile`? Give a hardware example.**
<details><summary><code><b>💡 See Solution</b></code></summary>

**Yes.** A **read-only hardware status register** or timer counter register is `const volatile`: software must not write to it (`const`), yet the hardware changes it constantly so every read must actually access the register (`volatile`).
</details>

---

**53. Explain `volatile uint32_t * const reg`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

A **constant pointer** (`* const reg`—the register address itself cannot change) pointing to a **volatile 32-bit unsigned integer** (the hardware register contents can change unexpectedly).
</details>

---

**54. What happens to the lifetime of a static local variable?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Its lifetime extends to the **entire execution of the program** (stored in `.data` or `.bss` instead of the stack), while its scope remains limited to the function where it is declared. It retains its value between calls.
</details>

---

**55. What does `static` mean for a file-scope variable?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It gives the variable **internal linkage**, meaning it is visible only inside that `.c` file and cannot be accessed by other files via `extern`.
</details>

---

**56. What does `static` mean for a function?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It gives the function **internal linkage**, restricting it to be called only within the `.c` file where it is defined—useful for private driver helper functions and avoiding naming collisions.
</details>

---

**57. What does `extern` mean, and how do two `.c` files safely share a global variable?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`extern` declares a variable or function defined in another translation unit without allocating new storage. To share safely:
1. Define it once in `fileA.c` (e.g., `int sys_tick = 0;`).
2. Declare it in `fileA.h` (e.g., `extern int sys_tick;`).
3. `#include "fileA.h"` in `fileB.c`.
</details>

---

---

## 5. Memory Layout & Dynamic Memory (58–70)

**58. Explain `.text`, read-only data, `.data`, `.bss`, heap, and stack.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **`.text`:** Executable program instructions (Flash).
- **`.rodata`:** Read-only constants and string literals (Flash).
- **`.data`:** Initialized global and `static` variables (RAM, copied from Flash at startup).
- **`.bss`:** Uninitialized or zero-initialized global and `static` variables (RAM, zeroed at startup).
- **Heap:** Dynamically allocated memory (`malloc`/`free`).
- **Stack:** Local variables, function arguments, and return addresses.
</details>

---

**59. Where does an initialized global typically live?**
<details><summary><code><b>💡 See Solution</b></code></summary>

In the **`.data`** section in RAM (with its initial values stored in Flash and copied over by startup code before `main()`).
</details>

---

**60. Where does an uninitialized global/static typically live?**
<details><summary><code><b>💡 See Solution</b></code></summary>

In the **`.bss`** section in RAM, which is cleared to zero by the startup code before `main()`.
</details>

---

**61. Where does a string literal typically live?**
<details><summary><code><b>💡 See Solution</b></code></summary>

In the **`.rodata`** (read-only data) section, typically placed in Flash/ROM on microcontrollers.
</details>

---

**62. What happens to automatic locals when a function returns?**
<details><summary><code><b>💡 See Solution</b></code></summary>

The stack pointer is restored, popping the function's stack frame. Those variables' memory is reclaimed and can be overwritten by subsequent function calls.
</details>

---

**63. What is a stack frame?**
<details><summary><code><b>💡 See Solution</b></code></summary>

The block of memory pushed onto the stack for a single function call, holding its local variables, saved registers, arguments, and return address.
</details>

---

**64. What causes stack overflow in an embedded system?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Deep/unbounded recursion, allocating very large local arrays on the stack, deeply nested interrupts, or setting an RTOS task's stack size too small.
</details>

---

**65. Explain `malloc()`, `calloc()`, `realloc()`, and `free()`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- `malloc(size)`: Allocates `size` bytes of uninitialized heap memory.
- `calloc(n, size)`: Allocates memory for `n` elements and initializes all bytes to zero.
- `realloc(ptr, new_size)`: Resizes a previously allocated block (moving it if needed).
- `free(ptr)`: Returns allocated memory back to the heap.
</details>

---

**66. Compare `malloc()` and `calloc()`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

`malloc()` takes total bytes and leaves contents uninitialized (garbage). `calloc()` takes element count and element size, and guarantees the allocated memory is zero-initialized (slightly slower).
</details>

---

**67. What is a memory leak?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Allocating heap memory with `malloc`/`calloc` and losing the pointer to it (or forgetting to call `free()`), so that memory can never be reclaimed until the system resets.
</details>

---

**68. Explain use-after-free, double-free, and dangling pointers.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Dangling pointer:** A pointer still holding the address of freed/destroyed memory.
- **Use-after-free:** Reading or writing through a dangling pointer after `free()`.
- **Double-free:** Calling `free()` twice on the same address, corrupting the heap allocator's metadata.
</details>

---

**69. What is heap fragmentation?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Over time, repeated allocations and frees of varying sizes leave tiny unusable gaps scattered across the heap. Even though total free RAM may be large, a request for a single contiguous block can fail.
</details>

---

**70. Why do many safety-critical or constrained embedded systems restrict dynamic allocation after initialization?**
<details><summary><code><b>💡 See Solution</b></code></summary>

To guarantee **determinism** (predictable execution time), prevent **heap fragmentation**, avoid out-of-memory runtime failures, and eliminate memory leaks/double-frees in systems expected to run continuously for years.
</details>

---
---

## 6. Structures, Unions, Enums, & Alignment (71–82)

**71. What is structure padding, and why is it inserted?**
<details><summary><code><b>💡 See Solution</b></code></summary>

The compiler inserts unused "dummy" bytes between struct members (and at the end of the struct) so that each member starts at an address matching its natural alignment requirement, allowing the CPU to access it faster or without faulting.
</details>

---

**72. What is data alignment?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Data alignment means placing a data type in memory at an address that is a multiple of its size (e.g., a 4-byte `uint32_t` placed at an address divisible by 4).
</details>

---

**73. Given `struct A { char a; int b; char c; };`, what information is needed before asserting its exact size?**
<details><summary><code><b>💡 See Solution</b></code></summary>

You need the platform's **`sizeof(int)`** and the **alignment requirements** of `int` (typically 4 bytes on 32-bit/64-bit systems, yielding a padded size of 12 bytes: `a` + 3 pad + `b` + `c` + 3 pad).
</details>

---

**74. How can member order reduce padding?**
<details><summary><code><b>💡 See Solution</b></code></summary>

By ordering struct members from **largest alignment to smallest** (e.g., `uint64_t` / pointers $\rightarrow$ `uint32_t` $\rightarrow$ `uint16_t` $\rightarrow$ `uint8_t`). In `struct A { int b; char a; char c; };`, the size drops from 12 bytes to 8 bytes.
</details>

---

**75. Compare a structure and a union.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Struct:** Every member has its own separate memory address; total size is the sum of all members plus padding.
- **Union:** All members share the **exact same starting memory address**; writing to one member overwrites the others.
</details>

---

**76. How is union size determined?**
<details><summary><code><b>💡 See Solution</b></code></summary>

The size of a union is the size of its **largest member**, rounded up to a multiple of the union's strictest alignment requirement.
</details>

---

**77. Where can unions be useful in embedded programming?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Representing hardware registers that can be accessed either as a full 32-bit word or via individual bit-fields, saving RAM when storing mutually exclusive message types, or inspecting raw packet bytes.
</details>

---

**78. What risks come with packed structures?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Packing (`__attribute__((packed))`) removes padding, which can cause **unaligned memory accesses**. On some CPUs this slows down execution; on others (like ARM Cortex-M0) it triggers a **HardFault**.
</details>

---

**79. Why can unaligned access be problematic on some processors?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Memory buses fetch data in fixed-width aligned words (e.g., 4 bytes at a time). Reading an unaligned 32-bit value requires either two separate bus transactions plus shifting (performance penalty) or triggers a hardware fault if the CPU lacks unaligned access support.
</details>

---

**80. What is an `enum`, and when is it better than numeric macros?**
<details><summary><code><b>💡 See Solution</b></code></summary>

An `enum` defines a set of named integer constants. It is better than `#define` macros for related states/error codes because it provides better readability, shows up by name inside debuggers (GDB), and allows compilers to warn on missing `switch` cases.
</details>

---

**81. What does `typedef` do? Does it create a fundamentally distinct C type?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`typedef` creates an **alias** (nickname) for an existing type to improve readability (e.g., `typedef uint32_t reg32_t;`). It does **not** create a new distinct type—the compiler treats the alias identically to the underlying type.
</details>

---

**82. What does `offsetof()` do, and where is it useful?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Defined in `<stddef.h>`, `offsetof(type, member)` returns the byte offset of a member from the start of its struct. It is useful for verifying hardware register maps, serialization, and kernel-style `container_of` macros.
</details>

---

---

## 7. Bit Manipulation (83–97)

**83. How do you set the nth bit?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`reg |= (1U << n);`
</details>

---

**84. How do you clear the nth bit?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`reg &= ~(1U << n);`
</details>

---

**85. How do you toggle the nth bit?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`reg ^= (1U << n);`
</details>

---

**86. How do you test whether the nth bit is set?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`if ((reg & (1U << n)) != 0U)` or `((reg >> n) & 1U)`
</details>

---

**87. How would you count set bits in a 32-bit integer?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Use Brian Kernighan's algorithm: loop `while (x != 0U) { x &= (x - 1U); count++; }`. It runs only as many iterations as there are set bits (`1`s).
</details>

---

**88. How do you test whether a nonzero unsigned value is a power of two efficiently?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`(x != 0U) && ((x & (x - 1U)) == 0U)`
</details>

---

**89. Explain `x &= (x - 1);`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

It clears the **lowest (rightmost) set bit** in `x` while leaving all higher bits unchanged.
</details>

---

**90. How do you extract bits `[7:4]` from a register?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`uint32_t field = (reg >> 4) & 0xFU;`
</details>

---

**91. How do you update bits `[7:4]` without changing other bits?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Clear the field first, then OR in the new masked and shifted value:
`reg = (reg & ~(0xFU << 4)) | ((val & 0xFU) << 4);`
</details>

---

**92. How do you swap upper and lower nibbles of an 8-bit value?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`uint8_t swapped = (uint8_t)((x << 4) | (x >> 4));`
</details>

---

**93. How would you reverse bits in an 8-bit value?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Loop 8 times: shift `res` left by 1, OR in `x & 1U`, and shift `x` right by 1. (Or use a 256-byte lookup table for $O(1)$ speed.)
</details>

---

**94. How do you set multiple register bits with a mask?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`reg |= MASK;` (e.g., `reg |= (1U << 3) | (1U << 5);`).
</details>

---

**95. What is risky about shifting by at least the width of the promoted operand?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It is **Undefined Behavior** in C (e.g., `1U << 32` on a 32-bit `unsigned int`). Compilers may produce garbage, zero, or wrap the shift count depending on CPU instructions.
</details>

---

**96. Compare logical and arithmetic right shift; what does C guarantee for negative signed values?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Logical right shift:** Fills vacated left bits with `0`.
- **Arithmetic right shift:** Fills vacated left bits with the sign bit (`1` for negative numbers) to preserve the sign.
For negative signed integers, right-shifting is **implementation-defined** in C.
</details>

---

**97. Why are unsigned types usually better for bit manipulation?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because bitwise shifts and masks on unsigned types are completely well-defined—there are no sign-bit propagation surprises or implementation-defined right-shift behaviors.
</details>

---

---

## 8. Endianness & Byte Manipulation (98–104)

**98. Explain little-endian and big-endian byte order.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Little-endian:** Least significant byte (LSB) is stored at the lowest memory address (e.g., `0x12345678` stored as `78 56 34 12`). Used by ARM Cortex-M and x86.
- **Big-endian:** Most significant byte (MSB) is stored at the lowest memory address (`12 34 56 78`). Common in network protocols.
</details>

---

**99. How would you write a portable runtime endianness check?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Assign `uint32_t x = 1U;`, cast `&x` to `uint8_t *`, and check the first byte: if `*((uint8_t *)&x) == 1U`, the system is **little-endian**; otherwise, **big-endian**.
</details>

---

**100. Does endianness change an integer’s numeric value or its in-memory byte representation?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Only its **in-memory byte representation**. The numeric value inside a CPU register or during C arithmetic/bit-shifting is always the same.
</details>

---

**101. How do you byte-swap a 32-bit unsigned value?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`((x & 0x000000FFU) << 24) | ((x & 0x0000FF00U) << 8) | ((x & 0x00FF0000U) >> 8) | ((x & 0xFF000000U) >> 24)`
</details>

---

**102. How can you extract bytes from a `uint32_t` without relying on host endianness?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Use bit shifts and masks: `byte0 = (uint8_t)(x & 0xFFU);`, `byte1 = (uint8_t)((x >> 8) & 0xFFU);`, etc. Bitwise shifts always operate on the value, not memory order.
</details>

---

**103. What is network byte order?**
<details><summary><code><b>💡 See Solution</b></code></summary>

**Big-endian**—the standard byte order used for multi-byte fields in networking protocols (TCP/IP, Ethernet, etc.).
</details>

---

**104. How do you safely reconstruct a 32-bit big-endian protocol value from four bytes?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`uint32_t val = ((uint32_t)buf[0] << 24) | ((uint32_t)buf[1] << 16) | ((uint32_t)buf[2] << 8) | (uint32_t)buf[3];`
</details>

---

---

## 9. Macros & Preprocessor (105–115)

**105. Compare a macro and a function.**
<details><summary><code><b>💡 See Solution</b></code></summary>

A **macro** performs blind text substitution before compilation (zero call overhead, but no type checking, larger code size if repeated, and side-effect bugs). A **function** is compiled once, enforces strict type checking, and is easy to step through in a debugger.
</details>

---

**106. What is wrong with `#define SQUARE(x) x*x`?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Lack of parentheses causes operator precedence bugs: `SQUARE(1 + 2)` expands to `1 + 2 * 1 + 2`, which evaluates to `5` instead of `9`.
</details>

---

**107. Why is `SQUARE(i++)` dangerous even if the macro is parenthesized?**
<details><summary><code><b>💡 See Solution</b></code></summary>

`((i++) * (i++))` evaluates `i++` **twice** in the same expression without a sequence point, causing **Undefined Behavior** and unexpected double-incrementing.
</details>

---

**108. Why should macro parameters and the full macro expression be parenthesized?**
<details><summary><code><b>💡 See Solution</b></code></summary>

To prevent surrounding operators from binding tighter than the operators inside the macro (e.g., `#define ADD(a, b) ((a) + (b))`).
</details>

---

**109. What is conditional compilation?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Including or excluding blocks of source code before compilation based on preprocessor conditions (e.g., debug logging, different MCU boards, or platform-specific drivers).
</details>

---

**110. Explain `#if`, `#ifdef`, `#ifndef`, `#elif`, and `#endif`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- `#ifdef X`: True if macro `X` is defined.
- `#ifndef X`: True if macro `X` is *not* defined.
- `#if expr` / `#elif expr`: Evaluates constant integer expressions.
- `#endif`: Closes the conditional block.
</details>

---

**111. What problem do header guards solve?**
<details><summary><code><b>💡 See Solution</b></code></summary>

They (`#ifndef HEADER_H` / `#define HEADER_H` / `#endif`) prevent a header file from being included multiple times in the same `.c` file, avoiding "redefinition" compiler errors.
</details>

---

**112. Compare `#define` constants, `const` objects, and `enum` constants.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- `#define`: Untyped text replacement; invisible to the debugger.
- `const`: Typed, scoped, visible in debuggers, can have an address taken (stored in Flash/ROM if global).
- `enum`: Typed integer constants, scoped, visible in debuggers, ideal for grouped states/options.
</details>

---

**113. What do `#` and `##` do in the preprocessor?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- `#` (**stringification**): Converts a macro argument into a string literal (`#x` $\rightarrow$ `"x"`).
- `##` (**token pasting**): Concatenates two tokens into a single identifier (`a##b` $\rightarrow$ `ab`).
</details>

---

**114. What is a multi-statement macro, and why use `do { ... } while (0)`?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Wrapping multiple statements inside `do { stmt1; stmt2; } while (0)` makes the macro behave as a **single safe statement** when followed by a semicolon, preventing subtle bugs inside `if (...) MACRO(); else ...` blocks.
</details>

---

**115. When is an `inline` function preferable to a function-like macro?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Almost always! An `inline` function gives the same zero-overhead performance as a macro when optimized, while adding **type checking, proper scoping, single evaluation of arguments, and clean debugging**.
</details>

---
---

## 10. Functions, Callbacks, & State Machines (116–124)

**116. Does C support pass-by-reference, or only pass-by-value?**
<details><summary><code><b>💡 See Solution</b></code></summary>

C strictly supports **pass-by-value** only. To achieve pass-by-reference behavior (modifying a caller's variable), you pass a **pointer** to that variable—the pointer address itself is still passed by value.
</details>

---

**117. What happens conceptually during a normal function call?**
<details><summary><code><b>💡 See Solution</b></code></summary>

The caller places arguments into registers (or onto the stack), saves the return address (e.g., Link Register `LR` on ARM), and jumps to the callee's code. The callee creates its stack frame, runs, places the return value in a register, tears down its frame, and jumps back to the return address.
</details>

---

**118. What are the benefits and risks of recursion in embedded systems?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Benefits:** Clean, concise code for tree/graph or divide-and-conquer problems.
- **Risks:** Each recursive call consumes a new stack frame. On memory-constrained microcontrollers with small fixed stacks, unbounded or deep recursion causes **stack overflow**, silent memory corruption, or a HardFault.
</details>

---

**119. Why is recursion prohibited in some embedded projects?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Safety-critical standards (like MISRA C) forbid or restrict recursion because it makes **worst-case stack depth** and execution timing hard to prove statically at compile time.
</details>

---

**120. What is a callback function?**
<details><summary><code><b>💡 See Solution</b></code></summary>

A function passed as an argument (via a function pointer) to another module or driver, so that lower-level code can notify or invoke upper-level application code when an event occurs (e.g., `uart_rx_callback()`).
</details>

---

**121. How would you design a function-pointer table for device events?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Define an `enum` of events (e.g., `EVT_INIT`, `EVT_TX_DONE`, `EVT_ERROR`) and a `const` array of function pointers indexed by that enum:
`static void (*const event_table[])(void) = { handle_init, handle_tx_done, handle_error };`
Check bounds and `NULL` before invoking `event_table[evt]();`.
</details>

---

**122. How can function pointers implement a state machine?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Represent each state as a function with a common signature (`void state_fn(void)`), and maintain a `current_state` function pointer (or a state table indexed by `enum state_t`). On each tick or event, call `current_state();` and update the pointer to transition states.
</details>

---

**123. What is a reentrant function?**
<details><summary><code><b>💡 See Solution</b></code></summary>

A function that can be safely interrupted mid-execution and called again (by an ISR or another RTOS task) before the first call finishes, without corrupting data or producing wrong results.
</details>

---

**124. What makes a function non-reentrant?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Using **shared global or `static` variables** without protection, returning a pointer to a static buffer (like `strtok()`), modifying shared hardware registers directly, or calling other non-reentrant functions.
</details>

---

---

## 11. Memory-Mapped I/O & Embedded C (125–134)

**125. What is memory-mapped I/O?**
<details><summary><code><b>💡 See Solution</b></code></summary>

An architecture where hardware peripheral registers (GPIO, UART, Timers, ADC) are assigned specific addresses in the same address space as RAM/Flash. Reading or writing those addresses using normal pointer operations communicates directly with the hardware.
</details>

---

**126. Why can’t peripheral registers always be handled like ordinary RAM?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because reading or writing a peripheral register can have **hardware side effects** (e.g., reading a UART RX register clears the "data ready" flag and pops a byte), some bits are read-only/write-only, and hardware can change register values asynchronously without CPU writes.
</details>

---

**127. Explain `volatile uint32_t * const GPIO_REG = (volatile uint32_t *)0x40000000u;`.**
<details><summary><code><b>💡 See Solution</b></code></summary>

It defines a **constant pointer** (`* const GPIO_REG`) locked to the fixed hardware address `0x40000000`, pointing to a **volatile 32-bit unsigned integer** so the compiler never caches or eliminates accesses to that peripheral register.
</details>

---

**128. How do you set a GPIO control bit without intentionally changing other bits in a normal read/write register?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Use a bitwise OR assignment with a mask: `*GPIO_REG |= (1U << PIN_NUM);` (or use a dedicated atomic set/reset register like STM32's `BSRR` if the hardware provides one).
</details>

---

**129. What is a read-modify-write operation?**
<details><summary><code><b>💡 See Solution</b></code></summary>

A three-step sequence: (1) read the current register value into a CPU register, (2) modify specific bits (using `&`, `|`, or `^`), and (3) write the new value back to the register.
</details>

---

**130. Why can read-modify-write be unsafe for certain registers or concurrent execution contexts?**
<details><summary><code><b>💡 See Solution</b></code></summary>

If an interrupt or another task modifies the same register between step (1) read and step (3) write, step (3) will overwrite and **lose** that update. It is also unsafe for write-only or write-1-to-clear registers.
</details>

---

**131. What are write-one-to-clear registers, and why can ordinary read-modify-write be wrong?**
<details><summary><code><b>💡 See Solution</b></code></summary>

A **W1C** register clears a status/interrupt flag when software writes a `1` to that bit (writing `0` has no effect). If you do `REG |= (1U << 2);`, you accidentally write `1` back to *other* already-set flag bits and unintentionally clear them! Instead, write `REG = (1U << 2);`.
</details>

---

**132. Why can missing `volatile` break polling of asynchronously changing status registers?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Without `volatile`, the compiler assumes the register's memory location never changes inside `while ((*STATUS & READY) == 0);`. It reads `*STATUS` once before the loop and turns it into an infinite loop if it was initially `0`.
</details>

---

**133. Why must the peripheral datasheet guide register manipulation?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because the datasheet / reference manual specifies the exact bit definitions, reset values, access types (RO, WO, RW, W1C), required clock gating, and errata/timing constraints for each register.
</details>

---

**134. What can happen if reserved register bits are modified?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Hardware behavior is undefined—it can trigger unintended test modes, lock up the peripheral, cause spurious faults, or break compatibility with future silicon revisions of the chip.
</details>

---

---

## 12. Interrupts, Concurrency, & Atomicity (135–142)

**135. How should a global flag written by an ISR and read by `main()` be declared, and why?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Declare it **`volatile`** (e.g., `volatile uint8_t data_ready = 0;`) so the compiler always reads the latest value from memory instead of caching it in a CPU register.
</details>

---

**136. Why is `volatile` alone insufficient for read-modify-write shared with an ISR?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Because `volatile` only prevents compiler caching/reordering; it does **not** make a multi-instruction read-modify-write (like `count++`) atomic. An ISR firing mid-operation still causes a race condition.
</details>

---

**137. What is an atomic operation?**
<details><summary><code><b>💡 See Solution</b></code></summary>

An operation that executes completely in a single indivisible step—no interrupt or other thread can observe it half-finished or interleave with it.
</details>

---

**138. What is a race condition?**
<details><summary><code><b>💡 See Solution</b></code></summary>

A bug where the program's outcome depends on the unpredictable timing or interleaving of interrupts, threads, or DMA accesses competing for the same shared variable or hardware resource.
</details>

---

**139. What is a critical section?**
<details><summary><code><b>💡 See Solution</b></code></summary>

A short block of code that accesses a shared resource and must execute without interruption—typically protected by briefly disabling interrupts (bare-metal) or acquiring a mutex/semaphore (RTOS).
</details>

---

**140. Why should ISRs be short?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Long ISRs increase **interrupt latency** for all other interrupts of equal or lower priority, starve the main loop/RTOS tasks, and can cause missed real-time deadlines or buffer overruns.
</details>

---

**141. Why are blocking operations inappropriate in an ISR?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Operations like `delay_ms()`, waiting on a mutex, or calling `printf()` can stall the CPU inside interrupt context—potentially causing **deadlock** if the event being waited on requires another interrupt or task to run.
</details>

---

**142. How would you safely exchange data between an ISR and main-loop/task context?**
<details><summary><code><b>💡 See Solution</b></code></summary>

- For a simple event: set a `volatile` flag or use an RTOS task notification / binary semaphore (`FromISR` API).
- For streams of bytes/structs: push data inside the ISR into a **ring buffer** or RTOS **queue**, and process it in the main loop or a worker task.
</details>

---

---

## 13. Undefined Behavior, Compiler, & Optimization (143–150)

**143. What is undefined behavior? Give five examples.**
<details><summary><code><b>💡 See Solution</b></code></summary>

Code for which the C standard imposes **no requirements**—the compiler can do anything (crash, corrupt data, or optimize code away). Five examples:
1. Signed integer overflow
2. Dereferencing a `NULL` or dangling pointer
3. Out-of-bounds array indexing
4. Reading an uninitialized local variable
5. Modifying a string literal (`char *p = "hi"; p[0] = 'H';`)
</details>

---

**144. Compare undefined, unspecified, and implementation-defined behavior.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Undefined behavior (UB):** Illegal/erroneous C; anything can happen (e.g., divide by zero).
- **Unspecified behavior:** Multiple valid choices exist, and the compiler doesn't have to document which one it picks (e.g., order of evaluation of function arguments).
- **Implementation-defined:** Behavior depends on the compiler/platform, and the compiler **must document** its choice (e.g., `sizeof(int)`, whether plain `char` is signed).
</details>

---

**145. Why is reading an uninitialized automatic variable serious?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It contains indeterminate garbage from previous stack frames, causing non-reproducible bugs, failed branches, and Undefined Behavior (compilers can even optimize based on assuming it is never read uninitialized).
</details>

---

**146. Why can buggy code work at `-O0` and fail when optimized?**
<details><summary><code><b>💡 See Solution</b></code></summary>

At `-O0`, the compiler keeps variables in memory and generates literal instructions. At `-O2`/`-Os`, it aggressively removes dead code, caches non-`volatile` variables in registers, reorders instructions, and exploits Undefined Behavior assumptions—exposing latent bugs.
</details>

---

**147. What can a compiler optimize when it proves a computation has no observable effect?**
<details><summary><code><b>💡 See Solution</b></code></summary>

It can completely eliminate the computation (**dead-code elimination**)—for example, deleting an empty delay loop `for (int i = 0; i < 10000; i++) {}` if `i` is not `volatile`.
</details>

---

**148. Explain preprocessing → compilation → assembly → linking.**
<details><summary><code><b>💡 See Solution</b></code></summary>

1. **Preprocessing:** Expands `#include`, `#define`, and `#ifdef` into pure C.
2. **Compilation:** Translates C code into target-architecture assembly code.
3. **Assembly:** Converts assembly instructions into machine code object files (`.o`).
4. **Linking:** Combines all `.o` files and libraries, resolves external symbols, and places sections (`.text`, `.data`, `.bss`) into Flash/RAM using the linker script to produce the final firmware (`.elf`/`.bin`).
</details>

---

**149. Compare compiler, linker, and runtime errors; give an example of each.**
<details><summary><code><b>💡 See Solution</b></code></summary>

- **Compiler error:** Syntax or type error in a single `.c` file (e.g., missing semicolon or undeclared variable).
- **Linker error:** Missing or duplicate symbol definition across `.o` files (e.g., `undefined reference to 'foo'`).
- **Runtime error:** Code builds cleanly but fails while running on hardware (e.g., HardFault from NULL dereference, stack overflow, or buffer overrun).
</details>

---

**150. A firmware image works in debug but fails in release. How would you investigate undefined behavior, missing `volatile`, races, timing, corruption, stack usage, warnings, and generated assembly?**
<details><summary><code><b>💡 See Solution</b></code></summary>

Use a systematic checklist:
1. Enable strict warnings (`-Wall -Wextra -Werror`) and run static analysis / sanitizers.
2. Audit all hardware register pointers and ISR-shared flags for missing `volatile` and critical sections.
3. Check `.map` file and stack high-water marks for stack overflow or RAM overlap.
4. Test with optimization levels (`-O0`, `-O1`, `-O2`, `-Os`) to isolate whether timing or compiler optimizations trigger the bug.
5. Inspect generated assembly (`.list` / `objdump`) and check fault status registers (e.g., `CFSR`/`HFSR` on ARM Cortex-M) to pinpoint the exact faulting instruction.
</details>

---

---

## 📚 Related Resources

- [C & Embedded C Fundamentals](c-fundamentals.md)
- [Embedded C Coding Challenges](coding-challenges.md)
- [Barr Group Embedded C Coding Standard](https://barrgroup.com/sites/default/files/barr_c_coding_standard_2018.pdf)
- [Embedded Artistry: Bad C Analysis](https://embeddedartistry.com/blog/2017/06/05/interview-question-breakdown-bad-c-analysis/)