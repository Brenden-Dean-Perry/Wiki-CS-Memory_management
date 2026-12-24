# Comparing the Approaches

[← Memory Management Guide](../README.md) | [← Previous: Ownership and Borrowing](06-Ownership-and-Borrowing.md) | [Next: Finding and Preventing Problems →](08-Finding-and-Preventing-Problems.md)

Every approach has to answer the same question: **when is it safe to release this memory?** They differ in who answers it, and when.

| Approach | Who decides | When it is decided | Where you pay |
| --- | --- | --- | --- |
| [Manual](04-Manual-and-Scope-Based-Management.md#manual-management) | The programmer | While writing the code | Bugs, review, and debugging |
| [Scope-based](04-Manual-and-Scope-Based-Management.md#scope-based-management-raii) | The language, from scopes | Compile time | Designing clear ownership |
| [Reference counting](05-Garbage-Collection.md#reference-counting) | A counter in each object | Run time, continuously | Small cost on each reference change |
| [Tracing GC](05-Garbage-Collection.md#tracing-collection) | The runtime | Run time, periodically | Processor time, memory, and pauses |
| [Ownership and borrowing](06-Ownership-and-Borrowing.md) | The compiler, from checked rules | Compile time | Learning curve and design limits |

## Which errors each one prevents

This table describes ordinary code: safe Rust, C# without `unsafe`, and modern C++ using smart pointers.

| Error | C (manual) | C++ (scope-based) | C# (tracing GC) | Rust (ownership) |
| --- | --- | --- | --- | --- |
| Memory leak | Not prevented | Mostly prevented, except cycles | Partly: unreachable objects are reclaimed, forgotten references still leak | Mostly prevented, except cycles |
| Use-after-free | Not prevented | Reduced | Prevented | Prevented |
| Double free | Not prevented | Mostly prevented | Prevented | Prevented |
| Buffer overflow | Not prevented | Depends on the operation used | Prevented by bounds checks | Prevented by bounds checks |
| Uninitialized read | Not prevented | Not prevented for simple types | Prevented | Prevented |
| Null dereference | Not prevented | Not prevented | Becomes an exception, with compiler warnings | Prevented |
| Data race | Not prevented | Not prevented | Not prevented | Prevented |
| Stack overflow | Not prevented | Not prevented | Not prevented | Not prevented |
| Fragmentation | Not prevented | Not prevented | Reduced by compaction | Not prevented |

Three points are easy to miss:

- **No approach prevents every leak.** A program can always hold on to data it no longer needs.
- **Bounds checking is separate from release.** Garbage collection and ownership decide *when memory is released*. Overflows are stopped by index checks, which either kind of language can have.
- **"Not prevented" doesn't always mean "unsafe".** A data race in C# gives wrong data, and a stack overflow in Rust ends the program. Neither lets code run wild through memory, as they can in C.

## Strengths and weaknesses

| Approach | Strongest at | Weakest at | Examples |
| --- | --- | --- | --- |
| Manual | Control, tiny systems | Safety | C, Zig |
| Scope-based | Predictable release of any resource | Checking that every use is valid | C++ |
| Reference counting | Prompt release, simple model | Cycles, many shared updates across threads | Swift, CPython |
| Tracing GC | Productivity, freely shared data | Pauses and memory overhead | C#, Java, Go, JavaScript |
| Ownership | Safety and control together | Learning curve, highly connected data | Rust |

Real systems mix them. CPython adds a tracing collector to its counters, Rust programs use `Rc` where needed, and C# uses `using` for scope-based cleanup and `Span<T>` to work with stack memory safely.

## Is garbage collection slow?

Not in general. Allocation in a compacting collector can be faster than `malloc`, and collecting in bulk can beat many separate `free` calls. The real costs are **extra memory** and **less predictable timing**. A program short of memory suffers most, because the collector must run more often.

In most business applications, database and network time far outweigh collection. Measure before treating the collector as the problem.

## Choosing

| If you are building | Reasonable starting point | Why |
| --- | --- | --- |
| Web services, business and desktop applications | C#, Java, Go, or similar | Safe by default, and pauses rarely matter |
| Scripts and data analysis | Python | Development speed matters most, and heavy work runs in native libraries |
| Operating systems, drivers, embedded devices | Rust, or C where the platform requires it | No room for a runtime |
| Code that parses untrusted input | Any memory-safe language | Memory errors here become security holes |
| Audio, games, and trading systems | Rust or C++, or a GC language with careful allocation | A late pause is a visible failure |
| Changes to a large C or C++ system | The existing language, with [checking tools](08-Finding-and-Preventing-Problems.md), and safer languages for new parts | Full rewrites are costly and bring new bugs |

Team experience and available libraries often matter as much as the memory model. As a default, choose a memory-safe language, and move to finer control only when a measured need justifies it.
