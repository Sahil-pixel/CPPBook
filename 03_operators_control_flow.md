# Chapter 3 — Operators, Conditionals, and Loops

## 3.1 Arithmetic operators

| Operator | Meaning | Example |
|---|---|---|
| `+` | addition | `a + b` |
| `-` | subtraction | `a - b` |
| `*` | multiplication | `a * b` |
| `/` | division | `a / b` |
| `%` | modulo (remainder after division) | `a % b` |
| `++` | increment by 1 | `i++` or `++i` |
| `--` | decrement by 1 | `i--` or `--i` |

`i++` ("post-increment") returns `i`'s old value, *then* adds 1.
`++i` ("pre-increment") adds 1 *first*, then returns the new value. In a
plain loop-counter context they behave identically; the difference only
matters when you use the result of the expression itself.

## 3.2 Comparison operators

| Operator | Meaning |
|---|---|
| `==` | "is equal to" (comparison — never confuse with `=`, assignment!) |
| `!=` | "is not equal to" |
| `<` `>` `<=` `>=` | less than / greater than / less-or-equal / greater-or-equal |

## 3.3 Logical operators

| Operator | Meaning |
|---|---|
| `&&` | logical AND — both sides must be true |
| `\|\|` | logical OR — at least one side must be true |
| `!` | logical NOT — flips true/false |

```cpp
if (x >= 0 && x < 800) { /* x is a valid on-screen coordinate */ }
```

## 3.4 Assignment & compound assignment

| Operator | Meaning |
|---|---|
| `=` | assign right value into left variable |
| `+=` | `a += b;` is shorthand for `a = a + b;` |
| `-=` `*=` `/=` | same idea for subtract/multiply/divide |

## 3.5 `if` / `else if` / `else`

```cpp
int health = 40;

if (health <= 0) {
    std::cout << "Game over" << std::endl;
} else if (health < 50) {
    std::cout << "Low health!" << std::endl;
} else {
    std::cout << "You're fine" << std::endl;
}
```

- `if (condition)` — runs the block that follows *only if* `condition`
  evaluates to `true`.
- `else if (condition)` — checked only if every prior condition was false.
- `else` — the fallback, runs only if nothing above matched.
- Braces `{ }` group multiple statements into one block; if a branch is a
  single statement, braces are technically optional, but always using them
  is considered better style and avoids a classic class of bugs.

## 3.6 `for` loops — exactly like the one in your own `main.cpp`

Your `main.cpp` contains:

```cpp
int x = 0;
int y = 0;
for (int i = 0; i <= 100; i = i + 1) {
    for (int j = 0; j <= 10; j = j + 1) {
        // ... body continues in the file
    }
}
```

A `for` loop has three parts inside the parentheses, separated by `;`:

```
for ( initialization ; condition ; increment ) { body }
```

1. **Initialization** (`int i = 0`) — runs once, before the loop starts.
   Declares a fresh loop-counter variable `i` scoped only to this loop.
2. **Condition** (`i <= 100`) — checked *before every iteration*. As soon as
   this is false, the loop stops.
3. **Increment** (`i = i + 1`) — runs *after every iteration's body
   finishes*, before the condition is checked again.

So this loop runs its body for `i = 0, 1, 2, ... 100` — 101 total
iterations. The inner loop with `j` runs fully (11 iterations, `j = 0..10`)
for *every single* outer iteration, giving 101 × 11 = 1111 total inner
executions — this "loop inside a loop" pattern is called a **nested loop**,
extremely common for anything grid- or 2D-related (which is exactly why
your graphics code uses it — likely to place or animate a grid of shapes).

## 3.7 `while` and `do...while` loops

```cpp
int lives = 3;
while (lives > 0) {
    std::cout << "Playing..." << std::endl;
    lives--;
}
```

- `while (condition)` checks the condition *before* each iteration — if
  false immediately, the body never runs even once.

```cpp
int input;
do {
    std::cout << "Enter a number: ";
    std::cin >> input;
} while (input < 0);
```

- `do { ... } while (condition);` runs the body **first**, then checks —
  guaranteeing at least one execution. Note the trailing `;` after
  `while(...)` here — required for `do-while`, unlike a normal `while`.

## 3.8 `switch`

```cpp
int key = 2;
switch (key) {
    case 1:
        std::cout << "Left" << std::endl;
        break;
    case 2:
        std::cout << "Right" << std::endl;
        break;
    default:
        std::cout << "Unknown key" << std::endl;
        break;
}
```

- `switch (expr)` compares `expr` against each `case` value in turn.
- `case 2:` — a label, executed if `key == 2`.
- `break;` — exits the `switch` immediately. **Without `break`, execution
  "falls through" into the next case** — a classic C++ gotcha, sometimes
  used intentionally (grouping cases), but usually a bug when forgotten.
- `default:` — runs if no `case` matched, like `else` for `switch`.

This shape is exactly what you'd use inside `foton`'s event-handling code to
respond to different `SDL_Event` types (key press vs. mouse click, etc.).

## 3.9 `break` and `continue` inside loops

- `break;` — immediately exits the nearest enclosing loop entirely.
- `continue;` — skips the rest of the current iteration's body and jumps
  straight to the next iteration's condition check.

```cpp
for (int i = 0; i < 10; i++) {
    if (i == 5) break;       // stop the loop completely at i == 5
    if (i % 2 == 0) continue; // skip printing even numbers
    std::cout << i << std::endl;
}
```

Next: Chapter 4 — functions.
