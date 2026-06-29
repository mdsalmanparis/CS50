# CS50 — Week 0, Part 2: Scratch Programming

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 0 of 10
> **Part:** 2 of 2
> **Part 1:** Computer Science Fundamentals (representation, algorithms, pseudocode)

---

## What Is Scratch?

**Scratch** is a visual programming language developed at MIT. Instead of typing code, you drag and drop coloured blocks that snap together like puzzle pieces. Each block represents one instruction.

CS50 uses Scratch in Week 0 for one reason: it removes the biggest barrier to learning programming concepts, which is syntax. In C or Python, a misplaced semicolon or wrong indentation crashes your program. In Scratch, that's impossible — the blocks only connect in ways that make logical sense.

This means Week 0 is entirely about **concepts**, not characters on a keyboard. Every idea you learn in Scratch — functions, variables, conditionals, loops, events — maps directly to the same idea in every real programming language you will ever use.

Scratch programs run at [scratch.mit.edu](https://scratch.mit.edu) in your browser. No installation needed.

---

## The Scratch Environment

Before the concepts, a quick map of the interface:

- **Stage** — the canvas on the left where your program runs; 480×360 pixels
- **Sprite** — a character or object on the stage; each sprite has its own scripts
- **Scripts area** — the panel on the right where you drag and drop blocks to build a program
- **Block palette** — the panel in the middle; blocks are grouped by colour and category
- **Green flag** — clicking it starts all scripts that begin with `when green flag clicked`
- **Red stop sign** — stops all running scripts immediately

A Scratch program is a collection of **scripts**. Each script is a stack of blocks attached to an event trigger. One sprite can have multiple scripts running at the same time.

---

## Functions `[HIRE]` `[CORE]`

A **function** is a reusable, named block of instructions. You define it once and can run it as many times as you need from anywhere in your program.

In Scratch, functions are called **My Blocks**. You create one under the `My Blocks` category by clicking `Make a Block`, giving it a name, and building its body in the `define` hat block that appears.

### Why Functions Exist

Without functions, every time you wanted a sprite to draw a square, you would repeat the same four `move` and `turn` blocks. If you later decide the square should be larger, you must find and update every copy.

With a function called `draw square`, you write the four blocks once. Every call to `draw square` runs those four blocks. Change the body once — every call updates automatically.

This principle has a name: **DRY — Don't Repeat Yourself**. Functions are the primary tool for achieving it.

### Arguments

An **argument** (also called a **parameter**) is a value you pass into a function so it can behave differently each call without you writing a new function.

In Scratch, you add arguments when creating a My Block by clicking `Add an input`. The argument appears as an orange oval placeholder inside the block definition:

```
define draw square (size)
    repeat 4
        move (size) steps
        turn 90 degrees
```

Now you can call:

```
draw square (100)   → draws a 100-step square
draw square (50)    → draws a 50-step square
draw square (200)   → draws a 200-step square
```

One function, three different behaviours, controlled by one argument. In Python this would be:

```python
def draw_square(size):
    for i in range(4):
        move(size)
        turn(90)
```

The mental model is identical. Only the syntax differs.

### Return Values

A **return value** is data a function sends back to whoever called it. The caller can store that value, use it in a condition, pass it to another function, or display it.

Scratch's My Blocks do not support return values directly (they are procedures, not functions in the strict sense). But the concept is demonstrated through Scratch's built-in **reporter blocks** — the rounded, oval-shaped blocks that produce a value:

- `(answer)` — returns what the user typed after an `ask` block
- `(x position)` — returns the sprite's current X coordinate
- `(pick random 1 to 10)` — returns a random number in that range
- `(length of [hello])` — returns `5`

These are functions that return values. You use them inside other blocks because they evaluate to something:

```
set (score) to (pick random 1 to 10)
```

`pick random 1 to 10` runs, returns a number, and that number becomes the new value of `score`. In Python:

```python
import random
score = random.randint(1, 10)
```

Same concept. The function runs and hands a value back to the caller.

---

## Variables `[HIRE]` `[CORE]`

A **variable** is a named container for storing a value that can change while the program runs.

In Scratch, you create variables under the `Variables` category with `Make a Variable`. You give it a name — `score`, `lives`, `speed` — and Scratch creates a set of blocks for it:

- `set (score) to (0)` — assigns a value
- `change (score) by (1)` — increments or decrements
- `(score)` — the reporter block that reads the current value

### Why Variables Matter

Without variables, a program cannot remember anything. Every game, app, or tool that tracks state uses variables:

- A game tracks `score`, `lives`, `level`
- A counter tracks how many times a button was clicked
- A timer tracks how many seconds have elapsed

Variables are how a program maintains state between steps. They answer the question: "what does this program remember right now?"

### Variable Scope

In Scratch, when you create a variable you choose:

- **For all sprites** — any sprite's scripts can read and change this variable (global)
- **For this sprite only** — only this sprite's scripts can access it (local)

This is your first encounter with **scope** — the concept that a variable is only visible within a certain region of a program. Every programming language has scope rules. Python has local and global scope. JavaScript has block, function, and global scope. The idea originates here.

Good practice: keep variables as local as possible. A variable that every part of a program can modify is a variable that every part of a program can accidentally corrupt.

---

## Boolean Expressions `[HIRE]` `[CORE]`

A **Boolean expression** is any expression that evaluates to exactly one of two values: `true` or `false`. The name comes from George Boole, the 19th-century mathematician who formalised binary logic.

In Scratch, Boolean expressions are the **hexagonal (pointy-sided) blocks**. They cannot stand alone — they slot into the condition slot of an `if` block or a `repeat until` block.

### Comparison Operators

```
(score) > (10)       → true if score is greater than 10
(lives) = (0)        → true if lives equals zero
(x position) < (-200) → true if sprite has left the left edge
```

### Logical Operators

Scratch provides three Boolean logic blocks under `Operators`:

- `<A> and <B>` — true only if **both** A and B are true
- `<A> or <B>` — true if **at least one** of A or B is true
- `not <A>` — true if A is false; false if A is true

Truth tables make this precise:

| A     | B     | A and B | A or B |
|-------|-------|---------|--------|
| true  | true  | true    | true   |
| true  | false | false   | true   |
| false | true  | false   | true   |
| false | false | false   | false  |

Real example in Scratch:

```
if < (lives) = (0) and (timer) > (60) >
    say "Game over!"
```

This condition is only true when both `lives` equals zero AND more than 60 seconds have elapsed. Either condition alone is not enough.

In Python:

```python
if lives == 0 and timer > 60:
    print("Game over!")
```

Boolean expressions are the building block of every decision a program makes. Every `if` statement, every loop condition, every filter in a database query — all Boolean expressions at the core.

---

## Conditionals `[HIRE]` `[CORE]`

A **conditional** runs different code depending on whether a Boolean expression is true or false. It gives a program the ability to make decisions.

### `if`

The simplest conditional: run these blocks only if the condition is true. If it's false, skip them.

```
if <(lives) = (0)>
    say "You lost!"
```

If `lives` is not zero, the `say` block never runs.

### `if / else`

Run one set of blocks if the condition is true, a different set if it's false. One of the two branches always runs — never both, never neither.

```
if <(score) > (100)>
    say "You win!"
else
    say "Keep trying."
```

### Nested Conditionals

You can place an `if` block inside another `if` block to check multiple conditions in sequence:

```
if <(score) > (100)>
    if <(time) < (30)>
        say "Speed bonus!"
    else
        say "You win!"
else
    say "Keep trying."
```

This is readable in Scratch because the indentation is visual. In text-based languages, deeply nested conditionals become hard to read — which is why the `else if` form exists.

### `else if` (chained conditionals)

Scratch's `if / else` blocks can be chained by nesting an `if / else` inside the `else` branch. In real code this is written as `elif` (Python) or `else if` (C, JavaScript):

```python
if score > 100:
    print("Gold medal")
elif score > 50:
    print("Silver medal")
elif score > 25:
    print("Bronze medal")
else:
    print("No medal")
```

Exactly one branch runs — the first one whose condition is true. If none match, the `else` branch runs.

---

## Loops `[HIRE]` `[CORE]`

A **loop** runs a set of blocks multiple times without you copying and pasting them. It is how a program does repetitive work.

Without loops, drawing 100 squares would require 400 `move` and `turn` blocks. With a loop, it is 4 blocks inside a `repeat (100)`.

### `repeat (n)`

Runs the enclosed blocks exactly `n` times, then continues with whatever comes after.

```
repeat (4)
    move (100) steps
    turn (90) degrees
```

This draws a square. The four blocks run 4 times, rotating 90° each time, for a total of 360°. In Python:

```python
for i in range(4):
    move(100)
    turn(90)
```

### `forever`

Runs the enclosed blocks in an infinite loop — it never stops unless you press the red stop button or a `stop all` block is reached.

```
forever
    if <touching (edge)?>
        turn (180) degrees
    move (10) steps
```

This is a basic bouncing animation — move forward, and if you hit an edge, turn around. A `forever` loop powers almost every game loop: check for input, update positions, check for collisions, repeat.

In Python, the equivalent is:

```python
while True:
    if touching_edge():
        turn(180)
    move(10)
```

### `repeat until <condition>`

Runs the enclosed blocks repeatedly until the condition becomes true, then stops.

```
repeat until <(distance to [goal]) < (10)>
    move (5) steps
    point towards [goal]
```

The key difference from `repeat (n)`: you do not know in advance how many times it will run. It runs as many times as needed until the condition is satisfied. In Python:

```python
while distance_to_goal >= 10:
    move(5)
    point_towards_goal()
```

### Choosing the Right Loop

| Situation | Loop to use |
|-----------|-------------|
| You know exactly how many times | `repeat (n)` |
| You need to run forever (game loop, animation) | `forever` |
| You run until something happens | `repeat until` |

---

## Events `[CORE]`

An **event** is something that happens in the program's environment that triggers a script to run. Events are how programs respond to the world instead of just running top-to-bottom and stopping.

In Scratch, every script must start with a **hat block** — a rounded block that sits at the top and waits for a specific event. A script with no hat block never runs.

### Common Event Hat Blocks

- `when green flag clicked` — runs when the user starts the program
- `when [space] key pressed` — runs when a specific key is pressed; you choose the key
- `when this sprite clicked` — runs when the user clicks on this sprite
- `when I receive [message]` — runs when another script broadcasts a named message
- `when backdrop switches to [backdrop]` — runs when the stage background changes

### Events Enable Interactivity

Without events, a program runs from top to bottom and stops. There is no waiting, no responding, no reacting. Events are what makes programs interactive — they allow the program to wait for a human action and respond to it.

A simple example: a sprite that changes costume when clicked.

```
when this sprite clicked
    next costume
```

This script does nothing until the user clicks the sprite. Then it runs once. Then it waits again. The program is reactive, not sequential.

### Broadcasting

Scratch's `broadcast [message]` and `when I receive [message]` blocks are a simple **event system** — one script fires a named event, and any script listening for that event responds.

```
-- Script 1 (on player sprite):
when green flag clicked
    forever
        if <key (space) pressed?>
            broadcast [jump]

-- Script 2 (on player sprite, separate script):
when I receive [jump]
    change y by (50)
    wait (0.3) seconds
    change y by (-50)
```

Script 1 constantly checks for the spacebar. When pressed, it broadcasts `jump`. Script 2 is listening and responds by moving the sprite up, waiting, then bringing it back down.

This separation — one script fires the event, a different script handles it — is the same pattern used in JavaScript's `addEventListener`, Python's `signal` library, and every UI framework ever built.

---

## Threads `[CORE]`

A **thread** is an independent line of execution. A program with multiple threads is doing multiple things at the same time.

In Scratch, every script that starts running is its own thread. If three scripts all have `when green flag clicked` hat blocks, clicking the green flag starts all three simultaneously — they all run at the same time, independently.

### Example — Three Simultaneous Scripts

```
-- Thread 1: animate the background
when green flag clicked
forever
    next backdrop
    wait (2) seconds

-- Thread 2: move the player based on input
when green flag clicked
forever
    if <key (right arrow) pressed?>
        change x by (10)
    if <key (left arrow) pressed?>
        change x by (-10)

-- Thread 3: track the score
when green flag clicked
forever
    if <touching (coin)?>
        change (score) by (1)
        wait (0.5) seconds
```

All three scripts run simultaneously. Thread 1 cycles backgrounds every 2 seconds. Thread 2 responds to arrow keys every frame. Thread 3 checks for coin collisions every frame.

If these were a single sequential script, the program would get stuck on `wait (2) seconds` in Thread 1 and stop reading keyboard input entirely.

### Why Threads Matter

Threads solve the problem of programs that need to do multiple things at once:

- A game must handle input AND update positions AND play sounds AND track score — all simultaneously
- A web server must handle multiple incoming requests at the same time
- An app must download data in the background while keeping the UI responsive

Scratch's threading model is simple — no shared memory problems, no deadlocks. Real threading in Python (`threading` module), C (`pthreads`), or JavaScript (`Web Workers`) is more complex, but the core idea is identical: separate tasks run in parallel instead of waiting for each other.

### Threads vs Events

These concepts overlap in Scratch:

- **Events** decide *when* a script starts (what triggers it)
- **Threads** describe *how* multiple scripts run (simultaneously, not waiting for each other)

A broadcast event can start a new thread. A `when green flag clicked` hat block starts a thread. The event is the trigger; the thread is the thing that runs.

---

## Putting It All Together

A complete Scratch program uses every concept from this lesson simultaneously. Here is a minimal game skeleton in pseudocode that maps every concept to a Scratch component:

```
-- Setup (runs once on green flag)
set score to 0                          ← variable
set lives to 3                          ← variable
broadcast [start game]                  ← event

-- Game loop thread
when I receive [start game]             ← event + thread
forever                                 ← loop
    move player based on arrow keys     ← conditionals inside loop
    if touching enemy                   ← boolean expression
        change lives by -1              ← variable mutation
        if lives = 0                    ← conditional
            broadcast [game over]       ← event

-- Scoring thread (separate, runs simultaneously)
when I receive [start game]             ← separate thread
forever
    if touching coin                    ← boolean expression
        change score by 1              ← variable mutation
        play sound "collect"

-- Game over handler
when I receive [game over]              ← event
stop all scripts                        ← terminates all threads
say "Final score: " + score            ← function (say) + variable
```

Every block in this skeleton maps to one of the seven concepts in this lesson. Real Scratch games at cs50.harvard.edu/x/2026/psets/0 use exactly this structure.

---

## Concept → Real Code Mapping

| Scratch concept | Python equivalent | C equivalent |
|----------------|-------------------|--------------|
| My Block (define) | `def function_name():` | `void function_name()` |
| My Block with input | `def f(argument):` | `void f(int argument)` |
| Reporter block | `return value` | `return value;` |
| Variable | `score = 0` | `int score = 0;` |
| Boolean expression | `score > 10 and lives == 0` | `score > 10 && lives == 0` |
| `if / else` | `if condition:` / `else:` | `if (cond) { } else { }` |
| `repeat (n)` | `for i in range(n):` | `for (int i=0; i<n; i++)` |
| `forever` | `while True:` | `while (1) { }` |
| `repeat until` | `while not condition:` | `while (!condition) { }` |
| Event hat block | `@app.route()` / `addEventListener` | callback function |
| Multiple scripts | threads / async | threads / `fork()` |

---

## Key Takeaways

- **Scratch teaches concepts, not syntax** — every idea here transfers directly to C, Python, and every other language
- **Functions (My Blocks)** make code reusable; **arguments** make functions flexible; **return values** give results back to the caller
- **Variables** store state — without them, a program cannot remember anything between steps
- **Boolean expressions** evaluate to `true` or `false` and are the foundation of every decision a program makes
- **Conditionals** (`if / else if / else`) give programs the ability to choose different paths based on data
- **Loops** (`repeat`, `forever`, `repeat until`) prevent repetition and allow programs to do work of unknown or large scale
- **Events** make programs reactive — code waits for something to happen, then responds
- **Threads** allow multiple things to happen simultaneously — the model behind every interactive program ever built