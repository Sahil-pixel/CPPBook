# Chapter 4 — Functions

## 4.1 Anatomy of a function

```cpp
int add(int a, int b) {
    return a + b;
}
```

- `int` (first one) — the **return type**: the type of value this function
  sends back to whoever calls it.
- `add` — the function's name.
- `(int a, int b)` — the **parameter list**: named inputs, each with its own
  type. `a` and `b` are local to this function only.
- `{ ... }` — the function **body**.
- `return a + b;` — computes `a + b` and immediately hands that value back,
  ending the function.

Calling it:

```cpp
int result = add(3, 4);   // result == 7
```

## 4.2 `void` functions (no return value)

```cpp
void greet(std::string name) {
    std::cout << "Hello, " << name << std::endl;
    // no return statement needed
}
```

`void` means "this function doesn't hand back a value." You can still write
a bare `return;` inside it to exit early, just without a value after it.

## 4.3 Declaration vs. definition (why headers matter)

A function's **declaration** (also called a **prototype**) just announces
its name/return type/parameters, without a body:

```cpp
int add(int a, int b);   // declaration — "trust me, this exists somewhere"
```

Its **definition** is the declaration *plus* the body:

```cpp
int add(int a, int b) {   // definition — the actual code
    return a + b;
}
```

This split is exactly why your project has both `.h` files (declarations —
what other files are *allowed to call*) and `.cpp` files (definitions — the
actual implementation). For example `foton/core/window/sdl_window.h`
declares the `SDLWindow` class's functions, while
`foton/core/window/sdl_window.cpp` defines what they actually do. Other
files only need to `#include` the `.h` to know a function exists; the
linker (Chapter 1) later connects each call to its real definition once
everything is compiled.

## 4.4 Passing arguments: by value vs. by reference

```cpp
void byValue(int x)      { x = 99; }   // modifies a LOCAL COPY only
void byReference(int& x) { x = 99; }   // modifies the ORIGINAL variable
```

- `int x` — a plain parameter is passed **by value**: the function receives
  a brand-new copy. Changes inside the function never affect the caller's
  variable.
- `int& x` — the `&` here means **reference** parameter (Chapter 5 covers
  references fully): the function receives an alias to the *original*
  variable itself, so changes inside it are visible to the caller too.

This matters enormously for performance with large objects — copying a big
object every function call is wasteful, so C++ code (including yours) often
passes objects **by const reference**:

```cpp
void drawLabel(const Label& label) { /* read-only access, no copy made */ }
```

- `const Label&` — "a reference to a `Label`, and I promise not to modify
  it." This is the single most common parameter pattern in real C++ code:
  fast (no copy) *and* safe (can't accidentally mutate the caller's data).

## 4.5 Default arguments

```cpp
void log(std::string message, bool urgent = false) {
    if (urgent) std::cout << "[URGENT] ";
    std::cout << message << std::endl;
}

log("Saved file");          // urgent defaults to false
log("Disk full!", true);    // urgent explicitly true
```

`bool urgent = false` in the parameter list means: "if the caller doesn't
supply this argument, use `false` automatically."

## 4.6 Function overloading

C++ allows **multiple functions with the same name**, as long as their
parameter types/counts differ — the compiler picks the right one based on
what you pass in, at compile time.

```cpp
int square(int x)    { return x * x; }
double square(double x) { return x * x; }
```

```cpp
square(5);      // calls the int version
square(5.5);    // calls the double version
```

This is *not* the same as overriding (Chapter 6) — overloading is resolved
at compile time based purely on the argument types you write.

## 4.7 Lambdas — anonymous inline functions

Your own `main.cpp` uses this exact pattern:

```cpp
button->onClick = [label]() {
    label->text = "Button Clicked!";
    std::cout << "Clicked" << std::endl;
};
```

This is a **lambda expression** — a function written inline, with no name,
assigned directly to `button->onClick`. Breaking it down:

- `[label]` — the **capture list**: "let this lambda use the outside
  variable `label` (a `shared_ptr<Label>`) from inside its own body," even
  though `label` isn't a parameter. Capturing `[label]` by value copies the
  shared pointer (cheap — it's just a reference-counted handle, Chapter 8),
  so both the lambda and the rest of `main` still refer to the *same*
  underlying `Label` object.
- `()` — the parameter list (empty here — this lambda takes no arguments
  when called).
- `{ ... }` — the body, identical in spirit to any normal function body.
- The whole `[label]() { ... }` expression evaluates to a callable object,
  which gets stored into `button->onClick` (likely a `std::function<void()>`
  member — Chapter 11) so it can be invoked later, whenever the button is
  actually clicked.

Common capture forms:

| Syntax | Meaning |
|---|---|
| `[]` | capture nothing |
| `[x]` | capture `x` by value (a copy) |
| `[&x]` | capture `x` by reference (the real variable) |
| `[=]` | capture everything used, by value |
| `[&]` | capture everything used, by reference |
| `[this]` | capture the enclosing object's `this` pointer (inside a class method) |

Next: Chapter 5 — pointers, references, arrays, and strings.
