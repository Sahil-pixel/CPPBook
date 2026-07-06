# The Foton C++ Book
### Learn C++ from Zero, Using Your Own FotonV3 Project as the Example Code

This is a complete C++ book written for you as a total beginner. Every idea is
explained in plain words first, then shown with a tiny example, and finally
connected back to real code taken from **your own `FotonV3` project**
(the SDL2 + Skia UI/graphics framework you uploaded). By the end you will
understand every piece of syntax used in files like `main.cpp`,
`show_case.cpp`, `foton/ui/button.h`, and your `Makefile`.

## How to read this book

The book is split into chapters, each its own file, so you can read it like a
real book (one chapter at a time) instead of one giant wall of text.

| # | Chapter | What you'll learn |
|---|---------|--------------------|
| 1 | `01_intro_and_toolchain.md` | What C++ is, installing a compiler, and **how compiling + linking actually works** |
| 2 | `02_hello_world_basics.md` | Hello World, variables, types, keywords, `#include`, `main()` |
| 3 | `03_operators_control_flow.md` | Operators, `if/else`, loops, `switch` |
| 4 | `04_functions.md` | Functions, parameters, overloading, default args, `inline` |
| 5 | `05_pointers_references_arrays_strings.md` | Pointers, references, arrays, `std::string`, `const` |
| 6 | `06_oop_classes.md` | `struct`/`class`, constructors, inheritance, virtual functions, polymorphism (using your `Widget`/`Button`/`Label` classes) |
| 7 | `07_templates_stl.md` | Templates, the STL (`vector`, `map`), `auto`, lambdas, `std::shared_ptr` |
| 8 | `08_memory_management_raii.md` | Stack vs heap, `new`/`delete`, RAII, smart pointers in depth |
| 9 | `09_namespaces_preprocessor_headers.md` | `namespace`, header guards, macros, the preprocessor |
| 10 | `10_multifile_build_makefiles_linking.md` | Multi-file projects, object files, static/shared libraries, **your real Makefile explained line by line** |
| 11 | `11_modern_cpp_advanced.md` | Move semantics, `std::function`, captures, `static_cast`, modern idioms used in Foton |
| 12 | `12_foton_project_walkthrough.md` | A guided tour of your own `main.cpp` / `show_case.cpp`, explaining every single line |

## A note on style

Every C++ keyword or symbol you meet for the first time is written like
`this`, followed immediately by a one-line plain-English meaning. Longer
explanations follow after the code block, not before it — so you always see
the code first, then understand it, the way you'd explain it to a friend
looking over your shoulder.

Start with Chapter 1.
