# Stack and Heap

[← Memory Management Guide](../README.md) | [Next: Pointers and References →](02-Pointers-and-References.md)

The stack and the heap are two regions of the same physical memory. The hardware is identical. What differs is **how space is handed out and taken back**.

**[Open the stack and heap animation](../animations/stack-vs-heap/index.html)** ([how to play it](../README.md#playing-the-animations)) for a visual version of this page.

## Where they sit

A running program, called a **process**, sees its memory as a range of numbered addresses. A typical simplified layout is:

```text
high addresses
┌──────────────────────┐
│ Stack                │  one per thread; commonly grows downward
│   ↓                  │
│                      │
│   ↑                  │
│ Heap                 │  shared by all threads
├──────────────────────┤
│ Static data          │  global and static variables
├──────────────────────┤
│ Code                 │  the program's instructions
└──────────────────────┘
low addresses
```

These are **virtual addresses**, private to each process. The processor and operating system translate them to physical memory in fixed-size blocks called **pages**, commonly 4 KB. This has three effects worth knowing:

- Two programs can both use address 1000 without seeing each other's data.
- Touching an address with no page behind it is caught by the hardware, which is why many bad pointers cause a crash.
- When physical memory runs short, the operating system can move pages to disk, called **paging** or **swapping**. The program keeps working, but far more slowly.

## The stack

Each time a function is called, the program adds a **stack frame**: a block holding that call's parameters, local variables, and the address to return to. When the function returns, its frame is removed. The last frame added is always the first removed, which is called **last in, first out (LIFO)**.

```text
Main calls Edit       Edit calls Crop       Crop returns

                      ┌───────────┐
                      │ Crop      │
┌───────────┐         ├───────────┤         ┌───────────┐
│ Edit      │         │ Edit      │         │ Edit      │
├───────────┤         ├───────────┤         ├───────────┤
│ Main      │         │ Main      │         │ Main      │
└───────────┘         └───────────┘         └───────────┘
```

**Why it is fast.** The processor keeps the address of the top of the stack in a **register** (a tiny storage slot inside the processor itself), called the **stack pointer**. Reserving a frame means moving that pointer, and removing the frame means moving it back. There is no search for free space and no cleanup list. The top of the stack is also used constantly, so it is usually already in the processor's fast cache.

**What it can't do:**

- **Outlive the function.** Once the frame is gone, so is its data.
- **Hold very large data.** A stack has a fixed limit, commonly 1 MB per thread on Windows and 8 MB for the main thread on Linux. Exceeding it is a [stack overflow](03-Memory-Errors.md#stack-overflow).

## The heap

The heap is a large pool from which a program can request a block of any size at any time. The block stays valid until it is released, no matter which function asked for it.

That freedom needs bookkeeping. A component called an **allocator** records which parts are in use, finds a block that fits each request, and takes blocks back.

**What it costs:**

- **Allocation usually takes more work** than moving a pointer. Some garbage-collected runtimes do allocate by moving a pointer, but then pay later, when they clean up.
- **Something must decide when to release each block.** This is the central problem of pages [4](04-Manual-and-Scope-Based-Management.md), [5](05-Garbage-Collection.md), and [6](06-Ownership-and-Borrowing.md).
- **Data can be spread out,** so the processor may wait for slower main memory more often.

> The heap here has nothing to do with the **heap data structure** used for priority queues. They only share a name.

## Side by side

| | Stack | Heap |
| --- | --- | --- |
| Holds | Call frames: parameters, locals, return addresses | Data that is large, changes size, or outlives a call |
| Lifetime | Until the function returns | Until released, by hand or automatically |
| Cost to allocate | Very low | Usually higher |
| Size | Small and fixed per thread | Large, limited by available memory |
| Shared between threads | Normally no, each has its own | Yes, so access may need locking |
| Typical failure | Stack overflow | Leaks, use-after-free, running out of memory |

## Value types and reference types in C\#

C# makes the difference visible in what assignment copies. A **value type** (`struct`, `int`, `bool`) holds its data directly. A **reference type** (`class`, arrays, `string`) holds a reference to an object stored elsewhere.

```csharp
Point a = new Point(1, 2);
Point b = a;                    // copies the data
b.X = 99;
Console.WriteLine(a.X);         // 1

int[] first = [1, 2, 3];
int[] second = first;           // copies the reference, not the array
second[0] = 99;
Console.WriteLine(first[0]);    // 99

struct Point(int x, int y)
{
    public int X = x;
    public int Y = y;
}
```

`first` and `second` refer to one array on the heap, so a change through either is visible through both. (Like most examples here, this describes how the program behaves. The compiler may store a small array elsewhere, as explained next.)

### "Value types live on the stack" is not quite right

This is a common simplification. A value type lives **wherever its container lives**:

- A local `int` is normally in the stack frame, or only in a processor register.
- An `int` that is a field of a class is inside that object, on the heap.
- An `int` in an array is inside the array, on the heap.
- A local captured by a lambda or used across an `await` may be moved into a heap object, because it must outlive the frame.

The reverse also happens. If the compiler can prove an object never leaves the method, it may place it on the stack. This is called **escape analysis**. .NET does it [for some objects and small arrays](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/runtime), and Go relies on it heavily.

What the language guarantees is the *behavior*: value types copy their data, reference types share it. The location is an implementation choice.

## Which one to use

| Situation | Use |
| --- | --- |
| Small data, needed only inside one function | Stack |
| Data returned to the caller or kept for later | Heap |
| Size known only at run time, or large | Heap |
| Data shared between threads or long-lived objects | Heap |

In C and Rust you choose directly. In C#, Java, Python, and Go, the language and compiler mostly decide, but knowing the difference still explains performance, copying behavior, and the errors on [page 3](03-Memory-Errors.md).
