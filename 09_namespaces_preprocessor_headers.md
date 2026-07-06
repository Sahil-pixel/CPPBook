# Chapter 9 — Namespaces, Header Guards, and the Preprocessor

## 9.1 Why namespaces exist

As programs grow, and especially once you combine your own code with
libraries (SDL2, Skia), name collisions become likely — two different
libraries might both define something called `Color` or `Window`.
**Namespaces** solve this by putting related names inside a named box.

Every file in your project does this:

```cpp
namespace foton {

class Widget { /* ... */ };
class Label : public Widget { /* ... */ };

} // namespace foton
```

Everything between `namespace foton { ... }` belongs to the `foton`
namespace. From outside, you'd refer to it fully as `foton::Widget`,
`foton::Label`, etc.

## 9.2 `using namespace`

```cpp
using namespace foton;

int main() {
    SDLWindow window(800, 600, "Foton UI");   // no "foton::" needed
    // ...
}
```

`using namespace foton;` pulls every name out of `foton` into the current
scope, so you can write `SDLWindow` instead of `foton::SDLWindow`
everywhere below that line. This is convenient in a small `main.cpp`, but
in large header files it's generally discouraged, since it can quietly
cause the exact name collisions namespaces were meant to prevent — a
common piece of advice is "never write `using namespace X;` inside a header
file that other files will `#include`."

## 9.3 `using` for a single name

```cpp
using foton::Label;   // only pulls in Label, nothing else from foton
```

More targeted than a blanket `using namespace`.

## 9.4 Nested/qualified access with `::`

```cpp
foton::Label::Align::Center
```

Read left to right: "inside namespace `foton`, inside class `Label`,
inside enum `Align`, the value `Center`." Each `::` walks one level deeper
into a named scope.

## 9.5 The preprocessor, revisited

Recall from Chapter 1 that the preprocessor runs *before* real compilation
and works by pure text substitution. Its directives all start with `#`.

### `#include`

```cpp
#include <iostream>            // angle brackets: system/standard headers
#include "foton/ui/button.h"    // quotes: your OWN project's headers first
```

The quote-vs-angle-bracket distinction changes *where the compiler looks
first* — quotes check your project's own folders (relative to the
including file, then your `-I` include paths) before falling back to
system paths; angle brackets go straight to system/library search paths.

### `#define` — macros

```cpp
#define PI 3.14159
#define SQUARE(x) ((x) * (x))

double area = PI * SQUARE(5);   // expands to: 3.14159 * ((5) * (5))
```

A macro is pure textual find-and-replace, performed with zero understanding
of C++ syntax or types — this is exactly why modern C++ prefers `const`
variables and real (template) functions over macros wherever possible: a
macro can't be type-checked, and can behave surprisingly if you're not
careful with parentheses (notice how `SQUARE` wraps everything in extra
`()` precisely to avoid operator-precedence bugs from raw text
substitution).

### `#pragma once` — the header guard your project actually uses

Every single header in your `FotonV3` project (`widget.h`, `label.h`,
`button.h`, `event.h`, ...) starts with:

```cpp
#pragma once
```

**The problem it solves:** if `main.cpp` includes both `label.h` and
`button.h`, and `button.h` *also* includes `label.h` internally (which it
does, since a `Button` owns a `Label`), then without protection, `label.h`'s
entire contents would get pasted into the final expanded file **twice** —
causing "class Label redefined" compiler errors.

`#pragma once`, placed at the very top of a header file, tells the
preprocessor: "if this exact file has already been included once during
this compilation, skip it silently the second time." It's a modern,
compiler-supported shortcut for the older, more verbose pattern you'll
still see in many codebases:

```cpp
#ifndef WIDGET_H      // "if WIDGET_H has NOT been defined yet"
#define WIDGET_H       // define it now, so future includes get skipped
// ... entire header contents ...
#endif                  // end of the #ifndef block
```

Both achieve the identical goal; `#pragma once` is simply less typing and
less error-prone (no risk of copy-pasting the wrong guard name into a new
file), though technically it's a compiler extension rather than part of the
official C++ standard — in practice, every major compiler (GCC, Clang,
MSVC) supports it.

### `#ifdef` / `#ifndef` / `#endif` for conditional compilation

```cpp
#ifdef _WIN32
    // Windows-only code
#else
    // everything else (Linux, in your Makefile's case)
#endif
```

This lets one codebase compile differently depending on platform, build
configuration, or feature flags, entirely at the preprocessor stage —
before the real compiler ever sees the "wrong" branch's code at all.

## 9.6 Order of operations recap

For any given `.cpp` file being built:

1. **Preprocessor** expands all `#include`s and `#define`s (this chapter).
2. **Compiler** checks syntax/types of the fully-expanded text, using
   `namespace`s (this chapter) to resolve which `Widget`, `Label`, etc. you
   mean.
3. **Assembler** and **Linker** finish the job (Chapter 1), with the linker
   needing to find the *actual* compiled code for every name your compiled
   `.o` file references — including names inside `namespace foton`.

Next: Chapter 10 — multi-file builds, object files, and a full line-by-line
explanation of your project's actual `Makefile`.
