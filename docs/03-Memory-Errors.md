# Memory Errors

[← Memory Management Guide](../README.md) | [← Previous: Pointers and References](02-Pointers-and-References.md) | [Next: Manual and Scope-Based Management →](04-Manual-and-Scope-Based-Management.md)

Memory errors fall into two groups with very different consequences:

- **Memory safety errors** read or write memory the program should not touch. The result can be a crash, wrong data, or a security hole.
- **Resource errors**, such as leaks, waste memory. They slow or stop a program but don't corrupt its data.

| Error | Group | What it means | Typical result |
| --- | --- | --- | --- |
| [Memory leak](#memory-leak) | Resource | Unneeded memory is never released | Slowdown, then out of memory |
| [Null dereference](#null-dereference) | Safety in C, a defined error in C# | Following a pointer to nothing | Usually an immediate crash |
| [Dangling pointer](#dangling-pointer-and-use-after-free) | Safety | Using memory after it was released | Corruption, code execution |
| [Double free](#double-free) | Safety | Releasing the same block twice | Corrupted allocator, code execution |
| [Buffer overflow](#buffer-overflow-and-over-read) | Safety | Accessing past the end of a block | Corruption, data theft, code execution |
| [Uninitialized read](#uninitialized-read) | Safety | Using memory before setting it | Unpredictable results, leaked data |
| [Data race](#data-race) | Safety in C, C++, and Go | Unsynchronized access from two threads | Rare, inconsistent failures |
| [Stack overflow](#stack-overflow) | Resource | Using more stack than is available | Crash, or an error in some languages |
| [Fragmentation](#fragmentation) | Resource | Free space split into small gaps | Higher memory use |

## Undefined behavior: why these bugs are hard

In C and C++, the safety errors above are **undefined behavior**: the language places no requirements at all on what happens next. The program might crash, print the right answer, or quietly damage unrelated data. The compiler may also assume undefined behavior never happens and optimize on that basis, so a bug can appear only in a release build.

An immediate crash is therefore the *good* outcome, because it points near the cause. Silent corruption can surface minutes later in code that did nothing wrong.

## Memory leak

A **leak** is memory the program no longer needs but never releases. In C, the usual cause is losing the last pointer to a block.

![Animated diagram: each request allocates a buffer and loses its pointer, until the heap is full of leaked blocks and the next allocation fails](../images/memory-leak.svg)

1. `handle_request()` allocates a buffer and keeps its address in the local variable `buf`.
2. The function returns without calling `free`. `buf` disappears with its frame, but the block stays.
3. Every request leaves another block that nothing can reach.
4. The heap fills with unreachable blocks.
5. The next allocation fails, or the operating system ends the process.

**Implications.** One small leak in a short program doesn't matter, because the operating system reclaims everything when a process ends. In a server running for months, a leak of 1 KB per request at 100 requests per second is about 8.6 GB a day. Expect growing memory use, more [paging](01-Stack-and-Heap.md#where-they-sit) or garbage collection, and finally a failed allocation or a process ended by the operating system. If an outsider can trigger the leak at will, it is also a way to take the service down.

**Garbage collection doesn't prevent every leak.** A collector removes what is *unreachable*, not what is *unneeded*. An object you forgot about but still refer to is kept. Here a long-lived event keeps every subscriber alive. The example watches each object through a **weak reference**, which can observe an object without keeping it alive:

```csharp
using System.Runtime.CompilerServices;

WeakReference subscribed = Create(subscribe: true);
WeakReference plain = Create(subscribe: false);

GC.Collect();  // for demonstration only

Console.WriteLine($"Subscribed screen still in memory: {subscribed.IsAlive}");  // True
Console.WriteLine($"Plain screen still in memory: {plain.IsAlive}");            // False

[MethodImpl(MethodImplOptions.NoInlining)]
static WeakReference Create(bool subscribe)
{
    var screen = new Screen();
    if (subscribe) Clock.Tick += screen.Refresh;  // never removed with -=
    return new WeakReference(screen);             // observes without keeping alive
}

static class Clock
{
    public static event Action? Tick;
    public static void Raise() => Tick?.Invoke();
}

class Screen
{
    private readonly byte[] _image = new byte[1_000_000];
    public void Refresh() => _image[0]++;
}
```

Common sources in C# and similar languages are event handlers that are never removed, static collections, caches with no size limit, and timers that are never disposed.

## Null dereference

Following a null pointer or reference. In C# this raises `NullReferenceException`, and in Java `NullPointerException`. In C it is undefined, but on common systems the process is stopped with a **segmentation fault**: the operating system's response to touching an address the process may not use.

**Implications.** Usually a crash rather than corruption, so it is mostly an availability problem. It is also very common, because null is a legal value of so many types.

## Dangling pointer and use-after-free

A **dangling pointer** still holds the address of memory that has been released. Using it is a **use-after-free**.

![Animated diagram: a pointer keeps its old address after free, the block is reused for a session token, and the old pointer now reads that token](../images/dangling-pointer.svg)

1. `p` holds the address `0x1000`, where the program stored 42.
2. `free(p)` returns the block, but `p` still holds `0x1000`. It now dangles.
3. A later request for memory is given the same address, for different data.
4. Following `p` now reads that other data. Writing through `p` would corrupt it.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *score = malloc(sizeof *score);
    if (score == NULL) return 1;
    *score = 42;
    free(score);
    printf("%d\n", *score);  // BUG: undefined behavior, may print anything
    return 0;
}
```

Freeing a block doesn't erase the pointer, much as handing back a hotel key card doesn't make you forget the room number. If the room still opens, someone else's belongings are inside.

The same error happens with the stack, when a function returns the address of its own local variable: the frame is gone as soon as the function returns.

**Implications.** This is among the most exploited bugs. If an attacker controls what gets placed in the reused block, the program treats the attacker's data as its own object, which can lead to running the attacker's code. Setting a pointer to `NULL` after `free` helps, but any *other* copies of the address still dangle.

## Double free

Calling `free` twice on one block. The allocator tracks free blocks in its own data structures, and the second call can damage them, so that two later requests are given the *same* memory.

**Implications.** Similar to use-after-free. Modern allocators detect the simple cases and stop the program, but not all of them. The root cause is nearly always unclear ownership: two parts of the code each believed the block was theirs to release.

## Buffer overflow and over-read

A **buffer** is a block holding a sequence of items. An **overflow** writes past its end, and an **over-read** reads past it.

![Animated diagram: nine characters are copied into an eight-byte buffer and the ninth overwrites the neighboring is_admin value](../images/buffer-overflow.svg)

1. `name` has room for 8 bytes. Another variable, `is_admin`, sits next to it and holds 0.
2. `alice` and its ending zero byte take 6 bytes, so they fit.
3. Nine bytes are copied with no length check, and the ninth lands on `is_admin`.
4. `is_admin` is no longer 0, so `if (is_admin)` treats this user as an administrator.

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char name[8];
    const char *input = "a name that is too long";

    // strcpy(name, input);                   // BUG: writes past the end of name
    snprintf(name, sizeof name, "%s", input);  // stops at the size of name
    printf("%s\n", name);                      // a name
    return 0;
}
```

The layout in the diagram is simplified. A real compiler decides where variables go, and may add padding or protection between them.

**Implications.** An overflow can change neighboring variables, or the return address stored in the stack frame, and so redirect the program. An over-read can expose secrets. In C#, Java, Go, Python, and safe Rust, every index is checked, so the same mistake becomes a clear error such as `IndexOutOfRangeException`.

## Uninitialized read

Using memory before storing anything in it. In C, a local variable or a `malloc` block starts with whatever bytes were already there.

**Implications.** Results that change from run to run, and possible exposure of old data such as passwords. C# requires locals to be assigned before use and sets new objects to zero. Rust also requires a value first.

## Data race

Two threads access the same memory at the same time, at least one of them writes, and nothing coordinates them. The heap is shared between threads, so any heap object can be involved.

**Implications.** Lost updates and half-written values that appear only under certain timing. In C and C++ a data race is undefined behavior. In C# and Java it can't break memory safety in ordinary code, but the data can still be wrong. Go sits in between: a race on a value made of several parts, such as a slice, can mix one thread's pointer with another's length and [corrupt memory](https://go.dev/ref/mem). **Garbage collection does not prevent data races.** Safe Rust does, at compile time.

## Stack overflow

Too many nested calls, or very large locals, use up the stack. Usually the cause is **recursion** (a function calling itself) with no working stopping condition:

```csharp
Console.WriteLine(SumTo(4));  // 10

static int SumTo(int n)
{
    if (n <= 0) return 0;     // without this line, the calls never stop
    return n + SumTo(n - 1);
}
```

**Implications.** It depends on the language. In .NET, Go, and Rust, the process ends, and .NET can't handle it with `try`/`catch`. Java and Python raise an error that a program can catch. In C the behavior is undefined, though the usual result is a crash. If input controls the depth, as when parsing deeply nested JSON, an attacker can use it to crash the program, so set a depth limit or use a loop.

## Fragmentation

After many allocations and releases, free memory may be split into gaps too small to use. There can be 100 MB free in total and still no single 10 MB gap.

**Implications.** The process holds more memory than its data requires. On a 64-bit system the allocator can usually ask the operating system for more, so higher use is the main effect. On 32-bit systems, small devices, or under a strict memory limit, a large request can fail outright. This is not a bug in one line but an effect of allocation patterns. Compacting collectors fix it by [moving objects together](05-Garbage-Collection.md#tracing-collection).

## What this costs in practice

- **Heartbleed (2014).** A [missing bounds check](https://owasp.org/www-community/vulnerabilities/Heartbleed_Bug) in OpenSSL allowed an over-read of up to 64 KB per request. Attackers could collect [secret keys and passwords](https://www.cisa.gov/ncas/alerts/TA14-098A) from servers.
- **CrowdStrike outage (2024).** An update to a security product used 21 input values, but the code that processed it was [supplied with only 20](https://www.techtarget.com/cybersecurity/news/366596579/CrowdStrike-Content-validation-bug-led-to-global-outage). Reading the 21st went past the end of the array and crashed about 8.5 million Windows machines.
- **Across the industry.** Microsoft attributed [about 70%](https://www.microsoft.com/en-us/msrc/blog/2019/07/we-need-a-safer-systems-programming-language) of its CVEs (publicly cataloged security flaws) [from 2006 to 2018](https://www.cyber.gov.au/resources-business-and-government/governance-and-user-education/secure-by-design/case-memory-safe-roadmaps) to memory safety. In 2020, Chromium [found the same share](https://www.chromium.org/Home/chromium-security/memory-safety/) among its serious security bugs since 2015, half of them use-after-free. In Android, the share [fell below 20% in 2025](https://blog.google/security/rust-in-android-move-fast-fix-things/) after new code moved to memory-safe languages.

These figures cover large codebases that contain a lot of C and C++. They don't mean 70% of bugs in a typical C# application are memory errors.
