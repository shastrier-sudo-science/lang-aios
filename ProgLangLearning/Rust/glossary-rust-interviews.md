# Rust Interview Glossary Template

Fill every empty cell in your own words.  
Do not copy from any book or solution.

**Recommended order (highest leverage for OS + interviews)**  
1. Ownership / Borrowing / Lifetimes  
2. Concurrency & Async  
3. Unsafe Rust  
4. Core data structures in Rust  
5. Systems / low-level questions  
6. Classic algorithms with Rust idioms

---

## 1. Ownership, Borrowing & Lifetimes (Core of every Rust interview)

| Concept | Meaning / Mechanism (your words) | Common interview question / How to answer | OS connection |
|---------|----------------------------------|-------------------------------------------|---------------|
| Ownership rules | | | |
| Move vs Copy | | | |
| Borrowing rules | | | |
| Mutable vs immutable borrows | | | |
| Lifetime annotations | | | |
| Lifetime elision | | | |
| 'static | | | |
| Lifetime in structs / functions | | | |
| Dangling references | | | |
| Interior mutability | | | |

## 2. Concurrency & Async

| Concept | Meaning / Mechanism (your words) | Common interview question / How to answer | OS connection |
|---------|----------------------------------|-------------------------------------------|---------------|
| Send + Sync | | | |
| Mutex / RwLock | | | |
| Arc | | | |
| Channels (mpsc / crossbeam) | | | |
| async / await | | | |
| Future trait | | | |
| Pin | | | |
| Executor / waker | | | |
| Cooperative vs preemptive | | | |

## 3. Unsafe Rust & Low-Level

| Concept | Meaning / Mechanism (your words) | Common interview question / How to answer | OS connection |
|---------|----------------------------------|-------------------------------------------|---------------|
| unsafe block | | | |
| Raw pointers (*const / *mut) | | | |
| When is unsafe justified | | | |
| Transmute | | | |
| FFI | | | |
| no_std | | | |
| Memory layout / repr | | | |

## 4. Core Data Structures (implement from scratch)

| Structure | Key operations + complexity | Rust-specific points | Common follow-up |
|-----------|-----------------------------|----------------------|------------------|
| Vec | | | |
| Linked List | | | |
| HashMap | | | |
| Binary Tree / BST | | | |
| Graph (adjacency list) | | | |
| Stack / Queue | | | |
| Heap / Priority Queue | | | |

## 5. Systems & OS-Related Interview Topics

| Concept | Meaning / Mechanism (your words) | Typical question | Your OS project link |
|---------|----------------------------------|------------------|----------------------|
| Page tables / virtual memory | | | |
| Interrupts / IDT | | | |
| Kernel vs user space | | | |
| Memory allocation strategies | | | |
| Concurrency in kernels | | | |
| Boot process | | | |

## 6. Classic Algorithm Patterns (Rust style)

| Pattern | When to use | Rust idiom / ownership tip | Example problem type |
|---------|-------------|----------------------------|----------------------|
| Two pointers | | | |
| Sliding window | | | |
| Binary search | | | |
| DFS / BFS | | | |
| Dynamic programming | | | |
| Greedy | | | |
| Backtracking | | | |

## 7. Behavioural + Process

| Topic | What interviewers look for | Your prepared example |
|-------|----------------------------|-----------------------|
| Debugging a hard ownership error | | |
| Explaining a complex lifetime | | |
| Trade-offs you made in a project | | |
| How you learn a new systems concept | | |

---

## How to use this file

1. After reading a section in the official Rust Book or Comprehensive Rust, immediately fill the corresponding rows.
2. For every concept, write one realistic interview question and your 60-second answer.
3. Practise answering out loud while looking only at the left column.

## Personal Progress Log

| Date | Section | Rows filled | Can explain without notes? |
|------|---------|-------------|---------------------------|
|      |         |             |                           |
|      |         |             |                           |
