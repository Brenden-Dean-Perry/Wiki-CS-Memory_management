# Garbage Collection

[← Memory Management Guide](../README.md) | [← Previous: Manual and Scope-Based Management](04-Manual-and-Scope-Based-Management.md) | [Next: Ownership and Borrowing →](06-Ownership-and-Borrowing.md)

**Garbage collection (GC)** is automatic release of heap memory the program can no longer use. The programmer allocates, and the runtime works out when to release.

There are two families. **Tracing** finds what is still in use and discards the rest. **Reference counting** tracks how many references each object has. In everyday speech, "garbage collection" often means only the first.

## "Managed memory" and garbage collection

These terms are often used as if they were alternatives, but one contains the other. **Managed memory** is memory controlled by a **runtime**, a program that runs alongside yours, such as the .NET CLR or the Java Virtual Machine. Managed code gets several services together:

- Garbage collection
- Bounds checks on arrays
- Type checks, so memory is not misread as a different type
- Zeroed memory for new objects

So garbage collection is *one part* of managed memory. It prevents dangling references, and the other checks prevent overflows and type confusion. "Unmanaged" memory is anything the runtime doesn't track, such as a block from a C library.

## Tracing collection

The key idea is **reachability**. The collector starts from **roots**: places the program can use directly, such as local variables on the stack and static fields. Any object that can be reached by following references from a root is **live**. Everything else is garbage, because no code could ever get to it.

![Animated diagram: roots lead to objects A, C and E, which are marked live; B, D and F are swept, leaving gaps; alternatively, the survivors are compacted into one block](../images/gc-mark-sweep-compact.svg)

1. **Mark.** Follow references from the roots and mark each object found. Here, A, C, and E.
2. **Reclaim** everything unmarked. B refers to D, but nothing reaches B, so both go, along with F. There are two ways to do this:
   - **Sweep:** record the dead objects' space as free and leave the survivors where they are. This is less work but leaves gaps, which is [fragmentation](03-Memory-Errors.md#fragmentation).
   - **Compact:** move the survivors together and update every reference to them. This is more work, but it removes the gaps and makes the next allocations as cheap as moving a pointer.

The diagram shows both results for the same heap: steps 3 and 4 are a sweep, and step 5 is what compacting would give instead. Some collectors always use one method. .NET [chooses for each collection](https://github.com/dotnet/coreclr/blob/master/Documentation/botr/garbage-collection.md): it estimates what compacting would achieve, compacts if that is worthwhile, and sweeps if not.

Two consequences follow from this design:

- **Cycles are not a problem.** Two objects that refer only to each other are unreachable, so they are collected.
- **Marking work depends on what is alive, not on how much garbage there is.** Creating many objects that die quickly can be cheap. Keeping many objects alive is what makes a full collection expensive.

Reachable is not the same as needed. The gap between them is where [leaks in garbage-collected languages](03-Memory-Errors.md#memory-leak) come from.

## Generations

Most objects die young: a temporary string or a list used in one method. Long-lived objects tend to stay. **Generational** collectors use this pattern by examining young objects often and old ones rarely.

.NET has [three generations](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals):

| Generation | Holds | Collected |
| --- | --- | --- |
| 0 | New objects | Most often |
| 1 | Survivors of a generation 0 collection | Less often |
| 2 | Long-lived objects | Least often. This is a **full collection** |

```csharp
object data = new object();
Console.WriteLine(GC.GetGeneration(data));  // 0

GC.Collect();                               // for demonstration only
Console.WriteLine(GC.GetGeneration(data));  // 1

GC.Collect();
Console.WriteLine(GC.GetGeneration(data));  // 2

GC.KeepAlive(data);
```

### References from old objects to new ones

A generation 0 collection is fast because it skips old objects. But suppose an old list has just been given a new item, and nothing else refers to that item. Skipping the list would make the item look like garbage.

Generational collectors solve this with a **write barrier**: a few extra instructions that run when a reference is stored in a heap object. In .NET they flag the small region, called a **card**, that was written to. A generation 0 collection then checks the roots *and* the flagged cards, instead of the whole old generation. The price is a small cost on each such write.

### Large objects

Objects of 85,000 bytes or more go on a separate **large object heap**. It is collected with generation 2 and normally not compacted, because moving large blocks is expensive. Repeatedly allocating large arrays is therefore a common cause of GC trouble in .NET. Reusing them through `ArrayPool<T>` helps.

## Pauses

While the collector works, the program could be changing the very references it is following. The simplest answer is to stop all the program's threads, a **stop-the-world pause**. Modern collectors do much of the work **concurrently**, alongside the program, and pause only for short steps.

This is a trade between three goals, and improving one usually costs another:

- **Latency:** how long any single pause lasts
- **Throughput:** how much total processor time goes to the program rather than the collector
- **Footprint:** how much extra memory is needed

For example, Java's [ZGC](https://openjdk.org/jeps/439) aims for pauses of no more than 1 millisecond, even on very large heaps, but it needs spare memory so the program can keep allocating while collection runs.

## Reference counting

Each object stores the number of references to it. Adding a reference adds 1, and removing one subtracts 1. At 0, the object is released immediately. Swift uses this approach (as ARC), as does CPython, the standard Python implementation. C++ and Rust offer it through smart pointers.

Its weakness is the **reference cycle**:

![Animated diagram: parent and child refer to each other, so neither count reaches zero and both leak; making the link from child to parent weak lets both be freed](../images/reference-counting-cycle.svg)

1. A variable and `child` both refer to `parent`, so its count is 2. `child` has a count of 1.
2. The variable goes away, and `parent` drops to 1, not 0.
3. Each object keeps the other alive although nothing else can reach them. Both leak.
4. The fix: the link from `child` back to `parent` becomes a weak reference, which is not counted.
5. Now, when the variable goes away, `parent` reaches 0 and is released. That removes the last reference to `child`, so it is released too.

Fixes are to make one direction a **weak reference**, which doesn't count, or to add a tracing collector for cycles, as CPython does.

| | Tracing | Reference counting |
| --- | --- | --- |
| When memory is released | Later, when a collection runs | As soon as the count reaches 0 |
| Where the cost falls | In collections | On every reference change |
| Cycles | Handled | Leak without extra help |
| Pauses | Possible | Usually small, but releasing a large structure takes time |
| Extra memory | Spare heap space | A counter per object |

With threads, updating a counter safely needs **atomic** operations, which are slower than ordinary ones.

## Pros and cons

| Pros | Cons |
| --- | --- |
| No dangling references or double frees in ordinary code | Uses processor time and extra memory |
| Little to think about when writing code | Tracing collectors can pause at unpredictable moments |
| Easy to share data between parts of a program | Forgotten references still leak |
| Compaction can remove fragmentation | Needs a runtime, which rules out some small or low-level systems |
| Faster development | Files, sockets, and locks still need explicit cleanup |

## Finalizers: what if you forget Dispose?

The collector responds to memory pressure, not to a shortage of file handles or database connections. So in C#, close resources with [`using`](04-Manual-and-Scope-Based-Management.md#the-same-idea-in-c).

If you forget, a **finalizer** may act as a backstop. It is a method, written `~ClassName()`, that the runtime calls some time after the object becomes unreachable. Built-in types that hold operating system resources, such as `FileStream`, have this protection through an internal handle object. It is a poor substitute for `Dispose`:

- **The timing is unknown.** A file could stay locked long after you finished with it.
- **It might not run at all.** Modern .NET [doesn't run finalizers when the program exits](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/finalizers).
- **It delays release.** The object must survive at least one collection so its finalizer can run, and its memory is reclaimed only later.

You rarely need to write one. Wrap operating system handles in a `SafeHandle`, which already does this correctly. An ordinary `IDisposable` class without a finalizer, like the `Connection` example on the previous page, gets no backstop: forget `Dispose` and it never runs.
