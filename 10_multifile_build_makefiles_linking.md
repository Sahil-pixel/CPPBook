# Chapter 10 — Multi-File Projects, Object Files, and Your Real Makefile

## 10.1 Why real projects are split into many files

A single giant `.cpp` file becomes unmanageable fast. Your `FotonV3`
project splits code by responsibility:

```
foton/core/window/sdl_window.h    + sdl_window.cpp     (window management)
foton/core/renderer/skia_renderer.h + skia_renderer.cpp (drawing backend)
foton/ui/widget.h, label.h, button.h, ...               (UI widgets)
show_case.cpp / main.cpp / examples/*.cpp                (actual programs)
```

Each `.h` file is the **interface** (what other files are allowed to use —
Chapter 4's "declaration"); each `.cpp` is the **implementation** (the real
logic — Chapter 4's "definition"). This split means changing
`skia_renderer.cpp`'s internals doesn't force every file that merely
`#include`s `skia_renderer.h` to change — only files that actually use the
changed behavior need recompiling, once you have a real build system.

## 10.2 Compiling multiple files, step by step

Recall Chapter 1's four stages. For a multi-file project, Stages 1-3
(preprocess/compile/assemble) happen **separately for every `.cpp` file**,
producing one `.o` object file each:

```bash
g++ -c show_case.cpp                        -o show_case.o
g++ -c foton/core/window/sdl_window.cpp      -o sdl_window.o
g++ -c foton/core/renderer/skia_renderer.cpp -o skia_renderer.o
g++ -c foton/graphics/path.cpp               -o path.o
```

Only Stage 4 (linking) combines them **all at once**, into one executable:

```bash
g++ show_case.o sdl_window.o skia_renderer.o path.o -o show_case <LDFLAGS...>
```

Doing this by hand for a real project (dozens of files, dozens of linker
flags) is tedious and error-prone — which is exactly the problem `make`
solves.

## 10.3 What `make` and a `Makefile` actually are

`make` is a build-automation tool. A `Makefile` describes **rules**: "to
produce output X, you need inputs Y, and here's the exact command to run."
`make` then figures out what actually needs rebuilding (by comparing file
modification timestamps) and runs only the necessary commands.

## 10.4 Your project's actual root Makefile, explained line by line

```make
# Skia + SDL2 + OpenGL build
SKIA_DIR=$(HOME)/skia

CXX = g++
CXXFLAGS = -std=c++17 -O2 `sdl2-config --cflags` -I$(SKIA_DIR) -I.
LDFLAGS = `sdl2-config --libs` \
          -L$(SKIA_DIR)/out/Release \
          -lskottie \
          -lsvg \
          -lskshaper \
          -lskunicode_icu \
          -lskunicode_core \
          -ljsonreader \
          -lskresources \
          -lsksg \
          -lskia \
          -lfontconfig \
          -lGL -ldl -lpthread -lfreetype

TARGET = show_case
SRC = show_case.cpp \
      foton/core/window/sdl_window.cpp \
      foton/core/renderer/skia_renderer.cpp \
      foton/graphics/path.cpp

all: $(TARGET)

$(TARGET): $(SRC)
	$(CXX) $(CXXFLAGS) $(SRC) -o $(TARGET) $(LDFLAGS)

clean:
	rm -f $(TARGET)
```

- `SKIA_DIR=$(HOME)/skia` — a **Makefile variable**, `SKIA_DIR`, holding a
  file path. `$(HOME)` is your shell's home-directory environment variable,
  expanded by `make`. `$(SKIA_DIR)` later re-uses this value.
- `CXX = g++` — the variable naming which compiler to invoke. Using a
  variable (instead of hard-coding `g++` everywhere below) means switching
  compilers only requires changing this one line.
- `CXXFLAGS` — conventionally, "the flags passed to the C++ compiler":
  - `-std=c++17` — "use the C++17 language standard" (the version of the
    C++ language rules to follow — newer standards add features like
    improved `auto`, structured bindings, etc.).
  - `-O2` — an optimization level: ask the compiler to make the resulting
    machine code run faster (at the cost of longer compile times and
    slightly harder-to-debug output). `-O0` (default) does no optimizing;
    `-O3` optimizes even more aggressively.
  - `` `sdl2-config --cflags` `` — backticks run a shell command and
    substitute its *output* directly into the Makefile line; `sdl2-config`
    is a small helper program (installed with SDL2's dev package) that
    prints exactly which `-I` (include path) flags are needed to compile
    against SDL2 on *this specific machine* — avoiding hardcoding a path
    that might differ between computers.
  - `-I$(SKIA_DIR)` and `-I.` — "also look for headers inside `$(SKIA_DIR)`
    and inside the current directory (`.`)" — this is what lets
    `#include "foton/ui/button.h"` (a quoted, relative include, Chapter 9)
    successfully resolve.
- `LDFLAGS` — conventionally, "the flags passed to the **linker**"
  (Chapter 1, Stage 4):
  - `` `sdl2-config --libs` `` — again runs a shell command, this time
    producing the `-lSDL2` (and related) flags needed to link SDL2 itself.
  - `-L$(SKIA_DIR)/out/Release` — "also search this folder for library
    files" (where Skia was built to).
  - `-lskottie -lsvg -lskshaper ... -lskia -lfontconfig -lGL -ldl -lpthread
    -lfreetype` — each is a separate `-lXXX` flag (Chapter 1): "link
    against `libXXX`." Skia's animation support (`skottie`, used by your
    `LottieWidget`), SVG support (`svg`, used by `svg.h`), font shaping
    (`skshaper`, `skunicode_*`, `fontconfig`, `freetype`), OpenGL rendering
    (`GL`), dynamic loading (`dl`), and threading (`pthread`) are all
    external libraries your code depends on, and *every single one* must be
    listed here or the linker will report "undefined reference" errors for
    any function it can't find.
- `TARGET = show_case` — the name of the final executable this Makefile
  produces.
- `SRC = show_case.cpp \` ... — a list of every `.cpp` **source file**
  needed for this particular executable. The trailing `\` at the end of a
  line is Makefile syntax for "this logical line continues on the next
  physical line" — purely for readability, since the list would otherwise
  be one enormous single line.
- `all: $(TARGET)` — a **rule**: the target named `all` "depends on"
  `$(TARGET)` (i.e. `show_case`). Running plain `make` with no arguments
  builds the *first* rule in the file by convention, so this makes `make`
  alone equivalent to `make show_case`.
- `$(TARGET): $(SRC)` — the real rule: "to build `show_case`, you need all
  the files listed in `$(SRC)`." If any of those `.cpp` files (or a header
  they depend on) is newer than the existing `show_case` binary, `make`
  knows a rebuild is needed.
- The next line, indented **with a real tab character** (not spaces — this
  trips up almost every Makefile beginner at least once), is the actual
  shell command to run to satisfy that rule: invoke `$(CXX)` with all the
  flags, compiling *and* linking all of `$(SRC)` together in one command —
  in this simple setup, `g++` quietly performs Stages 1-4 all at once
  per invocation, rather than the project keeping separate persisted `.o`
  files between builds.
- `clean:` — a conventional rule name (not special to `make` itself) that
  deletes build output, letting you force a full rebuild with `make clean
  && make`.

## 10.5 Running it

```bash
make            # builds show_case using the rules above
./show_case      # runs the compiled program
make clean       # deletes show_case
```

## 10.6 Your `examples/Makefile` — same pattern, different target

```make
TARGET = demo4
SRC = demo4.cpp \
      foton/core/window/sdl_window.cpp \
      foton/core/renderer/skia_renderer.cpp
```

Notice `examples/` reuses the *exact same* `CXXFLAGS`/`LDFLAGS` structure,
just pointing `TARGET`/`SRC` at a different example file (`demo4.cpp`
instead of `show_case.cpp`) — this is why your project has so many
near-identical `Makefile`/`Makefile2` variants scattered around (one per
example program you wanted to build standalone).

## 10.7 Static (`.a`) vs shared (`.so`) libraries, briefly

- A **static library** (`.a`) is copied *into* your final executable at
  link time — the executable becomes self-contained but larger.
- A **shared library** (`.so`, "shared object") stays as a separate file on
  disk; your executable only stores a reference to it, and the operating
  system loads it at runtime. This is why running a freshly-built
  executable on a different machine can fail with "cannot find libX.so" —
  the shared library itself must also be present at runtime, not just at
  link time.

Skia's `libskia.a`/`.so` and SDL2's `libSDL2.so` are exactly the kind of
libraries your `-l` flags above are asking the linker to find and use.

Next: Chapter 11 — modern C++ idioms: move semantics, `static_cast`, and
tying `std::function` together properly.
