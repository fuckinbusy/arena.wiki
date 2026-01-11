# **Welcome to the arena wiki! Here you will find information about this library.**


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
| Windows (x86/x64)| Fully Supported| ```C VirtualAlloc ```|
| Linux/Unix       | Fully Supported|    ```C mmap ```     |
| macOS            | Fully Supported|    ```C mmap  ```    |

_**Why This Arena?**_

**Compared to Other Solutions:**
| Feature          | This Arena    | Other Arena| ```C malloc``` |
|:----------------:|:-------------:|:----------:|:--------------:|
| Single Header    | Yes           | Usually not|  N/A           |
| Growth Strategies| 4 Types       | 1-2 types  |   N/A          |
| SIMD Alignment   | Full Support  | Rare       | No             |
| Debug Features   | Extensive     | Basic      | Basic          |
| Performance      | Optimized     | Good       | Slow          

_**License & Credits**_

License: MIT - Free for personal and commercial use

Original Author: Alexey Kutepov reximkut@gmail.com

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
    uint8_t* base;           // Start of memory block
    size_t offset;           // Current position
    size_t capacity;         // Total size
    size_t max_capacity;     // Growth limit
    // ... configuration
} Arena;
```
2. Allocation Strategies
* Fixed Size - No growth (embedded systems)
* Linear Growth - Add fixed amount when full
* Exponential Growth - Double when full
* Page-Based - Grow by system pages

3. Alignment Support
* Automatic alignment
* SIMD alignment (SSE, AVX, AVX512)
* Cache-line alignment
* Custom alignment

# Key features

_**PERFORMANCE**_

* O(1) bump-pointer allocation - 70-100x faster than malloc
* Zero per-allocation overhead - No metadata bloat
* Contiguous memory layout - Eliminates fragmentation, improves cache locality
* Bulk deallocation - Free everything with one arena_reset() call

_**GROWTH STRATEGIES**_
* Fixed - No growth (embedded systems)
* Linear - Add fixed amount when full
* Exponential - Double size when full (minimizes reallocations)
* Page-based - Grow by system page size

_**MEMORY ALIGNMENT**_
* Automatic alignment - Guarantees proper alignment
* SIMD support - SSE (16B), AVX (32B), AVX512 (512B)
* Cache-line alignment - 64-byte boundaries
* Custom alignment - Any power-of-two

_**TYPE-SAFE MACROS**_
```C
arena_alloc_struct(arena, Type)        // Single structure
arena_alloc_array(arena, count, Type)  // Array allocation
arena_alloc_struct_zero(arena, Type)   // Zero-initialized
arena_alloc_array_zero(arena, count, Type)
```
_**DEBUG & SAFETY**_
* Memory poisoning - Detect use-after-free bugs
* Error reporting - Clear error codes (OOM, invalid alignment)
* Debug tracking - Monitor allocations, alignment waste
* Bounds checking - Safe memory operations within arena

_**OPTIMIZATION**_
* Platform-specific allocation - VirtualAlloc (Windows), mmap (Unix), malloc (fallback)
* Custom fast memcpy/memset - Optimized implementations
* String utilities - arena_strdup(), arena_strlen_fast()
* SIMD prefetch hints - CPU pipeline optimization

_**SINGLE-HEADER LIBRARY**_
* No dependencies - Just arena.h
* C99 compatible - Works with any compiler
* Drop-in ready - Easy integration
* Cross-platform - Windows, Linux, macOS, embedded

_**CONFIGURATION**_
* Capacity constants - 512B to 8GB predefined sizes
* Growth control - Max capacity, growth factor
* Feature flags - Debug mode, zero-fill, alignment enforcement
* Memory source - Can use pre-allocated buffers

_**USE CASE OPTIMIZED**_
* Game development - Frame-based memory, entity systems
* Parsers/Compilers - AST allocation, temporary memory
* Network servers - Per-connection memory pools
* Real-time systems - Predictable allocation timing

_**FEATURE SUMMARY**_

| Feature     | Benefit |
|:---------:|:-----:|
| Fast Allocation   | O(1), just increment pointer     |
| No Fragmentation  | Contiguous memory blocks         |
| Bulk Free         | One call frees everything        |
| Smart Growth      | 4 strategies for different needs |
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
}' > test.c && gcc test.c -o test && ./test
```
