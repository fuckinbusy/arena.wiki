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

Maintainers: [List of current maintainers]

Special Thanks: All contributors and users who helped shape this project! 
