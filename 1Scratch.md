# CS50 — Week 0, Part 1: Computer Science Fundamentals

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 0 of 10
> **Part:** 1 of 2
> **Part 2:** Scratch Programming (visual programming concepts)

---

## What Is Computer Science?

**Computer science** is not about computers the way astronomy is about telescopes. The computer is just the tool. Computer science is fundamentally about **problem solving** — taking a problem, designing a solution, and expressing that solution in a precise enough way that a machine can carry it out.

The core skill CS50 teaches is **algorithmic thinking**: the ability to break down a fuzzy real-world problem into exact, unambiguous steps. This skill transfers to every language, framework, and technology you'll ever use.

---

## Computational Thinking `[CORE]`

**Computational thinking** is the process of approaching a problem the way a computer would need to execute it — precisely, step by step, with no gaps or assumptions.

Humans fill in gaps automatically. If someone says "make tea," you know to boil water, find a cup, and add a teabag. A computer has none of that background knowledge. Every step must be stated explicitly.

Three skills make up computational thinking:

- **Decomposition** — breaking a large problem into smaller sub-problems you can solve independently
- **Pattern recognition** — noticing similarities across problems so you can reuse solutions
- **Abstraction** — ignoring irrelevant detail and focusing only on what matters for the current problem

A real example — "sort a list of 1000 names alphabetically":

- A human reads that and just does it intuitively
- A computer needs: how do you compare two names? what do you do when one comes before the other? how do you know when you're done? do you work through the list once or many times?

Computational thinking is the process of answering those questions before writing a single line of code.

---

## Problem Solving Model `[CORE]`

Every program ever written is a solution to the same abstract problem:

```
Input → [ Algorithm ] → Output
```

- **Input** — the data your program receives (a number, a file, a button click, a search query)
- **Algorithm** — the precise set of instructions that processes the input
- **Output** — the result the program produces (a sorted list, a rendered page, a database row)

This model matters because it forces clarity before you write code. Before touching a keyboard, you should be able to answer:

- What exactly is my input? What form does it take?
- What exactly should the output look like?
- What is the algorithm in between?

A vague answer to any of those three questions means the program will be vague too. Precision at the model stage prevents bugs at the code stage.

---

## Representation `[HIRE]` `[CORE]`

Computers store everything — text, images, audio, video, code — as numbers. Numbers are stored as **bits** (binary digits): electrical signals that are either ON (`1`) or OFF (`0`).

This section explains how computers go from raw bits to the world of text, colors, and everything else you see on a screen.

### Number Systems

Before binary makes sense, you need to see it alongside the two systems you already know.

**Unary** is the simplest system — one symbol, repeated:

```
||||| = 5
```

Tally marks are unary. Unary is impractical for large numbers; representing 1000 requires 1000 symbols.

**Decimal** (base 10) is the system humans use. It has 10 symbols: `0` through `9`. Each position in a number represents a power of 10:

```
365 = (3 × 100) + (6 × 10) + (5 × 1)
    = (3 × 10²) + (6 × 10¹) + (5 × 10⁰)
```

**Binary** (base 2) is the system computers use. It has only 2 symbols: `0` and `1`. Each position represents a power of 2:

```
Binary:  1  0  1  1
Powers:  8  4  2  1

= (1 × 8) + (0 × 4) + (1 × 2) + (1 × 1)
= 8 + 0 + 2 + 1
= 11 in decimal
```

Why does the computer use binary? Because it's built from transistors — tiny switches that are either on or off. There is no "3" state — only two states. Binary maps perfectly to physical reality.

A single binary digit is a **bit**. Eight bits make a **byte**. One byte can represent 2⁸ = 256 different values (0 through 255).

### ASCII `[HIRE]`

A computer can store numbers natively. But how does it store the letter `A`?

The answer: agree on a mapping. **ASCII** (American Standard Code for Information Interchange) is a standard table that assigns a number to each character:

| Decimal | Binary    | Character |
|---------|-----------|-----------|
| 65      | 0100 0001 | `A`       |
| 66      | 0100 0010 | `B`       |
| 67      | 0100 0011 | `C`       |
| 97      | 0110 0001 | `a`       |
| 48      | 0011 0000 | `0`       |
| 32      | 0010 0000 | ` ` (space) |

When you type `A`, your keyboard sends the number `65`. The text editor reads `65` and displays the character `A`. The file stores `65`. ASCII is just an agreed-upon convention — nothing magical.

ASCII was designed in the 1960s for English. It covers:

- Uppercase letters A–Z (65–90)
- Lowercase letters a–z (97–122)
- Digits 0–9 (48–57)
- Punctuation and control characters

ASCII uses 7 bits, giving it 128 possible characters. That is enough for English, but not for the rest of the world.

### Unicode `[HIRE]`

**Unicode** solves ASCII's limitation by extending the mapping to cover every writing system on Earth.

Unicode currently defines over 149,000 characters including:

- Every Latin, Arabic, Chinese, Hindi, Tamil, Japanese character
- Mathematical symbols, currency symbols
- Emoji (😊 is Unicode code point U+1F60A)

The most common encoding of Unicode is **UTF-8**:

- Characters 0–127 are identical to ASCII (backward compatible)
- Characters beyond 127 use 2, 3, or 4 bytes as needed
- This is why a plain English `.txt` file and a Unicode `.txt` file look identical for English text

The key insight: **text is always numbers underneath**. The difference between `A` and `😊` is just which number is stored and which table you use to look it up.

### RGB `[CORE]`

If text is numbers, what about images?

Every color on a screen is made by mixing three light sources: **Red**, **Green**, and **Blue**. Each channel is a number from `0` (off) to `255` (full intensity):

```
RGB(0, 0, 0)       = Black   (all lights off)
RGB(255, 255, 255) = White   (all lights full)
RGB(255, 0, 0)     = Red
RGB(0, 255, 0)     = Green
RGB(0, 0, 255)     = Blue
RGB(255, 165, 0)   = Orange
```

A single **pixel** on your screen is one RGB triplet — three bytes (24 bits). A 1920×1080 screen has 2,073,600 pixels. At 3 bytes each, a raw uncompressed frame is about 6 MB.

An image file is just a grid of RGB values, stored as numbers, stored as bytes, stored as bits. Formats like JPEG and PNG compress that grid using algorithms — but the underlying data is still numbers.

The same logic extends to everything else:

- **Audio** — sound waves sampled thousands of times per second, each sample a number representing amplitude
- **Video** — a sequence of image frames, each frame a grid of RGB values
- **Emoji** — a Unicode code point, rendered by your OS as a tiny image

Everything a computer stores or processes is, at the lowest level, a number.

---

## Abstraction `[HIRE]` `[CORE]`

**Abstraction** is the practice of hiding implementation detail so you can work at a higher level without needing to know how things work underneath.

You use abstraction constantly without thinking about it:

- You drive a car without knowing how the engine works
- You use `printf()` in C without knowing how it converts a number to pixels on screen
- You call a Python function without knowing how the CPU executes the bytecode

In computing, abstraction is layered:

```
Your Python code
      ↓
Python interpreter
      ↓
C code (CPython is written in C)
      ↓
Assembly language
      ↓
Machine code (binary)
      ↓
Transistors (electrical signals)
      ↓
Physics (electrons)
```

Each layer hides the one below it. You work at the Python layer and get all the power of the layers beneath it without managing any of them directly.

Abstraction is also a design tool. When you write a function called `get_user_by_email()`, the caller doesn't need to know whether it queries a database, reads a file, or calls an API. The name is the interface; the implementation is hidden. This is why good function names matter — they are the abstraction's contract.

The tradeoff: abstraction hides bugs as well as complexity. When something breaks at a lower layer, you need to be able to lift the abstraction and look underneath — which is exactly why CS50 starts with C before Python.

---

## Algorithms `[HIRE]` `[CORE]`

An **algorithm** is a finite, precise sequence of steps that solves a problem for any valid input.

Three properties every algorithm must have:

- **Finite** — it must terminate; an infinite loop is not an algorithm
- **Precise** — each step must be unambiguous; "sort of check" is not a valid step
- **Correct** — it must produce the right output for all valid inputs, not just some of them

### Example — Searching a Phone Book

Suppose you want to find "Mohamed" in a printed phone book of 1000 pages.

**Algorithm 1 — Linear search:**

```
Open to page 1
If "Mohamed" is on this page → done
Otherwise, turn to the next page
Repeat until found or book ends
```

Worst case: 1000 page turns.

**Algorithm 2 — Binary search:**

```
Open to the middle page (page 500)
If "Mohamed" is here → done
If "Mohamed" comes before this page → search the first 500 pages the same way
If "Mohamed" comes after this page → search the last 500 pages the same way
Repeat, halving the remaining pages each time
```

Worst case: 10 page turns (because 2¹⁰ = 1024 > 1000).

Same problem, two algorithms, vastly different performance. Choosing the right algorithm matters more than writing fast code.

### Properties of a Good Algorithm

- **Correct** — produces the right answer for all valid inputs
- **Efficient** — doesn't use more time or memory than necessary
- **Clear** — readable and maintainable; another programmer can understand and modify it

---

## Running Times `[HIRE]`

**Running time** describes how an algorithm's speed changes as the input size grows. This is not about seconds on your machine — it's about the relationship between input size `n` and number of steps.

This intuition prepares you for formal **Big-O notation** in Week 3. For now, the key idea is: some algorithms grow slowly with input size, and some grow catastrophically fast.

### Common Growth Patterns

- **Constant** — the number of steps stays the same regardless of input size
  - Example: accessing the first element of an array
  - 1 step whether the array has 10 or 10 million elements

- **Logarithmic** — steps grow very slowly as input doubles
  - Example: binary search — every time input doubles, you only need 1 more step
  - 1000 items → 10 steps; 1,000,000 items → 20 steps

- **Linear** — steps grow in direct proportion to input size
  - Example: linear search — 1000 items means up to 1000 steps; 2000 items means up to 2000 steps

- **Quadratic** — steps grow as the square of input size
  - Example: bubble sort — 1000 items means up to 1,000,000 steps; 2000 items means up to 4,000,000 steps

Visualised as a graph with input size on the X axis and steps on the Y axis, constant is flat, logarithmic barely rises, linear rises steadily, and quadratic shoots upward steeply.

### Why This Matters

A quadratic algorithm on 1000 items might run in 0.01 seconds and feel instant. On 1,000,000 items, the same algorithm takes 1,000,000× more steps — suddenly it takes hours. Algorithm choice is not a performance micro-optimisation; it is the difference between a feature that works and one that is unusable at scale.

You will never build a large system without thinking about running times.

---

## Pseudocode `[CORE]`

**Pseudocode** is algorithm logic written in plain English (or any human language) before it is translated into real code. It is not executable — it is a thinking tool.

Good pseudocode is precise enough that any programmer could translate it into code in any language, but human enough that a non-programmer could follow the logic.

### Example — Finding the Largest Number in a List

```
Set largest to the first number in the list

For each remaining number in the list:
    If this number is greater than largest:
        Set largest to this number

Print largest
```

This pseudocode translates directly to Python:

```python
numbers = [3, 17, 2, 9, 41, 8]
largest = numbers[0]

for number in numbers[1:]:
    if number > largest:
        largest = number

print(largest)
```

And to C:

```c
int numbers[] = {3, 17, 2, 9, 41, 8};
int largest = numbers[0];

for (int i = 1; i < 6; i++) {
    if (numbers[i] > largest) {
        largest = numbers[i];
    }
}

printf("%d\n", largest);
```

The pseudocode is identical. Only the syntax changes. This is why CS50 teaches you to think in pseudocode before writing code — the algorithm is language-agnostic.

### Pseudocode Conventions

There are no strict rules. Common elements:

- **Verbs** for actions: `Set`, `Check`, `Print`, `Repeat`, `Return`
- **Indentation** to show which steps are inside a loop or condition
- **Plain English conditions**: `If this number is greater than largest` not `if (num > max)`
- **No syntax details**: no semicolons, no curly braces, no type declarations

Pseudocode is used in CS50 problem sets to explain what your program should do before you implement it. It is also used in technical interviews — writing pseudocode before code shows you think before you type.

---

## Key Takeaways

- **Computational thinking** is the skill of decomposing problems into exact, unambiguous steps — the foundation of every program ever written
- **Everything in a computer is a number** — text (ASCII/Unicode), color (RGB), audio, images, and video are all numbers stored as bits
- **Binary is base 2** — computers use it because transistors have exactly two states
- **ASCII maps 65 → A**; Unicode extends this to every language and emoji
- **RGB uses three 0–255 values** to represent every color a screen can display
- **Abstraction** lets you work at a higher level without managing the complexity beneath
- **An algorithm must be finite, precise, and correct** — vague steps are not algorithms
- **Running time describes how an algorithm scales**, not how fast it runs on one machine
- **Pseudocode** lets you design the algorithm before committing to any language's syntax