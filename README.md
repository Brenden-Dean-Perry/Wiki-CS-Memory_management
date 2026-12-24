# Memory Management Guide

Every running program needs somewhere to keep its data: the total on an invoice, the text of a document, a photo being edited. That place is **memory**, and it is limited. **Memory management** is how a program gets space for data, keeps it for as long as it is needed, and gives it back afterward.

Think of a workshop. Your workbench holds what you need for the task in your hands, and you clear it when the task is done. The storeroom holds things that must last longer or don't fit on the bench, but someone has to keep track of what is in there and throw out what is no longer needed. In a program, the workbench is the **stack** and the storeroom is the **heap**.

## The problem it solves

Clearing the workbench is easy. The storeroom is the hard part, because the program must decide **when each piece of heap data is no longer needed**:

- Never release it, and memory slowly fills up. This is a **memory leak**.
- Release it too early, and some code still uses space that now belongs to something else. This is a **use-after-free**, one of the most serious kinds of security bug.

In C, the programmer makes that decision by hand:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *scores = malloc(3 * sizeof *scores);  // ask for heap memory
    if (scores == NULL) return 1;              // the request can fail
    scores[0] = 90;
    printf("%d\n", scores[0]);                 // 90
    free(scores);                              // give it back, exactly once
    return 0;
}
```

In C#, a **garbage collector** makes it. It finds data the program can no longer reach and reclaims the space:

```csharp
int[] scores = new int[3];
scores[0] = 90;
Console.WriteLine(scores[0]);  // 90
```

Rust takes a third route: the **compiler** works out where each release belongs and rejects code that could use data after it is gone.

## Why there are several approaches

Early programs often had all their memory laid out in advance. Requesting memory while running made programs far more flexible, but it created the "when do we release it?" problem. Garbage collection appeared with Lisp around 1960 and removed the burden at the cost of extra work at run time. C kept the decision with the programmer for speed and control. Rust came much later, aiming for C's control without its memory bugs. No approach is free. Each one moves the cost to a different place, and this guide explains where.

## A first example

This C# program uses both areas:

```csharp
int[] scores = BuildScores();
Console.WriteLine(scores[0]);  // 90

static int[] BuildScores()
{
    int count = 3;
    int[] result = new int[count];
    result[0] = 90;
    return result;
}
```

1. Calling `BuildScores` reserves a small area on the stack, called a **stack frame**, for that call.
2. `count` is a simple number. It lives in the frame.
3. `new int[count]` creates the array on the heap. `result`, in the frame, holds only a **reference**: a value that says where the array is.
4. When the method returns, its frame disappears, and `count` and `result` go with it. The array stays, because `scores` now refers to it.
5. When nothing refers to the array anymore, the garbage collector may reclaim it.

Watch the same idea in motion. **[Open the stack and heap animation](animations/stack-vs-heap/index.html)** ([how to play it](#playing-the-animations)):

[![Still from the animation: a cabinet labeled Memory, with stack trays at the top and heap crates at the bottom](images/preview-stack-vs-heap.png)](animations/stack-vs-heap/index.html)

## Pages

Read pages 1 to 3 in order. After that, go to whichever approach you need.

| Page | What it covers |
| --- | --- |
| [1. Stack and Heap](docs/01-Stack-and-Heap.md) | How each area works, how they differ, and what goes where |
| [2. Pointers and References](docs/02-Pointers-and-References.md) | Addresses, dereferencing, and null |
| [3. Memory Errors](docs/03-Memory-Errors.md) | Leaks, dangling pointers, overflows, and the rest: what they mean and what they cause |
| [4. Manual and Scope-Based Management](docs/04-Manual-and-Scope-Based-Management.md) | `malloc` and `free`, and tying memory to a scope |
| [5. Garbage Collection](docs/05-Garbage-Collection.md) | Managed memory, tracing collectors, generations, and reference counting |
| [6. Ownership and Borrowing](docs/06-Ownership-and-Borrowing.md) | How Rust checks memory safety before the program runs |
| [7. Comparing the Approaches](docs/07-Comparing-the-Approaches.md) | Pros and cons side by side, and how to choose |
| [8. Finding and Preventing Problems](docs/08-Finding-and-Preventing-Problems.md) | Optional: tools and habits for each kind of bug |

## Playing the animations

The diagrams inside the pages are looping images, and each one has its steps written out below it. They stay still if your system is set to reduce motion. The three **interactive** animations are small web pages, and GitHub shows a web page's source code rather than running it. To play them, use either option:

- **On your computer:** clone or download the repo and open the `index.html` file in a browser. No internet connection is needed.
- **Online:** turn on GitHub Pages for the repo (**Settings → Pages → Deploy from a branch**), then open the same path on your Pages site, such as `https://YOUR-NAME.github.io/YOUR-REPO/animations/stack-vs-heap/`. If this guide sits in a subfolder, include that folder in the path.

> **Before turning on Pages:** a Pages site can be [public even if its repository is private](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site), depending on your plan and settings.

| Animation | Goes with |
| --- | --- |
| [Stack vs heap memory](animations/stack-vs-heap/index.html) | [Page 1](docs/01-Stack-and-Heap.md) |
| [C pointers and addresses](animations/c-pointers/index.html) | [Page 2](docs/02-Pointers-and-References.md) |
| [Rust ownership and borrowing](animations/rust-ownership/index.html) | [Page 6](docs/06-Ownership-and-Borrowing.md) |
