# Writing an OS in Rust – Working Glossary

Fill the **Why required / Mechanism** column as you progress.  
Keep this file open while you follow each post.

---

## 1. Core Rust Attributes & Syntax for Kernels

| Term / Syntax | Meaning | Why required / Mechanism (fill this) |
|---------------|---------|--------------------------------------|
| `#![no_std]` | Disables the Rust standard library. Kernel cannot rely on OS services. | |
| `#![no_main]` | Disables the normal Rust entry-point chain (`main` + runtime). | |
| `#[panic_handler]` | Marks the function the compiler calls on panic. Must return `!`. | |
| `#[no_mangle]` / `#[unsafe(no_mangle)]` | Prevents name mangling so the linker can find the exact symbol. | |
| `extern "C"` | Uses the C calling convention. | |
| `-> !` | Diverging function (never returns). | |
| `#[repr(u8)]` | Stores enum as a single unsigned byte. | |
| `#[repr(C)]` | Guarantees C-compatible field layout and ordering. | |
| `#[repr(transparent)]` | Makes a newtype have the exact same layout as its single field. | |
| `unsafe` | Marks code that can violate memory safety guarantees. | |
| `static mut` | Global mutable static (later replaced by safer patterns). | |
| `core::` | Subset of the standard library that works without an OS. | |

---

## 2. Boot & Minimal Kernel Terms

| Term | Meaning | Why required / Mechanism (fill this) |
|------|---------|--------------------------------------|
| Freestanding / bare-metal binary | Executable that runs with zero OS underneath. | |
| Bootloader | Loads kernel, switches CPU modes, jumps to `_start`. | |
| `bootimage` crate | Packages kernel + bootloader into a bootable disk image. | |
| Target triple / custom target JSON | Describes CPU + environment (`x86_64-unknown-none`). | |
| Long mode | 64-bit mode on x86_64. | |
| Real mode | 16-bit legacy mode the CPU starts in. | |
| Protected mode | 32-bit mode. | |
| `_start` | Conventional kernel entry-point name. | |
| Linker (`rust-lld`) | Combines object files into the final binary. | |
| `panic = "abort"` | Aborts on panic instead of unwinding. | |

---

## 3. VGA Text Mode

| Term | Meaning | Why required / Mechanism (fill this) |
|------|---------|--------------------------------------|
| VGA text buffer | Hardware memory at physical address `0xb8000` (80×25). | |
| Memory-mapped I/O | Hardware registers appear as normal memory addresses. | |
| `Color` / `ColorCode` | Foreground + background colour packed into one byte. | |
| `ScreenChar` | One character cell: ASCII byte + colour byte. | |
| `Buffer` | The 80×25 array of `ScreenChar`. | |
| `Writer` | Safe interface that tracks cursor and writes to the buffer. | |
| `volatile` | Prevents compiler from optimising away hardware side-effect writes. | |
| Byte literal (`b'H'`) | Creates an ASCII byte value. | |

---

## 4. Testing

| Term | Meaning | Why required / Mechanism (fill this) |
|------|---------|--------------------------------------|
| Custom test framework | `#![test_runner]` + `#[test_case]` (normal harness needs `std`). | |
| QEMU exit device / `isa-debug-exit` | Special port that lets the kernel tell QEMU to shut down with a code. | |
| `bootimage` test support | Runs the kernel in QEMU and reports test results. | |

---

## 5. Interrupts & Exceptions

| Term | Meaning | Why required / Mechanism (fill this) |
|------|---------|--------------------------------------|
| Exception | CPU-generated fault (divide-by-zero, page fault, etc.). | |
| Interrupt | Hardware or software signal that forces a jump to a handler. | |
| IDT (Interrupt Descriptor Table) | Table the CPU consults for the handler of each vector. | |
| `InterruptDescriptorTable` | Type from the `x86_64` crate that represents the IDT. | |
| `extern "x86-interrupt"` | Calling convention that preserves all registers. | |
| Interrupt Stack Frame | Registers the CPU automatically pushes before calling a handler. | |
| Double fault | Exception that occurs while already handling another exception. | |
| Triple fault | Fatal; CPU resets. | |
| IST (Interrupt Stack Table) | Separate stacks for critical handlers (esp. double-fault). | |
| PIC (Programmable Interrupt Controller) | Hardware that routes IRQ lines to the CPU (8259). | |
| Handler / Gate | Function pointer + metadata stored in an IDT entry. | |

---

## 6. Memory Management (Paging)

| Term | Meaning | Why required / Mechanism (fill this) |
|------|---------|--------------------------------------|
| Virtual address | Address the CPU sees (after translation). | |
| Physical address / Frame | Real location in RAM. | |
| Page | Fixed-size block of virtual memory (usually 4 KiB). | |
| Frame | Fixed-size block of physical memory (same size as a page). | |
| Page table | Data structure that maps pages → frames. | |
| 4-level page tables (x86_64) | PML4 → PDPT → PD → PT. Each level has 512 entries. | |
| CR3 | CPU register holding the physical address of the top-level page table. | |
| Identity mapping | Virtual address == physical address. | |
| Frame allocator | Code that hands out free physical frames. | |
| Heap / Allocator | Dynamic memory (`Box`, `Vec`, etc.). | |
| Bump allocator | Simple allocator that only moves a pointer forward. | |
| Linked-list allocator | Can free memory by maintaining a free list. | |
| Fixed-size block allocator | Allocates from fixed-size pools. | |
| `alloc` crate | Provides heap types once a global allocator exists. | |
| `GlobalAlloc` trait | Trait you implement to supply the global allocator. | |

---

## 7. Multitasking (Async/Await)

| Term | Meaning | Why required / Mechanism (fill this) |
|------|---------|--------------------------------------|
| Cooperative multitasking | Tasks voluntarily yield the CPU. | |
| Preemptive multitasking | OS forcibly switches tasks (not in this series). | |
| `Future` trait | Represents a value that may not be ready yet. | |
| `poll` | Checks whether a `Future` is ready (`Ready` or `Pending`). | |
| `Pin` | Guarantees a value will not move in memory. | |
| Executor | Loop that repeatedly polls ready tasks. | |
| Waker | Notifies the executor when a task can make progress. | |
| Async task | Cooperative unit of work. | |

---

## 8. Supporting Crates & Tools

| Crate / Tool | Purpose | Notes (fill this) |
|--------------|---------|-------------------|
| `x86_64` | Safe wrappers for CPU structures (IDT, page tables, registers). | |
| `bootloader` / `bootimage` | Creates the bootable image. | |
| `spin` or `lazy_static` | Global mutable state without `std`. | |
| `volatile` | Memory-mapped hardware access. | |
| `uart_16550` / serial | Debug output when VGA is insufficient. | |
| QEMU | Emulator used for almost all development and testing. | |

---

## How to use this file

1. After finishing each post, return here and fill the empty column for the terms you just used.
2. Add one concrete example or failure mode you personally hit.
3. Keep the file in the same directory as your kernel so it stays with the code.

---

**Personal Progress Log** (optional)

| Date | Module completed | Key insight written in glossary |
|------|------------------|---------------------------------|
|      |                  |                                 |
|      |                  |                                 |
|      |                  |                                 |
