# CS50 — Week 3: Algorithms

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 3 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 2 — Arrays (compilation pipeline, strings, command-line arguments)
> **Next:** Week 4 — Memory (pointers, heap, dynamic allocation)

---

## Overview

Week 3 is the most conceptually important week in CS50. Every week before this taught you *how* to write code. This week teaches you *how to think about* code — how to measure whether one solution is genuinely better than another, and by how much.

The tools here (Big-O notation, algorithmic complexity) are the shared language of every technical interview at every software company. When an interviewer asks "what is the time complexity of your solution?" this is the week that gives you the answer.

---

## Searching

Searching is the problem of finding a target value inside a collection. It is one of the most fundamental operations in computing — every database query, every autocomplete, every "find in page" is a search.

### Linear Search `[CORE]`

**Linear search** — also called sequential search — checks every element in order, one by one, from left to right, until it finds the target or exhausts the array.

```c
#include <cs50.h>
#include <stdio.h>

int main(void)
{
    int numbers[] = {4, 8, 15, 16, 23, 42};
    int n = 6;
    int target = 23;

    for (int i = 0; i < n; i++)
    {
        if (numbers[i] == target)
        {
            printf("Found at index %i\n", i);
            return 0;
        }
    }

    printf("Not found\n");
    return 1;
}
```

**Analysis:**

- **Best case** — the target is the first element. One comparison. Ω(1).
- **Worst case** — the target is the last element, or not present at all. `n` comparisons. O(n).
- **Works on** — any array, sorted or unsorted.

Linear search on a 1-billion-element array can require up to 1 billion comparisons. That is fine if you only do it occasionally. It is catastrophic if you do it millions of times per second (e.g. a web server handling requests).

### Binary Search `[HIRE]`

**Binary search** works by exploiting a sorted array. Instead of checking from the left, it checks the **middle element**. If the target is smaller, it eliminates the entire right half. If larger, it eliminates the entire left half. It repeats on the surviving half.

```
Array: [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
Target: 7

Step 1: middle = index 4, value = 9
        7 < 9 → search left half: [1, 3, 5, 7, 9]

Step 2: middle = index 2, value = 5
        7 > 5 → search right half: [7, 9]

Step 3: middle = index 3, value = 7
        7 == 7 → FOUND at index 3
```

Three comparisons to find the target in a 10-element array. Linear search would have taken 4.

```c
int binary_search(int arr[], int n, int target)
{
    int low = 0;
    int high = n - 1;

    while (low <= high)
    {
        int mid = low + (high - low) / 2;   // avoids integer overflow vs (low+high)/2

        if (arr[mid] == target)
        {
            return mid;       // found — return index
        }
        else if (arr[mid] < target)
        {
            low = mid + 1;    // target is in the right half
        }
        else
        {
            high = mid - 1;   // target is in the left half
        }
    }

    return -1;   // not found
}
```

**Analysis:**

- **Best case** — target is the middle element on the first check. Ω(1).
- **Worst case** — the array is halved until one element remains. O(log n).

Why log n? Because you divide by 2 each step. Starting from n elements:

```
After 1 step:  n/2 remain
After 2 steps: n/4 remain
After k steps: n/2^k remain

When n/2^k = 1 → k = log₂(n) steps
```

Concrete comparison — searching 1 billion elements:

| Algorithm | Worst-case comparisons |
|-----------|----------------------|
| Linear search | 1,000,000,000 |
| Binary search | 30 (because log₂(10⁹) ≈ 30) |

**The hard requirement:** binary search only works on **sorted input**. If the array is unsorted, you cannot assume anything about which half contains the target. Sort first, then binary search — and if you will search many times, the cost of sorting is repaid quickly.

---

## Sorting `[HIRE]` `[CORE]`

Sorting is the problem of arranging elements in order. It seems mundane, but sorting algorithms are one of the richest areas in computer science — small differences in approach produce enormous differences in performance at scale.

CS50 covers three sorting algorithms. Two are simple and slow; one is the model for how real-world sorting works.

### Bubble Sort `[HIRE]`

**Bubble sort** makes repeated passes through the array. On each pass, it compares adjacent pairs and swaps them if they are out of order. After the first pass, the largest element has "bubbled" to the end. After the second pass, the second-largest is in place. After n passes, the array is sorted.

```
Pass 1: [5, 3, 8, 1, 9, 2]
Compare 5,3 → swap → [3, 5, 8, 1, 9, 2]
Compare 5,8 → no swap
Compare 8,1 → swap → [3, 5, 1, 8, 9, 2]
Compare 8,9 → no swap
Compare 9,2 → swap → [3, 5, 1, 8, 2, 9]   ← 9 is now in its correct position

Pass 2: [3, 5, 1, 8, 2, 9]
...and so on until fully sorted
```

```c
void bubble_sort(int arr[], int n)
{
    for (int i = 0; i < n - 1; i++)           // n-1 passes
    {
        for (int j = 0; j < n - 1 - i; j++)   // each pass goes one step shorter
        {
            if (arr[j] > arr[j + 1])
            {
                // swap
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}
```

**Analysis:**

- **Worst case** — array is in reverse order. Every comparison results in a swap. The outer loop runs n−1 times; the inner loop runs up to n−1 times. Total comparisons: approximately n²/2. O(n²).
- **Best case** — array is already sorted. With the optimisation of stopping early when no swaps occur in a pass, this becomes Ω(n). Without that optimisation, it is Ω(n²).
- **Memory** — only the `temp` variable for swapping. O(1) extra space. Called an **in-place** sort.

O(n²) is acceptable for small arrays (n < 1000). For n = 1,000,000, it requires approximately 10¹² comparisons — at a billion operations per second, that is 1000 seconds. Bubble sort does not scale.

### Selection Sort `[HIRE]`

**Selection sort** divides the array into a sorted left portion and an unsorted right portion. On each pass, it scans the entire unsorted portion to find the minimum element and moves it to the boundary.

```
Initial: [5, 3, 8, 1, 9, 2]
         sorted|unsorted

Pass 1: find min in [5,3,8,1,9,2] → 1 at index 3 → swap with index 0
        [1, 3, 8, 5, 9, 2]
         1|sorted boundary moves right

Pass 2: find min in [3,8,5,9,2] → 2 at index 5 → swap with index 1
        [1, 2, 8, 5, 9, 3]

Pass 3: find min in [8,5,9,3] → 3 at index 5 → swap with index 2
        [1, 2, 3, 5, 9, 8]

...continues until sorted
```

```c
void selection_sort(int arr[], int n)
{
    for (int i = 0; i < n - 1; i++)
    {
        int min_index = i;

        // find the minimum in the unsorted portion
        for (int j = i + 1; j < n; j++)
        {
            if (arr[j] < arr[min_index])
            {
                min_index = j;
            }
        }

        // swap minimum into its correct position
        if (min_index != i)
        {
            int temp = arr[i];
            arr[i] = arr[min_index];
            arr[min_index] = temp;
        }
    }
}
```

**Analysis:**

- **Worst case** — O(n²). Always performs the full scan of the unsorted portion regardless of current order.
- **Best case** — Ω(n²). Even if the array is already sorted, selection sort still performs every comparison. It has no mechanism to detect that the array is already in order.
- Θ(n²) — best and worst case are the same. This makes it strictly worse than bubble sort (which can detect a sorted array early).
- **Memory** — O(1) extra space. In-place.
- **Swaps** — at most n−1 swaps total, which is fewer than bubble sort. On hardware where writes are expensive (flash memory, disk), selection sort's swap-minimising property can matter.

### Merge Sort `[HIRE]`

**Merge sort** is fundamentally different from the previous two. It uses a strategy called **divide and conquer**: split the problem in half, solve each half, combine the results.

The key insight: it is easy to merge two already-sorted arrays into one sorted array in O(n) time. Merge sort exploits this by recursively sorting each half before merging.

```
Initial: [5, 3, 8, 1, 9, 2, 7, 4]

Split:   [5, 3, 8, 1]        [9, 2, 7, 4]
Split:   [5, 3]  [8, 1]      [9, 2]  [7, 4]
Split:   [5][3]  [8][1]      [9][2]  [7][4]

Merge:   [3, 5]  [1, 8]      [2, 9]  [4, 7]
Merge:   [1, 3, 5, 8]        [2, 4, 7, 9]
Merge:   [1, 2, 3, 4, 5, 7, 8, 9]
```

The merge step — combining two sorted halves:

```c
void merge(int arr[], int left, int mid, int right)
{
    int n1 = mid - left + 1;
    int n2 = right - mid;

    // temporary arrays for each half
    int L[n1], R[n2];

    for (int i = 0; i < n1; i++) L[i] = arr[left + i];
    for (int j = 0; j < n2; j++) R[j] = arr[mid + 1 + j];

    int i = 0, j = 0, k = left;

    // compare front elements of each half, place the smaller one
    while (i < n1 && j < n2)
    {
        if (L[i] <= R[j])
        {
            arr[k++] = L[i++];
        }
        else
        {
            arr[k++] = R[j++];
        }
    }

    // copy any remaining elements
    while (i < n1) arr[k++] = L[i++];
    while (j < n2) arr[k++] = R[j++];
}
```

**Analysis:**

- **Worst case** — O(n log n). There are log n levels of splitting; at each level, all n elements are visited during merging.
- **Best case** — Ω(n log n). Unlike bubble sort, merge sort cannot detect existing order and terminate early. It always splits and merges.
- Θ(n log n) — best and worst case are the same.
- **Memory** — O(n) extra space for the temporary arrays used during merging. Not in-place. This is the tradeoff for the speed advantage.

**Why n log n is dramatically faster than n²:**

| n | n² | n log₂ n |
|---|-----|-----------|
| 1,000 | 1,000,000 | ~10,000 |
| 1,000,000 | 10¹² | ~20,000,000 |
| 1,000,000,000 | 10¹⁸ | ~30,000,000,000 |

At n = 1,000,000: bubble sort does 1 trillion operations; merge sort does 20 million. That is a 50,000× difference. This is not an academic distinction — it is the difference between a query that takes milliseconds and one that takes days.

Python's built-in `sorted()` and JavaScript's `Array.sort()` both use variants of merge sort (Timsort), which is why they are fast enough for real applications.

---

## Asymptotic Notation `[HIRE]`

**Asymptotic notation** is the formal language for describing how an algorithm's resource usage (time or space) grows as input size `n` grows. It describes the *shape* of growth, not the exact number of operations — which removes hardware-specific details and lets us compare algorithms abstractly.

"Asymptotic" means "as n approaches infinity." We care about large inputs because small inputs are fast on any hardware. The challenge is always scale.

### Big-O — Upper Bound `[HIRE]`

**Big-O (`O`)** describes the **worst-case** running time — the maximum number of operations the algorithm will ever perform on an input of size `n`.

This is the notation you use most. When someone asks "what is the complexity of your algorithm?" they almost always mean Big-O.

`O(f(n))` means: for large enough `n`, the running time grows **no faster than** `f(n)` (up to a constant factor).

Why "up to a constant factor"? Because we do not care whether an O(n) algorithm does exactly n operations or 3n operations — on a machine twice as fast, the 3n algorithm would be faster than the n algorithm. The growth *shape* is what matters, not the constant multiplier.

```
O(1)        — constant time
O(log n)    — logarithmic time
O(n)        — linear time
O(n log n)  — linearithmic time
O(n²)       — quadratic time
O(2ⁿ)       — exponential time
```

### Omega — Lower Bound

**Omega (`Ω`)** describes the **best-case** running time — the minimum number of operations the algorithm performs on the most favourable input.

Ω is useful when you want to prove that no matter how clever your implementation, the algorithm cannot be faster than a certain bound. For comparison-based sorting, the best possible lower bound is Ω(n log n) — proven mathematically, no comparison sort can do better.

### Theta — Tight Bound

**Theta (`Θ`)** means the algorithm's best and worst cases have the **same growth rate**. Θ(f(n)) implies both O(f(n)) and Ω(f(n)).

When you say an algorithm is Θ(n log n), you are saying it always takes n log n time — no lucky input makes it faster.

| Algorithm | Best case | Worst case | Tight bound? |
|-----------|-----------|------------|--------------|
| Linear search | Ω(1) | O(n) | No |
| Binary search | Ω(1) | O(log n) | No |
| Bubble sort | Ω(n)* | O(n²) | No* |
| Selection sort | Ω(n²) | O(n²) | Θ(n²) |
| Merge sort | Ω(n log n) | O(n log n) | Θ(n log n) |

*with early-exit optimisation

### The Complexity Hierarchy `[HIRE]`

From fastest-growing to slowest-growing (i.e. best to worst for algorithms):

```
O(1)        Constant     — array index access, hash table lookup
O(log n)    Logarithmic  — binary search, balanced BST operations
O(n)        Linear       — linear search, single-pass array scan
O(n log n)  Linearithmic — merge sort, heap sort, efficient sorts
O(n²)       Quadratic    — bubble sort, selection sort, nested loops
O(2ⁿ)       Exponential  — brute-force subset enumeration
O(n!)       Factorial    — brute-force permutation generation (TSP)
```

Visualised: at n = 64:

| Complexity | Operations |
|------------|------------|
| O(1) | 1 |
| O(log n) | 6 |
| O(n) | 64 |
| O(n log n) | 384 |
| O(n²) | 4,096 |
| O(2ⁿ) | 18,446,744,073,709,551,616 |

The jump from O(n²) to O(2ⁿ) is not a performance problem — it is a fundamental barrier. O(2ⁿ) algorithms are computationally infeasible beyond tiny inputs. This is why problems like the Travelling Salesman Problem (find the shortest route visiting n cities) remain unsolved for large n despite decades of research.

### Dropping Constants and Lower-Order Terms

Asymptotic notation drops constants and lower-order terms because they become irrelevant at large n:

```
5n² + 3n + 100  →  O(n²)      (3n and 100 are swamped by 5n² as n grows)
2n log n + n    →  O(n log n)  (n is swamped by 2n log n)
1000            →  O(1)        (1000 is a constant — does not grow with n)
```

This is why O(n²) and O(100n²) are both written as O(n²) — they have the same growth shape. An O(n log n) algorithm is always better than an O(n²) algorithm for sufficiently large n, regardless of the constants.

---

## Recursion `[HIRE]` `[CORE]`

**Recursion** is when a function calls itself to solve a smaller version of the same problem. It is not a trick or an advanced technique — it is an alternative to iteration that can express certain algorithms more naturally and clearly.

Every recursive function has exactly two parts:

- **Base case** — the condition that terminates the recursion. Without it, the function calls itself forever until the stack overflows.
- **Recursive case** — the call to itself on a smaller or simpler version of the problem. Must make progress toward the base case on every call.

### Example — Factorial `[HIRE]`

The factorial of n (written n!) is defined mathematically as:

```
n! = n × (n−1) × (n−2) × ... × 2 × 1
0! = 1   (base case, by definition)
```

This definition is inherently recursive: `n! = n × (n−1)!`

```c
int factorial(int n)
{
    // base case: stop recursion here
    if (n == 0)
    {
        return 1;
    }

    // recursive case: call itself on n-1
    return n * factorial(n - 1);
}
```

Tracing `factorial(4)`:

```
factorial(4)
→ 4 * factorial(3)
→ 4 * (3 * factorial(2))
→ 4 * (3 * (2 * factorial(1)))
→ 4 * (3 * (2 * (1 * factorial(0))))
→ 4 * (3 * (2 * (1 * 1)))       ← base case returns 1
→ 4 * (3 * (2 * 1))
→ 4 * (3 * 2)
→ 4 * 6
→ 24
```

Each call to `factorial` is a new **stack frame** — a new record on the call stack containing its own local variable `n`. When the base case is reached, the stack unwinds: each frame returns its result to the frame that called it.

The same logic written iteratively:

```c
int factorial_iterative(int n)
{
    int result = 1;
    for (int i = 1; i <= n; i++)
    {
        result *= i;
    }
    return result;
}
```

Both produce the same result. The recursive version directly mirrors the mathematical definition. The iterative version uses a loop. For factorial, iterative is slightly more efficient (no function call overhead). For merge sort, recursion is the natural expression of the algorithm.

### Stack Overflow

If you write a recursive function with no base case, or a base case that is never reached, the function calls itself indefinitely. Each call pushes a new frame onto the call stack. The stack has limited size. Eventually:

```
Segmentation fault (core dumped)
```

This is a **stack overflow** — the call stack ran out of space. It is the same crash you get from an array out-of-bounds access, but caused by too many function calls rather than a bad memory address.

```c
// WRONG: no base case — infinite recursion → stack overflow
int factorial(int n)
{
    return n * factorial(n - 1);
}

// WRONG: base case unreachable if called with negative n
int factorial(int n)
{
    if (n == 0) return 1;
    return n * factorial(n - 1);   // factorial(-1) → factorial(-2) → forever
}

// RIGHT: guard against invalid input
int factorial(int n)
{
    if (n <= 0) return 1;
    return n * factorial(n - 1);
}
```

### Recursion vs Iteration

Every recursive algorithm can be rewritten iteratively, and vice versa. The choice is about clarity:

| Problem | Natural expression |
|---------|-------------------|
| Factorial | Either — iterative is simpler |
| Fibonacci | Either — iterative avoids redundant calls |
| Tree traversal | Recursive — trees are recursive structures |
| Merge sort | Recursive — divide and conquer is inherently recursive |
| Binary search | Either — CS50 shows iterative; recursive is elegant |

When the problem itself is defined recursively (trees, file systems, mathematical sequences), use recursion — it produces code that directly mirrors the problem structure. When the problem is inherently sequential, use iteration.

### Merge Sort Is Recursive `[HIRE]`

Merge sort is the canonical example of recursion being the right choice. The algorithm is defined recursively:

```
To sort an array:
    If the array has 0 or 1 elements → it is already sorted (base case)
    Otherwise:
        Split the array in half
        Sort the left half (recursive call)
        Sort the right half (recursive call)
        Merge the two sorted halves
```

```c
void merge_sort(int arr[], int left, int right)
{
    // base case: array of 0 or 1 elements is already sorted
    if (left >= right)
    {
        return;
    }

    int mid = left + (right - left) / 2;

    merge_sort(arr, left, mid);        // sort left half
    merge_sort(arr, mid + 1, right);   // sort right half
    merge(arr, left, mid, right);      // merge the two sorted halves
}
```

The recursion tree for an 8-element array has log₂(8) = 3 levels of splitting. At each level, all 8 elements are visited during merging. Total work: 3 × 8 = 24 operations, or n log n.

Without recursion, expressing merge sort requires maintaining an explicit stack manually — the code becomes longer and harder to read than the recursive version without any performance benefit.

---

## Putting It All Together

Algorithm choice is one of the highest-leverage decisions in software engineering. A well-chosen algorithm can make an impossible problem feasible; a badly-chosen one can make a simple problem catastrophically slow.

The decision framework:

```
Do I need to search?
    → Is the data sorted?
        Yes → Binary search, O(log n)
        No  → Linear search, O(n) — or sort once and binary search many times

Do I need to sort?
    → Is n small (< ~1000)?
        Yes → Any sort works; bubble or selection are simple to implement
        No  → Use merge sort or a library sort (Timsort, introsort) — O(n log n)

Is my algorithm nested loops over the same data?
    → Almost certainly O(n²) — look for a way to eliminate the inner loop
```

In Python:

```python
numbers = [5, 3, 8, 1, 9, 2]
numbers.sort()        # Timsort — O(n log n)

import bisect
index = bisect.bisect_left(numbers, 8)   # binary search — O(log n)
```

The built-in `sort()` and `bisect` are Week 3 algorithms, implemented and optimised by language maintainers. Understanding the algorithms behind them is what lets you reason about when they are appropriate and what their limitations are.

---

## Key Takeaways

- **Linear search** is O(n) worst case and works on any array; **binary search** is O(log n) but requires sorted input — log n is dramatically faster at scale (30 comparisons vs 1 billion on 10⁹ elements)
- **Bubble sort** and **selection sort** are both O(n²) — simple to understand and implement, but unusable at large scale
- **Merge sort** is Θ(n log n) — always fast, always the same, at the cost of O(n) extra memory; the model for how production sorting works
- **Big-O** is worst case (the one you care about most); **Omega** is best case; **Theta** is when they are equal
- Constants and lower-order terms are dropped — O(5n²) is written O(n²); growth shape is all that matters
- Every recursive function must have a **base case** (stops recursion) and a **recursive case** (makes progress toward the base case) — missing either causes a stack overflow
- Recursion is not magic — it is function calls where each call pushes a frame onto the call stack; the stack unwinds when the base case is reached
- Merge sort's O(n log n) comes directly from recursion: log n levels of splitting × n elements visited per level during merging
- **n log n vs n²** is not a micro-optimisation: at n = 1,000,000, the difference is 20 million operations vs 1 trillion — a 50,000× gap