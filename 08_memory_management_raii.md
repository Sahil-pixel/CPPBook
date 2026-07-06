# Chapter 8 — Memory Management: Stack, Heap, RAII, and Smart Pointers

## 8.1 The stack

Every time a function is called, its local variables are placed on the
**stack** — a fast, automatically-managed region of memory. When the
function returns, all its stack variables are automatically destroyed —
instantly, with zero effort from you.

```cpp
void makeWindow() {
    SDLWindow window(800, 600, "Foton UI");   // window lives ON THE STACK
} // window is automatically destroyed right here, when makeWindow() returns
```

This is exactly what your `main.cpp` does with `window` and `renderer` and
`gui` — all plain stack objects, cleaned up automatically when `main()`
ends.

## 8.2 The heap

The **heap** is a much larger memory region *you* control manually, used
whenever an object needs to outlive the function that created it, or when
you don't know its size until the program is running.

```cpp
int* p = new int(5);   // allocate one int on the heap, holding 5
std::cout << *p;         // 5
delete p;                 // MUST manually free it, or it's a memory leak
```

- `new` — a keyword that allocates memory on the heap and returns a pointer
  to it.
- `delete` — frees heap memory you got from `new`. Forgetting this is a
  **memory leak**: the memory stays reserved forever (until the program
  exits), unusable by anything else.
- `new Widget[10]` (array form) must be freed with `delete[]`, not plain
  `delete` — mismatching these is undefined behavior.

## 8.3 The core problem raw `new`/`delete` creates

In any real program with many code paths (early returns, exceptions,
branches), it's extremely easy to forget a `delete`, or to `delete` twice,
or to use a pointer *after* it's been deleted ("dangling pointer" /
"use-after-free"). This entire category of bug essentially disappears once
you adopt the pattern below.

## 8.4 RAII — Resource Acquisition Is Initialization

RAII is C++'s central memory-safety idea: **tie a resource's lifetime to an
object's lifetime**. Acquire the resource in the constructor; release it in
the destructor. Then the language's own automatic stack cleanup (8.1) does
all your cleanup work for you, even across early returns or exceptions.

`std::string` and `std::vector` are both RAII types: their destructors
automatically free their internal heap buffers — you never call `delete`
yourself when using them.

## 8.5 `std::shared_ptr<T>` — the RAII solution your code uses everywhere

```cpp
auto label = std::make_shared<Label>(150, 500, 100, 50, "Foton Framework");
```

A `shared_ptr` wraps a heap-allocated object and keeps an internal
**reference count**: a number tracking how many `shared_ptr`s currently
point at that same object.

- Copying a `shared_ptr` (e.g. capturing `[label]` in a lambda, Chapter 4)
  increments the count.
- Every time a `shared_ptr` is destroyed (goes out of scope), the count
  decrements.
- **The moment the count hits zero, the object is automatically deleted** —
  no manual `delete` anywhere.

This is precisely why your `Widget::children` vector is
`std::vector<std::shared_ptr<Widget>>`: multiple parts of the program (a
parent widget's `children` list, a local variable in `main`, a lambda
capture) can all safely share ownership of the *same* underlying object,
and it only gets destroyed once truly nobody needs it anymore — regardless
of which one of them happens to go out of scope first.

```cpp
button->onClick = [label]() {
    label->text = "Button Clicked!";
};
```

Here, the lambda captures `label` **by value**, copying the `shared_ptr`
(cheap — just incrementing the count, not copying the whole `Label`). Even
after `main()`'s own local `label` variable is gone, the lambda's captured
copy keeps the reference count above zero, so the `Label` object stays
alive for as long as the button (and its stored lambda) exists.

## 8.6 `std::make_shared<T>(...)` vs `std::shared_ptr<T>(new T(...))`

```cpp
auto a = std::make_shared<Label>(0, 0, 10, 10, "Hi");   // preferred
auto b = std::shared_ptr<Label>(new Label(0, 0, 10, 10, "Hi")); // works, but avoid
```

`make_shared` is preferred: it performs one single memory allocation
(bundling the object and its reference-count bookkeeping together) instead
of two, and there's no way to accidentally leak the raw `new` pointer if an
exception happened to occur mid-expression.

## 8.7 `std::unique_ptr<T>` (mentioned for completeness)

Not used in your Foton snippets shown so far, but worth knowing:

```cpp
std::unique_ptr<Label> label = std::make_unique<Label>(0, 0, 10, 10, "Hi");
```

A `unique_ptr` guarantees **exactly one** owner — it cannot be copied at
all, only *moved* (Chapter 11). Use it whenever an object should never be
shared, for the cheapest possible smart pointer with zero reference-
counting overhead.

## 8.8 Summary: choosing where an object lives

| Situation | Choice |
|---|---|
| Object only needed inside this function/block | plain stack variable |
| Object must outlive the function, single owner | `std::unique_ptr<T>` |
| Object must outlive the function, shared by several owners (like your widget tree) | `std::shared_ptr<T>` |
| You truly need manual control (rare in modern code) | raw `new`/`delete` |

Next: Chapter 9 — namespaces, header guards, and the preprocessor in depth.
