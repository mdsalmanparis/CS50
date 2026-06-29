# CS50 — Week 6: Python

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 6 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 5 — Data Structures (linked lists, BSTs, hash tables, tries)
> **Next:** Week 7 — SQL (databases, queries, indexes, security)

---

## Overview

Week 6 is the reward for Weeks 1–5. Everything you wrote in C — variables, loops, conditionals, functions, arrays, data structures — exists in Python. But Python strips away the ceremony: no types to declare, no semicolons to remember, no memory to manage, no compiler to appease before you can run a single line.

The five weeks of C were not wasted. They mean you understand what Python is doing *underneath* when you write `x = 10` (name binding, reference counting, object allocation). You understand why `list.append()` is O(1) amortised (dynamic array doubling). You understand why Python dicts are O(1) average (hash tables). The abstraction is transparent to you now, not magic.

This week also completes the first half of CS50. Weeks 7–9 build on Python to add databases, the web, and a full backend framework.

---

## Python vs C — Key Differences `[HIRE]` `[CORE]`

### No Type Declarations — Dynamic Typing

In C, every variable has a fixed type declared at compile time. The compiler allocates exactly the right amount of memory and refuses to compile if you mix types incorrectly.

```c
int age = 25;       // 4 bytes, must always be an int
float price = 9.99; // 4 bytes, must always be a float
```

In Python, variables have no type declaration. The type is a property of the **object**, not the variable. The variable is just a name that points to an object.

```python
age = 25        # age points to the integer object 25
age = "twenty-five"  # now age points to a string object — perfectly valid
age = [1, 2, 3]      # now age points to a list — still valid
```

This is **dynamic typing** — the type is checked at runtime, not compile time. The benefit: faster to write, more flexible. The cost: type errors surface at runtime instead of compile time, and Python is slower because type checking happens on every operation.

Python's dynamic typing is implemented using reference counting and a type tag on every object. Every Python integer, string, and list carries metadata about what type it is. This is what makes `type(x)` work on any object at any time — unlike C, where the variable's type is erased after compilation.

### No Semicolons or Braces — Indentation as Structure

C uses `{ }` to delimit blocks and `;` to terminate statements. Python uses neither. Instead, **indentation level** defines which block code belongs to.

```c
// C
if (score > 90)
{
    printf("A\n");
    printf("Excellent!\n");
}
```

```python
# Python
if score > 90:
    print("A")
    print("Excellent!")
```

The colon `:` at the end of `if`, `for`, `while`, `def`, and `class` introduces a new indented block. All lines at the same indentation level are in the same block. Dedenting closes the block.

**Indentation is not style — it is syntax.** A misaligned line is a syntax error (`IndentationError`), not a cosmetic issue. Convention: 4 spaces per indentation level. Never mix tabs and spaces.

```python
if score > 90:
    print("A")
  print("wrong")   # IndentationError: unexpected indent
```

### No Manual Memory Management — Garbage Collection

In C, every `malloc` must be matched with a `free`. In Python, you never call anything analogous to either. Python's **garbage collector** handles allocation and deallocation automatically.

Python uses **reference counting** as its primary mechanism: every object has a count of how many variables point to it. When the count drops to zero, the object is immediately freed.

```python
x = [1, 2, 3]   # list object created, reference count = 1
y = x            # reference count = 2
del x            # reference count = 1
del y            # reference count = 0 → object freed automatically
```

For cycles (object A points to object B, B points back to A — both reference counts are 1 even with no external references), Python runs a **cyclic garbage collector** periodically to detect and free unreachable cycles.

The cost: Python programs use more memory than equivalent C programs because every object carries reference count metadata. The benefit: an entire class of bugs — use-after-free, double-free, memory leaks — simply does not exist in Python.

### Interpreted, Not Compiled

C source is compiled to machine code once. The resulting binary runs directly on the CPU with no translation overhead.

Python source is compiled to **bytecode** (`.pyc` files in `__pycache__/`) and then interpreted by the **CPython virtual machine** line by line at runtime. Every Python operation involves:

1. Reading the next bytecode instruction
2. Looking up its handler function in CPython's interpreter loop
3. Executing the handler (which may itself be compiled C code)
4. Returning to step 1

This overhead is why Python is typically 10–100× slower than C for CPU-intensive tasks. It is also why Python's scientific computing stack (NumPy, Pandas) is written in C and Fortran under the hood — the Python layer is just the API; the computation is C speed.

For web backends, databases, and most real-world tasks, this speed difference is irrelevant — the bottleneck is network I/O and database queries, not CPU. Python is fast enough for everything CS50 Weeks 7–9 build.

### No `main()` Required

In C, execution always starts at `main()`. Every statement outside a function is a declaration, not executable code.

```c
int x = 5;         // OK: global variable declaration
printf("%i\n", x); // ILLEGAL: executable statement outside a function
```

In Python, **top-level code runs immediately** when the file is executed. There is no mandatory entry point function.

```python
x = 5
print(x)   # runs immediately — no function wrapper required
```

When Python imports a module, the top-level code in that module also runs. This is why Python files that are meant to be both importable and runnable use the convention:

```python
def main():
    print("Hello")

if __name__ == "__main__":
    main()
```

`__name__` is `"__main__"` when the file is run directly, and the module's filename when it is imported. The guard prevents the `main()` call from running on import while still exposing the `main` function for other modules to call. CS50 Python problem sets use this pattern in every file.

---

## Python Basics `[HIRE]` `[CORE]`

### Functions

```python
def greet(name):
    print(f"Hello, {name}!")

greet("Mohamed")   # Hello, Mohamed!
```

`def` defines a function. No return type. No parameter types. The body is indented. Call by name with parentheses.

**f-strings** — the modern way to embed variables in strings (Python 3.6+):

```python
name = "Mohamed"
age = 22
print(f"My name is {name} and I am {age} years old.")
# My name is Mohamed and I am 22 years old.
```

The `f` prefix turns the string into a **formatted string literal**. Everything inside `{ }` is evaluated as a Python expression and inserted. `f"{price * 1.1:.2f}"` works — any valid expression, with optional format spec after `:`.

**Default arguments:**

```python
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Mohamed")           # Hello, Mohamed!
greet("Mohamed", "Ayya")   # Ayya, Mohamed!
```

Default values are evaluated once at function definition time — which produces the mutable default argument trap:

```python
# WRONG: the list is created once and shared across all calls
def add_item(item, items=[]):
    items.append(item)
    return items

add_item("a")   # ['a']
add_item("b")   # ['a', 'b']  ← NOT ['b'] — same list object reused

# RIGHT: use None as default, create new list each call
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

This is the same mutable default trap from Week 1's C gotchas — Python just hides it more subtly.

### Return Values

```python
def square(n):
    return n * n

result = square(5)   # 25
```

A function with no `return` statement returns `None` implicitly. `None` is Python's equivalent of `void` — it represents "no value." It is not zero, not an empty string, not False — it is its own type (`NoneType`) with exactly one instance.

```python
def print_square(n):
    print(n * n)
    # implicitly returns None

x = print_square(5)   # prints 25
print(x)              # None
```

Functions can return multiple values as a tuple:

```python
def min_max(numbers):
    return min(numbers), max(numbers)   # returns a tuple

lo, hi = min_max([3, 1, 4, 1, 5, 9])   # tuple unpacking
print(lo, hi)   # 1 9
```

### Variables and Dynamic Typing `[HIRE]`

```python
x = 10          # x is an int
x = "hello"     # x is now a str — no error
x = [1, 2, 3]  # x is now a list — still no error
```

Every assignment in Python is a **name binding** — `x = 10` means "bind the name x to the object 10." It does not mean "store 10 in a memory slot named x" as in C. This distinction matters for mutable objects:

```python
a = [1, 2, 3]
b = a          # b and a point to the SAME list object
b.append(4)
print(a)       # [1, 2, 3, 4] — a changed because b and a are the same object

c = a.copy()   # c is a NEW list with the same values
c.append(5)
print(a)       # [1, 2, 3, 4] — a unchanged
```

**`is` vs `==`:**

- `==` compares **values** — do they contain the same data?
- `is` compares **identity** — are they the exact same object in memory?

```python
a = [1, 2, 3]
b = [1, 2, 3]

print(a == b)   # True — same values
print(a is b)   # False — different objects

c = a
print(a is c)   # True — same object
```

Always use `==` to compare values. Use `is` only for `None` checks (`if x is None`) — the Python style guide (PEP 8) recommends this because `None` is a singleton (there is exactly one `None` object) so `is None` is both correct and clearer than `== None`.

### Boolean Expressions `[HIRE]`

Python's Boolean operators are English words, not symbols:

| Python | C equivalent | Meaning |
|--------|-------------|---------|
| `and` | `&&` | true if both sides are true |
| `or` | `\|\|` | true if at least one side is true |
| `not` | `!` | inverts true/false |

```python
age = 20
has_id = True

if age >= 18 and has_id:
    print("Entry permitted")

if age < 13 or age > 65:
    print("Special pricing applies")

if not has_id:
    print("ID required")
```

**Truthiness — what counts as True in a Boolean context:**

In C, zero is false and everything else is true. Python extends this with **truthiness** rules:

| Value | Truthiness |
|-------|-----------|
| `0`, `0.0` | False |
| `""` (empty string) | False |
| `[]`, `{}`, `()`, `set()` | False (empty containers) |
| `None` | False |
| Everything else | True |

```python
name = ""
if name:            # equivalent to: if name != ""
    print("Hello")
else:
    print("No name provided")   # prints this

items = [1, 2, 3]
if items:           # equivalent to: if len(items) > 0
    print("List has items")     # prints this
```

This lets you write `if items:` instead of `if len(items) > 0:` — both are correct; the former is idiomatic Python.

**Short-circuit evaluation:** `and` stops at the first `False` value; `or` stops at the first `True` value. This is the same as C's `&&` and `||`:

```python
# safe — the second condition is never evaluated if x is None
if x is not None and x > 0:
    print(x)
```

### Conditionals `[HIRE]`

```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"Grade: {grade}")
```

No parentheses around the condition. No braces around the body. `elif` is Python's spelling of "else if" — a single keyword, not two.

**Ternary expression** — inline conditional:

```python
# C: int abs_x = (x >= 0) ? x : -x;
abs_x = x if x >= 0 else -x
```

Python's ternary reads as English: "x if x is non-negative, else -x."

**`match` statement (Python 3.10+)** — Python's switch-case equivalent:

```python
command = "quit"

match command:
    case "quit":
        print("Exiting")
    case "help":
        print("Commands: quit, help, status")
    case "status":
        print("Running")
    case _:           # default case
        print(f"Unknown command: {command}")
```

### Loops `[HIRE]`

**`for` loop — iterates over any iterable:**

```python
# over a list
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# over a string (each character)
for char in "hello":
    print(char)

# over a range
for i in range(5):       # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):   # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2):  # 0, 2, 4, 6, 8 (step = 2)
    print(i)
```

`range()` returns a **range object** — it does not create a list in memory. `range(1000000)` uses O(1) memory regardless of its size. This is why `for i in range(1000000)` is memory-efficient even though it "looks like" it generates a million numbers.

**`enumerate()` — get both index and value:**

```python
fruits = ["apple", "banana", "cherry"]
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")
# 0: apple
# 1: banana
# 2: cherry
```

**`zip()` — iterate over two sequences in parallel:**

```python
names  = ["Alice", "Bob", "Carol"]
scores = [95, 82, 88]

for name, score in zip(names, scores):
    print(f"{name}: {score}")
# Alice: 95
# Bob: 82
# Carol: 88
```

**`while` loop:**

```python
n = 1
while n < 100:
    n *= 2
print(n)   # 128 — first power of 2 >= 100
```

**`break` and `continue`** — same semantics as C:

```python
for i in range(10):
    if i == 5:
        break       # exit loop immediately
    if i % 2 == 0:
        continue    # skip even numbers, go to next iteration
    print(i)        # prints 1, 3
```

### `range()` in Depth

`range(start, stop, step)` — all three arguments are integers:

- `range(n)` — 0 to n−1
- `range(a, b)` — a to b−1 (stop is exclusive, matching array indexing)
- `range(a, b, s)` — a to b−1, stepping by s
- `range(10, 0, -1)` — 10 down to 1 (countdown)

```python
# C: for (int i = 10; i > 0; i--)
for i in range(10, 0, -1):
    print(i)   # 10, 9, 8, ..., 1
```

---

## Python Data Structures `[HIRE]`

The data structures you built manually in C (Week 5) exist as Python built-ins. Understanding their C equivalents makes their performance characteristics obvious.

### Lists — Dynamic Arrays

```python
numbers = [1, 2, 3, 4, 5]

numbers.append(6)       # O(1) amortised — add to end
numbers.insert(0, 0)    # O(n) — insert at front, shifts everything right
numbers.pop()           # O(1) — remove from end
numbers.pop(0)          # O(n) — remove from front, shifts everything left
numbers[2]              # O(1) — index access

len(numbers)            # O(1) — length is stored, not computed
```

Python lists are **dynamic arrays** — like a C array that automatically doubles in capacity when full. Appending is O(1) amortised because doubling happens rarely (on average, each element is copied O(1) times across all doublings).

**List slicing:**

```python
nums = [0, 1, 2, 3, 4, 5]

nums[1:4]    # [1, 2, 3] — index 1 to 3 (stop exclusive)
nums[:3]     # [0, 1, 2] — from start to index 2
nums[3:]     # [3, 4, 5] — from index 3 to end
nums[::2]    # [0, 2, 4] — every second element
nums[::-1]   # [5, 4, 3, 2, 1, 0] — reversed
```

Slicing creates a new list — it does not modify the original. `nums[::-1]` is the idiomatic Python way to reverse a sequence.

### Dictionaries — Hash Tables `[HIRE]`

```python
person = {"name": "Mohamed", "age": 22, "city": "Chennai"}

person["name"]          # "Mohamed" — O(1) lookup
person["email"] = "m@example.com"  # O(1) insert
del person["city"]      # O(1) delete
"age" in person         # True — O(1) membership test

person.get("phone")     # None — safe lookup, no KeyError if missing
person.get("phone", "N/A")  # "N/A" — default value if missing
```

Python dicts are hash tables (with open addressing + compact layout since Python 3.6). Since Python 3.7, dicts are also **insertion-ordered** — they remember the order keys were inserted.

**Iterating:**

```python
for key in person:                    # iterate over keys
    print(key)

for value in person.values():         # iterate over values
    print(value)

for key, value in person.items():     # iterate over key-value pairs
    print(f"{key}: {value}")
```

### Tuples — Immutable Sequences

```python
point = (3, 4)      # tuple — immutable after creation
x, y = point        # unpacking

coordinates = [(1, 2), (3, 4), (5, 6)]
for x, y in coordinates:
    print(f"({x}, {y})")
```

Tuples are like lists but cannot be modified. Use them for data that should not change — coordinates, RGB values, database rows. They are also hashable (can be used as dict keys), unlike lists.

### Sets — Hash Tables for Membership `[HIRE]`

```python
words = {"apple", "banana", "apple", "cherry"}  # duplicates removed
print(words)   # {'apple', 'banana', 'cherry'}  — order not guaranteed

"apple" in words      # True — O(1)
words.add("date")     # O(1)
words.discard("fig")  # O(1) — no error if not present

# set operations
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
a & b   # {3, 4}      — intersection
a | b   # {1,2,3,4,5,6} — union
a - b   # {1, 2}      — difference
```

Sets are hash tables storing only keys (no values). Membership testing is O(1) — use a set, not a list, whenever you only need to check whether an item exists and do not care about order or duplicates.

---

## Modules and Packages `[HIRE]` `[CORE]`

### What Is a Module?

A **module** is simply a `.py` file. When you write a program with multiple files, each file is a module. When you import one, Python executes its top-level code and makes its names available.

```python
# math_helpers.py
def square(n):
    return n * n

PI = 3.14159
```

```python
# main.py
import math_helpers

print(math_helpers.square(5))   # 25
print(math_helpers.PI)          # 3.14159
```

### Import Forms `[HIRE]`

```python
import math                   # import the whole module; access with math.sqrt(4)
from math import sqrt         # import one name; access directly as sqrt(4)
from math import sqrt, pi     # import multiple names
from math import sqrt as root # import with alias; access as root(4)
import math as m              # import module with alias; access as m.sqrt(4)
from math import *            # import all public names — AVOID in production
```

`from math import *` pollutes the local namespace — if `math` exports a name that clashes with your own, it silently overwrites yours. Explicit imports are always preferable.

**Import mechanics:** when Python executes `import math`, it:

1. Checks `sys.modules` — if `math` is already imported, return the cached module object (import runs only once)
2. Finds `math.py` (or `math/` package directory) on `sys.path`
3. Compiles it to bytecode (`.pyc`) if not already cached
4. Executes the module's top-level code
5. Binds the module object to the name `math` in the current namespace

### Standard Library — Selected Modules `[HIRE]`

Python ships with a rich standard library. Knowing what exists saves you from reimplementing it:

| Module | Key contents | Example use |
|--------|-------------|-------------|
| `math` | `sqrt`, `floor`, `ceil`, `log`, `pi`, `e` | Mathematical operations |
| `random` | `randint`, `choice`, `shuffle`, `sample` | Random numbers and selection |
| `sys` | `argv`, `exit()`, `stdin`, `stdout`, `path` | Command-line args, exit |
| `os` | `path.exists`, `listdir`, `mkdir`, `getcwd` | File system operations |
| `os.path` | `join`, `basename`, `dirname`, `splitext` | Path manipulation |
| `csv` | `reader`, `writer`, `DictReader`, `DictWriter` | CSV file I/O |
| `json` | `loads`, `dumps`, `load`, `dump` | JSON serialisation |
| `datetime` | `date`, `time`, `datetime`, `timedelta` | Date and time arithmetic |
| `re` | `search`, `match`, `findall`, `sub` | Regular expressions |
| `collections` | `Counter`, `defaultdict`, `namedtuple`, `deque` | Specialised containers |
| `itertools` | `chain`, `product`, `combinations`, `permutations` | Iterator combinatorics |
| `pathlib` | `Path` | Object-oriented file paths |

CS50's Week 6 problem sets use `sys.argv` (command-line arguments — the Python equivalent of C's `argc`/`argv`) and `csv` (reading data files) extensively.

### `sys.argv` in Python `[HIRE]`

```python
import sys

# python greet.py Mohamed
# sys.argv = ['greet.py', 'Mohamed']

if len(sys.argv) != 2:
    print("Usage: python greet.py name")
    sys.exit(1)

name = sys.argv[1]
print(f"Hello, {name}!")
```

`sys.argv[0]` is always the script name. User arguments start at `sys.argv[1]`. `len(sys.argv)` replaces C's `argc`. This is structurally identical to Week 2's `main(int argc, char *argv[])`.

### Packages `[CORE]`

A **package** is a directory of modules. It must contain an `__init__.py` file (which can be empty) so Python recognises it as a package rather than a plain directory.

```
myproject/
    __init__.py
    utils/
        __init__.py
        strings.py
        numbers.py
    models/
        __init__.py
        user.py
```

```python
from myproject.utils.strings import capitalise
from myproject.models.user import User
```

**`pip` — Python's package manager:**

```bash
pip install requests        # install from PyPI (Python Package Index)
pip install flask           # install Flask web framework
pip install -r requirements.txt   # install all packages listed in a file
pip list                    # list installed packages
pip show requests           # show details about one package
```

Third-party packages installed with `pip` live in your Python environment's `site-packages` directory. Using a **virtual environment** (`python -m venv venv`) isolates packages per project so different projects can have different versions of the same library without conflict.

---

## C → Python Side-by-Side `[HIRE]`

Seeing the same program in both languages makes Week 6's simplification concrete:

**Caesar cipher — C (Week 2) vs Python (Week 6):**

```c
// C — 45 lines
#include <cs50.h>
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char *argv[])
{
    if (argc != 2) { printf("Usage: ./caesar key\n"); return 1; }

    int key = atoi(argv[1]);
    string plaintext = get_string("Plaintext:  ");
    int n = strlen(plaintext);

    printf("Ciphertext: ");
    for (int i = 0; i < n; i++)
    {
        char c = plaintext[i];
        if (isupper(c))
            printf("%c", (c - 'A' + key) % 26 + 'A');
        else if (islower(c))
            printf("%c", (c - 'a' + key) % 26 + 'a');
        else
            printf("%c", c);
    }
    printf("\n");
    return 0;
}
```

```python
# Python — 14 lines
import sys

if len(sys.argv) != 2:
    print("Usage: python caesar.py key")
    sys.exit(1)

key = int(sys.argv[1])
plaintext = input("Plaintext:  ")
ciphertext = []

for c in plaintext:
    if c.isupper():
        ciphertext.append(chr((ord(c) - ord('A') + key) % 26 + ord('A')))
    elif c.islower():
        ciphertext.append(chr((ord(c) - ord('a') + key) % 26 + ord('a')))
    else:
        ciphertext.append(c)

print(f"Ciphertext: {''.join(ciphertext)}")
```

The algorithm is identical. The C version requires: two header includes for character functions, a manual loop with `strlen`, manual `printf` format specifiers, and a `return 0`. The Python version uses built-in string methods (`.isupper()`, `.islower()`), `ord()` and `chr()` instead of ASCII arithmetic, and `''.join()` to build the result.

**Key Python functions for character operations:**

| C (ctype.h) | Python equivalent |
|-------------|-------------------|
| `isupper(c)` | `c.isupper()` |
| `islower(c)` | `c.islower()` |
| `isalpha(c)` | `c.isalpha()` |
| `isdigit(c)` | `c.isdigit()` |
| `toupper(c)` | `c.upper()` |
| `tolower(c)` | `c.lower()` |
| `(int) c` — ASCII value | `ord(c)` |
| `(char) n` — from ASCII | `chr(n)` |

---

## Key Takeaways

- **Dynamic typing** means type is a property of the object, not the variable — `x = 10` then `x = "hello"` is valid; the cost is runtime type errors instead of compile-time errors
- **Indentation is syntax** — not style; `IndentationError` is a real syntax error; use 4 spaces consistently
- Python's **garbage collector** uses reference counting; objects are freed when their reference count hits zero; cycles are handled by a cyclic GC that runs periodically
- Python is **10–100× slower** than C for CPU-bound work but fast enough for I/O-bound tasks (web backends, scripts, data pipelines); production Python uses C extensions (NumPy, Pandas) for the heavy lifting
- Functions return `None` by default; use `is None` (not `== None`) to check for it
- The **mutable default argument trap** (`def f(items=[])`) is the same class of bug as C's unintended aliasing — use `None` as the default and create a new object inside the function
- Python's `for item in iterable:` replaces C's index-based `for` loop for most use cases; use `enumerate()` when you also need the index
- `list` is a dynamic array — O(1) append, O(n) front insert; `dict` and `set` are hash tables — O(1) average lookup
- Use `==` to compare values; use `is` only for `None` checks
- `sys.argv` in Python is the direct equivalent of `argc`/`argv` in C — same structure, same pattern, built-in module instead of function signature
- The standard library covers most common tasks — know that `csv`, `json`, `re`, `os`, `sys`, `math`, `random`, and `collections` exist before reaching for a third-party package