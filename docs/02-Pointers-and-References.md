# Pointers and References

[← Memory Management Guide](../README.md) | [← Previous: Stack and Heap](01-Stack-and-Heap.md) | [Next: Memory Errors →](03-Memory-Errors.md)

Heap data has no name of its own. The program reaches it through a value that says where it is. Most memory errors come from that value being wrong, so it is worth understanding first.

## Addresses and pointers

Memory works like a long row of numbered mailboxes. The number is the **address**, and the contents are the data. A **pointer** is a variable whose value is an address.

**Dereferencing** a pointer means following the address to reach the data stored there, either to read it or to change it. In C, `&` gives an address and `*` dereferences:

```c
#include <stdio.h>

int main(void) {
    int x = 42;
    int *p = &x;          // p holds the address of x
    printf("%d\n", *p);   // 42: read through p
    *p = 7;               // write through p
    printf("%d\n", x);    // 7: x itself changed
    return 0;
}
```

With made-up addresses, memory looks like this:

| Variable | Its address | Its value |
| --- | --- | --- |
| `x` | 1000 | 42, then 7 |
| `p` | 2000 | 1000 |

So `p` is 1000, `*p` is 7, and `&p` is 2000. The `*` has two jobs: in `int *p` it declares a pointer, and in `*p = 7` it dereferences one.

**[Open the C pointers animation](../animations/c-pointers/index.html)** ([how to play it](../README.md#playing-the-animations)):

[![Still from the animation: numbered mailboxes, with the & key giving an address and the * key going to the data](../images/preview-c-pointers.png)](../animations/c-pointers/index.html)

## Why dereferencing is risky

A pointer is only a number. In C, nothing in that number says whether the address is still valid, how large the data is, or what type it has. Dereferencing is safe only if **all** of these hold:

1. The pointer was set to a real address.
2. The data there has not been released.
3. The access stays inside the data's bounds.
4. The data really is the type the pointer claims.

C checks none of them at run time. Each broken condition is a different error on [the next page](03-Memory-Errors.md).

## Null

**Null** is a special value meaning "points to nothing". It is useful for "no result" or "not set yet", but dereferencing it is an error. On most systems the lowest addresses are deliberately left unusable, so a null dereference normally stops the program at once. In C this is not guaranteed. Dereferencing null is **undefined behavior**, meaning the language makes no promise about what happens ([more on the next page](03-Memory-Errors.md#undefined-behavior-why-these-bugs-are-hard)).

## References

A **reference** also leads to data stored elsewhere, but the language restricts what you can do with it. A C# reference can't be set to an arbitrary number or moved to the next address by adding 1, and it can't outlive its object, because the garbage collector keeps the object alive while the reference exists.

A C# reference can still be null. Dereferencing one raises a well-defined exception instead of corrupting memory:

```csharp
int[]? scores = null;

try
{
    Console.WriteLine(scores!.Length);
}
catch (NullReferenceException)
{
    Console.WriteLine("scores refers to nothing");  // this line runs
}

Console.WriteLine(scores?.Length ?? 0);  // 0: checks for null first
```

The `!` tells the compiler to skip its null warning, which is here only to show the failure. Catching `NullReferenceException` is also only for demonstration. In real code, check for null as the last line does, because the exception means there is a bug to fix. With **nullable reference types** enabled, the compiler warns when a value marked `?` is used without a check. Rust goes further: ordinary references can never be null, and a possibly missing value is an `Option` that must be checked before use.

Three terms help in reading the comparison below:

- A **span** (C#) or **slice** (Rust, Go) is a view of part of an array: a location plus a length.
- `unsafe` marks code where C# or Rust allows operations the compiler can't check.
- A **raw pointer** is Rust's equivalent of a C pointer. Following one requires `unsafe`.

| | C pointer | C# reference | Rust reference |
| --- | --- | --- | --- |
| Can be null | Yes | Yes, with compiler warnings | No |
| Can outlive its data | Yes | No, the reference keeps the object alive | No, the compiler rejects it |
| Bounds checked | No | Yes, for arrays and spans | Yes, for arrays and slices |
| Arithmetic on the address | Yes | Only in `unsafe` code | Only on raw pointers |
