# CS50 — Week 4: Memory

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 4 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 3 — Algorithms (searching, sorting, Big-O, recursion)
> **Next:** Week 5 — Data Structures (linked lists, hash tables, tries)

---

## Overview

Week 4 is the hardest week in CS50. Not because the concepts are complicated — they are not — but because they require you to completely change how you think about variables.

Until now, a variable was a name for a value. `int x = 5` meant "x is 5." That model is a simplification. What is actually happening: `x` is a name for a **location in memory** that currently holds the value `5`. The location has an address. Other variables can hold that address. This is what pointers are.

Once you understand pointers, you understand how arrays actually work, how strings are passed between functions, how operating systems allocate memory, how buffer overflow attacks work, and why languages like Python and Java abstract this away. The rest of computer science becomes less mysterious.

---

## Pointers `[HIRE]` `[CORE]`

### Memory as a Grid

Every byte of RAM has a unique numeric address — think of it as a street address for memory. On a modern 64-bit machine, addresses are 8-byte numbers, but CS50 diagrams show them as simple values like `0x10`, `0x14` for clarity.

When you declare a variable:

```c
int x = 5;
```

The compiler allocates 4 bytes of memory somewhere on the stack, stores the value `5` in those bytes, and associates the name `x` with that location. Whenever you write `x` in code, the compiler translates it to "read 4 bytes from address 0x10" (or wherever `x` lives).

```
Address  │ Value
─────────┼───────
0x0c     │  ???   ← other variable
0x10     │   5    ← x lives here (4 bytes)
0x14     │  ???   ← next variable
```

### What Is a Pointer?

A **pointer** is a variable whose value is a memory address — specifically, the address of another variable.

```c
int x = 5;
int *p = &x;
```

- `int *p` — declares `p` as a pointer to an `int`. The `*` is part of the type, not the variable name.
- `&x` — the **address-of operator**; returns the memory address of `x`, not its value.
- `p` now holds the address of `x` — something like `0x10`.

The memory picture:

```
Address  │ Value      │ Name
─────────┼────────────┼──────
0x10     │   5        │ x
0x18     │  0x10      │ p    ← p stores the address of x
```

`p` itself occupies memory (8 bytes on a 64-bit machine, because it stores a 64-bit address). The value it holds is `0x10` — the address where `x` lives.

### Dereferencing `[HIRE]`

**Dereferencing** a pointer means: "go to the address stored in this pointer and read (or write) the value there."

```c
int x = 5;
int *p = &x;

printf("%i\n", x);    // 5  — reads x directly
printf("%i\n", *p);   // 5  — dereferences p: goes to address 0x10, reads value

*p = 99;              // writes 99 to the address p holds
printf("%i\n", x);    // 99 — x changed, because p pointed at x
```

The `*` operator has two completely different meanings in C depending on context:

- In a **declaration** (`int *p`) — it means "p is a pointer to int"
- In an **expression** (`*p`) — it means "dereference p; go to the address p holds"

This double meaning is the source of most pointer confusion. Read them separately: declaration syntax vs runtime operation.

### Pointer Types

The type of a pointer specifies what kind of value lives at the address it holds. `int *` points to an int (4 bytes). `char *` points to a char (1 byte). `double *` points to a double (8 bytes).

The type matters because when you dereference, C needs to know how many bytes to read:

```c
int x = 5;
int *p = &x;
*p;           // reads 4 bytes starting at the address in p

char c = 'A';
char *q = &c;
*q;           // reads 1 byte starting at the address in q
```

A `void *` pointer holds an address without specifying the type. `malloc` returns `void *` because it does not know what type you will store there — you cast it yourself.

### The Null Pointer `[HIRE]`

**`NULL`** is a special pointer value that means "this pointer points to nothing." It is defined as address `0`, which is a memory address the OS reserves specifically so that any program that accidentally reads it crashes immediately — making the bug obvious rather than silently corrupting data.

```c
int *p = NULL;    // p points to nothing

if (p == NULL)
{
    printf("p is not pointing at anything\n");
}
```

**Always initialise pointers.** An uninitialised pointer contains garbage — whatever bytes happened to be in that memory from a previous use. Dereferencing garbage produces undefined behaviour: corrupt data, wrong results, or a crash with no helpful error.

```c
int *p;     // garbage value — could be ANY address
*p = 5;     // writes 5 to some random memory location — catastrophic

int *p = NULL;   // explicitly points to nothing
*p = 5;          // CRASH — but a predictable, debuggable crash
```

A crash is better than silent corruption. `NULL` is how you make the crash happen immediately and predictably.

### Segmentation Fault `[HIRE]`

A **segmentation fault** (segfault) is a crash caused by accessing memory that your program does not own. The OS detects the illegal access and terminates the program with `Segmentation fault (core dumped)`.

Common causes:

```c
// 1. Dereferencing NULL
int *p = NULL;
printf("%i\n", *p);        // segfault

// 2. Dereferencing an uninitialised pointer
int *p;
printf("%i\n", *p);        // segfault (usually)

// 3. Array out-of-bounds access
int arr[5] = {1, 2, 3, 4, 5};
printf("%i\n", arr[10]);   // segfault (or garbage — undefined behaviour)

// 4. Freeing and then using a pointer (use-after-free)
int *p = malloc(sizeof(int));
free(p);
*p = 5;                    // segfault (or silent corruption)
```

The segfault message itself tells you almost nothing. The tools that tell you more: `valgrind` (detects exactly which line caused an invalid memory access), `debug50`/`gdb` (shows the call stack at the moment of the crash).

---

## Memory Regions `[HIRE]` `[CORE]`

A running program's memory is divided into distinct regions, each with a different purpose and lifetime. Understanding these regions explains why local variables disappear when a function returns, why `malloc` memory survives after a function returns, and why stack overflow crashes programs.

```
High addresses
┌─────────────────┐
│   Stack         │  ← grows downward; local variables, function frames
├─────────────────┤
│       ↓         │
│                 │
│       ↑         │
├─────────────────┤
│   Heap          │  ← grows upward; malloc/calloc memory lives here
├─────────────────┤
│   BSS segment   │  ← uninitialised global variables
├─────────────────┤
│   Data segment  │  ← initialised global/static variables
├─────────────────┤
│   Text segment  │  ← your compiled machine code (read-only)
└─────────────────┘
Low addresses
```

### The Stack `[HIRE]`

The **stack** is automatically managed memory for local variables and function call information. When you call a function, a **stack frame** is pushed onto the stack containing:

- The function's local variables
- The function's parameters
- The return address (where to go when the function returns)

When the function returns, its frame is **popped** — those bytes are marked as free to reuse. This is why local variables cease to exist after their function returns.

```c
void add(int a, int b)
{
    int result = a + b;   // 'result' lives on the stack, inside add's frame
    printf("%i\n", result);
}   // add's frame is popped here — 'result' no longer exists

int main(void)
{
    add(3, 4);
    // 'result' is gone — you cannot access it from here
}
```

**Stack size is limited** — typically 1–8 MB. Deeply recursive functions that push thousands of frames cause a **stack overflow**:

```c
void infinite(void)
{
    int x = 0;      // each call adds a frame with 'x'
    infinite();     // calls itself forever
}                   // stack fills up → segfault
```

**Do not return pointers to local variables.** After the function returns, the stack frame is gone — the address is now garbage:

```c
int *dangerous(void)
{
    int x = 5;
    return &x;      // WRONG: returns address of a local variable
}                   // x's stack frame is freed when dangerous() returns

int main(void)
{
    int *p = dangerous();
    printf("%i\n", *p);   // undefined behaviour — that memory is gone
}
```

### The Heap `[HIRE]`

The **heap** is manually managed memory. It does not grow and shrink automatically. You ask the OS for heap memory explicitly with `malloc`, use it for as long as you need, and explicitly return it with `free`.

Heap memory **survives beyond the function that allocated it** — until you explicitly `free` it. This makes the heap the right place for:

- Data that needs to outlive the function that created it
- Data whose size is not known at compile time
- Large data that would overflow the stack

The cost: if you never call `free`, that memory is never reclaimed — a **memory leak**. In a long-running program (a web server, a game), memory leaks accumulate until the process exhausts all available RAM and crashes or is killed by the OS.

### Buffer Overflow `[HIRE]`

A **buffer overflow** occurs when you write more data into a fixed-size buffer than it can hold, overwriting the adjacent memory that follows it on the stack.

```c
void vulnerable(char *input)
{
    char buffer[8];         // 8 bytes allocated on the stack
    strcpy(buffer, input);  // copies input into buffer — no bounds check
}

int main(void)
{
    vulnerable("AAAAAAAAAAAAAAAAAAAAAAAA");  // 24 bytes into an 8-byte buffer
}
```

On the stack, right after `buffer` is the function's saved return address. Overwriting it with attacker-controlled data lets an attacker make the function "return" to any address they choose — including the address of their own malicious code that they injected into the buffer.

This is how most classic security exploits work. Buffer overflows have been the root cause of vulnerabilities in operating system kernels, web servers, browsers, and network daemons — real vulnerabilities causing real breaches at real companies.

Prevention:

```c
// WRONG: strcpy has no length limit
strcpy(buffer, input);

// RIGHT: strncpy copies at most n-1 characters, always null-terminates
strncpy(buffer, input, sizeof(buffer) - 1);
buffer[sizeof(buffer) - 1] = '\0';
```

Modern compilers and operating systems deploy mitigations (stack canaries, ASLR, non-executable stacks) that make exploitation harder — but the underlying bug (writing past array bounds) remains the programmer's responsibility to prevent.

---

## Dynamic Memory Allocation `[HIRE]`

### `malloc` — Memory Allocate

```c
void *malloc(size_t n);
```

`malloc(n)` requests `n` bytes of memory from the heap and returns a pointer to the start of that block. It returns `NULL` if the allocation fails (out of memory).

```c
// allocate memory for one int
int *p = malloc(sizeof(int));
if (p == NULL)
{
    // allocation failed — handle the error
    return 1;
}
*p = 42;
printf("%i\n", *p);   // 42
free(p);

// allocate an array of 10 ints
int *arr = malloc(10 * sizeof(int));
if (arr == NULL) return 1;

for (int i = 0; i < 10; i++)
{
    arr[i] = i * i;   // arr[i] works exactly like a stack array
}

free(arr);
```

`sizeof(int)` returns the size of an `int` in bytes on the current platform (always 4 on modern systems). Using `sizeof` rather than hardcoding `4` makes the code portable.

**Always check for `NULL` after `malloc`.** In production code, unchecked `malloc` failures are bugs. In CS50, for simplicity, you may skip the check — but know that it exists.

**Always `free` what you `malloc`.** Every `malloc` must have a corresponding `free`. Asymmetry causes memory leaks.

### `free` — Release Memory

```c
void free(void *p);
```

`free(p)` returns the memory block starting at `p` to the heap for future reuse. After calling `free(p)`:

- The memory is returned to the OS (or held in the heap allocator's free list for later reuse)
- `p` still holds the old address — but that address is now invalid
- Set `p = NULL` after freeing to prevent accidental use-after-free

```c
int *p = malloc(sizeof(int));
*p = 5;
free(p);
p = NULL;    // good practice: null out after freeing

// *p = 10;  // would be use-after-free — segfault or silent corruption
```

### `calloc` — Cleared Allocation

```c
void *calloc(size_t count, size_t size);
```

`calloc(count, size)` allocates memory for `count` elements of `size` bytes each, and **zeroes all the bytes**. Equivalent to `malloc(count * size)` followed by `memset(p, 0, count * size)`.

```c
int *arr = calloc(10, sizeof(int));  // 10 ints, all initialised to 0
// arr[0] through arr[9] are all 0 — no garbage values
free(arr);
```

Use `calloc` when you need the initial values to be zero (a common case). Use `malloc` when you are going to overwrite every element anyway and the zero initialisation is wasted work.

### `realloc` — Resize Allocation

```c
void *realloc(void *p, size_t new_size);
```

`realloc(p, new_size)` resizes the block that `p` points to. It may move the block to a new location if the current block cannot expand in place, copying the existing data. It returns the new pointer (which may differ from `p`).

```c
int *arr = malloc(5 * sizeof(int));   // 5 ints

// need 10 ints now
arr = realloc(arr, 10 * sizeof(int));
if (arr == NULL) return 1;

// arr now points to a 10-int block; first 5 values are preserved
free(arr);
```

**Always assign `realloc`'s return value to a (possibly different) pointer.** If you do `realloc(arr, new_size)` without capturing the return value, and `realloc` moves the block, `arr` still points to the old (now freed) location — a dangling pointer.

### Memory Leak Detection with `valgrind`

**`valgrind`** is a tool that tracks every `malloc` and `free` and reports leaks, use-after-free, and reads of uninitialised memory at the end of program execution.

```bash
valgrind --leak-check=full ./myprogram
```

Output when a leak exists:

```
LEAK SUMMARY:
   definitely lost: 40 bytes in 1 blocks
```

Output when clean:

```
All heap blocks were freed -- no leaks are possible
```

In CS50, `check50` often runs `valgrind` on your submissions automatically. A program that produces the right output but leaks memory is not fully correct.

---

## File I/O `[CORE]`

Every program you have written so far reads from the keyboard and writes to the terminal. Both of those are **streams** — the OS models them the same way it models files. `stdin` is the stream your keyboard writes to; `stdout` is the stream the terminal reads from. File I/O uses the same mechanism.

### Opening and Closing Files

```c
FILE *fopen(const char *filename, const char *mode);
int  fclose(FILE *file);
```

`fopen` returns a pointer to a `FILE` struct — an opaque handle representing the open file. It returns `NULL` if the file cannot be opened (does not exist, wrong permissions, disk full).

| Mode | Meaning |
|------|---------|
| `"r"` | Read — file must exist |
| `"w"` | Write — creates file if it doesn't exist; truncates if it does |
| `"a"` | Append — creates if doesn't exist; writes go to end |
| `"rb"` | Read binary — same as `"r"` but disables newline translation on Windows |
| `"wb"` | Write binary |

```c
FILE *f = fopen("data.txt", "r");
if (f == NULL)
{
    printf("Could not open file\n");
    return 1;
}

// ... use the file ...

fclose(f);   // always close; flushes any buffered writes to disk
```

`fclose` flushes the OS write buffer and marks the file handle as free. Forgetting `fclose` on a write-mode file can result in data that you thought you wrote never reaching disk.

### Formatted Text I/O

```c
int fprintf(FILE *file, const char *format, ...);
int fscanf(FILE *file, const char *format, ...);
```

`fprintf` and `fscanf` work exactly like `printf` and `scanf` but target a file instead of `stdout`/`stdin`.

```c
FILE *log = fopen("log.txt", "a");
if (log == NULL) return 1;

fprintf(log, "Score: %i at time %i\n", score, time);   // write to file

fclose(log);
```

Reading from a text file line by line:

```c
FILE *f = fopen("names.txt", "r");
if (f == NULL) return 1;

char line[256];
while (fgets(line, sizeof(line), f) != NULL)
{
    printf("%s", line);   // fgets keeps the newline, so no \n needed here
}

fclose(f);
```

`fgets(buffer, size, file)` reads at most `size - 1` characters from the file into `buffer`, stopping at newline or EOF. It always null-terminates. It returns `NULL` at end-of-file or on error — which is why the `while` condition works.

### Binary I/O

```c
size_t fread(void *ptr, size_t size, size_t count, FILE *file);
size_t fwrite(const void *ptr, size_t size, size_t count, FILE *file);
```

`fread` and `fwrite` read and write raw bytes — not formatted text. They are used for binary file formats (images, audio, compiled data structures) where you need to read exactly `count` elements of `size` bytes each.

```c
// read 3 bytes (one RGB pixel) from a BMP file
uint8_t pixel[3];
fread(pixel, 1, 3, bmp_file);   // read 3 elements of 1 byte each
// pixel[0] = red, pixel[1] = green, pixel[2] = blue
```

`fread` returns the number of elements actually read — which may be less than `count` if end-of-file is reached. Always check the return value when correctness depends on a full read.

---

## Applied: Images (BMP Files) `[CORE]`

A BMP (Bitmap) file is one of the simplest image formats. It stores pixels as raw RGB values with no compression — which makes it the ideal format for learning binary file I/O and pointer-based memory access.

### BMP File Structure

A BMP file has three parts:

```
┌─────────────────────────┐
│   File Header (14 bytes)│  ← magic bytes "BM", file size, offset to pixels
├─────────────────────────┤
│   Info Header (40 bytes)│  ← image width, height, bit depth, compression
├─────────────────────────┤
│   Pixel Data            │  ← rows of RGB triples, bottom-to-top, left-to-right
└─────────────────────────┘
```

CS50 defines the header structs directly in the `helpers.h` file they provide:

```c
typedef struct
{
    uint16_t bfType;       // "BM" — magic bytes identifying this as a BMP
    uint32_t bfSize;       // file size in bytes
    uint16_t bfReserved1;
    uint16_t bfReserved2;
    uint32_t bfOffBits;    // byte offset where pixel data begins
} __attribute__((__packed__)) BITMAPFILEHEADER;

typedef struct
{
    uint32_t biSize;       // size of this header (40)
    int32_t  biWidth;      // image width in pixels
    int32_t  biHeight;     // image height in pixels (negative = top-down)
    uint16_t biPlanes;
    uint16_t biBitCount;   // bits per pixel (24 for RGB)
    uint32_t biCompression;
    uint32_t biSizeImage;
    int32_t  biXPelsPerMeter;
    int32_t  biYPelsPerMeter;
    uint32_t biClrUsed;
    uint32_t biClrImportant;
} __attribute__((__packed__)) BITMAPINFOHEADER;
```

`__attribute__((__packed__))` tells the compiler not to add padding bytes between struct fields — essential for reading binary file formats where the exact byte layout is specified by the format.

### Reading a BMP

```c
FILE *infile = fopen("input.bmp", "rb");
if (infile == NULL) return 1;

BITMAPFILEHEADER bf;
BITMAPINFOHEADER bi;

fread(&bf, sizeof(BITMAPFILEHEADER), 1, infile);   // read file header
fread(&bi, sizeof(BITMAPINFOHEADER), 1, infile);   // read info header

int width  = bi.biWidth;
int height = abs(bi.biHeight);  // height can be negative; abs() makes it positive
```

### Iterating Pixels

BMP rows are padded to a multiple of 4 bytes. A 3-pixel-wide image (9 bytes per row) pads to 12 bytes — the extra 3 bytes are ignored:

```c
int padding = (4 - (width * 3) % 4) % 4;   // bytes of padding per row

for (int i = 0; i < height; i++)
{
    for (int j = 0; j < width; j++)
    {
        RGBTRIPLE pixel;
        fread(&pixel, sizeof(RGBTRIPLE), 1, infile);

        // grayscale: set all three channels to their average
        uint8_t avg = (pixel.rgbtRed + pixel.rgbtGreen + pixel.rgbtBlue) / 3;
        pixel.rgbtRed   = avg;
        pixel.rgbtGreen = avg;
        pixel.rgbtBlue  = avg;

        fwrite(&pixel, sizeof(RGBTRIPLE), 1, outfile);
    }

    // skip padding bytes on read; write padding bytes on write
    fseek(infile, padding, SEEK_CUR);
    for (int k = 0; k < padding; k++)
    {
        fputc(0x00, outfile);
    }
}
```

### Why BMP Is the Right Teaching Tool

BMP manipulation exercises every concept from Week 4 simultaneously:

- **Pointers** — passing `&bf` to `fread` passes the address where the struct lives
- **Structs** — headers are structs read directly from binary data into memory
- **Heap allocation** — storing the full pixel grid for blur requires `malloc`
- **File I/O** — `fread`/`fwrite` with exact byte counts
- **Pointer arithmetic** — `fseek` moves the file position pointer by exact byte offsets
- **Buffer management** — padding math to keep rows aligned on 4-byte boundaries

A grayscale filter, a blur (averaging 3×3 pixel neighbourhoods), and an edge detection filter (Sobel operator) all build on this same foundation.

---

## The Full Memory Picture

Putting all four regions together with a concrete program:

```c
#include <stdio.h>
#include <stdlib.h>

int global_count = 0;          // Data segment — persists for program lifetime

void process(int n)
{
    int local = n * 2;         // Stack — exists only while process() is running

    int *heap_arr = malloc(n * sizeof(int));   // Heap — survives beyond this function
    if (heap_arr == NULL) return;

    for (int i = 0; i < n; i++)
    {
        heap_arr[i] = i;
    }

    global_count++;

    // heap_arr must be freed before this function returns,
    // OR the pointer must be returned to the caller who will free it.
    // If we just return here, the heap memory is never freed → leak.
    free(heap_arr);
}

int main(void)
{
    process(5);
    printf("Processed %i time(s)\n", global_count);
    return 0;
}
```

The rule: whoever allocates heap memory is responsible for freeing it. If `process` returns a pointer, the caller frees it. If `process` keeps the pointer itself, it frees before returning. There is no third option.

---

## Key Takeaways

- A **pointer** stores a memory address; `&x` gets the address of `x`; `*p` goes to the address stored in `p` and reads or writes the value there
- `*` in a **declaration** means "this is a pointer"; `*` in an **expression** means "dereference"
- Always initialise pointers — either to a valid address or to `NULL`; uninitialised pointers contain garbage addresses
- **Segfaults** are caused by accessing memory you do not own: NULL deref, uninitialised pointer deref, out-of-bounds array access, use-after-free
- **Stack** frames are created on function call and destroyed on return — never return a pointer to a local variable
- **Heap** memory lives until you explicitly `free` it — it does not disappear when the allocating function returns
- **Buffer overflow** writes past the end of an array into adjacent stack memory — overwrites return addresses — the root cause of most classic security exploits
- `malloc` returns `NULL` on failure — always check; always pair every `malloc` with a `free`
- `calloc` zeroes memory; `realloc` resizes and may move the block — always capture `realloc`'s return value
- `fopen` returns `NULL` if the file cannot be opened — always check; always `fclose` when done
- `fread`/`fwrite` work on raw bytes — essential for binary formats like BMP where byte layout is specified exactly
- Use `valgrind` to find memory leaks and invalid accesses that do not immediately crash the program