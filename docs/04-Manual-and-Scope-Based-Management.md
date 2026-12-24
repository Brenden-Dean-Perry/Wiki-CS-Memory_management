# Manual and Scope-Based Management

[← Memory Management Guide](../README.md) | [← Previous: Memory Errors](03-Memory-Errors.md) | [Next: Garbage Collection →](05-Garbage-Collection.md)

These two approaches release memory at a **known point in the program**. In the first, the programmer writes the release. In the second, the language inserts it.

## Manual management

In C, `malloc` requests a block and `free` releases it. Nothing connects the two except the programmer's care.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// Returns a new string. The caller must free it.
char *copy_text(const char *text) {
    size_t size = strlen(text) + 1;   // +1 for the ending zero byte
    char *copy = malloc(size);
    if (copy == NULL) return NULL;
    memcpy(copy, text, size);
    return copy;
}

int main(void) {
    char *name = copy_text("Ada");
    if (name == NULL) return 1;
    printf("%s\n", name);             // Ada
    free(name);
    return 0;
}
```

The most important line is the comment. The compiler doesn't know who should release the string, so the rule exists only in documentation. **Ownership**, meaning responsibility for releasing a block, is a convention that every caller must follow on every path, including early returns and errors.

| Pros | Cons |
| --- | --- |
| Full control over when and how memory is used | Every error on [page 3](03-Memory-Errors.md) is possible |
| No collector and almost no runtime needed | Correctness depends on every path in the code |
| Release happens at a predictable point | Ownership rules are not checked |
| Works on tiny devices and in operating system kernels | Slower to write, review, and debug |

"No runtime cost" is a common misunderstanding. `malloc` and `free` do real work, and their time can vary. What manual management avoids is a separate collector and its pauses.

### Arenas

An **arena** (or region) is a common way to make manual management simpler. The program takes one large block, hands out pieces from it, and releases the *whole block* at once. A web server might use one arena per request.

This makes allocation very fast and removes the need to track each piece. The limitation is that nothing is released until everything is, so it suits data that shares one lifetime.

## Scope-based management (RAII)

A **scope** is the part of the code where a variable exists, usually the block between `{` and `}`. In scope-based management, a variable *owns* a resource, and the language releases it automatically when the variable goes out of scope. C++ calls this **RAII**, "resource acquisition is initialization". The name is awkward, but the idea is simple: **tie the lifetime of the resource to the lifetime of a variable**.

Rust shows it compactly. `Drop` is the code that runs when an owner goes out of scope:

```rust
struct Buffer {
    name: &'static str,
}

impl Drop for Buffer {
    fn drop(&mut self) {
        println!("released {}", self.name);
    }
}

fn main() {
    let _outer = Buffer { name: "outer" };
    {
        let _inner = Buffer { name: "inner" };
        println!("inside the block");
    }
    println!("after the block");
}
// inside the block
// released inner
// after the block
// released outer
```

There is no release call to forget, and it also runs on early returns.

### Smart pointers

A **smart pointer** is an object that behaves like a pointer and also handles release. The type states who owns the data:

| Ownership | C++ | Rust | When the data is released |
| --- | --- | --- | --- |
| One owner | `std::unique_ptr` | `Box<T>` | When the owner goes out of scope |
| Shared owners | `std::shared_ptr` | `Rc<T>`, `Arc<T>` | When the last owner is gone |
| Observer only | `std::weak_ptr` | `Weak<T>` | Doesn't keep the data alive |

Shared owners are tracked with a counter, covered under [reference counting](05-Garbage-Collection.md#reference-counting).

| Pros | Cons |
| --- | --- |
| Release is automatic and predictable | In C++, raw pointers can still dangle |
| Handles files, locks, and connections as well as memory | Shared ownership can form cycles that leak |
| No collector and no collection pauses | Requires thinking about who owns what |
| Ownership is visible in the types | Releasing a very large structure can itself take time |

C++ made release automatic but doesn't check that every *use* of the data happens before it. That missing check is what [Rust's borrow checker](06-Ownership-and-Borrowing.md) adds.

### The same idea in C\#

C# uses garbage collection for memory, but files and connections should be closed promptly, so `using` gives them scope-based release:

```csharp
using (var log = new Connection())
{
    Console.WriteLine("working");
}
Console.WriteLine("after");
// working
// closed
// after

class Connection : IDisposable
{
    public void Dispose() => Console.WriteLine("closed");
}
```

`Dispose` releases the *resource*. The memory of the `Connection` object itself is still reclaimed later by the garbage collector.
