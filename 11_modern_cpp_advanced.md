# Chapter 11 — Modern C++: Move Semantics, Operator Overloading, Casts, `static`, `constexpr`

This chapter explains the more advanced keywords/patterns your project
actually uses in `foton/graphics/path.h`, `color.h`, and `clock.h`.

## 11.1 Copying vs. moving

Copying an object duplicates all its data. **Moving** an object instead
*steals* its internals and leaves the original in a valid-but-empty state —
much cheaper when the original is about to be discarded anyway (e.g. a
temporary, or a return value).

Your `Path` class deliberately disables copying and only allows moving:

```cpp
class Path {
public:
    Path();
    ~Path();

    // Movable, non-copyable for performance
    Path(Path&& other) noexcept;
    Path& operator=(Path&& other) noexcept;
    Path(const Path&) = delete;
    Path& operator=(const Path&) = delete;
    // ...
};
```

- `Path(Path&& other) noexcept;` — the **move constructor**. `Path&&` is an
  **rvalue reference** — a reference that specifically binds to temporary,
  about-to-be-destroyed values (as opposed to `Path&`, which binds to a
  normal, ongoing variable). It means "build a new `Path` by stealing
  `other`'s internal data," rather than copying it.
- `Path& operator=(Path&& other) noexcept;` — the **move assignment
  operator**: same idea, but for `existingPath = someTemporaryPath;`.
- `noexcept` — a promise: "this function will never throw an exception."
  This matters a lot for containers like `std::vector`: when a vector needs
  to grow and relocate its elements, it will *only* use your move
  constructor (instead of falling back to a safer copy) if it's marked
  `noexcept` — otherwise the standard library can't guarantee safety if a
  move were to fail partway through.
- `Path(const Path&) = delete;` — the **copy constructor**, explicitly
  `= delete`d. This isn't "not implemented" — it's the compiler *refusing
  to compile* any code that tries to copy a `Path` at all, producing a
  clear error instead of a confusing linker error later.
- `Path& operator=(const Path&) = delete;` — likewise disables the **copy
  assignment operator**.

Why disable copying here? `Path` wraps `SkPathBuilder`, a potentially
expensive Skia geometry-building object — the class's author decided
copying an entire path's geometry silently, just from `Path a = b;`, would
be too easy to do by accident and too expensive to allow implicitly. If you
genuinely need a second copy, you'd have to write an explicit method for
it, making the cost visible in the code.

## 11.2 Operator overloading

C++ lets you redefine what operators like `+`, `=`, or even a type
conversion mean for your own classes, using the `operator` keyword.

```cpp
constexpr operator SkColor() const
{
    return SkColorSetARGB(a, r, g, b);
}
```

This is a **user-defined conversion operator**: it means "a `Color` object
can be silently used anywhere an `SkColor` is expected," automatically
calling this function to do the conversion. This is exactly why your
`main.cpp` can write:

```cpp
label->color = SK_ColorBLACK;
```

`SK_ColorBLACK` is a raw Skia `SkColor`, but if `label->color` were of type
`foton::Color`, this operator (in reverse conceptually — here shown
converting *from* `Color`) is the kind of mechanism that lets two related
color types interoperate without the caller writing manual conversion calls
everywhere. The comment in your own file even says so: `// IMPORTANT:
implicit conversion for old code compatibility`.

Fluent/chainable methods, also seen in `Path`, use `operator`-adjacent
design (returning a reference to `*this`) rather than a literal overloaded
operator:

```cpp
Path& moveTo(float x, float y);
Path& lineTo(float x, float y);
```

Each returns `Path&` (a reference to itself), enabling call-chaining:

```cpp
path.moveTo(0, 0).lineTo(10, 0).lineTo(10, 10).close();
```

Every call returns the same `Path` object by reference, so the next method
can be called directly on the result — this is called the "fluent
interface" pattern.

## 11.3 `constexpr`

```cpp
constexpr Color() : r(0), g(0), b(0), a(255) {}

constexpr Color(uint8_t r, uint8_t g, uint8_t b, uint8_t a = 255)
    : r(r), g(g), b(b), a(a) {}
```

`constexpr` means "the compiler can evaluate this at **compile time**, if
given compile-time-known inputs" — producing a genuine constant baked
directly into the compiled program, with zero runtime cost, rather than
computed each time the program actually runs. `Color`'s constructors and
helper functions (`RGBA`, `ARGB`, `toSkia`, `withAlpha`) are all marked
`constexpr` so that writing something like `constexpr Color red(255,0,0);`
at file scope costs literally nothing at runtime.

## 11.4 `static` (three different meanings — context matters!)

`static` means something different depending on where it's written:

**1. Inside a class, on a member function/variable** — "belongs to the
class itself, not to any one object":

```cpp
static void schedule_interval(const std::function<void(float)>& cb, double interval) {
    events().push_back({cb, interval, 0.0, true});
}
```

`Clock::schedule_interval(...)` is called directly on the *class*, with no
`Clock` object needed at all (`Clock::schedule_interval(...)`, not
`myClockInstance.schedule_interval(...)`), because it doesn't need any
particular object's own data.

**2. Inside a function body, on a local variable** — "keep this variable's
value between calls, instead of resetting it every time the function runs":

```cpp
static void update() {
    // ...
    static double lastTime = currentTime;
    double dtReal = currentTime - lastTime;
    lastTime = currentTime;
    // ...
}
```

`static double lastTime` is initialized *only once*, the very first time
`update()` ever runs. On every subsequent call, `lastTime` still holds
whatever it was set to at the end of the *previous* call — exactly what's
needed here to compute `dtReal` (delta time since the last frame) for a
game loop / clock system.

**3. At file scope, outside any function/class** — "only visible inside
this one `.cpp` file, not linkable from anywhere else" (less common in
modern code, mostly superseded by anonymous namespaces).

## 11.5 Casts: `static_cast`

```cpp
SkiaRenderer renderer(
    static_cast<SDL_Window*>(window.getNativeWindow())
);
```

`static_cast<NewType>(expression)` explicitly converts `expression` to
`NewType`, checked as much as possible at compile time. It's the
modern, safer replacement for old C-style casts like `(SDL_Window*)ptr`,
because it refuses conversions that make no logical sense (unlike a C-style
cast, which will forcibly reinterpret almost anything). Use it whenever you
need to convert between related types — numeric conversions
(`static_cast<int>(someDouble)`), or, as here, converting a generic
`void*` handle back into the specific pointer type you know it really is.

(Other cast forms exist — `dynamic_cast` for safe downcasting through
polymorphic hierarchies with a runtime check, `const_cast` for adding/
removing `const`, `reinterpret_cast` for low-level, unsafe bit
reinterpretation — but `static_cast` covers the overwhelming majority of
everyday needs.)

## 11.6 `mutable`

```cpp
private:
    mutable SkPathBuilder m_builder;
```

and:

```cpp
SkPath getNativePath() const { return m_builder.snapshot(); }
```

Recall from Chapter 6 that a `const` member function promises not to
modify the object. But `m_builder.snapshot()` might need to do some
internal bookkeeping on `m_builder` even though logically `getNativePath()`
is a read-only query from the caller's point of view. `mutable` marks
`m_builder` as an exception to `const`'s rule: it can still be modified even
inside `const` member functions — a controlled escape hatch for internal
implementation details that don't affect the object's externally-visible
state.

## 11.7 `std::function` recap and callback design

From Chapter 7/8, `Clock` stores callbacks as `std::function<void(float)>`:

```cpp
struct ClockEvent {
    std::function<void(float)> callback; // callback with dt
    double interval;
    double elapsed = 0.0;
    bool repeat = true;
};
```

`std::function<void(float)>` means "any callable taking one `float`
argument and returning nothing" — the `float` here is the frame's **delta
time** (`dt`, time elapsed since the last update), a near-universal pattern
in real-time graphics/game code for making animation speed independent of
how fast the computer happens to be running.

## 11.8 Brace/uniform initialization

```cpp
events().push_back({cb, interval, 0.0, true});
```

`{cb, interval, 0.0, true}` is **brace initialization**, constructing a
temporary `ClockEvent` directly from its four members in order, without
writing `ClockEvent(...)` explicitly — the compiler infers the target type
from `push_back`'s expected parameter type (`ClockEvent`).

Next: Chapter 12 — a full guided walkthrough of your own `main.cpp` and
`show_case.cpp`, tying every chapter in this book together on real code.
