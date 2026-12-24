# Ownership and Borrowing

[← Memory Management Guide](../README.md) | [← Previous: Garbage Collection](05-Garbage-Collection.md) | [Next: Comparing the Approaches →](07-Comparing-the-Approaches.md)

Rust has no garbage collector and no `free` calls in ordinary code. Instead, a set of rules lets the compiler decide where each release belongs. Code that breaks the rules doesn't compile, so the errors are found before the program ever runs.

**[Open the Rust ownership animation](../animations/rust-ownership/index.html)** ([how to play it](../README.md#playing-the-animations)):

[![Still from the animation: a painting stands on an easel labeled a, showing a value with one owner](../images/preview-rust-ownership.png)](../animations/rust-ownership/index.html)

## Ownership

1. Every value has exactly one **owner**, which is a variable or a part of another value.
2. When the owner goes out of scope, the value is **dropped** (released).
3. Assigning a value or passing it to a function **moves** ownership to the new place.

A move is what prevents a double free. A `String` keeps its text on the heap. If `a` and `b` both owned that text, both would release it. So after a move, the compiler doesn't let you use the old variable:

```rust
// Does not compile
fn main() {
    let a = String::from("sailboat");
    let b = a;             // ownership moves to b
    println!("{a}");       // error[E0382]: borrow of moved value: `a`
    println!("{b}");
}
```

Use `a.clone()` when you want a second, independent copy. Simple values such as integers are copied instead of moved, because their types implement `Copy`: a **trait** (a named set of abilities a type can have) for data that is safe to duplicate byte by byte.

## Borrowing

Moving a value every time a function needed to look at it would be tedious. **Borrowing** gives temporary access without taking ownership, using a **reference**:

```rust
fn length(text: &String) -> usize {      // borrows, read only
    text.len()
}

fn add_mark(text: &mut String) {         // borrows, may change it
    text.push('!');
}

fn main() {
    let mut word = String::from("hello");
    add_mark(&mut word);
    println!("{} has {} bytes", word, length(&word));  // hello! has 6 bytes
}
```

It is like lending a book: the borrower can read it, but you still own it and must get it back. (Rust programmers usually write `&str` rather than `&String` for the parameter. `&String` is used here to keep the types matching.)

The part of the compiler called the **borrow checker** enforces two rules:

- At any one time, a value can have **either any number of readers (`&T`) or exactly one writer (`&mut T`)**, not both.
- A reference can never outlive the value it refers to.

### Why "many readers or one writer"?

It looks restrictive until you see a bug it stops. A `Vec` is a growable list stored on the heap. When it runs out of room, `push` may move everything to a larger block and release the old one:

```rust
// Does not compile
fn main() {
    let mut scores = vec![10, 20, 30];
    let first = &scores[0];   // a reader, pointing into the heap block
    scores.push(40);          // error[E0502]: the block might move
    println!("{first}");      // first could be dangling here
}
```

The equivalent C++ compiles and may read released memory. Rust rejects it, because `first` is still in use when `push` needs to be the only writer. Reading the value *after* the push fixes it:

```rust
fn main() {
    let mut scores = vec![10, 20, 30];
    scores.push(40);
    let first = &scores[0];
    println!("{first}");      // 10
}
```

### Data races

The same rule does most of the work of preventing [data races](03-Memory-Errors.md#data-race), since a race needs two threads using one value while at least one writes. Two more traits complete it: `Send` marks types that can move to another thread, and `Sync` marks types that threads can share by reference. The compiler assigns them automatically and rejects a type without them at the thread boundary. For example, `Rc<T>` is not `Send`, because its counter isn't safe to update from two threads. `Arc<T>` is the version that is.

## Lifetimes

A **lifetime** is the stretch of the program during which a reference is valid. The compiler usually works it out. Here it sees that the reference would outlive its value:

```rust
// Does not compile
fn main() {
    let longest;
    {
        let word = String::from("temporary");
        longest = &word;      // error[E0597]: `word` does not live long enough
    }                         // word is dropped here
    println!("{longest}");
}
```

Sometimes a function signature must state how lifetimes relate, with names such as `'a`. The annotation doesn't make anything live longer. It only describes a relationship for the compiler to check.

## When one owner is not enough

Some structures really do need shared ownership. Rust provides it through types that make the cost visible:

| Type | What it allows | Cost |
| --- | --- | --- |
| `Rc<T>` | Several owners, one thread | [Reference counting](05-Garbage-Collection.md#reference-counting) |
| `Arc<T>` | Several owners across threads | Atomic reference counting |
| `RefCell<T>` | Changing a value through a shared reference | Borrow rules checked at run time. Breaking them causes a panic |
| `Mutex<T>` | Changing a value shared across threads | Locking |

A **panic** is Rust's response to a bug it detects while running, such as an out-of-range index. By default it ends the current thread, running the usual cleanup on the way. If that is the main thread, the program ends.

## What it does not prevent

- **Leaks.** Rust doesn't count a leak as a memory safety error. An `Rc` cycle leaks in safe code.
- **Bugs inside `unsafe`.** The `unsafe` keyword permits operations the compiler can't verify, such as following raw pointers. The programmer takes over that responsibility, so good practice is to keep these blocks small and wrap them in a safe interface.
- **Logic errors, deadlocks, and panics.** An out-of-range index doesn't corrupt memory, but it does cause a panic.

## Pros and cons

| Pros | Cons |
| --- | --- |
| Rules out use-after-free, double free, and data races in safe code | Steep learning curve |
| No collector and no collection pauses | Some valid designs are rejected and need restructuring |
| Errors appear at compile time, not in production | Graphs and doubly linked structures are awkward |
| Release happens at a predictable point | Compile times can be long |
| Suitable for kernels and small devices | Guarantees weaken at `unsafe` blocks and calls into C |
