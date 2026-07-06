# Chapter 1 — What C++ Is, and How a Compiler Actually Works

## 1.1 What C++ is

C++ is a **compiled, statically-typed** programming language.

- **Compiled** means your human-readable text file (`.cpp`) is translated
  ahead of time into machine code (raw CPU instructions) that runs directly
  on the processor — unlike Python or JavaScript, which are read and
  executed line-by-line by an interpreter while the program runs.
- **Statically-typed** means every variable's type (whether it holds a
  number, text, etc.) is fixed and checked *before* the program ever runs,
  not while it's running.

Your `FotonV3` project is written in C++ because C++ gives you direct control
over memory and runs fast enough to draw graphics (via **Skia**) and read
input (via **SDL2**) many times per second — something a slower, interpreted
language struggles to do smoothly.

## 1.2 Installing a compiler

A **compiler** is the program that turns your `.cpp` files into an
executable program. On Linux (which your Makefile targets, using
`sdl2-config` and `g++`), the standard compiler is **GCC** (`g++` is its
C++ front-end):

```bash
sudo apt update
sudo apt install build-essential   # installs g++, gcc, make, etc.
```

Check it's installed:

```bash
g++ --version
```

Your project's Makefile already assumes `g++` exists (`CXX = g++`), so this
is the compiler your whole `FotonV3` framework is built with.

## 1.3 The four stages every C++ file goes through

This is the part almost nobody explains clearly to beginners, so let's go
slowly. When you run:

```bash
g++ -std=c++17 main.cpp -o main
```

`g++` is actually secretly running **four separate programs** in sequence.
Nothing is skipped — it just hides the intermediate steps from you.

```
main.cpp
   │
   │  Stage 1: PREPROCESSING
   ▼
main.i     (all #include files pasted in, all macros expanded)
   │
   │  Stage 2: COMPILING
   ▼
main.s     (CPU-independent assembly language)
   │
   │  Stage 3: ASSEMBLING
   ▼
main.o     (machine code, but not yet a runnable program — "object file")
   │
   │  Stage 4: LINKING
   ▼
main       (the final, runnable executable)
```

### Stage 1 — Preprocessing

The **preprocessor** handles every line starting with `#` (called a
**directive**) *before* real compiling begins. It does pure text substitution
— it doesn't understand C++ at all, only text.

- `#include "foton/ui/button.h"` → the entire contents of `button.h` are
  copy-pasted right there, replacing that line.
- `#define MAX 100` → every later occurrence of `MAX` in the file is
  replaced with `100`.

You can see this stage yourself:

```bash
g++ -E main.cpp -o main.i
```

Open `main.i` and you'll see thousands of lines — that's every header file
your `#include`s pulled in, fully expanded.

### Stage 2 — Compiling

Now the **compiler proper** reads that expanded text and checks it obeys
every C++ grammar rule (this is where you get errors like "expected `;`" or
"no matching function"). If it's all valid, the compiler translates your
C++ logic into **assembly language** — a very low-level, human-readable-ish
form of CPU instructions, one step above pure binary.

```bash
g++ -S main.cpp -o main.s
```

### Stage 3 — Assembling

The **assembler** turns that assembly text into actual binary machine code,
producing an **object file** (`.o`). This is real machine code, but it's not
runnable yet, because your program calls functions like `SDL_CreateWindow`
or `std::cout` that live in *other* files/libraries, and those calls are
just placeholders ("holes") at this point.

```bash
g++ -c main.cpp -o main.o
```

### Stage 4 — Linking

The **linker** is the final step, and it's the one most beginners have never
heard of by name, even though "linker error" / "undefined reference" is one
of the most common C++ error messages there is.

The linker's job: take *all* your `.o` object files, plus any external
**libraries** (`.a` static libraries or `.so` shared libraries), and fill in
every placeholder "hole" left by Stage 3, wiring each function call to the
actual address of that function's compiled code. It then bundles everything
into one final executable.

This is exactly what your project's `Makefile` does in one line:

```make
$(TARGET): $(SRC)
	$(CXX) $(CXXFLAGS) $(SRC) -o $(TARGET) $(LDFLAGS)
```

- `$(SRC)` — all your `.cpp` source files get compiled (Stages 1-3, done
  automatically) *and* linked together in this single `g++` call.
- `$(LDFLAGS)` — this is the **linker's** ingredient list: `-lskia`,
  `-lSDL2`, `-lGL`, etc. Each `-lXXX` tells the linker "go find
  `libXXX.so` (or `.a`) and use it to fill in the holes."
- `-L$(SKIA_DIR)/out/Release` tells the linker *where* to look for those
  library files (a search path), separate from where headers are found
  (`-I`, used in Stage 1/2).

**"Undefined reference to X"** = the linker searched every library you gave
it and could never find the real code for function/symbol `X`. It is
*always* a linking-stage error, never a compiling-stage error — which is why
the fix is almost always "add the right `-lXXX` flag," not "fix your syntax."

## 1.4 Compiling vs. running

Once linking succeeds, you have a real, standalone executable (e.g.
`show_case`, the `TARGET` in your Makefile). Running it —

```bash
./show_case
```

— asks your operating system to load that machine code into memory and jump
the CPU's instruction pointer to your `main()` function. Nothing about
"compiling" happens at this point anymore; it is pure execution.

## 1.5 Summary table

| Term | What it means |
|---|---|
| Preprocessor | Text-substitution pass; handles `#include`, `#define`, `#ifdef` |
| Compiler | Checks grammar/types, turns C++ into assembly |
| Assembler | Turns assembly into machine code (`.o` object file) |
| Linker | Stitches all `.o` files + libraries into one runnable executable |
| `-I` | "Include path" — where to find header files |
| `-L` | "Library path" — where to find `.a`/`.so` library files |
| `-l` | "Link this library" — e.g. `-lSDL2` links `libSDL2.so` |

Next: Chapter 2, where we write and fully dissect an actual Hello World.
