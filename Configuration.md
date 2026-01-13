# Arena Configuration

**Overview**

The `ArenaConfig` structure is the central configuration mechanism for creating arenas with specific behaviors, performance characteristics, and memory management strategies. It allows fine-grained control over how the arena allocates, grows, and manages memory.

**Structure Definition**

```c
typedef struct ArenaConfig {
    arena_size_t        capacity;        // Initial capacity in bytes
    arena_size_t        max_capacity;    // Maximum allowed capacity (0 = unlimited)
    ArenaGrowthContract growth_contract; // Growth strategy
    size_t              growth_factor;   // How much to grow (contract-specific)
    ArenaFlag           flags;           // Behavior flags
} ArenaConfig;
```

**Field-by-Field Explanation**

**1. `capacity` - Initial Capacity**
**Type:** `arena_size_t`  
**Purpose:** Sets the initial size of the arena.

**Usage:**
```c
// Using predefined capacity macros (recommended)
ArenaConfig config = {
    .capacity = ARENA_CAPACITY_4MB,  // 4 megabytes
    // ...
};

// Using raw byte values
ArenaConfig config2 = {
    .capacity = 1024 * 1024,  // 1 megabyte
    // ...
};

// Let arena choose default
ArenaConfig config3 = {
    .capacity = ARENA_CAPACITY_CHOOSE_FOR_ME_PLS,  // Uses ARENA_CAPACITY_DEFAULT (4KB)
    // ...
};
```

**Guidelines:**
- **Scratch/temporary arenas:** 64KB-256KB
- **Frame-based arenas:** 1MB-4MB  
- **Level/asset arenas:** 16MB-64MB
- **Persistent arenas:** 64MB-256MB

**Predefined Capacity Macros:**
```c
// Common sizes
ARENA_CAPACITY_64KB      // 64 KB - Good for scratch memory
ARENA_CAPACITY_1MB       // 1 MB - Good for frame data
ARENA_CAPACITY_16MB      // 16 MB - Good for level data
ARENA_CAPACITY_256MB     // 256 MB - Good for persistent data

// Special values
ARENA_CAPACITY_CHOOSE_FOR_ME_PLS  // Arena chooses default (4KB)
ARENA_CAPACITY_DEFAULT            // 4KB
ARENA_CAPACITY_MAX                // 8GB - Maximum allowed
ARENA_CAPACITY_MIN                // 512B - Minimum allowed
```
---

**2. `max_capacity` - Maximum Capacity**
**Type:** `arena_size_t`  
**Purpose:** Limits how large the arena can grow.

**Special Values:**
- `0`: Unlimited growth (use with caution!)
- Same as `capacity`: Fixed-size arena (cannot grow)

**Usage:**
```c
// Fixed-size arena (cannot grow)
ArenaConfig fixed = {
    .capacity = ARENA_CAPACITY_1MB,
    .max_capacity = ARENA_CAPACITY_1MB,  // Same as capacity = fixed size
    // ...
};

// Limited growth arena
ArenaConfig limited = {
    .capacity = ARENA_CAPACITY_4KB,
    .max_capacity = ARENA_CAPACITY_16MB,  // Can grow up to 16MB
    // ...
};

// Unlimited growth (dangerous!)
ArenaConfig unlimited = {
    .capacity = ARENA_CAPACITY_4KB,
    .max_capacity = 0,  // No limit - can exhaust system memory!
    // ...
};
```

**Best Practices:**
- Always set a reasonable `max_capacity`
- Use `0` only in controlled environments
- Consider setting `max_capacity` to 2-4x expected peak usage

---

**3. `growth_contract` - Growth Strategy**
**Type:** `ArenaGrowthContract` enum  
**Purpose:** Defines how the arena grows when it runs out of space.

**Available Strategies:**

```c
typedef enum ArenaGrowthContract : uint32_t {
    ARENA_GROWTH_CONTRACT_FIXED       = 0,  // Cannot grow - allocation fails when full
    ARENA_GROWTH_CONTRACT_REALLOC     = 2,  // Reallocate single chunk
    ARENA_GROWTH_CONTRACT_CHUNKY      = 4,  // Add new chunks
} ArenaGrowthContract;
```

`ARENA_GROWTH_CONTRACT_FIXED`

**Characteristics:**
- Never grows after creation
- Allocation fails when arena is full
- Fastest performance
- Predictable memory usage

**Use Cases:**
- Scratch memory
- Temporary buffers with known maximum size
- Embedded systems with strict memory limits
- Safety-critical applications

**Example:**
```c
ArenaConfig fixed_config = {
    .capacity = ARENA_CAPACITY_64KB,
    .max_capacity = ARENA_CAPACITY_64KB,  // Must match capacity
    .growth_contract = ARENA_GROWTH_CONTRACT_FIXED,
    .growth_factor = ARENA_GROWTH_FACTOR_NONE,
    .flags = ARENA_FLAG_NONE
};
```

`ARENA_GROWTH_CONTRACT_REALLOC`

**Characteristics:**
- Single contiguous memory block
- Grows via `realloc()` (or platform equivalent)
- Maintains pointer validity until next growth
- May copy memory when growing

**Use Cases:**
- General-purpose allocation
- When contiguous memory is important
- Moderate growth patterns

**Example:**
```c
ArenaConfig realloc_config = {
    .capacity = ARENA_CAPACITY_1MB,
    .max_capacity = ARENA_CAPACITY_16MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,  // Double each time
    .flags = ARENA_FLAG_NONE
};
```

 `ARENA_GROWTH_CONTRACT_CHUNKY`
**Characteristics:**
- Multiple chunks linked together
- Adds new chunks when needed
- Faster growth (no copying)
- Non-contiguous memory
- Pointers invalidated by growth

**Use Cases:**
- Unpredictable growth patterns
- Very large allocations
- When growth speed is critical

**Example:**
```c
ArenaConfig chunky_config = {
    .capacity = ARENA_CAPACITY_4KB,
    .max_capacity = ARENA_CAPACITY_64MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_64KB,  // Add 64KB chunks
    .flags = ARENA_FLAG_NONE
};
```
---

**4. `growth_factor` - Growth Amount**
**Type:** `size_t`  
**Purpose:** How much to grow when expansion is needed. Interpretation depends on `growth_contract`.

**For `ARENA_GROWTH_CONTRACT_REALLOC`:**
- Multiplicative factor
- Valid values: `ARENA_GROWTH_FACTOR_REALLOC_2X`, `_4X`, `_8X`

**For `ARENA_GROWTH_CONTRACT_CHUNKY`:**
- Size of new chunks to add
- Valid values: `ARENA_GROWTH_FACTOR_CHUNKY_*` (512B to 2MB)

**For `ARENA_GROWTH_CONTRACT_FIXED`:**
- Must be `ARENA_GROWTH_FACTOR_NONE`

**Growth Factor Constants:**
```c
// For REALLOC contract
ARENA_GROWTH_FACTOR_REALLOC_2X  // Double size (recommended)
ARENA_GROWTH_FACTOR_REALLOC_4X  // Quadruple size  
ARENA_GROWTH_FACTOR_REALLOC_8X  // 8x size

// For CHUNKY contract
ARENA_GROWTH_FACTOR_CHUNKY_4KB    // Good for small allocations
ARENA_GROWTH_FACTOR_CHUNKY_64KB   // Good general-purpose
ARENA_GROWTH_FACTOR_CHUNKY_1MB    // Good for large allocations
```

**Choosing Growth Factors:**
```c
// Conservative growth (2x each time)
ArenaConfig conservative = {
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,
    // ...
};

// Aggressive growth (8x each time)
ArenaConfig aggressive = {
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_8X,
    // ...
};

// Small chunk growth (for many small allocations)
ArenaConfig small_chunks = {
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4KB,
    // ...
};

// Large chunk growth (for fewer, larger allocations)
ArenaConfig large_chunks = {
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_1MB,
    // ...
};
```
---

**5. `flags` - Behavior Flags**
**Type:** `ArenaFlag` enum (bitfield)  
**Purpose:** Enable special behaviors and debugging features.

**Available Flags:**
```c
typedef enum ArenaFlag {
    ARENA_FLAG_NONE              = 0,      // Default behavior
    ARENA_FLAG_FILLZEROES        = 1,      // Zero-initialize all allocations
    ARENA_FLAG_DEBUG             = 1 << 1, // Collect debug information
    ARENA_FLAG_ENFORCE_ALIGNMENT = 1 << 2, // Force cache line alignment
    ARENA_FLAG_RESET_AFTER_GROW  = 1 << 3, // Auto-reset after growth
} ArenaFlag;
```

`ARENA_FLAG_FILLZEROES`

**Effect:** All allocated memory is initialized to zero.

**Use Cases:**
- Security-sensitive applications
- Deterministic behavior
- Avoiding uninitialized memory reads

**Performance Impact:** Small overhead on allocation.

**Example:**
```c
ArenaConfig zero_config = {
    .capacity = ARENA_CAPACITY_1MB,
    .flags = ARENA_FLAG_FILLZEROES,
    // ...
};

// All allocations are zeroed:
int *nums = arena_alloc_raw(&arena, 100 * sizeof(int), alignof(int));
// nums[0] through nums[99] are all 0
```

 `ARENA_FLAG_DEBUG`
**Effect:** Enables collection of debug statistics in `arena.debug`.

**Collected Data:**
- `total_allocations`: Count of allocation calls
- `bytes_lost`: Total bytes wasted due to alignment
- `end`: Pointer to end of last allocation

**Use Cases:**
- Development and debugging
- Memory usage profiling
- Alignment efficiency analysis

**Example:**
```c
ArenaConfig debug_config = {
    .capacity = ARENA_CAPACITY_1MB,
    .flags = ARENA_FLAG_DEBUG,
    // ...
};

Arena arena = arena_create_ex(debug_config);

// After allocations:
printf("Total allocations: %zu\n", arena.debug.total_allocations);
printf("Alignment waste: %llu bytes\n", arena.debug.bytes_lost);
```

 `ARENA_FLAG_ENFORCE_ALIGNMENT`
**Effect:** Forces all allocations to cache line alignment (64 bytes).

**Use Cases:**
- Multi-threaded applications
- Preventing false sharing
- Performance optimization for concurrent access

**Warning:** Can significantly increase memory waste for small allocations.

**Example:**
```c
ArenaConfig aligned_config = {
    .capacity = ARENA_CAPACITY_1MB,
    .flags = ARENA_FLAG_ENFORCE_ALIGNMENT,
    // ...
};

// Even if you request 1-byte alignment:
char *c = arena_alloc_raw(&arena, 1, 1);
// Actually gets 64-byte alignment
```

`ARENA_FLAG_RESET_AFTER_GROW`
**Effect:** Automatically calls `arena_reset()` after the arena grows.

**Use Cases:**
- Temporary arenas that should reset on growth
- Ensuring allocations don't survive across growth boundaries

**Danger:** Invalidates all existing pointers after growth!

**Example:**
```c
ArenaConfig auto_reset_config = {
    .capacity = ARENA_CAPACITY_4KB,
    .max_capacity = ARENA_CAPACITY_16MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .flags = ARENA_FLAG_RESET_AFTER_GROW,
    // ...
};

Arena arena = arena_create_ex(auto_reset_config);
int *ptr1 = arena_alloc_raw(&arena, 100 * sizeof(int), alignof(int));

// If arena grows:
// 1. arena_reset() is automatically called
// 2. ptr1 becomes INVALID!
// 3. All previous allocations are lost
```

**Flag Combinations:**
```c
// Development configuration
ArenaFlag dev_flags = ARENA_FLAG_FILLZEROES | ARENA_FLAG_DEBUG;

// Production performance configuration  
ArenaFlag prod_flags = ARENA_FLAG_ENFORCE_ALIGNMENT;

// Safe configuration
ArenaFlag safe_flags = ARENA_FLAG_FILLZEROES | ARENA_FLAG_ENFORCE_ALIGNMENT;

// Debug with auto-reset (for testing)
ArenaFlag test_flags = ARENA_FLAG_DEBUG | ARENA_FLAG_RESET_AFTER_GROW;
```
---

_**Creating ArenaConfig**_

**Using `arena_config_create()`**
```c
static inline ArenaConfig arena_config_create(
    arena_size_t capacity,
    arena_size_t max_capacity,
    ArenaGrowthContract contract,
    size_t growth_factor,
    ArenaFlag flags
);
```

**Example:**
```c
// Complete configuration
ArenaConfig config = arena_config_create(
    ARENA_CAPACITY_4MB,           // capacity
    ARENA_CAPACITY_64MB,          // max_capacity
    ARENA_GROWTH_CONTRACT_REALLOC, // growth_contract
    ARENA_GROWTH_FACTOR_REALLOC_2X, // growth_factor
    ARENA_FLAG_FILLZEROES | ARENA_FLAG_DEBUG  // flags
);
```

**Using Designated Initializers (C99+)**
```c
// More readable initialization
ArenaConfig config = {
    .capacity = ARENA_CAPACITY_4MB,
    .max_capacity = ARENA_CAPACITY_64MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,
    .flags = ARENA_FLAG_FILLZEROES | ARENA_FLAG_DEBUG
};
```
---

_**Common Configuration Patterns**_

**1. Scratch/Temporary Arena**
```c
ArenaConfig scratch_config = {
    .capacity = ARENA_CAPACITY_64KB,
    .max_capacity = ARENA_CAPACITY_64KB,  // Fixed size
    .growth_contract = ARENA_GROWTH_CONTRACT_FIXED,
    .growth_factor = ARENA_GROWTH_FACTOR_NONE,
    .flags = ARENA_FLAG_NONE  // Fast, no overhead
};
```

**2. Frame-Based Arena (Games)**
```c
ArenaConfig frame_config = {
    .capacity = ARENA_CAPACITY_2MB,
    .max_capacity = ARENA_CAPACITY_8MB,  // Allow some growth
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,
    .flags = ARENA_FLAG_DEBUG  // Track allocations per frame
};
```

 **3. Asset Loading Arena**
```c
ArenaConfig asset_config = {
    .capacity = ARENA_CAPACITY_16MB,
    .max_capacity = ARENA_CAPACITY_256MB,  // Large growth allowance
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4MB,  // Large chunks
    .flags = ARENA_FLAG_FILLZEROES  // Zero-initialize assets
};
```

**4. Multi-threaded Arena**
```c
ArenaConfig threaded_config = {
    .capacity = ARENA_CAPACITY_1MB,
    .max_capacity = ARENA_CAPACITY_16MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_4X,
    .flags = ARENA_FLAG_ENFORCE_ALIGNMENT  // Prevent false sharing
};
```

**5. Development/Debug Arena**
```c
ArenaConfig debug_config = {
    .capacity = ARENA_CAPACITY_4KB,
    .max_capacity = ARENA_CAPACITY_16MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4KB,
    .flags = ARENA_FLAG_FILLZEROES | ARENA_FLAG_DEBUG | ARENA_FLAG_RESET_AFTER_GROW
};
```
---

_**Validation and Defaults**_

When creating an arena with `arena_create_ex()`, the configuration is validated and defaults are applied:

```c
Arena arena_create_ex(ArenaConfig config) {
    // Default capacity if not specified
    if (config.capacity == ARENA_CAPACITY_CHOOSE_FOR_ME_PLS) {
        config.capacity = ARENA_CAPACITY_DEFAULT;
    }
    
    // Default max_capacity to capacity if not specified
    config.max_capacity = config.max_capacity ? config.max_capacity : config.capacity;
    
    // Validate and adjust growth factors based on contract
    switch (config.growth_contract) {
        case ARENA_GROWTH_CONTRACT_CHUNKY:
            if (config.growth_factor < ARENA_GROWTH_FACTOR_CHUNKY_MIN) {
                config.growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_MIN;
            }
            if (config.growth_factor > ARENA_GROWTH_FACTOR_CHUNKY_MAX) {
                config.growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_MAX;
            }
            break;
            
        case ARENA_GROWTH_CONTRACT_REALLOC:
            if (config.growth_factor > ARENA_GROWTH_FACTOR_REALLOC_8X) {
                config.growth_factor = ARENA_GROWTH_FACTOR_REALLOC_8X;
            }
            if (config.growth_factor < 2) {
                config.growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X;
            }
            break;
            
        default:  // FIXED
            config.growth_factor = ARENA_GROWTH_FACTOR_NONE;
            break;
    }
    
    // ... create arena with validated config
}
```
---

_**Error Handling**_

Invalid configurations may result in:
- `ARENA_EMPTY` return from `arena_create_ex()`
- Default values being substituted
- Runtime failures (out of memory)

**Common Configuration Errors:**
```c
// Error: max_capacity < capacity
ArenaConfig bad1 = {
    .capacity = ARENA_CAPACITY_1MB,
    .max_capacity = ARENA_CAPACITY_512KB,  // ERROR: less than capacity
    // ...
};

// Error: Invalid growth factor for contract
ArenaConfig bad2 = {
    .capacity = ARENA_CAPACITY_1MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_FIXED,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,  // ERROR: not allowed
    // ...
};

// Error: Flags incompatible with use case
ArenaConfig bad3 = {
    .capacity = ARENA_CAPACITY_1MB,
    .flags = ARENA_FLAG_RESET_AFTER_GROW,  // DANGEROUS if not expected
    // ...
};
```
---
_**Configuration Best Practices**_

1. **Always set `max_capacity`:** Avoid unlimited growth (`max_capacity = 0`)
2. **Match growth factor to contract:** Use appropriate factors for each contract type
3. **Use flags judiciously:** Debug flags in development, performance flags in production
4. **Choose capacity wisely:** Estimate peak usage and add 20-50% buffer
5. **Document configurations:** Use comments to explain why specific settings were chosen

---

_**Complete Example**_

```c
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main() {
    // Configure a development arena
    ArenaConfig config = arena_config_create(
        ARENA_CAPACITY_4MB,           // Start with 4MB
        ARENA_CAPACITY_64MB,          // Can grow to 64MB
        ARENA_GROWTH_CONTRACT_REALLOC, // Contiguous growth
        ARENA_GROWTH_FACTOR_REALLOC_2X, // Double when growing
        ARENA_FLAG_FILLZEROES |       // Safe initialization
        ARENA_FLAG_DEBUG              // Collect stats
    );
    
    // Create the arena
    Arena arena = arena_create_ex(config);
    if (arena.reserved == 0) {  // Check for failure
        fprintf(stderr, "Failed to create arena\n");
        return 1;
    }
    
    // Use the arena
    int *numbers = arena_alloc_array(&arena, 1000, int);
    char *text = arena_strdup(&arena, "Hello, Arena!");
    
    // Check debug info
    printf("Total allocations: %zu\n", arena.debug.total_allocations);
    printf("Bytes lost to alignment: %llu\n", arena.debug.bytes_lost);
    
    // Clean up
    arena_destroy(&arena);
    
    return 0;
}
```
---
# Growth Strategies

Arena provides three distinct growth strategies through the `ArenaGrowthContract` system. Each strategy has different performance characteristics, memory usage patterns, and use cases.

_**Growth Contract Overview**_

```c
typedef enum ArenaGrowthContract : uint32_t {
    ARENA_GROWTH_CONTRACT_FIXED       = 0,  // Cannot grow
    ARENA_GROWTH_CONTRACT_REALLOC     = 2,  // Reallocate single chunk
    ARENA_GROWTH_CONTRACT_CHUNKY      = 4,  // Add new chunks
} ArenaGrowthContract;
```
---

_**1. Fixed Growth (ARENA_GROWTH_CONTRACT_FIXED)**_

 **Characteristics**

- **No growth after creation**
- **Fastest performance** - no allocation overhead
- **Predictable memory usage**
- **Allocation fails when full** - returns `NULL`

**Memory Layout**
```
[ Arena Memory Block ]
┌─────────────────────────────────┐
│          Fixed Size             │
│      (capacity = max_capacity)  │
└─────────────────────────────────┘
```

**Configuration**
```c
ArenaConfig fixed_config = {
    .capacity = ARENA_CAPACITY_64KB,        // Initial and final size
    .max_capacity = ARENA_CAPACITY_64KB,    // MUST equal capacity
    .growth_contract = ARENA_GROWTH_CONTRACT_FIXED,
    .growth_factor = ARENA_GROWTH_FACTOR_NONE,  // Must be NONE
    .flags = ARENA_FLAG_NONE
};
```

**Performance Characteristics**
| Metric | Value | Notes |
|--------|-------|-------|
| Allocation Time | O(1) | Very fast |
| Growth Time | N/A | Never grows |
| Memory Overhead | Lowest | No growth metadata |
| Pointer Stability | High | Never invalidated |

**Use Cases**

**1. Scratch Memory**
```c
// Perfect for temporary calculations
ArenaConfig scratch_config = {
    .capacity = ARENA_CAPACITY_64KB,
    .max_capacity = ARENA_CAPACITY_64KB,
    .growth_contract = ARENA_GROWTH_CONTRACT_FIXED,
    .growth_factor = ARENA_GROWTH_FACTOR_NONE
};

Arena scratch = arena_create_ex(scratch_config);
// Use for temporary calculations, reset frequently
arena_reset(&scratch);  // Reuse without reallocation
```

**2. Embedded Systems**
```c
// Known maximum memory usage
ArenaConfig embedded_config = {
    .capacity = 32768,  // 32KB exactly
    .max_capacity = 32768,
    .growth_contract = ARENA_GROWTH_CONTRACT_FIXED,
    .growth_factor = ARENA_GROWTH_FACTOR_NONE
};
```

**3. Safety-Critical Applications**
```c
// Predictable memory behavior
ArenaConfig safe_config = {
    .capacity = ARENA_CAPACITY_1MB,
    .max_capacity = ARENA_CAPACITY_1MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_FIXED,
    .growth_factor = ARENA_GROWTH_FACTOR_NONE,
    .flags = ARENA_FLAG_FILLZEROES  // Extra safety
};
```

**4. Stack Allocator Pattern**
```c
// Simulate stack allocation with marks
ArenaConfig stack_config = {
    .capacity = ARENA_CAPACITY_16KB,
    .max_capacity = ARENA_CAPACITY_16KB,
    .growth_contract = ARENA_GROWTH_CONTRACT_FIXED
};

Arena stack = arena_create_ex(stack_config);
ArenaMark m1 = arena_mark(&stack);
int *a = arena_alloc_array(&stack, 100, int);
ArenaMark m2 = arena_mark(&stack);
float *b = arena_alloc_array(&stack, 50, float);
arena_restore(&stack, m2, false);  // Free b, keep a
```

**Pros and Cons**

**Advantages:**

- **Fastest performance** - no growth overhead
- **Predictable memory usage** - never exceeds capacity
- **Memory safety** - cannot exhaust system memory
- **Deterministic behavior** - allocation either succeeds or fails

**Disadvantages:**

- **No flexibility** - cannot adapt to changing needs
- **Allocation failure** - must handle OOM explicitly
- **Requires accurate sizing** - must know maximum usage upfront

---

_**2. Realloc Growth (`ARENA_GROWTH_CONTRACT_REALLOC`)**_

**Characteristics**

- **Single contiguous memory block**
- **Grows via `realloc()` or platform equivalent**
- **Maintains pointer validity** (until next growth)
- **May copy memory** when growing

**Memory Layout**
```
Before Growth:
[ Arena Memory Block - Size: N ]
┌─────────────────────────────┐
│           Used              │
│          Free               │
└─────────────────────────────┘

During Growth (if realloc can't extend in-place):
[ Old Block ]        [ New Block ]
┌───────────┐ Copy → ┌─────────────────┐
│   Used    │        │      Used       │
│   Free    │        │     Larger      │
│           │        │      Free       │
└───────────┘        └─────────────────┘

After Growth:
[ Arena Memory Block - Size: N * growth_factor ]
┌─────────────────────────────────┐
│             Used                │
│            Larger               │
│             Free                │
└─────────────────────────────────┘
```

**Configuration**
```c
ArenaConfig realloc_config = {
    .capacity = ARENA_CAPACITY_1MB,         // Start with 1MB
    .max_capacity = ARENA_CAPACITY_16MB,    // Can grow to 16MB
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,  // Double each time
    .flags = ARENA_FLAG_NONE
};
```

**Growth Factors**
```c
typedef enum ArenaGrowthFactor : uint32_t {
    ARENA_GROWTH_FACTOR_REALLOC_2X    = 0x2,    // Double size (recommended)
    ARENA_GROWTH_FACTOR_REALLOC_4X    = 0x4,    // Quadruple size
    ARENA_GROWTH_FACTOR_REALLOC_8X    = 0x8,    // 8x size
} ArenaGrowthFactor;
```

**Growth Pattern Examples:**
```c
// Starting with 1MB, 2X growth:
// 1MB → 2MB → 4MB → 8MB → 16MB → ... (exponential)

// Starting with 4KB, 4X growth:
// 4KB → 16KB → 64KB → 256KB → 1MB → ...
```

**Performance Characteristics**
| Metric | Value | Notes |
|--------|-------|-------|
| Allocation Time | O(1) | Fast when not growing |
| Growth Time | O(N) | Copies memory if can't extend |
| Memory Overhead | Low | Single allocation |
| Pointer Stability | Medium | Invalidated only during growth |

**Use Cases**

**1. General-Purpose Allocation**
```c
// Good default for most applications
ArenaConfig general_config = {
    .capacity = ARENA_CAPACITY_4MB,
    .max_capacity = ARENA_CAPACITY_64MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,
    .flags = ARENA_FLAG_DEBUG  // Monitor growth
};
```

**2. File/Data Loading**
```c
// Loading variable-sized files
ArenaConfig file_config = {
    .capacity = ARENA_CAPACITY_64KB,      // Start small
    .max_capacity = ARENA_CAPACITY_16MB,  // Allow for large files
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_4X,  // Aggressive growth
    .flags = ARENA_FLAG_FILLZEROES
};

// Load file in chunks, arena grows as needed
while (!feof(file)) {
    size_t bytes_read = fread(buffer, 1, chunk_size, file);
    void *data = arena_alloc_raw(&arena, bytes_read, 1);
    memcpy(data, buffer, bytes_read);
}
```

**3. Dynamic Arrays/Collections**
```c
// Building collections dynamically
typedef struct {
    Arena arena;
    void **items;
    size_t count;
    size_t capacity;
} DynamicArray;

DynamicArray da_create() {
    DynamicArray da = {0};
    da.arena = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_4KB,
        .max_capacity = ARENA_CAPACITY_1MB,
        .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
        .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X
    });
    da.capacity = 16;
    da.items = arena_alloc_array(&da.arena, da.capacity, void*);
    return da;
}

void da_push(DynamicArray *da, void *item) {
    if (da->count >= da->capacity) {
        da->capacity *= 2;
        da->items = arena_alloc_array(&da->arena, da->capacity, void*);
    }
    da->items[da->count++] = item;
}
```

**4. Parser/Compiler Intermediate Storage**
```c
// Building AST or intermediate representation
ArenaConfig parser_config = {
    .capacity = ARENA_CAPACITY_16KB,
    .max_capacity = ARENA_CAPACITY_4MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,
    .flags = ARENA_FLAG_FILLZEROES | ARENA_FLAG_DEBUG
};
```

**Growth Algorithm**

```c
static inline size_t _arena_calc_realloc_size(Arena *arena, arena_size_t required_chunk_capacity) {
    arena_size_t cur_capacity = arena->last_chunk->capacity;
    
    // Exponential growth until we meet requirements
    while (cur_capacity < required_chunk_capacity && cur_capacity < arena->max_capacity) {
        cur_capacity = _arena_smul(cur_capacity, arena->growth_factor, arena->max_capacity);
    }
    
    return _arena_calc_chunk_real_size(cur_capacity);
}
```

**Growth Example:**
```c
// Arena: capacity=1MB, growth_factor=2X, max_capacity=16MB
// Request: 1.5MB allocation

// 1. Current capacity (1MB) < required (1.5MB)
// 2. Grow: 1MB * 2 = 2MB (now sufficient)
// 3. Allocate 1.5MB in new 2MB block
```

**Platform-Specific Behavior**

**Windows:**
```c
// Uses VirtualAlloc with MEM_RESERVE | MEM_COMMIT
new_chunk = VirtualAlloc(NULL, new_size, MEM_RESERVE | MEM_COMMIT, PAGE_READWRITE);
// May or may not copy depending on address space layout
```

**Unix/Linux:**
```c
// Uses mmap for new allocation
new_chunk = mmap(NULL, new_size, PROT_READ | PROT_WRITE, MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
// Always copies memory
```

**Fallback (LIBC):**
```c
// Uses realloc
new_chunk = realloc(old_chunk, new_size);
// May extend in-place or copy to new location
```

**Pros and Cons**

**Advantages:**

- **Contiguous memory** - good for cache locality
- **Maintains pointer validity** (except during growth)
- **Fast allocation** when not growing
- **Adaptive sizing** - grows as needed

**Disadvantages:**

- **Memory copying** during growth (performance hit)
- **Address space fragmentation** possible
- **Unpredictable growth time** (depends on realloc)

---

_**3. Chunky Growth (`ARENA_GROWTH_CONTRACT_CHUNKY`)**_

 _**Characteristics**_

- **Multiple linked memory chunks**
- **Adds new chunks when needed**
- **No memory copying** during growth
- **Pointers invalidated** by growth
- **Non-contiguous memory**

**Memory Layout**
```
Initial State:
[ Chunk 1 ]
┌─────────────────┐
│      Used       │
│      Free       │
└─────────────────┘

After Growth:
[ Chunk 1 ] → [ Chunk 2 ]
┌─────────┐    ┌─────────────────┐
│  Used   │    │      Free       │
│  Full   │    │  (new space)    │
└─────────┘    └─────────────────┘
               ↑
           All new allocations go here
```

**Configuration**
```c
ArenaConfig chunky_config = {
    .capacity = ARENA_CAPACITY_4KB,          // Start with small chunk
    .max_capacity = ARENA_CAPACITY_64MB,     // Total across all chunks
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_64KB,  // Add 64KB chunks
    .flags = ARENA_FLAG_NONE
};
```

**Growth Factors (Chunk Sizes)**
```c
// Available chunk sizes
ARENA_GROWTH_FACTOR_CHUNKY_512B   = 0x200,   // 512 bytes
ARENA_GROWTH_FACTOR_CHUNKY_1KB    = 0x400,   // 1 KB
ARENA_GROWTH_FACTOR_CHUNKY_2KB    = 0x800,   // 2 KB
ARENA_GROWTH_FACTOR_CHUNKY_4KB    = 0x1000,  // 4 KB
ARENA_GROWTH_FACTOR_CHUNKY_8KB    = 0x2000,  // 8 KB
ARENA_GROWTH_FACTOR_CHUNKY_16KB   = 0x4000,  // 16 KB
ARENA_GROWTH_FACTOR_CHUNKY_32KB   = 0x8000,  // 32 KB
ARENA_GROWTH_FACTOR_CHUNKY_64KB   = 0x10000, // 64 KB (recommended)
ARENA_GROWTH_FACTOR_CHUNKY_128KB  = 0x20000, // 128 KB
ARENA_GROWTH_FACTOR_CHUNKY_256KB  = 0x40000, // 256 KB
ARENA_GROWTH_FACTOR_CHUNKY_512KB  = 0x80000, // 512 KB
ARENA_GROWTH_FACTOR_CHUNKY_1MB    = 0x100000,// 1 MB
ARENA_GROWTH_FACTOR_CHUNKY_2MB    = 0x200000,// 2 MB
```

**Choosing Chunk Size:**
- **Small chunks (4KB-16KB):** Many small allocations
- **Medium chunks (64KB-256KB):** General purpose
- **Large chunks (1MB+):** Few, large allocations

**Performance Characteristics**
| Metric | Value | Notes |
|--------|-------|-------|
| Allocation Time | O(1) | Very fast |
| Growth Time | O(1) | Just allocates new chunk |
| Memory Overhead | Medium | Per-chunk metadata |
| Pointer Stability | Low | Invalidated by growth |

 **Use Cases**

**1. Unpredictable Allocation Patterns**
```c
// When you don't know how much memory you'll need
ArenaConfig unpredictable_config = {
    .capacity = ARENA_CAPACITY_4KB,
    .max_capacity = ARENA_CAPACITY_1GB,      // Allow large total
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_64KB,  // Reasonable chunks
    .flags = ARENA_FLAG_DEBUG
};
```

**2. Large File Processing**
```c
// Processing files larger than available contiguous memory
ArenaConfig large_file_config = {
    .capacity = ARENA_CAPACITY_1MB,
    .max_capacity = ARENA_CAPACITY_2GB,      // Very large total
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_16MB,  // Large chunks
    .flags = ARENA_FLAG_FILLZEROES
};
```

**3. Memory Pool for Variable-Sized Objects**
```c
// Pool with different sized objects
typedef struct MemoryPool {
    Arena arena;
    // Different chunk sizes for different object sizes
    Arena small_objects;   // 64KB chunks
    Arena medium_objects;  // 256KB chunks  
    Arena large_objects;   // 1MB chunks
} MemoryPool;

MemoryPool pool_create() {
    MemoryPool pool = {0};
    pool.small_objects = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_64KB,
        .max_capacity = ARENA_CAPACITY_16MB,
        .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
        .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_64KB
    });
    // ... similar for medium and large
    return pool;
}
```

**4. Database Query Results**
```c
// Storing variable-sized query results
ArenaConfig query_config = {
    .capacity = ARENA_CAPACITY_16KB,
    .max_capacity = ARENA_CAPACITY_256MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_64KB,
    .flags = ARENA_FLAG_FILLZEROES
};

// Each row can be different size, chunks added as needed
while (db_has_next(db)) {
    size_t row_size = db_get_row_size(db);
    void *row = arena_alloc_raw(&arena, row_size, 8);
    db_fetch_row(db, row);
}
```

**Growth Algorithm**

```c
static inline bool arena_grow(Arena *arena, arena_size_t required_capacity) {
    // ... for CHUNKY contract:
    arena_size_t chunk_capacity = arena->growth_factor;
    
    // If single allocation larger than chunk size, allocate bigger chunk
    if (chunk_capacity < required_capacity) {
        chunk_capacity = _arena_align_up(required_capacity, ARENA_ALIGN_512B);
    }
    
    // Check total capacity limit
    if (arena->reserved + chunk_capacity > arena->max_capacity) {
        return false;  // Would exceed max_capacity
    }
    
    // Allocate new chunk
    ArenaChunk *chunk = _arena_alloc_chunk(chunk_capacity, arena->alloc_type);
    
    // Link into chain
    arena->last_chunk->next = chunk;
    arena->last_chunk = chunk;
    arena->reserved += chunk->capacity;
    
    return true;
}
```

**Special Case:** Single large allocation
```c
// If requesting 2MB but chunk size is 64KB:
// chunk_capacity = align_up(2MB, 512B) = 2MB
// Allocates special 2MB chunk for this large allocation
```

**Memory Chunk Structure**
```c
typedef struct ArenaChunk {
    struct ArenaChunk  *next;      // Linked list pointer
    arena_size_t       capacity;   // Usable memory in this chunk
    arena_size_t       offset;     // Current allocation position
    uint8_t            base[];     // Actual memory (flexible array)
} ArenaChunk;
```

**Memory Layout per Chunk:**
```
[ ArenaChunk Header ] [ Usable Memory ]
┌──────────────────┐ ┌─────────────────┐
│ next pointer     │ │                 │
│ capacity         │ │                 │
│ offset           │ │    base[]       │
│ (24 bytes)       │ │   (capacity)    │
└──────────────────┘ └─────────────────┘
Total allocation = sizeof(ArenaChunk) + capacity
```

**Pros and Cons**

**Advantages:**

- **Fast growth** - just allocate new chunk
- **No memory copying** - preserves existing data
- **Handles fragmentation** - can allocate despite address space fragmentation
- **Flexible sizing** - each chunk can be different size

**Disadvantages:**

- **Non-contiguous memory** - worse cache locality
- **Pointer invalidation** - old pointers don't work after growth
- **Memory overhead** - per-chunk metadata
- **Complex traversal** - need to follow linked list

**Growth Strategy Comparison**

| Aspect | Fixed | Realloc | Chunky |
|--------|-------|---------|--------|
| **Growth Flexibility** | None | Medium | High |
| **Allocation Speed** | High | Good | High |
| **Growth Speed** | N/A | Low | ]High |
| **Memory Contiguity** | Yes | Yes | No |
| **Pointer Stability** | High | Medium | Low |
| **Memory Overhead** | Lowest | Low | Medium |
| **Cache Locality** | Best | Best | Good |
| **Max Size Predictability** | Exact | Estimate | Estimate |
| **Fragmentation Resistance** | N/A | Low | High |

---

_**Choosing the Right Strategy**_

**Decision Flowchart**

```
                          ┌─────────────────────┐
                          │  Choose Strategy    │
                          └──────────┬──────────┘
                                     │
         ┌───────────────────────────┼───────────────────────────┐
         │                           │                           │
    Known maximum size?        Need contiguous        Unpredictable
    + Never grows?            memory?                growth?
    + Fastest perf needed     + Pointer stability    + Many allocations
         │                    + Cache important      + Large total size
         │                           │                           │
         ▼                           ▼                           ▼
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│    FIXED        │      │    REALLOC      │      │    CHUNKY       │
│                 │      │                 │      │                 │
│ • Scratch mem   │      │ • General use   │      │ • Large files   │
│ • Embedded      │      │ • Collections   │      │ • DB queries    │
│ • Safety-critical│      │ • Parsers       │      │ • Unpredictable │
└─────────────────┘      └─────────────────┘      └─────────────────┘
```

 **Configuration Examples by Use Case**

**Game Development:**
```c
// Frame arena (reset each frame)
ArenaConfig frame = {
    .capacity = ARENA_CAPACITY_2MB,
    .max_capacity = ARENA_CAPACITY_8MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X
};

// Level arena (reset per level)
ArenaConfig level = {
    .capacity = ARENA_CAPACITY_16MB,
    .max_capacity = ARENA_CAPACITY_64MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4MB
};
```

**Web Server:**
```c
// Request arena (per HTTP request)
ArenaConfig request = {
    .capacity = ARENA_CAPACITY_4KB,
    .max_capacity = ARENA_CAPACITY_16MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_64KB
};

// Connection arena (persistent per connection)
ArenaConfig connection = {
    .capacity = ARENA_CAPACITY_64KB,
    .max_capacity = ARENA_CAPACITY_256MB,
    .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
    .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X
};
```

**Scientific Computing:**
```c
// Computation arena (large matrices)
ArenaConfig computation = {
    .capacity = ARENA_CAPACITY_64MB,
    .max_capacity = ARENA_CAPACITY_1GB,
    .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
    .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_16MB
};
```
---

_**Advanced Growth Patterns**_

**1. Hybrid Strategy**
```c
// Use different strategies for different allocation sizes
typedef struct HybridArena {
    Arena small;      // Fixed for small allocations
    Arena medium;     // Realloc for medium
    Arena large;      // Chunky for large
} HybridArena;

HybridArena hybrid_create() {
    HybridArena ha = {0};
    ha.small = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_64KB,
        .max_capacity = ARENA_CAPACITY_64KB,
        .growth_contract = ARENA_GROWTH_CONTRACT_FIXED
    });
    ha.medium = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_1MB,
        .max_capacity = ARENA_CAPACITY_16MB,
        .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
        .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X
    });
    ha.large = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_4MB,
        .max_capacity = ARENA_CAPACITY_256MB,
        .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
        .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4MB
    });
    return ha;
}
```

 **2. Growth Monitoring**
```c
// Track growth patterns to optimize configuration
typedef struct GrowthMonitor {
    size_t growth_count;
    size_t total_growth_bytes;
    size_t largest_allocation;
    double avg_growth_size;
} GrowthMonitor;

void monitor_growth(Arena *arena, GrowthMonitor *monitor) {
#ifdef ARENA_LOGGING
    // Parse ARENA_LOG output to track growth
    // Or add custom logging in arena_grow()
#endif
}
```

**3. Dynamic Growth Adjustment**
```c
// Adjust growth factor based on usage patterns
void adjust_growth_factor(Arena *arena, GrowthMonitor *monitor) {
    if (arena->growth_contract != ARENA_GROWTH_CONTRACT_CHUNKY) return;
    
    if (monitor->avg_growth_size < ARENA_CAPACITY_64KB) {
        // Many small allocations → smaller chunks
        arena->growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_16KB;
    } else if (monitor->avg_growth_size > ARENA_CAPACITY_1MB) {
        // Few large allocations → larger chunks
        arena->growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4MB;
    }
}
```

**Performance Tips**

1. **Fixed Strategy:**
   - Use for known maximum sizes
   - Perfect for temporary/scratch memory
   - Reset frequently instead of destroying

2. **Realloc Strategy:**
   - Use 2X growth for general purpose
   - Consider 4X growth if many growth events expected
   - Use with `ARENA_FLAG_DEBUG` to monitor growth patterns

3. **Chunky Strategy:**
   - Match chunk size to typical allocation size
   - Use `ArenaMemory` struct to track allocations across growth
   - Consider cache line size (64B) when choosing chunk sizes

---

**_Common Pitfalls_**

1. **Fixed with wrong size:**
   ```c
   // BAD: Underestimated capacity
   ArenaConfig bad = {
       .capacity = ARENA_CAPACITY_64KB,
       .max_capacity = ARENA_CAPACITY_64KB,
       .growth_contract = ARENA_GROWTH_CONTRACT_FIXED
   };
   // Fails when needs >64KB
   
   // GOOD: Add buffer
   ArenaConfig good = {
       .capacity = ARENA_CAPACITY_128KB,  // 2x estimated max
       .max_capacity = ARENA_CAPACITY_128KB,
       .growth_contract = ARENA_GROWTH_CONTRACT_FIXED
   };
   ```

2. **Realloc with aggressive growth:**
   ```c
   // BAD: Too aggressive
   ArenaConfig bad = {
       .capacity = ARENA_CAPACITY_1MB,
       .max_capacity = ARENA_CAPACITY_1GB,
       .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
       .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_8X  // Jumps too fast!
   };
   
   // GOOD: Conservative growth
   ArenaConfig good = {
       .capacity = ARENA_CAPACITY_1MB,
       .max_capacity = ARENA_CAPACITY_64MB,
       .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
       .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X  // Double each time
   };
   ```

3. **Chunky with wrong chunk size:**
   ```c
   // BAD: Mismatched chunk size
   ArenaConfig bad = {
       .capacity = ARENA_CAPACITY_4KB,
       .max_capacity = ARENA_CAPACITY_1GB,
       .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
       .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4KB  // Too small for 1GB!
   };
   
   // GOOD: Appropriate chunk size
   ArenaConfig good = {
       .capacity = ARENA_CAPACITY_4KB,
       .max_capacity = ARENA_CAPACITY_1GB,
       .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
       .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_64KB  // Better for large total
   };
   ```

**Summary**

Choosing the right growth strategy is critical for arena performance and memory efficiency:

- **Fixed:** When you know exact maximum size and want maximum speed
- **Realloc:** When you need contiguous memory and moderate growth
- **Chunky:** When you need fast growth and can handle non-contiguous memory



