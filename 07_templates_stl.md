# Chapter 7 — Templates, `auto`, and the Standard Template Library (STL)

## 7.1 The problem templates solve

Without templates, you'd need a separate `max` function for every type:

```cpp
int maxInt(int a, int b) { return a > b ? a : b; }
double maxDouble(double a, double b) { return a > b ? a : b; }
```

## 7.2 Function templates

```cpp
template <typename T>
T maxOf(T a, T b) {
    return a > b ? a : b;
}

maxOf(3, 7);       // T becomes int
maxOf(3.5, 2.1);   // T becomes double
```

- `template <typename T>` — declares that what follows is a **template**: a
  blueprint, not real code yet. `T` is a placeholder type name (any
  identifier works; `T` is just convention).
- `typename T` — "T is a type, to be decided later." (`class T` is an
  older, functionally identical, spelling.)
- The compiler generates a real, concrete function for *each different*
  type you actually call `maxOf` with, at compile time — this is called
  **template instantiation**. There is zero runtime cost; it's as if you'd
  hand-written `maxOf<int>` and `maxOf<double>` yourself.
- `a > b ? a : b` — the **ternary conditional operator**: `condition ?
  valueIfTrue : valueIfFalse`, a compact one-line `if/else` that produces a
  value.

## 7.3 Class templates

```cpp
template <typename T>
class Box {
public:
    T value;
    Box(T v) : value(v) {}
};

Box<int> intBox(5);
Box<std::string> strBox("hello");
```

`std::vector`, `std::shared_ptr`, `std::function` — every "container-like"
type you've seen so far is a class template. `Box<int>` reads as "the `Box`
template, instantiated with `T = int`."

## 7.4 `std::vector<T>` — a resizable array

```cpp
#include <vector>

std::vector<std::shared_ptr<Widget>> children;
children.push_back(myLabel);       // add an element at the end
children.size();                    // how many elements right now
children[0];                        // access by index, like a normal array
children.clear();                   // remove everything
```

This is exactly `Widget`'s own `children` member (Chapter 6):

```cpp
std::vector<std::shared_ptr<Widget>> children;
```

Read right to left: "a `vector` of (`shared_ptr` of `Widget`)" — a
resizable list, where each slot holds a smart pointer to some `Widget` (or
any of its subclasses, thanks to polymorphism).

Common operations used throughout your code:

```cpp
void addChild(const std::shared_ptr<Widget>& child) {
    children.push_back(child);
}

void removeChild(const std::shared_ptr<Widget>& child) {
    children.erase(
        std::remove(children.begin(), children.end(), child),
        children.end()
    );
}
```

- `children.begin()` / `children.end()` — **iterators**: `begin()` points
  to the first element, `end()` points *just past* the last element (a
  sentinel, never dereferenced). Together they describe a range.
- `std::remove(begin, end, value)` — from `<algorithm>`: doesn't actually
  shrink the vector; it shuffles all *non-matching* elements to the front
  and returns an iterator marking where the "removed" (now garbage) tail
  begins.
- `children.erase(newEnd, children.end())` — actually shrinks the vector,
  deleting everything from that returned iterator to the true end. This
  combined `remove` + `erase` two-step is famous enough to have a nickname:
  the **erase-remove idiom**.

## 7.5 `auto`

```cpp
auto x = 5;              // x is int
auto name = std::string("Foton"); // name is std::string
auto lottie = std::make_shared<LottieWidget>(100, 100, 200, 200, "lego_loader.json");
```

`auto` tells the compiler "look at the right-hand side and use *that*
expression's type for this variable — I don't want to spell it out myself."
This is invaluable for genuinely long types like
`std::shared_ptr<LottieWidget>`, exactly as seen in your own `main.cpp`.
`auto` is resolved entirely at compile time — it is **not** like a
dynamically-typed language variable; once deduced, the type is fixed
forever for that variable.

## 7.6 `std::shared_ptr<T>` (smart pointers, previewed here, detailed in Ch. 8)

```cpp
auto label = std::make_shared<Label>(150, 500, 100, 50, "Foton Framework");
```

`std::make_shared<Label>(...)` allocates a `Label` on the heap and wraps it
in a `std::shared_ptr<Label>` — a smart pointer that automatically deletes
the `Label` once nobody references it anymore (Chapter 8 explains exactly
how). `label` is used afterwards almost identically to a raw pointer:
`label->text = "..."`, `label->color = ...`.

## 7.7 `std::function<T>`

```cpp
std::function<void()> onClick;
```

`std::function<void()>` is a template type meaning "any callable thing that
takes no arguments and returns `void`" — could be a plain function, a
lambda, or more. Your `Button` class stores its click-handler this way,
which is exactly why it can accept the raw lambda `[label]() { ... }` from
`main.cpp` — the lambda's type is convertible into `std::function<void()>`.

## 7.8 `std::map` (a quick preview for later use)

```cpp
#include <map>
std::map<std::string, int> scoresByName;
scoresByName["Alice"] = 10;
scoresByName["Bob"] = 7;
std::cout << scoresByName["Alice"];   // 10
```

A `std::map<Key, Value>` stores key→value pairs, automatically kept sorted
by key, with fast lookup by key via `[]`.

## 7.9 The arrow operator `->`

You've seen `label->text`, `button->onClick`, `child->draw(canvas)`
everywhere. `ptr->member` is shorthand for `(*ptr).member` — "dereference
the pointer, then access a member" — one operator instead of two. It works
identically for raw pointers (`Widget*`) and smart pointers
(`shared_ptr<Widget>`), which is exactly why smart pointers can be used
"like" raw pointers throughout your codebase.

Next: Chapter 8 — memory management: stack vs heap, and exactly how
`shared_ptr` avoids memory leaks.
