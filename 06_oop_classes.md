# Chapter 6 — Classes, Structs, and Object-Oriented Programming
### Using Your Real `Widget` → `Label` / `Button` Hierarchy

## 6.1 `struct` vs `class`

Both `struct` and `class` let you bundle related variables (**members** /
**fields**) and functions (**member functions** / **methods**) into one
custom type. The *only* difference in C++:

- `struct` members are `public` by default.
- `class` members are `private` by default.

That's it — everything else is identical. Your project uses `class`
throughout (`class Widget { ... };`).

## 6.2 A minimal class

```cpp
class Counter {
public:
    int value = 0;

    void increment() {
        value = value + 1;
    }
};
```

```cpp
Counter c;
c.increment();
std::cout << c.value;   // 1
```

- `public:` — an **access specifier**: everything below it (until the next
  specifier) can be accessed from *outside* the class, e.g. `c.value`.
- `private:` — the opposite: only accessible from inside the class's own
  member functions. Used to hide internal details ("encapsulation").
- `c.increment()` — the **member access operator** `.` calls a function
  that belongs to object `c`. Inside `increment()`, `value` automatically
  refers to *this particular* `c`'s `value`.

## 6.3 Your real `Widget` base class

```cpp
class Widget {
public:
    float x = 0;
    float y = 0;
    float w = 100;
    float h = 50;
    bool visible = true;

    std::vector<std::shared_ptr<Widget>> children;

    Widget(float x_ = 0, float y_ = 0, float w_ = 100, float h_ = 50)
        : x(x_), y(y_), w(w_), h(h_) {}

    virtual ~Widget() = default;

    virtual void draw(SkCanvas* canvas) {
        if (!visible) return;
        for (auto& child : children) {
            child->draw(canvas);
        }
    }
    // ...
};
```

### The constructor

```cpp
Widget(float x_ = 0, float y_ = 0, float w_ = 100, float h_ = 50)
    : x(x_), y(y_), w(w_), h(h_) {}
```

A **constructor** is a special member function, named exactly like the
class, with no return type, that runs automatically whenever an object is
created. Here:

- `x_`, `y_`, `w_`, `h_` are the *parameters* — trailing underscores are
  just a naming convention to avoid shadowing the member variables `x, y, w,
  h` (having a parameter and a member with the identical name is legal but
  confusing).
- `= 0`, `= 100`, `= 50` are **default arguments** (Chapter 4) — you can
  write `Widget()` with zero arguments and get sensible defaults.
- `: x(x_), y(y_), w(w_), h(h_)` is a **member initializer list** — the
  preferred way to set member variables from constructor parameters,
  running *before* the constructor's own `{}` body. It directly initializes
  `x` with `x_`'s value, and so on.
- The body `{}` is empty here because everything needed was already done in
  the initializer list.

### `virtual` and the destructor

```cpp
virtual ~Widget() = default;
```

- `~Widget()` — the **destructor**: runs automatically when an object is
  destroyed (goes out of scope, or is `delete`d). Its name is the class
  name with a `~` (tilde) in front.
- `virtual` — the single most important keyword for this whole hierarchy.
  It tells C++: "when this function is called through a *base-class*
  pointer/reference, always run the *most-derived* version, not necessarily
  `Widget`'s own." Without `virtual` here, deleting a `Button` through a
  `Widget*` pointer would only run `Widget`'s destructor, silently leaking
  any `Button`-specific resources — this is why every base class meant to
  be inherited from should have a `virtual` destructor.
- `= default` — tells the compiler "generate the normal, do-nothing
  destructor automatically" (as opposed to writing a custom body).

### `virtual void draw(...)`

```cpp
virtual void draw(SkCanvas* canvas) {
    if (!visible) return;
    for (auto& child : children) {
        child->draw(canvas);
    }
}
```

Because `draw` is `virtual`, any subclass (like `Label` or `Button`) can
**override** it with its own version, and calling `draw()` through a
`Widget*`/`Widget&` will correctly run that subclass's version instead of
`Widget`'s. This mechanism is called **runtime polymorphism** — see 6.5.

`for (auto& child : children)` is a **range-based for loop**: "for each
element in `children`, call it `child` (as a reference, `&`, to avoid
copying each `shared_ptr`), and run the body." `auto` (Chapter 7) means
"let the compiler figure out `child`'s type from `children`'s element type"
— here, `std::shared_ptr<Widget>&`.

### `const` member functions

```cpp
bool contains(float px, float py) const {
    return px >= x && px <= x + w &&
           py >= y && py <= y + h;
}
```

The trailing `const` (after the parameter list) promises: "calling this
function will never modify the object's own members." This lets `contains`
be called even on a `const Widget&` — and documents to every reader that
it's a pure, read-only check.

## 6.4 Inheritance: `Label : public Widget`

```cpp
class Label : public Widget {
public:
    std::string text;
    // ...
    Label(float x, float y, float w = 200, float h = 40, const std::string& txt = "")
        : Widget(x, y, w, h), text(txt) {}

    void draw(SkCanvas* canvas) override {
        // ... Label-specific drawing ...
        Widget::draw(canvas);
    }
};
```

- `class Label : public Widget` — `Label` **inherits** from `Widget`,
  meaning every `Label` object *automatically has* all of `Widget`'s
  members (`x`, `y`, `w`, `h`, `children`, etc.) plus whatever new members
  `Label` itself adds (`text`, `font`, `textColor`...). `Widget` is called
  the **base class** (or parent/superclass); `Label` is the **derived
  class** (or child/subclass).
- `public Widget` — `public` inheritance means "everything `Widget` exposed
  as public stays public in `Label` too" — the normal, standard choice for
  "is-a" relationships (a `Label` *is a* `Widget`).
- `: Widget(x, y, w, h)` in the constructor's initializer list explicitly
  calls `Widget`'s own constructor first, passing along the position/size,
  before `Label`'s own body/members are set up. Every derived class's base
  must be constructed before the derived part exists.
- `void draw(SkCanvas* canvas) override` — `override` is a keyword
  (technically a "contextual keyword") that says "I intend this to replace
  a `virtual` function from the base class." If you misspell the function
  signature, `override` makes the compiler *error* instead of silently
  creating an unrelated new function — an extremely valuable safety net.
- `Widget::draw(canvas);` at the end — explicitly calls the *base class's*
  version of `draw` from within the override, so `Label` still draws its
  children after drawing its own text/background. The `::` here means "not
  the virtual dispatch — specifically `Widget`'s own version."

## 6.5 Polymorphism in action

```cpp
std::shared_ptr<Widget> w = std::make_shared<Label>(0, 0, 100, 20, "Hi");
w->draw(canvas);   // runs LABEL's draw(), even though w's static type is Widget!
```

This is **polymorphism**: the same line of code (`w->draw(canvas)`) behaves
differently depending on what *kind* of object `w` actually points to at
runtime, entirely because `draw` was declared `virtual`. Your `GUI` class
almost certainly stores a `std::vector<std::shared_ptr<Widget>>` of mixed
widgets (buttons, labels, images...) and calls `draw()` on each — this is
*the* central reason `Widget` exists at all: so unrelated widget types can
be treated uniformly through one common interface.

## 6.6 A second inheritance example: `Button : public Widget`

```cpp
class Button : public Widget {
public:
    std::function<void()> onClick;
    std::shared_ptr<Label> textLabel;

    Button(float x, float y, float w, float h, const std::string& text)
        : Widget(x, y, w, h)
    {
        textLabel = std::make_shared<Label>(x, y, w, h, text);
        addChild(textLabel);
    }

    bool handleEvent(Event& e) override {
        if (e.type == Event::Type::MouseDown) {
            if (contains(e.x, e.y)) { pressed = true; return true; }
        }
        if (e.type == Event::Type::MouseUp) {
            if (pressed && contains(e.x, e.y)) {
                pressed = false;
                if (onClick) onClick();
                return true;
            }
            pressed = false;
        }
        return false;
    }
};
```

Notice `Button` doesn't inherit from `Label` — instead it **owns** a
`Label` as a member (`textLabel`), and its constructor calls `addChild
(textLabel)`, which is `Widget`'s own method, adding the label into
`Button`'s inherited `children` vector. This is called **composition**
("has-a") as opposed to inheritance ("is-a") — `Button` *has a* `Label`
rather than *being* one, which is the correct modeling choice here since a
button isn't really "a kind of label."

`if (onClick) onClick();` — `std::function` (Chapter 11) can be checked in
a boolean context: it's "truthy" if some callable has actually been
assigned to it (as your `main.cpp` does with `button->onClick = [label](){
...};`), and "falsy" (empty) otherwise. This guards against calling an
unset callback.

## 6.7 `enum class`

```cpp
enum class Align { Left, Center, Right };
Align alignment = Align::Left;
```

An **enum class** (scoped enumeration) defines a small, named set of
possible values. `Align::Left` must always be written with its `Align::`
prefix (unlike old C-style `enum`, whose values leak into the surrounding
scope) — this avoids naming collisions and makes code more self-documenting
at every call site, e.g. `setAlignment(Label::Align::Center);` in `Button`'s
constructor.

## 6.8 Access specifiers in more depth

| Specifier | Visible from... |
|---|---|
| `public` | anywhere |
| `protected` | this class, and any class that inherits from it |
| `private` | only this class's own member functions |

Your `Widget`/`Label`/`Button` classes keep everything `public` for
simplicity, but larger, more defensive codebases often mark raw data
`private` and expose controlled `get`/`set` functions instead (you can see
the beginnings of this pattern in `Label`'s `setText()`, `setFontSize()`,
etc. — "setters" that could later add validation logic without changing
any calling code).

Next: Chapter 7 — templates and the Standard Template Library (STL): the
`std::vector`, `std::shared_ptr`, `auto`, and lambda machinery you've
already seen used throughout this hierarchy.
