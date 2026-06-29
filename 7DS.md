# CS50 — Week 5: Data Structures

> **Course:** CS50 — Harvard's Introduction to Computer Science
> **Week:** 5 of 10
> **Tags:** `[HIRE]` `[CORE]`
> **Previous:** Week 4 — Memory (pointers, heap, malloc, file I/O)
> **Next:** Week 6 — Python (same concepts, half the code)

---

## Overview

Week 5 is where Week 4's pointers pay off. Until now, pointers were a mechanism for accessing memory. This week they become a tool for *building* — linking nodes into chains, trees, and networks that grow and shrink at runtime in ways a fixed-size array never can.

Every data structure in this week is built from the same two ingredients: a `struct` to hold a value and a pointer to the next node, and `malloc`/`free` to create and destroy nodes at runtime. Everything else is just how you connect the nodes and what invariants you maintain.

These structures are also the direct answer to one of the most common interview question categories: "what data structure would you use for X and why?" After this week you have the vocabulary and reasoning to answer that question.

---

## Abstract Data Types `[CORE]`

An **abstract data type (ADT)** specifies *what* a data structure does — its operations and their contracts — without specifying *how* it is implemented. The implementation is hidden behind the interface.

The classic example: a **Stack** ADT defines:

- `push(item)` — add item to the top
- `pop()` — remove and return the item from the top
- `peek()` — return the top item without removing it
- `is_empty()` — return true if the stack has no items

Nothing in that definition says whether the stack is backed by an array, a linked list, or anything else. You can swap the implementation without changing any code that *uses* the stack — as long as the behaviour of each operation matches the contract.

This separation — interface vs implementation — is the foundation of every standard library. Python's `list`, `dict`, `set`, and `deque` are ADTs. You use them without knowing (or needing to know) whether the underlying memory is a contiguous array, a hash table, or a doubly-linked list. The ADT gives you a stable contract; the implementation gives you the performance characteristics.

The three questions to ask about any ADT:

- What operations does it support?
- What is the time complexity of each operation?
- What constraints or invariants does it maintain?

---

## Linear Structures `[HIRE]` `[CORE]`

### Queue — FIFO

A **queue** is a FIFO (First In, First Out) structure. Elements are added at one end (the **back** / **tail**) and removed from the other end (the **front** / **head**). The first element added is the first element removed — like a queue at a ticket counter.

Operations:

- `enqueue(item)` — add to the back; O(1)
- `dequeue()` — remove from the front; O(1)
- `peek()` — read the front without removing; O(1)

Real-world uses of queue semantics:

- OS process scheduler — processes wait in a queue for CPU time
- Print spooler — print jobs processed in the order they arrived
- BFS (Breadth-First Search) — the algorithm that drives "degrees of separation" calculations
- Web server request queue — incoming HTTP requests wait to be handled

Array implementation — fixed size, simple:

```c
typedef struct
{
    int items[100];
    int front;
    int back;
    int size;
} Queue;

void enqueue(Queue *q, int item)
{
    if (q->size == 100) return;    // queue is full
    q->items[q->back] = item;
    q->back = (q->back + 1) % 100; // wrap around — circular buffer
    q->size++;
}

int dequeue(Queue *q)
{
    if (q->size == 0) return -1;   // queue is empty
    int item = q->items[q->front];
    q->front = (q->front + 1) % 100;
    q->size--;
    return item;
}
```

The `% 100` makes the array behave as a **circular buffer** — when `back` reaches index 99, it wraps to 0, reusing freed slots from the front. Without the circular trick, a naive array implementation "walks" rightward forever and runs out of space even when slots are free at the front.

### Stack — LIFO

A **stack** is a LIFO (Last In, First Out) structure. Elements are added and removed from the same end (the **top**). The most recently added element is the first to be removed — like a stack of plates.

Operations:

- `push(item)` — add to the top; O(1)
- `pop()` — remove from the top; O(1)
- `peek()` — read the top without removing; O(1)

Real-world uses of stack semantics:

- **The call stack** — function calls push frames; returns pop them (you have been using a stack since Week 1)
- **Undo / redo** — every text editor stores operations on a stack
- **Expression evaluation** — compilers use stacks to evaluate `(3 + 4) * (2 - 1)`
- **DFS (Depth-First Search)** — graph traversal that goes deep before backtracking
- **Browser back button** — each page visit is pushed; back pops

Array implementation:

```c
typedef struct
{
    int items[100];
    int top;        // index of the top element; -1 means empty
} Stack;

void push(Stack *s, int item)
{
    if (s->top == 99) return;     // stack is full
    s->items[++(s->top)] = item;
}

int pop(Stack *s)
{
    if (s->top == -1) return -1;  // stack is empty
    return s->items[(s->top)--];
}
```

### Linked List `[HIRE]`

A **linked list** is a chain of **nodes**, where each node holds a value and a pointer to the next node. Unlike an array, nodes need not be contiguous in memory — they can be scattered across the heap, connected only by their pointers.

```c
typedef struct Node
{
    int value;
    struct Node *next;   // pointer to the next node in the chain
} Node;
```

`struct Node *next` uses the struct's own name inside its definition. This is why the tag (`struct Node`) is needed — the typedef (`Node`) is not complete yet when `next` is declared.

A linked list with three nodes:

```
Head
 │
 ▼
┌────────┐    ┌────────┐    ┌────────┐
│ val: 1 │───►│ val: 2 │───►│ val: 3 │───► NULL
└────────┘    └────────┘    └────────┘
```

**Inserting at the head — O(1):**

```c
Node *prepend(Node *head, int value)
{
    Node *new_node = malloc(sizeof(Node));
    if (new_node == NULL) return head;

    new_node->value = value;
    new_node->next = head;   // new node points to the old head
    return new_node;          // new node IS the new head
}
```

This is O(1) regardless of list length — you only touch the new node and the old head pointer. Arrays require shifting every element rightward for a front insertion — O(n).

**Searching — O(n):**

```c
bool search(Node *head, int target)
{
    Node *current = head;
    while (current != NULL)
    {
        if (current->value == target) return true;
        current = current->next;
    }
    return false;
}
```

Unlike arrays, there is no index arithmetic to jump to element n. You must walk the chain from the head every time.

**Freeing a linked list — visit every node:**

```c
void free_list(Node *head)
{
    Node *current = head;
    while (current != NULL)
    {
        Node *next = current->next;   // save next BEFORE freeing current
        free(current);
        current = next;
    }
}
```

If you `free(current)` before saving `current->next`, you lose the pointer to the rest of the list — a memory leak. Always save `next` first.

**Array vs Linked List — the tradeoff table:**

| Operation | Array | Linked List |
|-----------|-------|-------------|
| Access element at index i | O(1) | O(n) |
| Insert at front | O(n) — shift all | O(1) |
| Insert at back (with tail ptr) | O(1) | O(1) |
| Insert in middle | O(n) — shift | O(n) — find position |
| Delete from front | O(n) — shift | O(1) |
| Search (unsorted) | O(n) | O(n) |
| Memory overhead | None beyond elements | One pointer per node |
| Cache performance | Excellent — contiguous | Poor — scattered in heap |

The choice comes down to access pattern. If you frequently access elements by index, use an array. If you frequently insert or delete at the front, use a linked list. Most real-world problems favour arrays because **cache performance dominates** — modern CPUs fetch 64 bytes at a time from RAM into cache, so iterating a contiguous array is much faster in practice than the O notation alone suggests.

---

## Tree Structures `[HIRE]` `[CORE]`

### Binary Tree

A **binary tree** is a hierarchical structure where each node has at most two children: a **left child** and a **right child**. Nodes with no children are called **leaves**. The topmost node is the **root**.

```c
typedef struct BTree
{
    int value;
    struct BTree *left;
    struct BTree *right;
} BTree;
```

A tree with 7 nodes:

```
         4
        / \
       2   6
      / \ / \
     1  3 5  7
```

Key terminology:

- **Root** — the topmost node (4); it has no parent
- **Leaf** — a node with no children (1, 3, 5, 7)
- **Height** — the number of edges from the root to the deepest leaf (2 here)
- **Depth** — the number of edges from the root to a given node
- A **balanced** tree has roughly equal numbers of nodes on each side at every level

### Binary Search Tree (BST) `[HIRE]`

A **binary search tree** is a binary tree with one invariant: for every node, all values in its left subtree are less than the node's value, and all values in its right subtree are greater.

```
         4
        / \
       2   6
      / \ / \
     1  3 5  7
```

This invariant is the key. When searching for 5:

```
Start at root (4): 5 > 4 → go right
At 6: 5 < 6 → go left
At 5: 5 == 5 → FOUND
```

Three comparisons instead of seven. On a balanced BST with n nodes, search takes O(log n) because at each node you eliminate half the remaining tree — the same logic as binary search on a sorted array.

**BST search:**

```c
BTree *search(BTree *root, int target)
{
    if (root == NULL) return NULL;         // not found
    if (target == root->value) return root; // found

    if (target < root->value)
        return search(root->left, target);  // go left
    else
        return search(root->right, target); // go right
}
```

**BST insert:**

```c
BTree *insert(BTree *root, int value)
{
    if (root == NULL)
    {
        // create a new node here
        BTree *node = malloc(sizeof(BTree));
        node->value = value;
        node->left  = NULL;
        node->right = NULL;
        return node;
    }

    if (value < root->value)
        root->left  = insert(root->left,  value);
    else if (value > root->value)
        root->right = insert(root->right, value);
    // if value == root->value: already present, do nothing

    return root;
}
```

**The balance problem:** if you insert values in sorted order (`1, 2, 3, 4, 5...`), every node goes to the right child of the previous one. The BST degenerates into a linked list — O(n) for all operations instead of O(log n).

```
1
 \
  2
   \
    3
     \
      4   ← O(n) search, not O(log n)
```

Real-world BST implementations use **self-balancing** variants — AVL trees, Red-Black trees — that automatically rotate nodes to maintain balance after every insert. Python's `sortedcontainers.SortedList` and Java's `TreeMap` use Red-Black trees. CS50 introduces the concept; the self-balancing implementations are Week 5 extensions.

### Tree Traversal `[HIRE]`

Traversal means visiting every node in the tree in a specific order. There are three standard DFS (depth-first) traversal orders for binary trees:

**In-order (Left → Root → Right):**
Visits nodes in sorted order for a BST. Produces `1, 2, 3, 4, 5, 6, 7` for the example tree.

```c
void inorder(BTree *root)
{
    if (root == NULL) return;
    inorder(root->left);      // recurse left first
    printf("%i ", root->value); // visit root in the middle
    inorder(root->right);     // then right
}
```

**Pre-order (Root → Left → Right):**
Visits the root before children. Useful for copying a tree or serialising its structure.

```c
void preorder(BTree *root)
{
    if (root == NULL) return;
    printf("%i ", root->value); // visit root first
    preorder(root->left);
    preorder(root->right);
}
```

**Post-order (Left → Right → Root):**
Visits both children before the parent. The correct order for freeing a tree — you must free children before the parent, otherwise you lose the pointers to them.

```c
void free_tree(BTree *root)
{
    if (root == NULL) return;
    free_tree(root->left);    // free left subtree
    free_tree(root->right);   // free right subtree
    free(root);               // free this node last
}
```

All three traversals are O(n) — they visit every node exactly once.

---

## Hash-Based Structures `[HIRE]`

### Hash Table `[HIRE]`

A **hash table** is an array of **buckets** combined with a **hash function** that maps keys to bucket indices. It achieves near-constant-time insert, lookup, and delete by converting the search problem into an array index calculation.

The core idea: instead of searching through n elements to find a key, compute where it *should* be and go directly there.

```
Key: "Mohamed"
Hash function: sum of ASCII values % 26
"M"(77) + "o"(111) + "h"(104) + "a"(97) + "m"(109) + "e"(101) + "d"(100) = 699
699 % 26 = 23

"Mohamed" → bucket 23
```

Insert, lookup, and delete all compute the same hash index — O(1) work regardless of table size.

```c
#define TABLE_SIZE 26

typedef struct Node
{
    char *key;
    int   value;
    struct Node *next;
} Node;

Node *table[TABLE_SIZE];   // array of linked list heads; initialised to NULL

int hash(const char *key)
{
    int sum = 0;
    for (int i = 0; key[i] != '\0'; i++)
    {
        sum += tolower(key[i]);
    }
    return sum % TABLE_SIZE;
}
```

**Why average O(1)?** In the ideal case where the hash function distributes keys perfectly uniformly, each bucket has n/TABLE_SIZE keys. If TABLE_SIZE is proportional to n (a **load factor** near 1), each bucket has O(1) keys on average — so lookup is O(1) on average. Worst case, all keys collide into one bucket, making lookup O(n) — hence "average" O(1).

### Collision Handling `[HIRE]`

A **collision** occurs when two different keys hash to the same bucket index. Collisions are inevitable — by the **birthday paradox**, even with a perfect hash function, once you insert roughly √(TABLE_SIZE) keys, a collision becomes more likely than not.

**Chaining (separate chaining):**

Each bucket holds a linked list. When a collision occurs, the new key is simply prepended to that bucket's list.

```
Bucket 23: ["Mohamed" → "Ali" → "Amira" → NULL]
```

```c
void insert(const char *key, int value)
{
    int index = hash(key);
    Node *new_node = malloc(sizeof(Node));
    new_node->key   = strdup(key);
    new_node->value = value;
    new_node->next  = table[index];   // prepend to bucket's list
    table[index]    = new_node;
}

int lookup(const char *key)
{
    int index = hash(key);
    Node *cursor = table[index];
    while (cursor != NULL)
    {
        if (strcmp(cursor->key, key) == 0)
            return cursor->value;
        cursor = cursor->next;
    }
    return -1;   // not found
}
```

**Open addressing (alternative):**

Instead of a linked list at each bucket, open addressing finds the next empty slot in the array itself when a collision occurs. Variants: linear probing (check next slot), quadratic probing (check slots 1, 4, 9, 16... away), double hashing. Open addressing is cache-friendlier than chaining but more complex to implement correctly. Python's `dict` uses open addressing.

### What Makes a Good Hash Function `[HIRE]`

A hash function maps keys (strings, numbers, any data) to indices. It must be:

- **Deterministic** — the same key always produces the same index
- **Fast** — O(k) where k is the key length; never O(n) on the table size
- **Uniform** — distributes keys evenly across all buckets; minimises collisions
- **Avalanche effect** — small changes to the key produce large changes in the hash; prevents clustering

A bad hash function that just sums ASCII values maps "abc" and "bca" and "cab" to the same index — they are anagrams with the same character sum. A better hash (like **djb2** or **FNV-1a**) multiplies by a prime and XORs at each step to spread keys more uniformly:

```c
// djb2 — a fast, reasonably uniform hash for strings
unsigned long hash_djb2(const char *key)
{
    unsigned long hash = 5381;
    int c;
    while ((c = *key++))
    {
        hash = ((hash << 5) + hash) + c;   // hash * 33 + c
    }
    return hash % TABLE_SIZE;
}
```

Python's `dict` uses SipHash-1-3 (a cryptographic hash function) specifically to resist **hash flooding attacks** — where an attacker deliberately sends keys that all hash to the same bucket, turning O(1) operations into O(n) and DoS-ing the server. Knowing why Python chose a cryptographic hash for its dict is the kind of depth that impresses interviewers.

### Trie `[HIRE]`

A **trie** (from re**trie**val; pronounced "try") is a tree where each **edge** represents one character. A word is spelled out by the path from the root to a node. Each node has up to 26 children (one per letter of the alphabet).

```c
typedef struct TrieNode
{
    struct TrieNode *children[26];   // one slot per letter a-z
    bool is_end_of_word;             // true if a word ends at this node
} TrieNode;
```

Inserting and looking up "cat":

```
root
 └─ c (index 2)
     └─ a (index 0)
         └─ t (index 19, is_end_of_word = true)
```

If "car" is also inserted:

```
root
 └─ c
     └─ a
         ├─ t (is_end_of_word = true)   ← "cat"
         └─ r (is_end_of_word = true)   ← "car"
```

**Lookup:**

```c
bool trie_search(TrieNode *root, const char *word)
{
    TrieNode *current = root;
    for (int i = 0; word[i] != '\0'; i++)
    {
        int index = tolower(word[i]) - 'a';   // 'a'=0, 'b'=1, ..., 'z'=25
        if (current->children[index] == NULL)
            return false;                      // path doesn't exist
        current = current->children[index];
    }
    return current->is_end_of_word;
}
```

**Time complexity:** O(k) where k is the length of the word being looked up — completely independent of how many words are in the trie. Looking up "cat" in a trie with 1 word takes 3 steps. Looking up "cat" in a trie with 1 million words also takes 3 steps.

Compare this to a hash table: average O(k) to compute the hash, then O(1) for the lookup — similar average case, but the trie's worst case is also O(k) while the hash table's worst case is O(n).

**Where tries excel — prefix operations:**

```c
// Does any word in the trie start with "pre"?
// Walk the path for "pre" — if it exists, the answer is yes
bool starts_with(TrieNode *root, const char *prefix)
{
    TrieNode *current = root;
    for (int i = 0; prefix[i] != '\0'; i++)
    {
        int index = tolower(prefix[i]) - 'a';
        if (current->children[index] == NULL)
            return false;
        current = current->children[index];
    }
    return true;   // prefix path exists
}
```

This prefix check is O(p) where p is the prefix length — no hash table can do this efficiently. This is why search autocomplete and spell-checkers use tries: they need to find all words starting with the letters typed so far.

**Memory cost:** a trie can be memory-expensive. Each node allocates 26 pointers (208 bytes on a 64-bit system) even if only 1 or 2 children are used. A **compressed trie** (Patricia trie, radix tree) collapses single-child chains to reduce memory — the data structure behind Linux's routing table and many database indexes.

---

## Choosing the Right Structure `[HIRE]`

The interview question is never "implement a hash table." It is "what data structure would you use for X?" The answer requires knowing the tradeoff profile of each structure:

| Structure | Fast at | Slow at | Use when |
|-----------|---------|---------|----------|
| Array | Index access O(1), iteration | Insert/delete at front O(n) | Random access by position |
| Linked list | Insert/delete at front O(1) | Index access O(n) | Frequent front insertions, unknown size |
| Stack | Push/pop O(1) | Random access | LIFO order — undo, call stack, DFS |
| Queue | Enqueue/dequeue O(1) | Random access | FIFO order — scheduling, BFS |
| BST (balanced) | Search/insert/delete O(log n) | Unbalanced → O(n) | Sorted data, range queries |
| Hash table | Insert/lookup/delete avg O(1) | Worst case O(n), ordered iteration | Key-value lookup, set membership |
| Trie | Lookup O(k), prefix search O(p) | Memory overhead | Strings, autocomplete, spell-check |

A worked example: "design a spell-checker for a 300,000-word dictionary."

- **Array of strings:** load all words, sort them, binary search each query. Insert O(n), lookup O(log n). Viable but slow to build.
- **Hash table:** load all words into a hash table. Insert O(1) average, lookup O(1) average. Fast. Cannot answer "did you mean words starting with X?"
- **Trie:** load all words into a trie. Lookup O(k). Can find all words with a given prefix in O(p + results). Best choice if you also need autocomplete.

CS50's Week 5 problem set asks you to build exactly this — a spell-checker — and the choice of data structure directly determines whether it passes the speed tests.

---

## Key Takeaways

- An **ADT** defines operations and their contracts; the implementation is separate — you can swap linked list for array behind a Stack interface without changing calling code
- **Queue** is FIFO (enqueue at back, dequeue at front); **Stack** is LIFO (push and pop at top); both are O(1) for their core operations
- A **linked list** node holds a value and a `next` pointer; insertion at the head is O(1) but index access is O(n) — the inverse of arrays
- Always save `next` before freeing a node; always use post-order traversal (children before parent) to free a tree
- A **BST** maintains left < parent < right at every node; search, insert, delete are O(log n) on a **balanced** tree but degrade to O(n) if insertion order is sorted
- **In-order** traversal of a BST yields sorted output; **post-order** is the correct order for freeing memory
- A **hash table** maps keys to bucket indices via a hash function; average O(1) for all operations; collisions handled by **chaining** (linked list per bucket) or **open addressing** (probe to next slot)
- A good hash function is deterministic, fast, uniform, and avalanche-prone — Python's `dict` uses SipHash to resist hash flooding attacks
- A **trie** stores strings as paths from root to leaf; lookup is O(k) — independent of dictionary size — and prefix search is O(p); the right choice for autocomplete and spell-checkers
- The choice of data structure determines algorithm complexity more than any other single decision in software engineering