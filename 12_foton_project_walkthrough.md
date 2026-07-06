# Chapter 12 — Full Walkthrough of Your `examples/main.cpp`

Every technique below was covered in an earlier chapter — this chapter's
only job is to point at each line of your *actual* file and say exactly
which chapter explains it, tying the whole book together.

```cpp
#include "foton/core/window/sdl_window.h"
#include "foton/core/renderer/skia_renderer.h"
#include "foton/core/clock/clock.h"
#include "foton/ui/gui.h"
#include "foton/ui/button.h"
#include "foton/ui/label.h"
#include "foton/ui/lottie.h"
#include "foton/ui/svg.h"

#include <iostream>
#include <SDL2/SDL.h>

using namespace foton;
```

- Quoted `#include`s: your own project headers (Ch. 9). Angle-bracket
  ones: system/library headers (`iostream` = standard library, `SDL2/SDL.h`
  = the SDL2 library).
- `using namespace foton;` — pulls every name from `namespace foton` into
  reach without needing the `foton::` prefix (Ch. 9).

```cpp
int main() {
```

The single required entry point of every C++ program (Ch. 2).

```cpp
    SDLWindow window(800, 600, "Foton UI");
```

Creates a **stack** object (Ch. 8) named `window`, calling `SDLWindow`'s
constructor (Ch. 6) with three arguments: width `800`, height `600`, title
`"Foton UI"` (a `std::string`/string-literal, Ch. 5).

```cpp
    SkiaRenderer renderer(
        static_cast<SDL_Window*>(window.getNativeWindow())
    );
```

`window.getNativeWindow()` calls a member function (Ch. 6) on `window`,
returning some generic pointer type. `static_cast<SDL_Window*>(...)` (Ch.
11) converts it explicitly to the specific pointer type `SkiaRenderer`'s
constructor expects.

```cpp
    GUI gui;
```

Another stack object — presumably a class that owns a
`std::vector<std::shared_ptr<Widget>>` internally (Ch. 6/7), providing
`.add()`, `.draw()`, `.handleEvent()`.

```cpp
    auto lottie = std::make_shared<LottieWidget>(
        100, 100, 200, 200,
        "lego_loader.json"
    );
    lottie->play();

    gui.add(lottie);
```

- `auto` (Ch. 7): lets the compiler deduce `lottie`'s type
  (`std::shared_ptr<LottieWidget>`) from the right-hand side.
- `std::make_shared<LottieWidget>(...)` (Ch. 8): heap-allocates a
  `LottieWidget`, wrapped in reference-counted ownership.
- `lottie->play()` — arrow operator (Ch. 7) calling `LottieWidget`'s
  `play()` member function through the smart pointer.
- `gui.add(lottie)` copies the `shared_ptr` into `gui`'s internal list,
  bumping the reference count (Ch. 8) — both `lottie` (the local variable)
  and `gui`'s internal storage now share ownership of the same object.

```cpp
    auto label = std::make_shared<Label>(
        150, 500, 100, 50,
        "Foton Framework"
    );
    //label->loadFont("arial.ttf");

    label->color = SK_ColorBLACK;
    label->bgColor = SK_ColorRED;
   //label->bgColor = 0xFFFFC0CB;
```

- Same `make_shared` pattern as `lottie`, this time for `Label` (Ch. 6's
  `Label : public Widget`).
- The `//`-prefixed lines are disabled code (Ch. 2) — kept for reference or
  quick re-enabling, but skipped entirely by the preprocessor/compiler.
- `label->color = SK_ColorBLACK;` — direct member assignment (Ch. 6)
  through the arrow operator (Ch. 7). Note this file's `Label` variant
  exposes `color`/`bgColor` fields directly (a slightly different member
  naming than the `label.h` you saw in Chapter 6's `textColor`/
  `backgroundColor` — your project has multiple evolving versions of
  several files, e.g. `label.h` vs `label_.h`, which is worth eventually
  cleaning up so only one canonical version remains).

```cpp
    auto button = std::make_shared<Button>(
        500, 200,
        150, 50,
        "Click Me"
    );

    button->onClick = [label]() {
        label->text = "Button Clicked!";
        std::cout << "Clicked" << std::endl;
    };
```

- Constructs a `Button` (Ch. 6), which internally builds and owns its own
  `Label` child via composition.
- `button->onClick = [label]() { ... };` — assigns a lambda (Ch. 4) to the
  `std::function<void()>` member `onClick` (Ch. 7/11). `[label]` captures
  the outer `label` `shared_ptr` by value (Ch. 8): a cheap copy of the
  handle, both pointing at the same underlying `Label` object, keeping it
  alive as long as this lambda (stored inside `button`) exists.

```cpp
    int x = 0;
    int y = 0;
    for (int i = 0; i <= 100; i = i + 1) {
        for (int j = 0; j <= 10; j = j + 1) {

            auto svg = std::make_shared<SVG>(
                x, y, 20, 20,
                "github.svg"
            );

            y = y + j;
            gui.add(svg);
        }
        x = x + i;
    }
```

Nested `for` loops (Ch. 3), each iteration creating a new `SVG` widget (Ch.
6/8) positioned at the current `(x, y)`, then adding it to `gui`. `y = y +
j` increases `y` by an increasing amount each inner pass; `x = x + i`
increases `x` by the outer loop's own counter after each full inner loop
finishes — together laying out a scattering of SVG icons across the
screen with increasing spacing (rather than a perfectly even grid, since
the increments themselves grow each iteration).

```cpp
    gui.add(label);
    gui.add(button);
```

Finally register `label` and `button` too — note they were created earlier
but only added to `gui` here; order of *creation* and order of *adding to
the GUI* don't have to match.

```cpp
    bool running = true;
    Uint32 lastTime = SDL_GetTicks();
    int frameCount = 0;
```

- `bool running = true;` (Ch. 2) — controls the main loop below.
- `Uint32` — an SDL2 typedef for a 32-bit unsigned integer (Ch. 2's
  `unsigned int` family), used here for millisecond timestamps.
- `SDL_GetTicks()` — an SDL2 function (Ch. 4) returning milliseconds since
  the program started.

```cpp
    Clock::schedule_interval([lottie](float dt){
        lottie->update(dt);
    }, 1.0 / 10.0);
```

- `Clock::schedule_interval(...)` — a `static` member function (Ch. 11)
  called directly on the class, no `Clock` object needed.
- `[lottie](float dt){ ... }` — a lambda (Ch. 4) capturing `lottie` by
  value, taking one `float` parameter `dt` (delta time, Ch. 11), calling
  `lottie->update(dt)` each time this scheduled event fires.
- `1.0 / 10.0` — the interval in seconds between calls (every 0.1s here).

```cpp
    Clock::schedule_interval([button](float dt){
        Clock::schedule_once([button](float dt){
            std::cout << "This runs only once after " << dt << " seconds!" << std::endl;
            button->bgColor = SK_ColorBLUE;
        }, 3.0);
        // ...similar schedule_once calls for YELLOW at 6.0, RED at 9.0...
    }, 20);
```

A lambda capturing `button`, itself scheduling further one-shot lambdas
(`schedule_once`, Ch. 11) — nested lambdas are completely ordinary in C++;
each is just another callable value, storable, passable, and capable of
capturing whatever outer variables it needs (here, `button`, captured
again by value in each inner lambda).

```cpp
    while (running) {

        window.pollEvents([&](Event& e) {

            if (e.type == Event::Type::Quit)
                running = false;

            if (e.type == Event::Type::WindowResize)
                renderer.resize();

            gui.handleEvent(e);
        });
```

- `while (running)` (Ch. 3) — the main **game loop**, repeating every frame
  until `running` becomes `false`.
- `window.pollEvents([&](Event& e) { ... });` — passes a lambda into
  `pollEvents`, presumably called once per pending OS event.
  `[&]` (Ch. 4) captures *everything* used from the surrounding scope **by
  reference** — crucially including `running` itself, so the line `running
  = false;` inside the lambda actually modifies `main`'s own `running`
  variable, correctly stopping the outer `while` loop.
- `Event& e` — the event parameter, passed by reference (Ch. 5) to avoid
  copying, matching against `Event::Type` (Ch. 6's `enum class`, from
  `event.h`).
- `gui.handleEvent(e);` — forwards the event into `Widget::handleEvent`
  (Ch. 6), which recursively tries every child widget until one consumes
  it (e.g. `Button::handleEvent` reacting to a click).

```cpp
        SkCanvas* canvas = renderer.beginFrame();
        canvas->clear(SK_ColorWHITE);

        gui.draw(canvas);

        Clock::update();
        renderer.endFrame();
        window.swapBuffers();
```

- `SkCanvas* canvas = ...` — a raw pointer (Ch. 5) to Skia's drawing
  surface for this frame.
- `canvas->clear(SK_ColorWHITE);` — arrow operator (Ch. 7) calling Skia's
  own `clear` method.
- `gui.draw(canvas);` — calls `Widget::draw` (Ch. 6) polymorphically down
  the entire widget tree — every `Label`, `Button`, `SVG`, `LottieWidget`
  added earlier gets its own overridden `draw()` invoked in turn.
- `Clock::update();` — advances all scheduled callbacks (Ch. 11's `static
  double lastTime` trick computing real elapsed time).
- `renderer.endFrame(); window.swapBuffers();` — finish drawing this frame
  and present it on screen (double-buffering, a common graphics technique:
  draw off-screen, then swap the finished image into view all at once to
  avoid visible flicker/tearing).

```cpp
        frameCount++;
        Uint32 currentTime = SDL_GetTicks();
        if (currentTime - lastTime >= 1000) {
            float fps = frameCount * 1000.0f / (currentTime - lastTime);
            std::cout << "FPS: " << fps << std::endl;
            frameCount = 0;
            lastTime = currentTime;
        }
    }

    return 0;
}
```

- `frameCount++` (Ch. 3) — counts how many frames have rendered.
- Once a full second (`1000` ms) has passed, compute and print **frames per
  second** — a live performance counter — then reset the counter and
  timestamp for the next measuring window.
- `return 0;` (Ch. 2) — successful program exit, once `running` becomes
  `false` and the `while` loop ends.

## 12.2 What to read next

You now have every concept needed to read *any* file in your `FotonV3`
project — `foton/ui/gui.h`, `foton/core/renderer/skia_renderer.cpp`,
`foton/graphics/particle_system.h`, or any of your `examples/*.cpp` demos —
using exactly the same chapter references above. When you hit something
unfamiliar, it will almost always be:

- A new **class** with its own constructor/inheritance (Chapter 6).
- A new **STL container or smart pointer** (Chapter 7/8).
- A new **library function** (SDL2 or Skia's own API — not core C++ syntax
  at all, just a function you'd look up in that library's own docs, called
  exactly like any other function from Chapter 4).

Good luck, and happy building on Foton.
