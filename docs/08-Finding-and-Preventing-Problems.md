# Finding and Preventing Problems

[← Memory Management Guide](../README.md) | [← Previous: Comparing the Approaches](07-Comparing-the-Approaches.md)

This optional page covers practical tools and habits for the errors on [page 3](03-Memory-Errors.md).

## Start from the symptom

| Symptom | Likely causes | First step |
| --- | --- | --- |
| Memory use climbs steadily and never settles | Leak, or a cache with no limit | Compare two heap snapshots taken some time apart |
| Crash at a different place each time | Use-after-free, overflow, data race | Run with AddressSanitizer or ThreadSanitizer |
| Works in debug, fails in release | Undefined behavior | Run with AddressSanitizer and UndefinedBehaviorSanitizer, with all compiler warnings on |
| Results change from run to run with the same input | Uninitialized read, data race | Run with Valgrind or MemorySanitizer, then ThreadSanitizer |
| Regular short freezes in a GC language | Full collections, high allocation rate | Record GC counts and pause times |
| `StackOverflowException`, or a crash in deep recursion | Missing stopping condition, deeply nested input | Read the repeating part of the stack trace |

Rising memory alone doesn't prove a leak. Garbage-collected programs often let the heap grow before collecting, and allocators may keep released memory for reuse. The sign of a leak is a **baseline after full collections** that keeps rising.

## Tools

| Tool | For | Finds |
| --- | --- | --- |
| AddressSanitizer (`-fsanitize=address`) | C, C++ | Use-after-free, overflows, double frees, and leaks on Linux |
| ThreadSanitizer (`-fsanitize=thread`) | C, C++ | Data races |
| UndefinedBehaviorSanitizer (`-fsanitize=undefined`) | C, C++ | Integer overflow, bad shifts, misaligned access, and similar |
| MemorySanitizer (`-fsanitize=memory`, Clang only) | C, C++ | Uninitialized reads |
| Valgrind | C, C++ on Linux | Uninitialized reads, heap errors, and leaks, without recompiling. Much slower, and misses most overflows of arrays on the stack |
| `dotnet-counters` | .NET | Live heap size, GC counts, allocation rate |
| `dotnet-gcdump`, `dotnet-dump` | .NET | Which objects are alive and what refers to them |
| Visual Studio memory profiler, dotMemory | .NET | Snapshot comparison |
| Miri | Rust | Undefined behavior in `unsafe` code |
| `go test -race` | Go | Data races |

**No single tool covers everything.** AddressSanitizer doesn't report uninitialized reads, and Valgrind can miss an overflow inside the stack. A good routine is AddressSanitizer with UndefinedBehaviorSanitizer on every test run, plus an occasional Valgrind or MemorySanitizer run. Most sanitizers can't be combined in one build, so ThreadSanitizer and MemorySanitizer each need their own.

These tools report only what happens while the program runs. A bug on a path your tests never take stays hidden, so good test coverage matters.

### Example: AddressSanitizer

Save the [use-after-free program](03-Memory-Errors.md#dangling-pointer-and-use-after-free) as `score.c`, then build and run it:

```bash
gcc -g -fsanitize=address score.c -o score
./score
```

The report, shortened, names the error, the line that used the memory, and the line that freed it:

```text
ERROR: AddressSanitizer: heap-use-after-free on address 0x502000000010
READ of size 4 at 0x502000000010 thread T0
    #0 in main score.c:9
freed by thread T0 here:
    #1 in main score.c:8
```

Without the sanitizer, the same program may print a number and exit as if nothing were wrong.

### Finding a leak in .NET

1. Take a heap snapshot after the program has warmed up.
2. Repeat the suspect action many times, such as opening and closing one screen.
3. Take a second snapshot and compare. Look for a type whose count grew by the number of repetitions.
4. Follow the **path to root** for one of those objects. It shows the chain of references keeping it alive, and one link in that chain is the bug.

## Habits that prevent problems

**In C#**

- Put every `IDisposable` in a `using` statement.
- Remove event handlers with `-=` when a short-lived object subscribes to a long-lived one.
- Give every cache a size limit or an expiry time.
- Enable nullable reference types and treat the warnings as errors.
- Reuse large arrays with `ArrayPool<T>` in frequently run code.
- Don't call `GC.Collect()` in normal code. It usually makes performance worse.

**In C and C++**

- Prefer smart pointers and standard containers to `new`, `delete`, and raw arrays in C++.
- In C, document who owns each pointer, and release in one place per function.
- Pass a length with every buffer, and check it.
- Run the test suite with sanitizers in continuous integration.
- Turn on compiler warnings (`-Wall -Wextra`) and fix them.

**In Rust**

- Keep `unsafe` blocks small, and explain in a comment why each is sound.
- Use `Weak` for links that point back to a parent.
- Don't add `.clone()` only to silence the borrow checker. First ask who should own the value.

**In any language**

- Limit recursion depth and the size of anything built from outside input.
- Watch memory use in production, with alerts on the trend and not only on the maximum.
- Measure before optimizing. Intuition about allocation cost is often wrong.
