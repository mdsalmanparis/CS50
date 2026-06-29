# CS50 — Harvard's Introduction to Computer Science

> **Goal:** Learn computer science fundamentals and programming from scratch — no videos needed.
> **Source:** cs50.harvard.edu/x/2026 (all notes, slides, and problem sets are free text)
> **Duration:** 11 weeks + final project
> **Tags:** `[HIRE]` = tested in interviews · `[CORE]` = foundational knowledge · `[CAREER+]` = post-hire growth

---

## Overview

CS50 is Harvard University's introduction to the intellectual enterprises of computer science and the art of programming. It covers multiple languages and domains across its 11 weeks.

**Language progression:**

- Weeks 0 — CS concepts and Scratch (visual programming)
- Weeks 1–5 — C (low-level, memory-explicit programming)
- Week 6 — Python (high-level, the payoff after C)
- Week 7 — SQL (databases)
- Weeks 8–9 — HTML, CSS, JavaScript, Flask (the web)

**Why C first?** Understanding how C manages memory manually makes Python's automatic memory management, lists, and dicts make deep sense — not just syntactic sugar you take on faith.

---

## Week 0 — Scratch `[CORE]`

> No code. All concepts. Builds the mental model before any syntax gets in the way.

### Computer Science Fundamentals

- **Computational thinking** — breaking real-world problems into steps a computer can execute
- **Problem solving model** — inputs → algorithm → outputs
- **Representation** — how computers store everything as numbers:
  - **Unary** (tally marks), **binary** (base 2, 0s and 1s), **decimal** (base 10)
  - **ASCII** — mapping numbers to English characters (e.g. `65` = `A`)
  - **Unicode** — extending ASCII to cover all world languages and emoji
  - **RGB** — representing colors as three numbers (red, green, blue), each 0–255
- **Abstraction** — hiding complexity behind a simple interface so you can think at a higher level
- **Algorithms** — step-by-step instructions for solving a problem
- **Running times** — how fast an algorithm grows as input grows (intuition before formal notation)
- **Pseudocode** — writing algorithm logic in plain English before translating to real code

### Scratch Programming

> Scratch is a drag-and-drop visual language from MIT. Used here to teach programming concepts without syntax getting in the way.

- **Functions** — reusable named blocks of instructions; **arguments** pass data in; **return values** send data back
- **Variables** — named containers for storing values that can change
- **Boolean expressions** — conditions that evaluate to `true` or `false`
- **Conditionals** — `if / else if / else` blocks that run different code based on a condition
- **Loops** — `repeat`, `forever`, `repeat until` — running code multiple times
- **Events** — code that runs when something happens (e.g. green flag clicked, key pressed)
- **Threads** — multiple scripts running at the same time in one Scratch program

---

## Week 1 — C `[HIRE]` `[CORE]`

> Your first real programming language. Close to the machine — forces you to think about what the computer actually does.

### How Code Runs

- **Source code** — the human-readable `.c` file you write
- **Machine code** — binary instructions the CPU actually executes
- **Compiler** — the tool (`clang` / `make`) that translates source → machine code
- **Correctness, design, style** — the three axes CS50 grades every program on

### Development Environment

- **Visual Studio Code** (cs50.dev) — the browser-based editor CS50 uses
- **Syntax highlighting** — color-coding that makes code readable at a glance
- **CLI vs GUI** — command-line interface vs graphical user interface; CS50 uses the terminal
- **Linux commands** — `ls`, `cd`, `mkdir`, `rm`, `mv`, `cp` — navigating the file system

### C Syntax `[HIRE]`

- **Header files** — `#include <stdio.h>` imports libraries of pre-written functions
- **`printf()`** — printing output; **escape sequences** like `\n` (newline), `\t` (tab)
- **Types** — `int` (integer), `float` (decimal), `double` (more precise decimal), `char` (single character), `string` (from cs50.h), `bool` (true/false)
- **Variables** — must be declared with a type in C: `int age = 25;`
- **Constants** — `const int MAX = 100;` — values that cannot change after declaration
- **Conditionals** — `if`, `else if`, `else`; comparison operators `==`, `!=`, `<`, `>`, `<=`, `>=`
- **Loops** — `for (int i = 0; i < 10; i++)`, `while (condition)`, `do { } while (condition)`
- **Operators** — arithmetic (`+`, `-`, `*`, `/`, `%`), logical (`&&`, `||`, `!`)
- **Comments** — `// single line` and `/* multi-line */` — ignored by the compiler, for humans

### Gotchas `[HIRE]`

- **Integer overflow** — when a number exceeds the maximum value a type can hold, it wraps around (e.g. `INT_MAX + 1` becomes `INT_MIN`)
- **Floating-point imprecision** — `float` and `double` cannot represent all decimals exactly; `0.1 + 0.2` in C is not exactly `0.3`

---

## Week 2 — Arrays `[HIRE]` `[CORE]`

> How code actually compiles, plus storing multiple values and working with text.

### The Compilation Pipeline `[HIRE]`

Four stages happen every time you run `make`:

- **Preprocessing** — handles `#include` and `#define` directives; expands macros
- **Compiling** — translates C source into assembly language (`.s` files)
- **Assembling** — translates assembly into binary machine code (`.o` object files)
- **Linking** — combines your object files with library object files into a single executable

### Arrays and Strings

- **Arrays** — a contiguous block of memory holding multiple values of the same type: `int scores[3] = {72, 85, 90};`
- **Indexing** — arrays are zero-indexed; `scores[0]` is the first element
- **Strings in C** — arrays of `char` ending with a null terminator `\0`; `"hello"` is stored as `{'h','e','l','l','o','\0'}`
- **`strlen()`** — returns the length of a string (not counting `\0`)
- **`string.h`** — library of string manipulation functions (`strcpy`, `strcmp`, `strcat`)

### Command-Line Arguments

- `int main(int argc, char *argv[])` — `argc` is the argument count, `argv` is the array of argument strings
- `argv[0]` is always the program name itself; user arguments start at `argv[1]`

### Debugging

- **`printf()` debugging** — inserting print statements to trace variable values
- **`debug50`** / `gdb` — interactive debuggers that let you pause execution and inspect memory
- **Common bugs** — off-by-one errors, uninitialized variables, wrong format specifiers in `printf`

### Applied: Cryptography

- **Caesar cipher** — shifting each letter by a fixed number; `A` + 3 = `D`
- **Substitution cipher** — each letter maps to a different letter via a key
- Good practice for array indexing, ASCII arithmetic, and modular arithmetic (`%`)

---

## Week 3 — Algorithms `[HIRE]` `[CORE]`

> The most important week for thinking like a computer scientist. How to measure and compare solutions.

### Searching

- **Linear search** — check every element one by one; O(n) worst case
- **Binary search** — on a sorted array, check the middle element, eliminate half; O(log n) — requires sorted input

### Sorting `[HIRE]`

- **Bubble sort** — repeatedly swap adjacent out-of-order elements; O(n²) worst case
- **Selection sort** — find the minimum, move it to the front, repeat; O(n²) always
- **Merge sort** — recursively split in half, sort each half, merge; O(n log n) always — significantly faster for large inputs

### Asymptotic Notation `[HIRE]`

- **Big-O (`O`)** — upper bound; worst-case running time (what you most care about)
- **Omega (`Ω`)** — lower bound; best-case running time
- **Theta (`Θ`)** — tight bound; when best and worst case are the same
- Common complexities ranked fastest to slowest: `O(1)` < `O(log n)` < `O(n)` < `O(n log n)` < `O(n²)` < `O(2ⁿ)`

### Recursion `[HIRE]`

- A function that **calls itself** to solve a smaller version of the same problem
- Every recursive function needs a **base case** (the condition that stops recursion) and a **recursive case**
- Example — factorial: `n! = n * (n-1)!` with base case `0! = 1`
- Merge sort is implemented recursively: split → sort left → sort right → merge

---

## Week 4 — Memory `[HIRE]` `[CORE]`

> The hardest week. Pointers are how C (and computers) actually work under the hood.

### Pointers `[HIRE]`

- A **pointer** is a variable that stores a memory address instead of a value
- `int *p = &x;` — `p` holds the address of `x`; `&` is the address-of operator
- `*p` **dereferences** the pointer — reads the value at the address it holds
- **Null pointer** — `NULL` — a pointer that points to nothing; dereferencing it causes a crash
- **Segmentation fault** — crash caused by accessing memory you don't own (NULL deref, out-of-bounds array access)

### Memory Regions

- **Stack** — stores local variables and function call frames; managed automatically; grows and shrinks as functions are called and return
- **Heap** — manually managed memory; you ask the OS for it and must return it yourself
- **Buffer overflow** — writing past the end of an allocated array into adjacent memory; the basis for many real security vulnerabilities

### Dynamic Memory Allocation `[HIRE]`

- `malloc(n)` — allocates `n` bytes on the heap; returns a pointer to the start; returns `NULL` if it fails
- `free(p)` — releases heap memory back to the OS; forgetting to call this causes a **memory leak**
- `calloc(n, size)` — like malloc but zeroes the memory
- `realloc(p, new_size)` — resize an existing allocation

### File I/O

- `fopen("file.txt", "r")` — open a file for reading; `"w"` for writing; `"a"` for appending
- `fclose(f)` — close the file when done (always required)
- `fread()`, `fwrite()` — read/write binary data
- `fprintf()`, `fscanf()` — formatted text read/write to files

### Applied: Images

- BMP files are raw grids of RGB pixels — manipulating them (grayscale, blur, edge detect) is a direct application of pointer arithmetic and memory access

---

## Week 5 — Data Structures `[HIRE]` `[CORE]`

> Building useful data containers from pointers. The foundation of every language's standard library.

### Abstract Data Types

- An **abstract data type (ADT)** defines what operations a structure supports, not how it's implemented
- Example: a `Stack` supports `push` and `pop` — you can implement it with an array or a linked list

### Linear Structures `[HIRE]`

- **Queue** — FIFO (First In, First Out); like a line; `enqueue` adds to the back, `dequeue` removes from the front
- **Stack** — LIFO (Last In, First Out); like a stack of plates; `push` adds to the top, `pop` removes from the top
- **Linked list** — chain of nodes where each node holds a value and a pointer to the next node
  - Advantage over arrays: dynamic size, O(1) insertion at the head
  - Disadvantage: O(n) to access element at index n (no random access); extra memory for pointers

### Tree Structures `[HIRE]`

- **Binary tree** — each node has at most two children (left and right)
- **Binary search tree (BST)** — left child < parent < right child; enables O(log n) search, insert, delete on balanced trees
- **Tree traversal** — in-order (left → root → right), pre-order, post-order

### Hash-Based Structures `[HIRE]`

- **Hash table** — an array of buckets; a **hash function** maps a key to a bucket index
  - Average O(1) insert, lookup, delete — the data structure Python dicts are built on
  - **Collision** — two keys hash to the same bucket; handled by **chaining** (linked list at each bucket) or open addressing
  - A good hash function distributes keys uniformly and is fast to compute
- **Trie** — a tree where each node is one character; the path root → node spells a string
  - O(n) lookup where n is the length of the key (independent of number of stored keys)
  - Perfect for autocomplete, spell-checkers, prefix matching

---

## Week 6 — Python `[HIRE]` `[CORE]`

> Everything you learned in C, now without the ceremony. The same concepts, 5× less code.

### Python vs C — Key Differences

- **No type declarations** — Python infers types dynamically: `age = 25` not `int age = 25;`
- **No semicolons or braces** — indentation defines code blocks
- **No manual memory management** — Python's garbage collector handles `malloc`/`free` automatically
- **Interpreted, not compiled** — Python runs line by line via the interpreter; slower than C but much faster to write
- **No `main()` required** — code at the top level runs immediately

### Python Basics `[HIRE]`

- **Functions** — `def greet(name):` — defined with `def`, no return type needed
- **Return values** — `return result`; a function returns `None` by default if no return statement
- **Variables** — just assign: `x = 10`; type can change mid-program (dynamic typing)
- **Boolean expressions** — `True`, `False`; operators `and`, `or`, `not` (not `&&`, `||`, `!`)
- **Conditionals** — `if condition:` / `elif condition:` / `else:` — no parentheses required
- **Loops** — `for item in list:` (Python's most common loop), `while condition:`
- **`range()`** — `for i in range(10):` generates 0–9; `range(start, stop, step)`

### Modules and Packages

- **Module** — a `.py` file containing functions and variables you can import
- **`import` statement** — `import math` / `from math import sqrt` / `import math as m`
- **Standard library** — Python ships with hundreds of built-in modules: `math`, `random`, `sys`, `os`, `csv`, `json`
- **Package** — a directory of modules with an `__init__.py` file; install third-party packages with `pip`

---

## Week 7 — SQL `[HIRE]` `[CORE]`

> How to store, query, and protect structured data in relational databases.

### Tables and Types

- A **relational database** stores data in tables (rows and columns), like a spreadsheet with rules
- **SQLite** — the lightweight database CS50 uses; one `.db` file, no server needed
- **Column types** in SQLite: `TEXT`, `INTEGER`, `REAL` (float), `BLOB` (binary data), `NUMERIC`

### SQL Statements `[HIRE]`

```sql
-- Read data
SELECT name, age FROM users WHERE age > 18 ORDER BY name;

-- Insert a row
INSERT INTO users (name, age) VALUES ('Mohamed', 22);

-- Modify rows
UPDATE users SET age = 23 WHERE name = 'Mohamed';

-- Remove rows
DELETE FROM users WHERE age < 18;
```

### Constraints and Indexes `[HIRE]`

- **Constraints** — rules enforced on column values:
  - `NOT NULL` — the column must always have a value
  - `UNIQUE` — no two rows can have the same value in this column
  - `PRIMARY KEY` — uniquely identifies each row; implies `NOT NULL` + `UNIQUE`
  - `FOREIGN KEY` — links a column to a primary key in another table (enforces referential integrity)
- **Index** — a data structure (typically a B-tree) built on a column to speed up queries
  - Without an index: a `SELECT WHERE` query scans every row — O(n)
  - With an index: the database jumps directly to matching rows — O(log n)
  - Tradeoff: indexes speed up reads but slow down writes and use extra storage

### JOINs `[HIRE]`

- **`INNER JOIN`** — returns rows where there is a match in both tables
- **`LEFT JOIN`** — returns all rows from the left table; NULL for unmatched rows from the right
- Combine data across tables: `SELECT movies.title, directors.name FROM movies JOIN directors ON movies.director_id = directors.id;`

### Transactions

- A **transaction** groups multiple SQL statements into one atomic operation — either all succeed or all fail
- `BEGIN TRANSACTION` → SQL statements → `COMMIT` (or `ROLLBACK` on error)
- Prevents data corruption when multiple operations must succeed together (e.g. bank transfer: debit one account, credit another)

### Security `[HIRE]`

- **Race condition** — two simultaneous transactions reading and writing the same data can produce incorrect results; transactions with proper isolation prevent this
- **SQL injection** — user input interpreted as SQL code:

```sql
-- Dangerous: string concatenation
query = "SELECT * FROM users WHERE username = '" + user_input + "'"

-- Safe: parameterized query (? is a placeholder)
cursor.execute("SELECT * FROM users WHERE username = ?", (user_input,))
```

---

## Week 8 — HTML, CSS, JavaScript `[HIRE]` `[CORE]`

> How the internet works and how to build something a browser can display.

### How the Internet Works `[CORE]`

- **Routers** — devices that forward packets of data between networks
- **TCP/IP** — the protocol suite the internet runs on:
  - **IP** — addressing (every device gets an IP address)
  - **TCP** — reliable delivery (packets are numbered, missing ones are resent)
- **DNS** — the Domain Name System; translates `google.com` → `142.250.80.46`
- **HTTP** — HyperText Transfer Protocol; the rules browsers and web servers follow to communicate:
  - **`GET`** — request a resource (loading a page, fetching an image)
  - **`POST`** — send data to the server (submitting a form, logging in)
  - **URLs** — `https://example.com/path?key=value` — scheme + domain + path + query string
  - **Status codes** — `200 OK`, `301 Redirect`, `404 Not Found`, `500 Server Error`

### HTML — Structure `[HIRE]`

- **HyperText Markup Language** — describes the content and structure of a page using **tags**
- Tags wrap content: `<h1>Title</h1>`, `<p>Paragraph</p>`, `<a href="...">Link</a>`
- **Attributes** — extra information inside the opening tag: `<img src="photo.jpg" alt="A photo">`
- Common tags: `<html>`, `<head>`, `<body>`, `<h1>`–`<h6>`, `<p>`, `<a>`, `<ul>`, `<li>`, `<table>`, `<form>`, `<input>`, `<button>`

### CSS — Style `[HIRE]`

- **Cascading Style Sheets** — controls how HTML elements look
- **Selectors** — target which elements to style: `p` (tag), `.card` (class), `#header` (id)
- **Properties** — what to change: `color`, `font-size`, `margin`, `padding`, `display`, `background`
- **Frameworks** — pre-written CSS libraries like **Bootstrap** provide ready-made components (buttons, grids, navbars)
- **Regular expressions** — pattern matching for text validation (also used in Python and other languages)

### JavaScript — Behavior `[HIRE]`

- **JavaScript** runs in the browser and makes pages interactive
- **Variables** — `let x = 5;` (block-scoped), `const PI = 3.14` (immutable), `var` (avoid — function-scoped, legacy)
- **Conditionals and loops** — same syntax as C: `if`, `else`, `for`, `while`
- **DOM events** — code that runs when the user does something:

```javascript
document.querySelector('button').addEventListener('click', function() {
  alert('Button clicked!');
});
```

- **The DOM** — Document Object Model; the browser's tree representation of the HTML page that JavaScript can read and modify

---

## Week 9 — Flask `[HIRE]` `[CORE]`

> Python on the server side. Building a complete web application that responds to HTTP requests.

### Flask Basics `[HIRE]`

- **Flask** — a lightweight Python web framework; maps URLs to Python functions
- **Route** — a URL pattern and the function that handles it:

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def index():
    return "<h1>Hello, World!</h1>"

@app.route("/user/<name>")
def user(name):
    return f"Hello, {name}!"
```

- **Decorators** — `@app.route(...)` is a decorator that registers the function as a route handler (Week 6 Python knowledge applied here)
- **Templates** — HTML files with placeholders (`{{ variable }}`, `{% for item in list %}`) rendered by **Jinja2**

### Requests and Responses

- `request.args.get("key")` — read query string parameters from a `GET` request
- `request.form.get("key")` — read form data from a `POST` request
- `return redirect("/")` — send the user to a different URL
- `return render_template("page.html", data=value)` — render an HTML template with Python data

### State Management `[HIRE]`

- **HTTP is stateless** — each request is independent; the server remembers nothing between requests by default
- **Sessions** — a dictionary stored server-side, keyed by a cookie sent to the browser; persists data across requests
- **Cookies** — small pieces of data stored in the browser and sent with every request to that domain
- **Flask sessions** — `session["user_id"] = 1` sets a session value; `session.get("user_id")` reads it

---

## Week 10 — The End

> Reflection, next steps, and the final project.

### What You've Learned

After completing Weeks 0–9 you can:

- Think algorithmically and measure solution efficiency with Big-O notation
- Write programs in C with manual memory management
- Write programs in Python with idiomatic, clean syntax
- Design and query relational databases with SQL
- Build a complete web application with a Python backend and HTML/CSS/JavaScript frontend
- Explain how the internet works at the protocol level

### Where to Go Next

- **CS50W** — Web Programming with Python and JavaScript (Django, React)
- **CS50AI** — Introduction to Artificial Intelligence with Python
- **CS50P** — Introduction to Programming with Python (deeper Python focus)
- **FastAPI** — the modern Python web framework; natural next step after Flask

---

## Final Project `[CAREER+]`

> Open-ended capstone. Build anything that uses concepts from the course.

### Requirements

- Draws on at least one skill from Weeks 0–9
- Solves a real problem or addresses a real need
- Your own original work
- Any language or framework you choose (must be approved)

### Milestones

- **Proposal** — written description of what you'll build and why
- **Status report** — progress update; what's done, what remains
- **Implementation** — working code submitted along with a 2-minute demo video

### Ideas for a Python Backend Portfolio `[HIRE]`

- REST API with Flask or FastAPI backed by a SQLite or PostgreSQL database
- Personal finance tracker (ties to SQL, Python data processing)
- CLI tool that automates a repetitive task (demonstrates Python scripting depth)
- A web app that queries a public API and displays results (combines Flask + HTTP + SQL)

---

## How to Study CS50 Without Videos

All of CS50's text resources are free and public:

- **Lecture notes** — `cs50.harvard.edu/x/2026/notes/N` (replace `N` with week number 0–9)
- **Slides** — linked from each week's notes page
- **Problem sets** — `cs50.harvard.edu/x/2026/psets/N` — the hands-on coding exercises
- **Reference sheets** — `cs50.harvard.edu/x/2026/shorts/` — short focused explanations per topic
- **Manual pages** — `manual.cs50.io` — C library function reference

**Suggested workflow per week:**

1. Read the lecture notes top to bottom
2. Study the relevant reference sheets for any unclear topics
3. Complete the problem set for that week
4. Move to the next week only after submitting the problem set
