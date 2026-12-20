# 💻 Embedded C Coding Challenges (55 Practical Tasks)

A hands-on workbook to build real firmware implementation and debugging skills. Don't just read the answers—write, compile, break, and test every exercise yourself.

> **Companion guides:** Review the theory in [C Fundamentals](c-fundamentals.md) first, and pair these exercises with [Interview Q&A](interview-qna.md).

---

## 🛠️ How to Practice Each Challenge

For every problem below, follow this 5-step engineering routine:
1. **Write from scratch:** Solve it without copying a reference solution.
2. **State assumptions:** Define input limits, `NULL` handling, and error return values.
3. **Compile strictly:** Use `-Wall -Wextra -Werror` (zero warnings allowed).
4. **Test edge cases:** Try `0`, max values, empty buffers, single-element arrays, and invalid pointers.
5. **Explain trade-offs:** Note time/space complexity, RAM usage, atomicity, and determinism.

---

## 1. Bit Manipulation & Register Access (1–15)

1. Write a function to set the $n$-th bit of a `uint32_t` value.
2. Create four separate functions to **set**, **clear**, **toggle**, and **read** a specific bit position.
3. Set bits `4–7` of a 32-bit register to `1` without altering any other bits.
4. Replace bits `[11:8]` of a register with a given 4-bit value while preserving surrounding bits.
5. Count the total number of set bits (`1`s) in a `uint32_t` integer.
6. Reverse the order of all 32 bits in an unsigned integer.
7. Swap the upper and lower 4-bit nibbles of a `uint8_t` byte (e.g., `0xAB` $\rightarrow$ `0xBA`).
8. Swap every odd-positioned bit with its adjacent even-positioned bit in a `uint32_t`.
9. Check if an unsigned integer is a **power of two** without using loops or division.
10. Swap byte order (endianness conversion) to turn `0x12345678` into `0x78563412`.
11. Write safe macros for `SET_BIT`, `CLEAR_BIT`, `TOGGLE_BIT`, and `CHECK_BIT` (watch operator precedence!).
12. Read and write a memory-mapped hardware register at address `0x40001000` using a `volatile` 32-bit pointer.
13. Write a generic helper to update any multi-bit register field using `mask`, `shift`, and `value`.
14. Extract the **3rd byte** (bits `[23:16]`) from a 32-bit unsigned integer.
15. Find the bit index of the first (least significant) set bit in an unsigned integer.

---

## 2. Pointers & Low-Level Memory (16–25)

16. Implement your own `my_memcpy()` without using `<string.h>`.
17. Implement an overlap-safe `my_memmove()`.
18. Implement your own `my_memset()`.
19. Swap two integer variables using pointers.
20. Allocate an `int` array dynamically inside a function, return it to the caller, and safely handle allocation failure.
21. Safely parse a 32-bit little-endian integer from a `uint8_t` byte buffer with strict bounds checking.
22. Write a function taking a double pointer (`int **`) to modify which address the caller's pointer points to.
23. Write a short program demonstrating the difference between a **pointer to an array** and an **array of pointers**.
24. Implement a type-agnostic `generic_swap()` using `void *` and `size_t`.
25. Advance a pointer to the next array element and explain why the byte address jump differs for `uint8_t *` vs. `uint32_t *`.

---

## 3. Strings & Character Buffers (26–35)

26. Implement `my_strlen()` from scratch.
27. Implement `my_strcpy()` and explicitly document the destination buffer-size assumption.
28. Implement `my_strcmp()`.
29. Reverse a string **in place** without allocating a second buffer.
30. Check whether a string is a palindrome.
31. Remove all duplicate characters from a string in place.
32. Find the first non-repeating character in a string.
33. Count the frequency of every character in a string.
34. Reverse the order of **words** in a sentence while keeping each word's letters in the original order.
35. Write a safe copy function that copies at most `dest_size - 1` characters and guarantees null-termination whenever `dest_size > 0`.

---

## 4. Arrays & Algorithmic Thinking (36–45)

36. Find the largest and second-largest **distinct** values in a single pass through an array.
37. Given an array containing numbers from `1` to `N` with exactly one number missing, find the missing value.
38. Remove duplicate elements from a **sorted** array in place.
39. Rotate an array to the right by `K` positions using $O(1)$ extra space.
40. Merge two sorted arrays into a single sorted array.
41. Find the intersection (common elements) of two arrays.
42. Implement iterative **binary search** on a sorted array.
43. Move all zeros to the end of an array while keeping the relative order of non-zero elements intact.
44. Find the maximum sum of any contiguous subarray (Kadane's algorithm).
45. Find the unique element in an array where every other element appears twice, using $O(1)$ extra memory (hint: XOR).

---

## 5. Embedded Firmware Design (46–50)

46. **Ring Buffer (Circular FIFO):** Implement a fixed-size ring buffer with `init()`, `push()`, `pop()`, `isFull()`, and `isEmpty()`.
47. **Finite State Machine (FSM):** Build an `enum` + `switch` state machine with transitions `IDLE → START → RUNNING → ERROR` and `RUNNING → DONE`.
48. **Driver Callback System:** Use function pointers so a low-level driver can register and trigger a user-defined callback on an event.
49. **ISR-to-Main UART Architecture:** Design a UART receive flow where the RX ISR pushes incoming bytes into a ring buffer and the main loop parses them. Explain shared state, `volatile`, atomicity, and why the ISR must stay short.
50. **Fix the Hardware Polling Bug:** Inspect the snippet below, explain why it can hang forever under compiler optimization (`-O2`), and fix the declaration:
    > `uint32_t *status = (uint32_t *)0x40000000;`  
    > `while ((*status & 0x01) == 0) { }`  
    > `printf("Ready\n");`

---

## 6. Debug & Predict the Behavior (51–55)

51. **Dangling Stack Pointer:** Diagnose why returning `&x` below is dangerous and redesign the API cleanly:
    > `int *getValue(void) { int x = 10; return &x; }`

52. **Pass-by-Value Pointer Bug:** Fix `update()` so the caller actually receives the allocated memory, and handle `malloc` failure:
    > `void update(int *p) { p = malloc(sizeof(int)); *p = 100; }`

53. **String Literal Mutation:** Explain whether the following code is valid or causes Undefined Behavior (and why):
    > `char *p = "hello"; p[0] = 'H';`

54. **Heap Memory Audit:** Identify **every** memory bug in these four lines:
    > `int *p = malloc(10 * sizeof(*p));`  
    > `free(p);`  
    > `p[0] = 20;`  
    > `free(p);`

55. **ISR Synchronization:** Diagnose what is missing in this shared-flag example, and explain why adding `volatile` alone does not solve all race conditions:
    > `int flag = 0;`  
    > `void ISR(void) { flag = 1; }`  
    > `int main(void) { while (flag == 0) { } process(); }`

---

## 🚀 Future Roadmap
This starter bank covers **55 core challenges**. Future updates can expand this to 100+ problems by adding board-specific driver tasks, linker/map-file debugging scenarios, and automated unit tests (Unity/CMock).