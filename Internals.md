# How it works

__**Architecture**__

__Core Data Structures__
```c
typedef struct ArenaChunk {
    struct ArenaChunk  *next;
    arena_size_t       capacity;
    arena_size_t       offset;
    uint8_t            base[];
} ArenaChunk;

typedef struct Arena {
    arena_size_t        reserved;        // Total memory reserved across all chunks
    arena_size_t        max_capacity;    // Maximum allowed capacity
    arena_size_t        growth_factor;   // Growth multiplier
    ArenaGrowthContract growth_contract; // How arena grows
    ArenaFlag           flags;           // Behavioral flags
    ArenaError          error;           // Last error state
    uint32_t            alloc_type;      // Allocation strategy
    arena_size_t        epoch;           // Reset counter
    
    ArenaChunk          *head_chunk;     // First chunk in chain
    ArenaChunk          *last_chunk;     // Current chunk for allocations
    ArenaDebugInfo      debug;           // Debug statistics
} Arena;
```
---

__**Memory Layout**__

__Chunk Organization__

```
┌─────────────────────────────────────────────┐
│           ArenaChunk Metadata               │
├─────────────────────────────────────────────┤
│  next*     │ capacity   │ offset    │       │
│  8 bytes   │ 8 bytes    │ 8 bytes   │       │
├─────────────────────────────────────────────┤
│              base[] - User Memory           │
│                                             │
│  ┌─────┬─────┬─────┬─────────────────────┐  │
│  │ A1  │ Pad │ A2  │     Free Space      │  │
│  └─────┴─────┴─────┴─────────────────────┘  │
│  ↑     ↑     ↑                              │
│  │     │     └─ Aligned allocation          │
│  │     └─────── Alignment padding           │
│  └───────────── Raw allocation address      │
│                                             │
│  offset → points to end of last allocation  │
└─────────────────────────────────────────────┘
```

__Multi-Chunk Arena (Chunky Growth)__
```
┌─────┐    ┌─────┐    ┌─────┐
│Chunk│───→│Chunk│───→│Chunk│
│ #1  │    │ #2  │    │ #3  │
└─────┘    └─────┘    └─────┘
  ↓          ↓          ↓
[Memory]   [Memory]   [Memory]
```
---

__**Performance Optimizations**__

__1. Fast Path Allocation__
- Single pointer bump (`chunk->offset += size`)
- No free lists or search algorithms
- O(1) allocation time

__2. Memory Prefetching__
```c
// GCC/Clang built-in prefetch
_ARENA_PREFETCH(addr) // = __builtin_prefetch((addr))
```

__3. Zero-Cost Resets__
- Reset = set `offset = 0` on all chunks
- No memory deallocation
- O(1) reset time for single-chunk arenas
- O(n) for multi-chunk (n = number of chunks)

__4. Custom Memory Operations__
- Optimized `arena_memcpy` with 8-byte word copying
- Optimized `arena_memset` with word-sized patterns
- Fast string length calculation with word-based zero detection

---

__**Error Handling**__

**Error States**

- `ARENA_ERROR_NONE`: No error
- `ARENA_ERROR_OOM`: Out of memory
- `ARENA_ERROR_INVALID_ALIGNMENT`: Non-power-of-2 alignment

**Error Propagation**

- Errors stored in `arena->error`
- Functions return `NULL` or `false` on error
- Error state persists until next successful operation

---

__**Memory Safety Features**__

__1. Poisoning__
```c
#define _ARENA_POISON_ALLOC 0xCD  // Clean memory
#define _ARENA_POISON_RESET 0xDD  // Dead/reset memory
```

__2. Bounds Checking__

- All size calculations use safe arithmetic (`_arena_sadd`, `_arena_smul`)
- 32-bit system compatibility with overflow detection
- Maximum capacity enforcement

__3. Invariant Preservation__

- `chunk->offset ≤ chunk->capacity`
- `arena->reserved = Σ(chunk->capacity)`
- Pointer validity tracking through epochs

---

__**Epoch System**__

__Purpose__
Track arena resets to detect stale pointers:

```c
typedef struct ArenaMemory {
    ArenaChunk   *chunk;
    void         *data;
    size_t       alignment;
    arena_size_t offset;
    arena_size_t size;
    arena_size_t epoch;  // Arena epoch when allocated
} ArenaMemory;
```

__Validation__
```c
// arena_memory_resolve checks:
if (memory->epoch != arena->epoch) return NULL; // Stale pointer
```
---

__**Debug Features**__

__Statistics Tracking__

```c
typedef struct ArenaDebugInfo {
    uint8_t      *end;              // End of last allocation
    arena_size_t bytes_lost;        // Total alignment padding
    size_t       total_allocations; // Allocation count
} ArenaDebugInfo;
```

__Logging System__
```c
#ifdef ARENA_LOGGING
    #define ARENA_LOG(fmt, ...) printf("[+] "fmt"\n", ##__VA_ARGS__)
#else
    #define ARENA_LOG(...)
#endif
```
---

__**Thread Safety**__

__Current Status__
- **Not thread-safe** by default
- Multiple threads must synchronize access
- Designed for single-threaded or thread-local use

__Safe Patterns__
1. One arena per thread
2. External mutex for shared arenas
3. Arena pools with thread-safe acquisition

---

__**Platform Abstraction**__

__Detection__
```c
// Platform detection at compile time
#if defined(_WIN32)
    #define ARENA_PLATFORM _ARENA_PLATFORM_WIN32
#elif defined(__unix__)
    #define ARENA_PLATFORM _ARENA_PLATFORM_UNIX
// ...
```

__Memory Management__
```c
// Unified interface
static inline void *_arena_alloc_chunk(size_t capacity, uint32_t alloc_type)
{
#if ARENA_PLATFORM == _ARENA_PLATFORM_UNIX
    return mmap(/* ... */);
#elif ARENA_PLATFORM == _ARENA_PLATFORM_WIN32
    return VirtualAlloc(/* ... */);
#else
    return malloc(/* ... */);
#endif
}
```
---

__**Performance Characteristics**__

__Time Complexity__
- **Allocation**: O(1) (amortized with growth)
- **Reset**: O(1) for single-chunk, O(n) for multi-chunk
- **Destruction**: O(n) where n = number of chunks

__Cache Efficiency__
- Linear allocation pattern → good spatial locality
- Optional cache-line alignment → reduced false sharing
- Prefetch hints → reduced cache misses

---

__**Use Case Examples**__

__1. Frame-Based Allocation (Games)__
```c
// Each frame
arena_reset(&frame_arena);
// Allocate temporary objects...
// Next frame: reset and reuse
```

__2. Parser/Compiler Intermediate Storage__
```c
// Parse phase
ArenaMark mark = arena_mark(&parse_arena);
ASTNode *node = parse_expression();
// On error:
arena_restore(&parse_arena, mark, false);
```
__3. Batch Processing__
```c
// Process batch
for (int i = 0; i < batch_size; i++) {
    BatchItem *item = arena_alloc_struct(&batch_arena, BatchItem);
    // Process item...
}
// Done with batch
arena_reset(&batch_arena);
```
---

__**Limitations**__

1. **No Individual Deallocation**: Only bulk reset/destroy
2. **Fixed Growth Patterns**: Cannot shrink memory
3. **Pointer Invalidation**: Resets invalidate all previous pointers
4. **Memory Overcommit**: Chunky growth may waste space in last chunk
5. **Platform Dependencies**: Some features require specific OS support

__**Future Extensions**__

Potential enhancements (not currently implemented):
1. Sub-arena support (nested arenas)
2. Memory defragmentation for realloc strategy
3. Allocation statistics and profiling
4. Guard pages for overflow detection
5. Custom alignment strategies
6. Memory pooling for small objects

---

# Growth algorithms

 __Overview__

The arena allocator supports three distinct growth strategies, each optimized for different use cases. Understanding these algorithms is crucial for selecting the right strategy for your application.

__**Growth Strategy Comparison**__

| Strategy | Growth Pattern | Pointer Stability | Memory Overhead | Best For |
|----------|---------------|-------------------|-----------------|----------|
| **Fixed** | No growth | Always stable | None | Known maximum size |
| **Realloc** | Geometric (2x,4x,8x) | Invalid on growth | Moderate | Dynamic arrays |
| **Chunky** | Linear (fixed chunks) | Always stable | Per-chunk overhead | Linked structures |

__**1. Fixed Growth (No Growth)**__
__Algorithm__
```c
ARENA_GROWTH_CONTRACT_FIXED
```
- Single chunk with fixed capacity
- Allocation fails if insufficient space
- Simplest and fastest strategy


__**2. Realloc-Based Growth**__

 __Algorithm__
```c
ARENA_GROWTH_CONTRACT_REALLOC
```
- Single chunk that grows geometrically
- Growth factors: 2×, 4×, or 8×
- Uses platform-specific reallocation
- **Warning**: Existing pointers become invalid after growth!


__Pointer Invalidation__
```c
// Before growth:          After growth:
// ┌─────────────┐         ┌─────────────┐
// │ Old Memory  │──copy→  │ New Memory  │
// │ 0x1000      │         │ 0x2000      │
// │ [A][B][C]   │         │ [A][B][C]   │
// └─────────────┘         └─────────────┘
// Pointers to A,B,C:      Pointers to A,B,C:
// 0x1000, 0x1008, 0x1010  INVALID! Still point to 0x1000
```

__**3. Chunky Growth**__

__Algorithm__
```c
ARENA_GROWTH_CONTRACT_CHUNKY
```
- Chain of fixed-size chunks
- New chunk allocated when current is full
- All existing pointers remain valid
- Each chunk independent

---

__**Memory Waste Analysis**__

__Sources of Waste__

1. **Alignment Padding**: Per allocation
   ```c
   // Example: 12 bytes with 16-byte alignment
   // Waste: 4 bytes padding
   ```

2. **Chunky Growth Waste**: Per chunk
   ```c
   // If chunk size = 64KB, but only use 1KB
   // Waste: 63KB until chunk fills
   ```

3. **Realloc Growth Waste**: During expansion
   ```c
   // Growing from 4KB to 8KB, using only 4.1KB
   // Waste: 3.9KB until filled
   ```

 __Optimization Strategies__

```c
// 1. Choose appropriate alignment
void *p1 = arena_alloc_raw(&arena, sizeof(Node), alignof(Node));

// 2. Batch similar allocations
for (int i = 0; i < 100; i++) {
    nodes[i] = arena_alloc_raw(&arena, sizeof(Node), alignof(Node));
}

// 3. Use appropriate chunk size
// Small objects: 4KB-16KB chunks
// Large objects: 64KB-256KB chunks
```
---

__**Performance Characteristics**__

__Time Complexity__
| Operation | Fixed | Realloc | Chunky |
|-----------|-------|---------|--------|
| Allocation | O(1) | O(1) amortized | O(1) |
| Growth | N/A | O(n) copy | O(1) allocation |
| Reset | O(1) | O(1) | O(k) where k = chunks |

__Memory Access Patterns__
- **Fixed**: Excellent locality (single contiguous block)
- **Realloc**: Good locality, but copies break cache
- **Chunky**: Moderate locality (jumps between chunks)

---

__**Growth Factor Selection Guide**__

__Small Allocations (< 1KB)__
```c
// Realloc strategy with 2× growth
ArenaConfig config = {
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,
    .capacity = ARENA_CAPACITY_4KB
};

// OR Chunky with small chunks
ArenaConfig config = {
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4KB
};
```

__Medium Allocations (1KB - 64KB)__
```c
// Chunky with medium chunks
ArenaConfig config = {
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_64KB
};

// OR Realloc with 4× growth
ArenaConfig config = {
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_4X,
    .capacity = ARENA_CAPACITY_64KB
};
```

__Large Allocations (> 64KB)__
```c
// Fixed or chunky with large chunks
ArenaConfig config = {
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_256KB,
    .max_capacity = ARENA_CAPACITY_4MB
};
```


__Debug Logging__
```c
// Enable to see growth decisions
#define ARENA_LOGGING 1
#include "arena.h"

// Output:
// [+] New chunk added at: 0x7f8a5c000000
// [+]     Capacity:          65536
// [+]     Growth factor:     65536
// [+]     Required capacity: 50000
```
---

__**Best Practices**__

__1. Estimate Maximum Size__
```c
// If you know maximum size, use fixed arena
size_t max_memory_needed = estimate_max_usage();
Arena arena = arena_create(max_memory_needed);
```

 __2. Preserve Pointer Validity__
```c
// Use ArenaMemory wrapper for realloc strategy
ArenaMemory mem = arena_alloc(&arena, sizeof(Data), alignof(Data));
Data *data = arena_memory_resolve(&arena, &mem); // Always valid
```

__3. Monitor Memory Usage__
```c
// Track reserved vs used
float utilization = (float)arena->last_chunk->offset / arena->reserved;
if (utilization < 0.5) {
    // Consider smaller chunks or realloc strategy
}
```

__4. Choose Based on Lifetime__
```c
// Short-lived: Realloc (fast reset)
// Long-lived: Chunky (pointer stability)
// One-shot: Fixed (simplest)
```
---

__**Growth Algorithm Selection Matrix**__

| Application Type | Recommended Strategy | Why |
|-----------------|---------------------|-----|
| **Temporary parsing** | Realloc 2× | Fast, resets frequently |
| **Long-lived structures** | Chunky 64KB | Pointer stability |
| **Fixed-size batches** | Fixed | Predictable, no waste |
| **Mixed allocation sizes** | Chunky 16KB | Handles variability |
| **Performance-critical** | Fixed or Realloc 4× | Best locality |
| **Debug builds** | Chunky 4KB | Easy to inspect |
