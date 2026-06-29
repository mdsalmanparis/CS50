# CS50 — Week 2: Arrays

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 2 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 1 — C (syntax, types, loops, conditionals)
> **Next:** Week 3 — Algorithms (searching, sorting, Big-O)

---

## Overview

Week 2 goes under the hood of two things you have been taking for granted: what `make` actually does when it compiles your code, and how C stores collections of values in memory. By the end of this week you will understand the full compilation pipeline, be able to work with arrays and strings at the byte level, accept arguments from the command line, and debug programs when they go wrong.

---

## The Compilation Pipeline `[HIRE]` `[CORE]`

When you run `make hello`, you see one line of output and an executable appears. That simplicity hides four distinct stages, each performed by a separate tool. Understanding them matters when compilation fails and you need to read an error message that names a specific stage.

The full command `make` runs under the hood looks something like:

```bash
clang -o hello hello.c -lcs50
```

But internally, `clang` executes these four stages in sequence:

### Stage 1 — Preprocessing

The **preprocessor** runs before any compilation happens. Its job is to process every line that starts with `#` — the **preprocessor directives**.

```c
#include <stdio.h>     // directive: copy the contents of stdio.h here
#define MAX 100        // directive: replace every occurrence of MAX with 100
```

What the preprocessor does to your file:

- `#include <stdio.h>` — opens the file `/usr/include/stdio.h` and **copies its entire contents** into your `.c` file at that point. This is why after preprocessing, your tiny `hello.c` becomes thousands of lines long. The function declarations for `printf`, `scanf`, and friends are now literally in your file.
- `#define MAX 100` — performs **text substitution**. Every occurrence of the word `MAX` in your source is replaced with the literal text `100` before the compiler ever sees it. There is no variable, no memory — just find-and-replace.

The output of this stage is a `.i` file (an expanded C source file). You can see it yourself:

```bash
clang -E hello.c -o hello.i
```

Open `hello.i` and you will find thousands of lines — everything from `stdio.h` included verbatim, then your own code at the bottom.

### Stage 2 — Compiling

The **compiler** takes the preprocessed `.i` file and translates it into **assembly language** — a human-readable, architecture-specific representation of CPU instructions.

Assembly is one level above machine code. Each assembly instruction maps directly to one machine code instruction, but uses human-readable mnemonics instead of binary.

A fragment of what `printf("hello\n")` becomes in x86-64 assembly:

```asm
.LC0:
    .string "hello\n"
main:
    push    rbp
    mov     rbp, rsp
    lea     rdi, .LC0[rip]
    call    printf@PLT
    mov     eax, 0
    pop     rbp
    ret
```

You do not need to read assembly in CS50. The point is that your human-readable C becomes this before it becomes binary. The output of this stage is a `.s` file:

```bash
clang -S hello.c -o hello.s
```

### Stage 3 — Assembling

The **assembler** takes the `.s` assembly file and translates it into **machine code** — raw binary bytes in a format the CPU can execute. The output is an **object file** with a `.o` extension.

An object file contains machine code but is **not yet executable**. It is like a compiled chapter of a book — complete in itself, but missing the rest of the book and the index that ties it together.

```bash
clang -c hello.c -o hello.o
```

### Stage 4 — Linking

The **linker** takes one or more `.o` object files and combines them with the object files from any libraries you used (`stdio`, `cs50`, `math`, etc.) into a single, self-contained **executable**.

This is why you get an error like `undefined reference to 'printf'` if you compile without linking to `stdio` — the linker cannot find the compiled machine code for `printf` to include in the executable. The `-l` flag tells the linker which libraries to link:

```bash
clang -o hello hello.o -lcs50    # -lcs50 links the CS50 library
```

The output is the final executable — the file you run with `./hello`.

### Why This Matters

The four-stage model explains compiler errors precisely:

| Error message type | Stage that caught it |
|--------------------|---------------------|
| `#include file not found` | Preprocessing |
| `syntax error`, `expected ';'` | Compiling |
| `invalid instruction` | Assembling (rare) |
| `undefined reference to 'X'` | Linking |

When you see `undefined reference`, you do not have a syntax error — you have a missing library. Add `-lm` to link `math.h`, `-lcs50` to link CS50. Knowing the stage tells you exactly where to look.

---

## Arrays and Strings

### Arrays `[HIRE]` `[CORE]`

An **array** is a contiguous block of memory that holds multiple values of the same type. Contiguous means the values are stored next to each other in memory with no gaps — `scores[0]` is at address N, `scores[1]` is at address N+4 (for `int`, which is 4 bytes), `scores[2]` is at N+8.

**Declaration and initialisation:**

```c
int scores[3];                     // declares array of 3 ints — values are garbage
int scores[3] = {72, 85, 90};     // declares and initialises
int scores[] = {72, 85, 90};      // size inferred from the initialiser list
```

**Indexing** — arrays are **zero-indexed**. The first element is at index `0`, the last at index `length - 1`.

```c
int scores[3] = {72, 85, 90};

printf("%i\n", scores[0]);   // 72
printf("%i\n", scores[1]);   // 85
printf("%i\n", scores[2]);   // 90
printf("%i\n", scores[3]);   // UNDEFINED — index 3 does not exist
```

Accessing `scores[3]` on a 3-element array is an **out-of-bounds** access. C does not check this. It does not crash with a useful error — it reads whatever bytes happen to be at that memory address, which could be another variable's data, a return address, or anything else. This is one of the most common sources of bugs and security vulnerabilities in C programs.

**Iterating over an array:**

```c
int scores[5] = {72, 85, 90, 68, 95};
int n = 5;

// print all scores
for (int i = 0; i < n; i++)
{
    printf("scores[%i] = %i\n", i, scores[i]);
}

// compute the average
int total = 0;
for (int i = 0; i < n; i++)
{
    total += scores[i];
}
float average = (float) total / n;
printf("Average: %.2f\n", average);
```

**Arrays cannot be resized.** You declare the size at compile time and it is fixed. If you need a dynamic-size collection, you use dynamic memory allocation (`malloc`) — covered in Week 4.

**Arrays cannot be assigned with `=`.** You cannot do `scores = other_scores`. To copy an array, you copy element by element in a loop, or use `memcpy` from `<string.h>`.

### Strings in C `[HIRE]` `[CORE]`

In C, a **string** is not a special type — it is an **array of `char` values** with one rule: it must end with a **null terminator**, the character `'\0'` (ASCII value 0).

```c
char name[] = "hello";
```

This is stored in memory as:

```
Index:  0     1     2     3     4     5
Value: 'h'   'e'   'l'   'l'   'o'  '\0'
```

Six bytes for a five-letter word. The `'\0'` is mandatory — it is how C functions know where the string ends. Without it, functions like `printf("%s")` and `strlen()` keep reading bytes until they accidentally find a zero somewhere in memory, producing garbage output or a crash.

When you write `"hello"` with double quotes, C automatically appends `'\0'`. When you build a string character by character in an array, you must append it yourself:

```c
char name[6];
name[0] = 'h';
name[1] = 'e';
name[2] = 'l';
name[3] = 'l';
name[4] = 'o';
name[5] = '\0';   // you must add this manually
```

**Strings and ASCII arithmetic:**

Because `char` stores the ASCII value of a character, you can do arithmetic on characters directly:

```c
char c = 'A';           // stores 65
printf("%c\n", c);      // A
printf("%i\n", c);      // 65
printf("%c\n", c + 1);  // B (65 + 1 = 66)
printf("%c\n", c + 25); // Z (65 + 25 = 90)
```

Lowercase letters start at 97. The difference between `'a'` and `'A'` is exactly 32. To convert any uppercase letter to lowercase:

```c
char lower = upper + 32;
// or more readably:
char lower = upper + ('a' - 'A');
```

This is the arithmetic behind both ciphers at the end of this week.

### `strlen()` `[HIRE]`

`strlen()` from `<string.h>` returns the number of characters in a string, **not counting** the null terminator.

```c
#include <string.h>

char name[] = "Mohamed";
int length = strlen(name);   // 7
```

A critical performance note: `strlen()` works by walking the array character by character until it finds `'\0'`. Every call takes O(n) time. A common beginner mistake:

```c
// SLOW: strlen() is called on every iteration
for (int i = 0; i < strlen(name); i++) { ... }

// FAST: compute length once, store it, reuse it
int n = strlen(name);
for (int i = 0; i < n; i++) { ... }
```

This is not premature optimisation — on a string of 1 million characters inside a loop of 1 million iterations, the first version does 1 trillion operations; the second does 2 million.

### `string.h` Functions `[HIRE]`

`<string.h>` provides the standard string manipulation functions. You cannot use `=`, `==`, or `+` on strings in C — you must use these functions instead.

| Function | Signature | What it does |
|----------|-----------|--------------|
| `strlen` | `size_t strlen(const char *s)` | length of string (not counting `\0`) |
| `strcpy` | `char *strcpy(char *dst, const char *src)` | copy `src` into `dst` |
| `strncpy` | `char *strncpy(char *dst, const char *src, size_t n)` | copy at most `n` chars (safer) |
| `strcmp` | `int strcmp(const char *s1, const char *s2)` | compare two strings; 0 if equal |
| `strcat` | `char *strcat(char *dst, const char *src)` | append `src` to end of `dst` |
| `strchr` | `char *strchr(const char *s, int c)` | find first occurrence of char `c` |
| `toupper` | `int toupper(int c)` — from `<ctype.h>` | convert char to uppercase |
| `tolower` | `int tolower(int c)` — from `<ctype.h>` | convert char to lowercase |
| `isalpha` | `int isalpha(int c)` — from `<ctype.h>` | true if char is a letter |
| `isdigit` | `int isdigit(int c)` — from `<ctype.h>` | true if char is `0`–`9` |

`strcmp` returns 0 if the strings are equal, a negative number if `s1` comes before `s2` alphabetically, and a positive number if `s1` comes after. This is why you **never** compare strings with `==` in C:

```c
char *name = "Mohamed";

// WRONG: compares memory addresses, not content — almost always false
if (name == "Mohamed") { ... }

// RIGHT: compares content character by character
if (strcmp(name, "Mohamed") == 0) { ... }
```

---

## Command-Line Arguments `[HIRE]`

Every program you have written so far uses `int main(void)` — it accepts no arguments from the command line. To accept arguments, you change the signature of `main`:

```c
int main(int argc, char *argv[])
```

- **`argc`** (argument count) — the number of command-line arguments, **including** the program name
- **`argv`** (argument vector) — an array of strings, one per argument

When you run:

```bash
./caesar 13
```

`argc` is `2` and `argv` looks like:

```
argv[0] = "./caesar"    // always the program name
argv[1] = "13"          // first user argument
argv[2] = NULL          // sentinel marking the end of argv
```

A complete example — a program that greets the name you pass on the command line:

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
    // validate: must have exactly one argument after the program name
    if (argc != 2)
    {
        printf("Usage: ./greet name\n");
        return 1;   // non-zero return signals an error to the shell
    }

    printf("Hello, %s!\n", argv[1]);
    return 0;
}
```

Run it:

```bash
$ ./greet Mohamed
Hello, Mohamed!

$ ./greet
Usage: ./greet name
```

**Important:** `argv` values are always **strings**, even if the user typed a number. `argv[1]` for `./caesar 13` is the string `"13"`, not the integer `13`. To convert to an integer, use `atoi()` from `<stdlib.h>`:

```c
int key = atoi(argv[1]);   // converts "13" → 13
```

`atoi` (ASCII to integer) returns `0` if the string is not a valid number — which means it cannot distinguish between the user typing `"0"` and the user typing `"abc"`. For more robust conversion, use `strtol()`, but `atoi` is sufficient for CS50 problem sets.

---

## Debugging `[CORE]`

A program that does not work correctly needs to be debugged. Debugging is the skill of finding the gap between what you think the program does and what it actually does. There are two main approaches.

### `printf()` Debugging

The simplest technique: insert `printf` calls at strategic points to print variable values and confirm the program is taking the path you expect.

```c
int main(void)
{
    int n = get_int("Number: ");
    printf("DEBUG: n = %i\n", n);   // confirm what was received

    for (int i = 0; i < n; i++)
    {
        printf("DEBUG: loop iteration i = %i\n", i);   // trace the loop
        // ... rest of loop
    }
}
```

Label debug output clearly (e.g. prefix with `DEBUG:`) so you can find and remove it later. Remove all debug `printf` calls before submitting — they are scaffolding, not part of the finished program.

`printf` debugging works well for simple bugs. It becomes unwieldy when:

- The bug is inside a deeply nested loop and you would need hundreds of output lines
- The bug is a crash — output may not be flushed to the terminal before the crash
- You need to inspect memory or pointer values

For those situations, use an interactive debugger.

### `debug50` / `gdb` `[HIRE]`

An **interactive debugger** lets you pause a running program, inspect the current values of all variables, execute one line at a time, and explore exactly what is happening at each step.

CS50 provides **`debug50`**, which is a graphical wrapper around `gdb` (GNU Debugger) inside the VS Code environment.

To use it:

1. Set a **breakpoint** — click the red dot in the gutter to the left of a line number in the editor. The program will pause when it reaches that line.
2. Run `debug50 ./hello` in the terminal.
3. The program starts and **pauses at the breakpoint**. You can now:
   - See all current variable values in the left panel
   - **Step over** (F10) — execute the current line and pause at the next
   - **Step into** (F11) — if the current line calls a function, jump inside that function
   - **Continue** (F5) — run until the next breakpoint or the program ends

`gdb` is the underlying command-line tool. In a production Linux environment without VS Code, you use it directly:

```bash
gdb ./hello
(gdb) break main       # set breakpoint at start of main
(gdb) run              # start the program
(gdb) next             # step to next line
(gdb) print score      # print the value of the variable 'score'
(gdb) continue         # continue running
(gdb) quit             # exit gdb
```

### Common Bugs `[HIRE]`

**Off-by-one errors** — the most frequent bug in loops and arrays. Caused by using `<=` instead of `<`, or starting at `1` instead of `0`, or stopping one element too early or too late.

```c
int scores[5] = {72, 85, 90, 68, 95};

// WRONG: i <= 5 accesses scores[5] — out of bounds
for (int i = 0; i <= 5; i++)
{
    printf("%i\n", scores[i]);
}

// RIGHT: i < 5 — last valid index is 4
for (int i = 0; i < 5; i++)
{
    printf("%i\n", scores[i]);
}
```

**Uninitialised variables** — reading a variable before assigning it gives you whatever garbage bytes were at that memory address.

```c
int total;                  // not initialised
total += scores[0];         // WRONG: total could be any value

int total = 0;              // initialised to 0
total += scores[0];         // RIGHT: 0 + 72 = 72
```

**Wrong format specifiers in `printf`** — using `%f` to print an `int`, or `%i` to print a `float`, produces garbage output or undefined behaviour.

```c
int score = 85;
float gpa = 3.7;

printf("%f\n", score);   // WRONG: score is int, not float
printf("%i\n", gpa);     // WRONG: gpa is float, not int

printf("%i\n", score);   // RIGHT
printf("%f\n", gpa);     // RIGHT
```

**Missing `'\0'` in manually built strings** — if you build a `char` array character by character and forget the null terminator, `printf("%s")` and `strlen()` will read past your string into adjacent memory.

---

## Applied: Cryptography `[CORE]`

CS50's Week 2 problem sets apply all of the above — arrays, string indexing, ASCII arithmetic, command-line arguments, and the modulo operator — to implement classical ciphers.

### ASCII Arithmetic Foundation

Every cipher operates on the **position of a letter in the alphabet**, not its ASCII value. So the first step is always: convert from ASCII to an alphabet index (0–25), apply the cipher math, convert back.

```c
char c = 'D';

// ASCII value of 'D' is 68
// position in alphabet: 68 - 65 = 3 (A=0, B=1, C=2, D=3)
int position = c - 'A';   // 3

// after cipher math, convert back to ASCII
char result = position + 'A';
```

Subtracting `'A'` (65) from any uppercase letter gives its 0-based alphabet index. Subtracting `'a'` (97) does the same for lowercase. This is the foundation of both ciphers below.

### Caesar Cipher `[HIRE]`

The **Caesar cipher** shifts every letter in a message forward by a fixed number called the **key**. Julius Caesar reportedly used a key of 3.

```
Key: 3
A → D    (0 + 3 = 3)
B → E    (1 + 3 = 4)
Z → C    (25 + 3 = 28, but 28 % 26 = 2 → C)
```

The `%` (modulo) operator handles the **wrap-around** — Z shifted by 3 wraps back to C, not some non-existent letter past Z.

```c
#include <cs50.h>
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char *argv[])
{
    if (argc != 2)
    {
        printf("Usage: ./caesar key\n");
        return 1;
    }

    int key = atoi(argv[1]);
    string plaintext = get_string("Plaintext:  ");
    int n = strlen(plaintext);

    printf("Ciphertext: ");

    for (int i = 0; i < n; i++)
    {
        char c = plaintext[i];

        if (isupper(c))
        {
            // shift uppercase letter, wrap with % 26
            printf("%c", (c - 'A' + key) % 26 + 'A');
        }
        else if (islower(c))
        {
            // shift lowercase letter, wrap with % 26
            printf("%c", (c - 'a' + key) % 26 + 'a');
        }
        else
        {
            // not a letter — spaces, punctuation pass through unchanged
            printf("%c", c);
        }
    }

    printf("\n");
    return 0;
}
```

The formula `(c - 'A' + key) % 26 + 'A'` in three steps:

1. `c - 'A'` → convert from ASCII to 0-based alphabet index
2. `+ key` → apply the shift; `% 26` → wrap around if past Z
3. `+ 'A'` → convert back from alphabet index to ASCII

### Substitution Cipher `[HIRE]`

The **substitution cipher** replaces each letter with a different letter according to a 26-character key — a permutation of the alphabet.

```
Key:       QWERTYUIOPLKJHGFDSAZXCVBNM
Plaintext: ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

`A` is encrypted as `Q`, `B` as `W`, `C` as `E`, and so on.

```c
// argv[1] is the 26-character key, e.g. "QWERTYUIOPLKJHGFDSAZXCVBNM"
string key = argv[1];
string plaintext = get_string("Plaintext:  ");

printf("Ciphertext: ");

for (int i = 0, n = strlen(plaintext); i < n; i++)
{
    char c = plaintext[i];

    if (isupper(c))
    {
        // find position of c in alphabet, look up in key
        printf("%c", toupper(key[c - 'A']));
    }
    else if (islower(c))
    {
        printf("%c", tolower(key[c - 'a']));
    }
    else
    {
        printf("%c", c);
    }
}
```

`key[c - 'A']` is the core of the substitution: convert the plaintext letter to an index (0–25), use that as an index into the key string to get the ciphertext letter.

These two problem sets exercise: `argc`/`argv` validation, `strlen` loop, character-level array indexing, `isalpha`/`isupper`/`islower` from `<ctype.h>`, modular arithmetic with `%`, and `toupper`/`tolower`. Every concept from Week 2 in one program.

---

## Key Takeaways

- `make` runs **four stages**: preprocessing (`#include` expansion) → compiling (C → assembly) → assembling (assembly → `.o`) → linking (`.o` + libraries → executable)
- Knowing the stage tells you what kind of error you have — `undefined reference` is a **linker** error, not a syntax error
- An **array** is a contiguous block of same-type values; it is **zero-indexed**; C does not bounds-check — going out of bounds is undefined behaviour
- A **string** in C is a `char` array with a `'\0'` null terminator at the end; never forget it when building strings manually
- `strlen()` is O(n) — call it once before a loop, store the result, do not call it inside the loop condition
- Never compare strings with `==` — use `strcmp(s1, s2) == 0`
- `argv[0]` is always the program name; user arguments start at `argv[1]`; `argv` values are always strings — use `atoi()` to convert to `int`
- **Off-by-one errors** (`<` vs `<=`), **uninitialised variables**, and **wrong `printf` format specifiers** are the three most common C bugs
- Caesar cipher formula: `(c - 'A' + key) % 26 + 'A'` — subtract base, shift, wrap with `%`, add base back
- The **modulo operator `%`** is what makes wrap-around work — `28 % 26 = 2`, so Z shifted by 3 becomes C