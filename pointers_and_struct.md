# Pointers & Structures in C

---

## Table of Contents

1. Preface & Learning Outcomes
2. Prerequisites
3. Why Pointers & Structures Matter (Industry Context)
4. Memory Model: Stack, Heap, Static — addresses & endianness
5. Pointer Fundamentals
    - Declaration, address-of, dereference
    - Pointer arithmetic
    - Pointers & arrays
    - Pointer to pointer
    - Function pointers
    - `const` and pointer correctness
    - Common pitfalls & undefined behavior
6. Dynamic Memory Allocation
    - `malloc`, `calloc`, `realloc`, `free`
    - Patterns: dynamic arrays, resizing
    - Memory errors: leaks, double-free, use-after-free
    - Debugging tips
7. Structures in C
    - Definition, initialization, `typedef`
    - Memory layout & padding
    - Nested structs, arrays in structs
    - Passing structs (by value vs pointer)
    - Deep vs shallow copy
    - Flexible array members, bit-fields
    - `union` vs `struct`
8. Combining Pointers & Structures
    - Struct pointers, `>` operator
    - Dynamic array of structs
    - Linked lists: implementation and operations (complete)
    - Generic containers using `void*`
9. Advanced Patterns & Topics (for strong undergrads)
    - Function pointers in structs (callbacks)
    - container_of pattern and intrusive containers (concept)
    - Memory pool (concept + simple example)
    - `restrict`, aliasing concerns, `volatile`
10. Common Interview/Exam Questions (with solutions)
11. Mini Projects & Assignments
12. Best Practices & Style Guide
13. Tools: Compiler flags, sanitizers, Valgrind, gdb quick commands
14. Further Reading

---

## 1. Preface & Learning Outcomes

This masterclass will make you fluent in the two C techniques that separate casual coders from systems programmers:

- **Pointers** — the language-level mechanism that gives you direct access to memory and enables efficient data structures.
- **Structures** — the primary C abstraction for grouping related data into coherent records.

**By the end of this document you will be able to:**

- Visualize stack and heap memory and reason about addresses.
- Use pointers safely and idiomatically in real programs.
- Use dynamic memory allocation patterns to build resizable containers.
- Design and implement `struct`based data models and linked data structures.
- Debug pointer-related bugs using common tools.

---

## 2. Prerequisites

Students should already be comfortable with:

- Basic C syntax (`if`, `for`, `while`, functions).
- Arrays and strings (C-style char arrays).
- Basic I/O (`printf`, `scanf`).

If any of the above feel shaky — review those briefly before proceeding.

---

## 3. Why Pointers & Structures Matter (Industry Context)

- **Systems programming:** OS kernels, device drivers, and low-level libraries use pointers and structs for performance and direct hardware control.
- **Data structures & algorithms:** Linked lists, trees, graphs are implemented with pointers and node structs.
- **Networking & serialization:** Structs mirror on-wire data layouts; pointers manage buffers.
- **Embedded & performance-critical code:** Pointers avoid copies and enable in-place updates.

Pointers + structs = the foundation of efficient, low-level software.

---

## 4. Memory Model Overview

### Stack vs Heap vs Data Segment

- **Stack:** Automatic storage for local variables and function call frames. Fast allocation/deallocation (LIFO). Addresses typically grow *downwards* on many architectures (implementation detail varies).
- **Heap:** Dynamic memory obtained via `malloc`/`free`. Not automatically reclaimed — programmer responsibility.
- **Data segment:** Global/static variables.

Visual:

```
High addresses
+---------------------------+
|   OS / libc / stack ...   |  <-- stack (grows down on many systems)
+---------------------------+
|        heap region        |  <-- grows up as you malloc
+---------------------------+
|   data & bss (globals)    |
+---------------------------+
|        text (code)        |
Low addresses

```

### Addresses & Pointers

- A pointer holds an **address**, an integer value indicating where an object lives.
- Use `%p` to print addresses in `printf`.

### Endianness (brief)

- **Little-endian**: least significant byte stored at lowest address (x86). Example: 0x12345678 stored as 78 56 34 12.
- **Big-endian**: opposite order.

Understanding endianness helps in low-level byte manipulation and serialization.

---

## 5. Pointer Fundamentals

### 5.1 Declaration, Address-of (`&`), Dereference ()

```c
#include <stdio.h>
int main(void) {
    int x = 42;        // an int stored somewhere in memory
    int *p = &x;       // p is pointer-to-int; stores address of x

    printf("x = %d\n", x);          // 42
    printf("p (address) = %p\n", (void*)p);
    printf("*p (value at p) = %d\n", *p); // 42

    *p = 100;         // write through pointer
    printf("x after *p=100: %d\n", x); // 100
    return 0;
}

```

**Rules:**

- Pointer type encodes the **type of object** at the target address: `int *` points to `int` objects, `char *` to `char`.
- Converting between pointer types requires explicit cast (dangerous if sizes differ).

**Printing addresses:** cast to `void*` when printing with `%p` to avoid warnings: `printf("%p", (void*)p);`.

### 5.2 Pointer Arithmetic

Pointer arithmetic advances by multiples of the pointed-to type size.

```c
int arr[3] = {10, 20, 30};
int *p = arr; // &arr[0]

// prints 10 20 30
for (int i = 0; i < 3; ++i) {
    printf("%d ", *(p + i));
}
printf("\n");

// p+1 points to arr[1]

```

**Important:** pointer arithmetic is only defined within the same array (one-past-the-end permitted for pointer comparisons, but dereferencing one-past is UB).

### 5.3 Pointers & Arrays: similarities and differences

- Array name `arr` in expressions *decays* to pointer to first element (`&arr[0]`).
- `sizeof(arr)` yields total size when `arr` is an actual array (not a pointer).

```c
int a[10];
int *p = a; // same as &a[0]

printf("sizeof a = %zu, sizeof p = %zu\n", sizeof a, sizeof p);

```

This distinguishes functions that accept `int arr[]` (decayed pointer) vs local compile-time arrays.

### 5.4 Pointer to Pointer

```c
int x = 1;
int *p = &x;
int **pp = &p;

printf("x=%d, *p=%d, **pp=%d\n", x, *p, **pp);

```

Useful for functions that modify a pointer (e.g., allocation function that sets the caller's pointer) and for multi-dimensional dynamic arrays.

### 5.5 Function Pointers

Function pointers allow passing behavior (callbacks) at runtime.

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

int operate(int x, int y, int (*op)(int, int)) {
    return op(x, y);
}

int main(void) {
    printf("add: %d\n", operate(3, 4, add)); // 7
    printf("mul: %d\n", operate(3, 4, mul)); // 12
}

```

Function pointers are typed: `int (*)(int,int)` is pointer to function taking two ints returning int.

### 5.6 `const` and Pointer Correctness

Three common patterns:

- `const int *p` — pointer to const int (cannot modify `p`, but `p` can change to point elsewhere).
- `int * const p` — const pointer to int (`p` cannot be changed to point elsewhere, but `p` may be modified).
- `const int * const p` — const pointer to const int.

Examples help:

```c
int a = 10, b = 20;
const int *p1 = &a;  // *p1 = ? (not allowed)
p1 = &b;            // allowed

int *const p2 = &a;  // p2 cannot point elsewhere
*p2 = 30;            // allowed

const int *const p3 = &a; // neither *p3 nor p3 can be changed

```

Always prefer to mark data as `const` when possible — it documents intent and helps the compiler optimize.

### 5.7 Common Pitfalls & Undefined Behavior (UB)

- Dereferencing a NULL pointer: `int *p = NULL; *p = 1;` => UB (usually crash).
- Dereferencing freed memory (use-after-free).
- Pointer arithmetic outside array bounds.
- Returning pointer to local stack variable: returning address of an automatic variable is UB.

```c
int *bad(void) {
    int x = 42;
    return &x; // BAD: x is on stack; memory becomes invalid after return
}

```

**Rule of thumb:** A pointer is valid while the object it points to is alive.

---

## 6. Dynamic Memory Allocation

### 6.1 `malloc`, `calloc`, `realloc`, `free`

- `malloc(size_t n)`: allocate `n` bytes, uninitialized. Returns `void*` (C automatically converts) — check for `NULL`.
- `calloc(size_t nmemb, size_t size)`: allocate and zero-initialize `nmemb * size` bytes.
- `realloc(void *ptr, size_t newsize)`: resize previously allocated block (may move it); returns new pointer or `NULL` on failure (old block remains if `NULL` returned — be careful).
- `free(void *ptr)`: release memory returned by `malloc/calloc/realloc`.

Example: dynamic int array

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    size_t n = 5;
    int *a = malloc(n * sizeof *a);
    if (!a) { perror("malloc"); return 1; }

    for (size_t i = 0; i < n; ++i) a[i] = (int)i * 10;

    // grow
    size_t new_n = 10;
    int *tmp = realloc(a, new_n * sizeof *a);
    if (!tmp) {
        // realloc failed; a still valid
        free(a);
        perror("realloc");
        return 1;
    }
    a = tmp;

    for (size_t i = n; i < new_n; ++i) a[i] = (int)i * 10;

    for (size_t i = 0; i < new_n; ++i) printf("%d ", a[i]);
    printf("\n");

    free(a);
    return 0;
}

```

**Best practices:**

- Check `malloc`/`calloc` return value.
- Use `sizeof *ptr` pattern when allocating: `ptr = malloc(n * sizeof *ptr);` — avoids duplication of type and errors on type changes.
- After `free(ptr)`, consider `ptr = NULL;` to prevent accidental reuse.

### 6.2 Common Memory Errors

- **Memory leak:** forgetting to `free` allocated memory — accumulates over time.
- **Double-free:** calling `free` twice on same pointer — undefined.
- **Use-after-free:** dereferencing pointer after free — undefined.

**Debugging:** Tools like Valgrind and AddressSanitizer (`-fsanitize=address`) help detect these.

### 6.3 Example: Simple Dynamic Vector (C-style)

```c
// dynarray.c - a minimal growable array for ints
#include <stdio.h>
#include <stdlib.h>

struct IntVec {
    int *data;
    size_t size;
    size_t cap;
};

void vec_init(struct IntVec *v) {
    v->data = NULL; v->size = 0; v->cap = 0;
}

int vec_push(struct IntVec *v, int x) {
    if (v->size >= v->cap) {
        size_t newcap = v->cap ? v->cap * 2 : 4;
        int *tmp = realloc(v->data, newcap * sizeof *tmp);
        if (!tmp) return 0; // allocation failed
        v->data = tmp; v->cap = newcap;
    }
    v->data[v->size++] = x;
    return 1;
}

void vec_free(struct IntVec *v) {
    free(v->data);
    v->data = NULL; v->size = v->cap = 0;
}

int main(void) {
    struct IntVec v;
    vec_init(&v);
    for (int i = 0; i < 20; ++i) vec_push(&v, i * 3);
    for (size_t i = 0; i < v.size; ++i) printf("%d ", v.data[i]);
    printf("\n");
    vec_free(&v);
}

```

This pattern is the basis for higher-level containers. Note robust production code would include error reporting and possibly shrink-to-fit.

---

## 7. Structures in C

### 7.1 Defining & Initializing

```c
struct Point {
    int x;
    int y;
};

struct Point p = { .x = 3, .y = 4 };
// designated initializers (C99)

printf("(%d,%d)\n", p.x, p.y);

```

Use `typedef` to simplify usage:

```c
typedef struct Point Point;
// or: typedef struct { int x, y; } Point;

```

### 7.2 Memory Layout & Padding

Structs may contain padding bytes to satisfy alignment constraints. Example:

```c
struct S1 { char c; int x; };
struct S2 { int x; char c; };

```

`sizeof(S1)` may be larger than `sizeof(char)+sizeof(int)` due to padding after `c`.

Use `offsetof` from `<stddef.h>` to inspect member offsets.

### 7.3 Nested Structs, Arrays Inside Structs

```c
struct Person {
    char name[64];
    int age;
    float scores[5];
    struct Point pos;
};

```

### 7.4 Passing Structs: By Value vs By Pointer

- Passing by value copies the entire struct onto the stack (cheap for small structs, expensive for large ones).
- Passing pointer avoids copy but requires lifetime management.

```c
void print_person(const struct Person *p) {
    printf("%s %d\n", p->name, p->age);
}

```

Use `const` on pointer parameters when function should not modify the struct.

### 7.5 Copying Structs: Shallow vs Deep

- Shallow copy (default assignment) copies member-by-member. If struct contains pointers, the pointed-to objects are not copied — both structs point to same memory.
- Deep copy duplicates pointed-to data.

Example shallow-copy pitfall:

```c
struct Node { char *s; } a, b;
char *buf = malloc(100);
strcpy(buf, "hello");
a.s = buf;
b = a; // b.s points to same buf
free(buf);
// now a.s and b.s are dangling

```

To deep copy, allocate new memory and copy contents.

### 7.6 Flexible Array Members (C99)

```c
struct Flex {
    size_t n;
    int data[]; // flexible array member
};

size_t n = 10;
struct Flex *f = malloc(sizeof *f + n * sizeof(int));
f->n = n;
// now use f->data[0..n-1]

```

Flexible arrays allow variable-sized tail arrays inside heap-allocated structs.

### 7.7 Bit-fields

```c
struct Flags {
    unsigned int a:1;
    unsigned int b:3;
    unsigned int c:4;
};

```

Useful for compact storage (e.g., protocol headers), but beware of portability and ordering issues.

### 7.8 `union` vs `struct`

- `struct`: each member has its own storage, total size >= sum of members (with padding).
- `union`: all members share same storage; size >= max(member sizes).

Unions useful for type punning (reinterpretation) and low-level parsing. Modern code prefers `memcpy` for strict-aliasing safety when type-punning.

---

## 8. Combining Pointers & Structures

### 8.1 Pointer to Struct & Arrow Operator

```c
struct Person p = { .name = "Rishi", .age = 20 };
struct Person *pp = &p;

printf("%s %d\n", pp->name, pp->age); // arrow is shorthand for (*pp).member

```

### 8.2 Dynamic Allocation: Array of Structs

```c
struct Person *people = malloc(n * sizeof *people);
if (!people) { perror("malloc"); exit(1); }

for (size_t i = 0; i < n; ++i) {
    // initialize people[i]
}

free(people);

```

### 8.3 Linked List — Complete Example

A canonical demonstration that combines both pointers and structs. This is production-level (safe allocation checks, clear API).

```c
// linked_list.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Node {
    int value;
    struct Node *next;
};

struct Node *node_new(int v) {
    struct Node *n = malloc(sizeof *n);
    if (!n) { perror("malloc"); return NULL; }
    n->value = v;
    n->next = NULL;
    return n;
}

void push_front(struct Node **head, int v) {
    struct Node *n = node_new(v);
    if (!n) return; // allocation failed
    n->next = *head;
    *head = n;
}

void pop_front(struct Node **head) {
    if (!*head) return;
    struct Node *tmp = *head;
    *head = (*head)->next;
    free(tmp);
}

struct Node *find(struct Node *head, int v) {
    while (head) {
        if (head->value == v) return head;
        head = head->next;
    }
    return NULL;
}

void free_list(struct Node *head) {
    while (head) {
        struct Node *tmp = head;
        head = head->next;
        free(tmp);
    }
}

void print_list(struct Node *head) {
    while (head) {
        printf("%d -> ", head->value);
        head = head->next;
    }
    printf("NULL\n");
}

int main(void) {
    struct Node *list = NULL;
    for (int i = 0; i < 10; ++i) push_front(&list, i);
    print_list(list);
    struct Node *f = find(list, 5);
    if (f) printf("found %d\n", f->value);
    pop_front(&list);
    print_list(list);
    free_list(list);
    return 0;
}

```

**Notes:**

- `push_front` takes `struct Node **head` so it can modify caller's head pointer.
- `node_new` checks allocation and returns `NULL` on failure.

### 8.4 Generic Containers using `void*`

Structures can hold `void*` payloads to hold arbitrary data; remember to document ownership (who frees) and provide callback to free payloads.

```c
struct GNode { void *data; struct GNode *next; };

```

Use carefully: void* loses type safety and requires casts.

---

## 9. Advanced Patterns & Topics

### 9.1 Function Pointers in Structs (Callbacks / Vtables)

```c
struct Shape {
    void (*draw)(struct Shape *self);
};

void circle_draw(struct Shape *s) { printf("draw circle\n"); }

int main() {
    struct Shape circle = { .draw = circle_draw };
    circle.draw(&circle);
}

```

This is how polymorphism is done in C (manually), and how vtables in C++/OO can be emulated.

### 9.2 container_of and intrusive containers (concept)

Linux kernel uses the `container_of` macro to get parent struct from pointer to member — powerful but advanced. The concept: when a struct embeds a `list_head`, given the `list_head*`, you compute the struct's address by offset arithmetic.

### 9.3 Memory pool (simple allocator concept)

For performance, pre-allocate a large block and carve out fixed-size nodes. Useful in games, embedded systems.

Basic idea:

- allocate `N * node_size` once
- maintain free-list of nodes
- `alloc_node` pops a node from free-list, `free_node` pushes back

This reduces fragmentation and speeds allocation.

### 9.4 `restrict`, aliasing, `volatile`

- `restrict` (C99): tells compiler that for lifetime of pointer, accesses through it are the only means to access the object — allows optimizations.
- Aliasing rules: strict-aliasing can cause surprising behavior when type-punning; prefer `memcpy` for reinterpreting object bytes.
- `volatile`: tells compiler variable can change unexpectedly (used for memory-mapped I/O). Avoid using `volatile` to fix concurrency issues.

---

## 10. Common Interview/Exam Questions

**Q1:** What is the output?

```c
#include <stdio.h>
int main() {
    int a[] = {1,2,3};
    int *p = a + 1;
    printf("%d %d %d\n", *p, p[1], *(--p));
}

```

**Answer:**

- `p` → `2`
- `p[1]` → `3`
- `(--p)` → decrements p to point to a[0], then dereferences → `1`
    
    So output `2 3 1`.
    

**Q2:** Swap two integers without using a temporary variable using pointers.

```c
void swap(int *a, int *b) {
    if (a == b) return; // same address
    *a = *a + *b;
    *b = *a - *b;
    *a = *a - *b;
}

```

But caution: this can overflow; better to use XOR swap for integers or use temporary variable in practice.

**Q3:** Why is returning address of local variable wrong?

- Because local variable lives on stack and is deallocated on function return; pointer becomes dangling.

**Q4:** Implement `strdup` (duplicate a string) manually using `malloc`.

```c
char *strdup_local(const char *s) {
    size_t n = strlen(s) + 1;
    char *p = malloc(n);
    if (!p) return NULL;
    memcpy(p, s, n);
    return p;
}

```

---

## 11. Mini Projects & Assignments

1. **Linked List extended**: implement insert-after, delete-by-value, reverse list (iterative & recursive), detect cycle (Floyd’s algorithm).
2. **Student DB**: use `struct Student` and dynamic array / linked list to store records. Implement add, delete, search, save to file, load from file.
3. **Dynamic Vector**: implement generic dynamic array using `void*` and element-size parameter.
4. **Memory Pool**: implement fixed-size allocator for Node objects and measure performance vs `malloc`/`free`.

Each project should include tests and memory checks via AddressSanitizer.

---

## 12. Best Practices & Style Guide

- Always check `malloc`/`realloc` return values.
- Prefer `sizeof *p` in allocations to avoid type duplication: `p = malloc(n * sizeof *p);`
- Use `const` to express immutability of parameters.
- Free what you malloc; set pointer to `NULL` after free when appropriate.
- Avoid naked `void*` unless you need generic containers; keep ownership discipline.
- Use `static` for file-local helpers.
- Compile with warnings: `Wall -Wextra -Wconversion -Wshadow` and treat warnings as errors in CI.
- Use sanitizers: AddressSanitizer (`fsanitize=address`), UndefinedBehaviorSanitizer (`fsanitize=undefined`) during development.

---

## 13. Tools: Compiler Flags & Quick Debugging

**Compile with warnings & sanitizers:**

```
cc -std=c11 -Wall -Wextra -O0 -g file.c -o file
cc -std=c11 -Wall -Wextra -O0 -g file.c -fsanitize=address,undefined -o file

```

**Valgrind (memory checks):**

```
valgrind --leak-check=full ./file

```

**gdb quick commands:**

```
gdb ./file
run [args]
break main
next      # step over
step      # step into
print var
backtrace

```

---

## 14. Further Reading

- *The C Programming Language* — Kernighan & Ritchie (classic)
- *C: A Reference Manual* — Harbison & Steele
- Linux kernel linked list and container_of patterns (advanced reading)
- Compiler documentation for `fsanitize` flags and Valgrind docs

---

## Exercises (consolidated)

1. Pointer Basics
    - Print addresses of multiple local variables and reason about stack layout.
    - Given `int a[5]`, write a function `void reverse(int *a, size_t n)` that reverses the array using pointer arithmetic only.
2. Dynamic Memory
    - Implement a string-builder type that concatenates strings efficiently using `realloc`.
3. Structures
    - Implement `struct Person` and write functions to clone (deep copy) and free it.
4. Linked List
    - Implement `reverse_list`, `find_middle`, `has_cycle` and provide tests.
5. Debugging
    - Write a program with a deliberate use-after-free bug; run with AddressSanitizer and interpret the output.

---

### Appendix: Quick Reference Snippets

**Print pointer/address:**

```c
int x = 5; int *p = &x;
printf("address: %p, value: %d\n", (void*)p, *p);

```

**Allocation pattern:**

```c
T *p = malloc(n * sizeof *p);
if (!p) { /* handle error */ }

```

**Freeing pattern:**

```c
free(p);
p = NULL;

```

**Struct pointer access:**

```c
s->member; // shorthand for (*s).member

```

---
