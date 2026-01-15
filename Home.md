**Welcome to the arena wiki! Here you will find information about this library.**


_**What is Area Allocator?**_

Arena Allocator is a high-performance, single-header C library for memory management that provides fast, predictable, and cache-friendly memory allocation. Unlike traditional malloc()/free(), it allocates memory in large contiguous blocks and frees everything at once, making it perfect for:

• Game engines (frame-based memory)

• Systems programming

• Parsers & compilers (AST allocation)

• Network servers (per-request memory)

• Real-time applications

• Scientific computing

• Embedded systems

_**The Problem It Solves**_

Traditional Allocation Pain Points:
```C
// Traditional approach - SLOW and FRAGMENTED
for (int i = 0; i < 10000; i++) {
    GameObject* obj = malloc(sizeof(GameObject));  // Slow
    // ... use object ...
    free(obj);  // Fragmentation
}
```

Arena Solution:
```C
// Arena approach - FAST and CONTIGUOUS
Arena arena = arena_create(ARENA_CAPACITY_16MB);

for (int i = 0; i < 10000; i++) {
    GameObject* obj = arena_alloc_struct(&arena, GameObject);  // Instant
    // ... use object ...
    // NO individual free needed!
}

arena_reset(&arena);  // Free ALL at once (instant)
arena_destroy(&arena);
```
_**Technical Highlights**_

Performance Characteristics:
``
| Operation     | Time Complexity | Notes                      |
|---------------|-----------------|----------------------------|
| Allocation    | O(1)            | Just bump pointer          |
| Deallocation  | O(1)            | Reset entire arena         |
| Memory Access | Cache-friendly  | Contiguous layout          |
| Fragmentation | Minimal         | No gaps between allocations|

_**Memory Efficiency:**_
```C
Traditional: 64 bytes overhead per allocation
Arena:       0 bytes overhead per allocation
            (only one header for entire arena)
```
_**When to Use Arena Allocator?**_

 Perfect For:
* Temporary objects (frame data, requests)
* Batched allocations (loading levels, scenes)
* Predictable workloads (known max size)
* Performance-critical code (games, real-time)
* Memory-constrained environments (embedded)

 Not Ideal For:
* Long-lived individual objects
* Random allocation/deallocation patterns
* When you need realloc() functionality
* Very dynamic, unpredictable memory usage

_**Platform Support**_

|      Platform    |     Status     |   Allocation Method  |
|:----------------:|:--------------:|:--------------------:|
| Windows (x86/x64)| Fully Supported| ``` VirtualAlloc ```|
| Linux/Unix       | Fully Supported|    ``` mmap ```     |
| macOS            | Fully Supported|    ``` mmap  ```    |

_**Why This Arena?**_

**Compared to Other Solutions:**
| Feature          | This Arena    | Other Arena| ```C malloc``` |
|:----------------:|:-------------:|:----------:|:--------------:|
| Single Header    | Yes           | Usually not|  N/A           |
| Growth Strategies| 3 Types       | 1-2 types  |   N/A          |
| SIMD Alignment   | Full Support  | Rare       | No             |
| Debug Features   | Extensive     | Basic      | Basic          |
| Performance      | Optimized     | Good       | Slow          

# Core Philosophy and Components

 _**Core Philosophy**_

Three Simple Rules:
1. Allocate fast - Just increment a pointer
2. Free instantly - Reset the entire arena
3. Stay predictable - No fragmentation, no surprises
```C
Traditional Heap:                    Arena Memory:
┌─────────────────┐                 ┌─────────────────────────────────┐
│ Block A (32B)   │                 │                                 │
├─────────────────┤                 │ All your allocations together:  │
│ Block B (128B)  │                 │ [Struct1][Array][String]...     │
├─────────────────┤                 │                                 │
│ ... fragmented  │                 │ Contiguous & cache-friendly!    │
└─────────────────┘                 └─────────────────────────────────┘
```

_**Core Components**_
1. Arena Structure
```C
typedef struct Arena {
    ArenaChunk *head_chunk;
    ArenaChunk *last_chunk;
    arena_size_t reserved;
    // ... configuration
} Arena;
```
2. Allocation Strategies
* Fixed Size - No growth (best for embedded systems)
* Realloc - exponential growing via reallocation.
* Chunky - growing singly linked list of chunks.

3. Alignment Support
* Automatic alignment
* SIMD alignment (SSE, AVX, AVX512)
* Cache-line alignment
* Custom alignment

_**TYPE-SAFE MACROS**_
```C
arena_alloc_struct(arena, Type)        // Single structure
arena_alloc_array(arena, count, Type)  // Array allocation
arena_alloc_struct_zero(arena, Type)   // Zero-initialized
arena_alloc_array_zero(arena, count, Type)
```
_**FEATURE SUMMARY**_

| Feature     | Benefit |
|:---------:|:-----:|
| Fast Allocation   | O(1), just increment pointer     |
| No Fragmentation  | Contiguous memory blocks         |
| Bulk Free         | One call frees everything        |
| Smart Growth      | 3 strategies for different needs |
| Perfect Alignment | SIMD and cache optimized         |
| Type Safety       | Macros prevent errors            |
| Debug Support     | Memory poisoning, tracking       |
| Cross-Platform    | One codebase, all platforms      |
| Memory Safe       | Bounds checking, error reporting |
| String Support    | Arena-aware string operations    |
| Configurable      | Extensive options for tuning     |
| Gradual Adoption  | Mix with malloc/free             |
| Performance Tools | Custom fast memory operations    |
| Real-time Ready   | Predictable timing, no GC pauses |

# Get Started Now!

1-Minute Setup:
```C
# Download
curl -O https://raw.githubusercontent.com/yourusername/arena/master/arena.h

# Test
echo '
#define ARENA_IMPLEMENTATION
#include "arena.h"
#include <stdio.h>

int main() {
    Arena a = arena_create(1024);
    printf("Arena ready at %p!\n", a.base);
    return 0;
} 
```

```bash
$ test.c && gcc test.c -o test && ./test
```

# _**License & Credits**_

License: MIT - Free for personal and commercial use

Original Author: Alexey Kutepov reximkut@gmail.com
