# Chapter 5 — Pointers, References, Arrays, and Strings

## 5.1 What memory addresses are

Every variable lives somewhere in your computer's RAM, at a numeric
**address**. Normally you never see these addresses — you just use the
variable's name and the compiler handles the rest. A **pointer** is a
variable whose *value is itself an address* — i.e., it "points to" where
another variable lives.

## 5.2 Declaring and using pointers

```cpp
int score = 10;
int* scorePtr = &score;   // scorePtr now holds the ADDRESS of score

std::cout << score;        // 10          (the value)
std::cout << scorePtr;      // 0x7ffee...  (some memory address)
std::cout << *scorePtr;     // 10          (the value AT that address)

*scorePtr = 99;            // changes score itself, through the pointer
std::cout << score;         // 99
```

- `int*` — "pointer to an `int`" — the type of a variable that stores an
  `int`'s address.
- `&score` — the **address-of operator**: "give me the memory address where
  `score` lives," not its value.
- `*scorePtr` — the **dereference operator**: "go to the address stored in
  `scorePtr`, and give me the value that lives there." Note `*` is reused
  for both multiplication *and* dereferencing — the compiler figures out
  which from context.

Exactly this pattern appears in your own code:

```cpp
SkiaRenderer renderer(
    static_cast<SDL_Window*>(window.getNativeWindow())
);
```

- `SDL_Window*` — "pointer to an `SDL_Window`" — `getNativeWindow()`
  returns some generic pointer, and `static_cast<SDL_Window*>(...)`
  (Chapter 11) tells the compiler "trust me, treat this pointer as
  specifically pointing to an `SDL_Window`."

## 5.3 `nullptr`

```cpp
int* p = nullptr;   // p points to nothing, deliberately
if (p == nullptr) {
    std::cout << "p is empty" << std::endl;
}
```

`nullptr` is a keyword representing "a pointer that intentionally points
nowhere." Dereferencing (`*p`) a null pointer is undefined behavior and
typically crashes your program (a "segmentation fault") — always check
`if (ptr != nullptr)` before using a pointer you're unsure about.

## 5.4 References

A **reference** is an alias — another name for an *already-existing*
variable, not a separate address-holding variable like a pointer.

```cpp
int score = 10;
int& scoreRef = score;   // scoreRef IS score, just under another name

scoreRef = 50;
std::cout << score;       // 50 — changing scoreRef changed score itself
```

| | Pointer | Reference |
|---|---|---|
| Can be reassigned to point elsewhere later | Yes | No — bound forever at creation |
| Can be `nullptr` / "empty" | Yes | No — must always refer to something |
| Needs `*` to access the value | Yes | No — used exactly like the original variable |
| Common use | Optional / reassignable ownership, arrays | Function parameters (Chapter 4) |

## 5.5 `const` — meaning "cannot change"

```cpp
const int MAX_LIVES = 3;
MAX_LIVES = 5;   // COMPILE ERROR — const means the value is locked
```

`const` before a type means: once initialized, this can never be reassigned.
Applied to pointers, position matters:

```cpp
const int* a;   // pointer to a CONST int — can't change the int through a
int* const b;   // a CONST pointer to an int — can't repoint b, but can change *b
```

Combined with references (Chapter 4's `const Label&`), `const` is central to
writing safe, efficient C++: "give me read-only, no-copy access."

## 5.6 Arrays

```cpp
int scores[5] = {10, 20, 30, 40, 50};
std::cout << scores[0];   // 10 — arrays are zero-indexed!
std::cout << scores[4];   // 50 — the LAST valid index is size-1
```

- `int scores[5]` — a fixed block of 5 `int`s laid out contiguously in
  memory, one right after another.
- `scores[i]` — **subscript operator**: access the element at index `i`
  (counting from `0`). Accessing `scores[5]` (out of bounds) is undefined
  behavior — C++ does *not* automatically check this for you, unlike many
  other languages.

A plain C-style array's name silently "decays" into a pointer to its first
element in most expressions — which is why array and pointer syntax often
look interchangeable in older C++ code.

## 5.7 `std::string`

Modern C++ almost never uses raw `char` arrays directly for text; instead:

```cpp
#include <string>

std::string name = "Foton Framework";
std::cout << name.length();      // 16 — number of characters
std::cout << name + " v3";        // string concatenation with +
name += " (Beta)";                 // append in place
```

- `std::string` is a class (Chapter 6) from the standard library that
  manages a resizable block of characters for you automatically — no manual
  memory management needed, unlike raw `char*`.
- `.length()` (or `.size()`) — a **member function**: called with `.` on a
  `string` object, returns how many characters it holds.

This is exactly the type used all through your UI code, e.g. the `Label`
constructor:

```cpp
auto label = std::make_shared<Label>(
    150, 500, 100, 50,
    "Foton Framework"
);
```

Here `"Foton Framework"` (a string literal) is implicitly converted into a
`std::string` to match whatever parameter type `Label`'s constructor
expects (Chapter 6 explains constructors).

## 5.8 `std::vector` preview (fully covered in Chapter 7)

Where a plain array has a fixed size decided at compile time, `std::vector`
is a resizable array:

```cpp
#include <vector>
std::vector<int> scores;
scores.push_back(10);   // grows the vector by one, adding 10 at the end
```

Next: Chapter 6 — classes, structs, and object-oriented programming, where
we dig into your project's `Widget`/`Button`/`Label` class hierarchy.
