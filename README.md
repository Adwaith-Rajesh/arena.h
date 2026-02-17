# arena.h Documentation

Detailed usage guide for the arena.h allocator.

## SOURCE: [https://git.adwaith.dev/Adwaith-Rajesh/arena.h](https://git.adwaith.dev/Adwaith-Rajesh/arena.h)

## Table of Contents

- [Overview](#overview)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Statistics](#statistics)
- [Backend Options](#backend-options)
- [Examples](#examples)

## Overview

arena.h is a simple arena allocator designed for specific needs. It provides basic memory allocation functionality without features that aren't currently needed (like reset functions or individual free operations).

**Note:** Some design choices may seem questionable. For example, setting the backend to mmap/malloc only changes the backend used to allocate the region; the metadata (i.e., `_Chunk`) is always allocated using malloc.

## Configuration

### Required Definitions

Before including `arena.h`, you must define:

```c
#define ARENA_IMPLEMENTATION
```

This enables the implementation code.

### Optional Configuration

#### Enable Statistics

To enable statistics tracking:

```c
#define ARENA_ENABLE_STATS 1
```

When enabled, the `Arena` structure will include statistics fields. You can disable stats by not defining `ARENA_ENABLE_STATS` (or setting it to `ARENA_NOSTATS`).

#### Backend Selection

Choose the allocation backend:

```c
#define ARENA_BACKEND ARENA_BACKEND_MMAP  // or ARENA_BACKEND_MALLOC
```

- `ARENA_BACKEND_MMAP` (default): Uses `mmap` for allocating regions
- `ARENA_BACKEND_MALLOC`: Uses `malloc` for allocating regions

**Note:** This only affects the backend used to allocate the region. The metadata (`_Chunk`) is always allocated using `malloc`.

#### Chunk Size

Customize the default chunk size:

```c
#define DEFAULT_CHUNK_SIZE (8 * 1024)  // Default is 8KB
```

#### Alignment

Customize the default alignment:

```c
#define DEFAULT_ALIGNMENT (2 * sizeof(void *))  // Default is 2 * sizeof(void *)
```

## API Reference

### `Arena arena_init()`

Creates and initializes a new arena.

**Returns:** An initialized `Arena` structure with `head` and `tail` set to `NULL`.

**Example:**
```c
Arena a = arena_init();
```

---

### `void *arena_alloc(Arena *arena, size_t size)`

Allocates memory from the arena with default alignment.

**Parameters:**
- `arena`: Pointer to the arena
- `size`: Number of bytes to allocate

**Returns:** Pointer to the allocated memory, or `NULL` if allocation fails or `size` is 0.

**Notes:**
- Uses `DEFAULT_ALIGNMENT` for alignment
- If the requested size is larger than `DEFAULT_CHUNK_SIZE`, returns `NULL`
- Automatically creates new chunks when the current chunk is full
- This is a macro that calls `arena_alloc_aligned()` with `DEFAULT_ALIGNMENT`

**Example:**
```c
char *msg = arena_alloc(&a, 16);
```

---

### `void *arena_alloc_aligned(Arena *arena, size_t size, size_t alignment)`

Allocates memory from the arena with a specific alignment.

**Parameters:**
- `arena`: Pointer to the arena
- `size`: Number of bytes to allocate
- `alignment`: Alignment requirement (must be a power of two)

**Returns:** Pointer to the allocated memory, or `NULL` if allocation fails, `size` is 0, or alignment is not a power of two.

**Notes:**
- If the requested size is larger than `DEFAULT_CHUNK_SIZE`, returns `NULL`
- Automatically creates new chunks when the current chunk is full
- Alignment must be a power of two

**Example:**
```c
void *ptr = arena_alloc_aligned(&a, 64, 16);
```

---

### `void *arena_realloc(Arena *arena, void *ptr, size_t old_size, size_t new_size)`

Reallocates memory previously allocated from the arena.

**Parameters:**
- `arena`: Pointer to the arena
- `ptr`: Pointer to the previously allocated memory (can be `NULL`)
- `old_size`: Size of the previously allocated memory
- `new_size`: New size requested

**Returns:** Pointer to the reallocated memory, or `NULL` if `new_size` is 0.

**Behavior:**
- If `ptr` is `NULL`, behaves like `arena_alloc(arena, new_size)`
- If `new_size` is 0, returns `NULL`
- If `ptr` is the last allocation in the current chunk and the new size fits in the chunk, extends the allocation in-place
- Otherwise, allocates new memory and copies the old data (up to `old_size` or `new_size`, whichever is smaller)

**Example:**
```c
msg = arena_realloc(&a, msg, 16, 64);
```

---

### `void arena_destroy(Arena *arena)`

Destroys the arena and frees all associated memory.

**Parameters:**
- `arena`: Pointer to the arena to destroy

**Notes:**
- Frees all chunks and their associated memory
- Uses `free()` for malloc backend or `munmap()` for mmap backend
- Also frees the chunk metadata structures

**Example:**
```c
arena_destroy(&a);
```

## Statistics

When `ARENA_ENABLE_STATS` is set to `ARENA_STATS` (or `1`), the `Arena` structure includes the following statistics fields:

### `size_t n_mallocs`

Number of allocations made using the `malloc` backend. Only incremented when `ARENA_BACKEND` is set to `ARENA_BACKEND_MALLOC`.

### `size_t n_mmaps`

Number of allocations made using the `mmap` backend. Only incremented when `ARENA_BACKEND` is set to `ARENA_BACKEND_MMAP`.

### `size_t n_chunks`

Total number of chunks created for the arena.

### `size_t total_size`

Total size of all allocated regions (in bytes). This does not include the space allocated to store chunk metadata.

### `size_t total_committed`

Total size of memory actually committed/used from the chunks (in bytes). This represents the actual memory used by your allocations.

**Note:** The statistics are for the allocated regions only and do not include the space allocated to store the chunk metadata.

**Example:**
```c
printf("n_mallocs: %ld\n", a.n_mallocs);
printf("n_mmaps: %ld\n", a.n_mmaps);
printf("n_chunks: %ld\n", a.n_chunks);
printf("total_size: %ld\n", a.total_size);
printf("total_committed: %ld\n", a.total_committed);
```

## Backend Options

### MMAP Backend (Default)

Uses `mmap` with `MAP_PRIVATE | MAP_ANONYMOUS` flags to allocate memory regions. This is the default backend.

**Advantages:**
- Can be more efficient for large allocations
- Memory is returned to the OS when unmapped

**Requirements:**
- Requires `<sys/mman.h>` header

### MALLOC Backend

Uses standard `malloc` to allocate memory regions.

**Advantages:**
- More portable
- Simpler implementation

**Note:** Regardless of backend choice, chunk metadata (`_Chunk` structures) are always allocated using `malloc`.

## Examples

### Basic Usage

```c
#define ARENA_ENABLE_STATS 1
#define ARENA_IMPLEMENTATION
#include "arena.h"

#include <stdio.h>
#include <string.h>

int main(void) {
    Arena a = arena_init();

    // Basic allocation
    char *msg = arena_alloc(&a, 16);
    strcpy(msg, "Hello");

    // Reallocate
    msg = arena_realloc(&a, msg, 16, 64);
    strcat(msg, ", Arena!");

    // Another normal allocation
    char *suffix = arena_alloc(&a, 16);
    strcpy(suffix, " OK");

    strcat(msg, suffix);

    printf("Message: %s\n", msg);

    // Show arena stats
    printf("\n--- Arena stats ---\n");
    printf("n_mallocs: %ld\n", a.n_mallocs);
    printf("n_mmaps: %ld\n", a.n_mmaps);
    printf("n_chunks: %ld\n", a.n_chunks);
    printf("total_size: %ld\n", a.total_size);
    printf("total_committed: %ld\n", a.total_committed);

    // Destroy arena
    arena_destroy(&a);

    return 0;
}
```

### Using Custom Alignment

```c
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main(void) {
    Arena a = arena_init();

    // Allocate with custom alignment (e.g., 16-byte alignment)
    void *aligned_ptr = arena_alloc_aligned(&a, 64, 16);

    // Use aligned_ptr...

    arena_destroy(&a);
    return 0;
}
```

### Using Malloc Backend

```c
#define ARENA_BACKEND ARENA_BACKEND_MALLOC
#define ARENA_ENABLE_STATS 1
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main(void) {
    Arena a = arena_init();

    // Allocations will use malloc backend
    void *ptr = arena_alloc(&a, 100);

    // Check malloc stats
    printf("Mallocs: %ld\n", a.n_mallocs);

    arena_destroy(&a);
    return 0;
}
```

## Limitations

- **No reset function:** Currently not implemented. Will be added when needed.
- **No individual free:** Individual memory blocks cannot be freed. All memory is freed when the arena is destroyed.
- **Size limit:** Allocations larger than `DEFAULT_CHUNK_SIZE` will fail and return `NULL`.
- **Metadata allocation:** Chunk metadata is always allocated using `malloc`, regardless of the backend setting.
