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

---

**_# Alignment options_**

**Overview**

Alignment is critical for memory performance, especially with modern CPUs and SIMD instructions. Arena provides comprehensive alignment control to optimize memory access patterns, prevent false sharing, and enable hardware acceleration.

---

**Basic Alignment Concept**

**What is alignment?**
Memory alignment means data addresses are multiples of specific values (2, 4, 8, 16, etc.). Proper alignment:

- Improves CPU cache performance
- Enables SIMD instructions
- Prevents segmentation faults on some architectures
- Reduces memory access latency

**Example:**
```c
// Properly aligned:
int *p = arena_alloc_raw(&arena, sizeof(int), 4);
// p % 4 == 0 (address divisible by 4)

// Misaligned (may cause performance penalty or crash):
int *p = (int*)((char*)arena_alloc_raw(&arena, sizeof(int), 1) + 1);
// p % 4 == 1 (not divisible by 4)
```
---

_**Alignment Constants**_

**Standard Alignments**
```c
typedef enum ArenaAlignment : uint32_t {
    // Power-of-two alignments
    ARENA_ALIGN_2B      = 2,
    ARENA_ALIGN_4B      = 4,
    ARENA_ALIGN_8B      = 8,
    ARENA_ALIGN_16B     = 16,
    ARENA_ALIGN_32B     = 32,
    ARENA_ALIGN_64B     = 64,
    ARENA_ALIGN_128B    = 128,
    ARENA_ALIGN_256B    = 256,
    ARENA_ALIGN_512B    = 512,
    
    // Default recommendation
    ARENA_ALIGN_DEFAULT = ARENA_ALIGN_16B,
    
    // SIMD alignments
    ARENA_ALIGN_SIMD_MMX       = 8,     // MMX (64-bit)
    ARENA_ALIGN_SIMD_SSE       = 16,    // SSE (128-bit)
    ARENA_ALIGN_SIMD_AVX       = 32,    // AVX (256-bit)
    ARENA_ALIGN_SIMD_AVX512    = 512,   // AVX-512 (512-bit)
    
    // Cache line optimizations
    ARENA_ALIGN_SIMD_CACHELINE = 64,    // x86/ARM cache line
    ARENA_ALIGN_CACHELINE      = 64,    // Same as above
} ArenaAlignment;
```
---

**_Using Alignments_**

**1. Basic Type Alignment**

```c
// Basic types with natural alignment
char *c   = arena_alloc_raw(&arena, 100, ARENA_ALIGN_2B);     // 2-byte alignment
short *s  = arena_alloc_raw(&arena, 100, ARENA_ALIGN_2B);     // 2-byte alignment  
int *i    = arena_alloc_raw(&arena, 100, ARENA_ALIGN_4B);     // 4-byte alignment
long *l   = arena_alloc_raw(&arena, 100, ARENA_ALIGN_8B);     // 8-byte alignment
float *f  = arena_alloc_raw(&arena, 100, ARENA_ALIGN_4B);     // 4-byte alignment
double *d = arena_alloc_raw(&arena, 100, ARENA_ALIGN_8B);     // 8-byte alignment

// Using alignof() (C11/C++11)
int *i2    = arena_alloc_raw(&arena, 100, alignof(int));      // Natural alignment
double *d2 = arena_alloc_raw(&arena, 100, alignof(double));   // Natural alignment
```

**2. Structure Alignment**

```c
// Struct with mixed types
typedef struct {
    char a;      // 1 byte
    int b;       // 4 bytes (needs 4-byte alignment)
    double c;    // 8 bytes (needs 8-byte alignment)
} MixedStruct;

// Get struct's natural alignment
MixedStruct *ms = arena_alloc_raw(&arena, sizeof(MixedStruct), alignof(MixedStruct));

// Or specify manually (usually 8 for this struct)
MixedStruct *ms2 = arena_alloc_raw(&arena, sizeof(MixedStruct), ARENA_ALIGN_8B);
```

**3. SIMD Alignment for Performance**

```c
// SSE operations require 16-byte alignment
typedef float v4sf __attribute__((vector_size(16)));  // SSE vector
v4sf *sse_data = arena_alloc_raw(&arena, 
                                 sizeof(v4sf) * 100, 
                                 ARENA_ALIGN_SIMD_SSE);  // Must be 16-byte aligned

// AVX operations require 32-byte alignment  
typedef double v4df __attribute__((vector_size(32)));  // AVX vector
v4df *avx_data = arena_alloc_raw(&arena,
                                sizeof(v4df) * 100,
                                ARENA_ALIGN_SIMD_AVX);  // Must be 32-byte aligned

// AVX-512 requires 64-byte alignment (or 512 for some operations)
typedef float v16sf __attribute__((vector_size(64)));  // AVX-512 vector
v16sf *avx512_data = arena_alloc_raw(&arena,
                                     sizeof(v16sf) * 100,
                                     ARENA_ALIGN_SIMD_AVX512);  // 64-byte alignment
```
---

_**Alignment Enforcement Flag**_

`ARENA_FLAG_ENFORCE_ALIGNMENT`

When this flag is set, **all allocations are forced to cache line alignment (64 bytes)**, regardless of the alignment parameter.

```c
ArenaConfig config = {
    .capacity = ARENA_CAPACITY_1MB,
    .flags = ARENA_FLAG_ENFORCE_ALIGNMENT  // Force 64-byte alignment
};

Arena arena = arena_create_ex(config);

// Even if you request 1-byte alignment:
char *c = arena_alloc_raw(&arena, 10, 1);
// Actually gets 64-byte alignment!

// Check alignment:
printf("Alignment: %zu\n", (uintptr_t)c % 64);  // Will print 0
```

**Use Cases:**

- Multi-threaded applications (prevents false sharing)
- Performance-critical code
- When unsure about optimal alignment

**Performance Impact:**

- Prevents false sharing (major performance win in multi-threaded code)
- Wastes memory (up to 63 bytes per allocation)
- May reduce cache efficiency for small allocations

**False Sharing Example:**
```c
// Without enforced alignment (BAD):
typedef struct {
    int counter1;  // Thread 1 writes here
    int counter2;  // Thread 2 writes here  
} Counters;

Counters *c = arena_alloc_raw(&arena, sizeof(Counters), alignof(Counters));
// Both counters likely share same cache line
// Writing to counter1 invalidates cache line for thread 2

// With enforced alignment (GOOD):
ArenaConfig config = {.flags = ARENA_FLAG_ENFORCE_ALIGNMENT};
Arena arena = arena_create_ex(config);

Counters *c = arena_alloc_raw(&arena, sizeof(Counters), alignof(Counters));
// Each counter gets its own cache line
// No false sharing between threads
```
---

**_Cache Line Alignment_**

**Why 64 Bytes?**

Modern CPU cache lines are typically 64 bytes:
- x86 (Intel/AMD): 64 bytes
- ARM: 32 or 64 bytes (usually 64 on newer)
- PowerPC: 128 bytes (but Arena uses 64 for compatibility)

**Benefits:**

1. **Prevents false sharing** in multi-threaded code
2. **Optimizes cache utilization**
3. **Aligned memory accesses are faster**

```c
// Cache-aligned data structures
typedef struct {
    int data[16];                   // 64 bytes total
    char padding[64 - sizeof(int) * 16];  // Explicit padding
} CacheAlignedData;

// Or use Arena's alignment:
CacheAlignedData *d = arena_alloc_raw(&arena, 
                                      sizeof(CacheAlignedData), 
                                      ARENA_ALIGN_CACHELINE);
```
---

_**Alignment in Practice**_

**1. Game Development (SIMD Heavy)**

```c
// Game engine with SIMD optimizations
typedef struct GameMemory {
    Arena transform_arena;      // For matrix/vector math (SIMD aligned)
    Arena physics_arena;        // For physics data (cache aligned)
    Arena general_arena;        // For general data (default alignment)
} GameMemory;

void init_game_memory(GameMemory *mem) {
    // Transform data needs SIMD alignment
    mem->transform_arena = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_4MB,
        .flags = ARENA_FLAG_ENFORCE_ALIGNMENT  // Force cache line
    });
    
    // Physics data benefits from cache alignment
    mem->physics_arena = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_16MB,
        .flags = ARENA_FLAG_ENFORCE_ALIGNMENT
    });
    
    // General data uses default alignment
    mem->general_arena = arena_create(ARENA_CAPACITY_64MB);
}

// Allocate SIMD data
typedef float Matrix4x4[4][4] __attribute__((aligned(16)));
Matrix4x4 *matrices = arena_alloc_raw(&mem->transform_arena,
                                      sizeof(Matrix4x4) * 1000,
                                      ARENA_ALIGN_SIMD_SSE);
```

**2. Scientific Computing**

```c
// Matrix operations with AVX
void matrix_multiply_avx(Arena *scratch, 
                         const float *a, const float *b, 
                         float *result, int n) {
    // Temporary buffer for AVX operations
    float *temp = arena_alloc_raw(scratch,
                                  n * n * sizeof(float),
                                  ARENA_ALIGN_SIMD_AVX);  // 32-byte alignment
    
    // AVX instructions require proper alignment
    // _mm256_load_ps() will crash on unaligned addresses!
}
```

**3. Multi-threaded Server**

```c
// Web server with per-connection counters
typedef struct ConnectionStats {
    uint64_t bytes_sent;
    uint64_t bytes_received;
    uint32_t request_count;
    // ... other stats
} ConnectionStats;

ArenaConfig stats_config = {
    .capacity = ARENA_CAPACITY_1MB,
    .flags = ARENA_FLAG_ENFORCE_ALIGNMENT  // Prevent false sharing
};

Arena stats_arena = arena_create_ex(stats_config);

// Each connection gets cache-aligned stats
ConnectionStats *conn_stats = arena_alloc_array(&stats_arena, 
                                                MAX_CONNECTIONS, 
                                                ConnectionStats);

// Now threads can update their stats without cache contention
```
---

**_Alignment Macros and Functions_**

**Helper Macros**

```c
// Calculate padding needed for alignment
#define ALIGN_PADDING(ptr, alignment) \
    ((alignment - ((uintptr_t)(ptr) & (alignment - 1))) & (alignment - 1))

// Align pointer upward
#define ALIGN_UP(ptr, alignment) \
    ((void *)(((uintptr_t)(ptr) + (alignment - 1)) & ~(alignment - 1)))

// Check if pointer is aligned
#define IS_ALIGNED(ptr, alignment) \
    (((uintptr_t)(ptr) & (alignment - 1)) == 0)
```

**Internal Alignment Functions**

Arena uses these internal functions:

```c
// Check if value is power of two (required for alignment)
_ARENA_FORCE_INLINE bool _arena_is_pow2(size_t value) {
    return ((value > 0) && ((value & (value - 1)) == 0));
}

// Check if address is aligned
_ARENA_FORCE_INLINE bool _arena_is_aligned_to(arena_size_t value, size_t alignment) {
    return (alignment > 0) && ((value % alignment) == 0);
}

// Align address upward
_ARENA_FORCE_INLINE arena_size_t _arena_align_up(arena_size_t value, size_t alignment) {
    if (alignment == 0) return value;  // Prevents UB
    return (_arena_sadd(value, alignment - 1, ARENA_U64_MAX)) & ~(alignment - 1);
}
```
---

_**Alignment and Memory Wastage**_

**Understanding Wasted Bytes**

When you allocate with alignment > 1, Arena may need to skip bytes to reach the next aligned address:

```c
// Example: Current offset = 61, request 8 bytes with 16-byte alignment
// Memory layout:
// [used][used][used][used][used][used][used][used][used][used][used][used][used]
// Offset 61 ↑
// Need 16-byte alignment → next multiple of 16 is 64
// Skip bytes 61, 62, 63 (3 bytes wasted)
// Start allocation at byte 64
```

**Tracking Wastage:**
```c
ArenaConfig config = {
    .capacity = ARENA_CAPACITY_1MB,
    .flags = ARENA_FLAG_DEBUG  // Track alignment wastage
};

Arena arena = arena_create_ex(config);

// Make some allocations with different alignments
arena_alloc_raw(&arena, 100, 4);   // Some wastage
arena_alloc_raw(&arena, 100, 16);  // More wastage
arena_alloc_raw(&arena, 100, 64);  // Most wastage

printf("Total bytes lost to alignment: %llu\n", arena.debug.bytes_lost);
```

**Minimizing Alignment Waste**

1. **Group allocations by alignment:**
   ```c
   // BAD: Mixed alignments cause more waste
   arena_alloc_raw(&arena, 10, 1);
   arena_alloc_raw(&arena, 100, 16);  // May need to skip many bytes
   
   // GOOD: Group by alignment
   arena_alloc_raw(&arena, 100, 16);
   arena_alloc_raw(&arena, 10, 1);    // Can fit in leftover space
   ```

2. **Use appropriate alignment:**
   ```c
   // BAD: Over-aligning small data
   char name[32];
   arena_alloc_raw(&arena, 32, 64);  // Wastes up to 63 bytes
   
   // GOOD: Use natural alignment
   arena_alloc_raw(&arena, 32, 1);   // No waste for strings
   ```

3. **Consider structure packing:**
   ```c
   // BAD: Poorly packed structure
   typedef struct {
       char a;
       double b;  // Needs 8-byte alignment
       char c;
   } BadStruct;  // Size = 24 bytes (50% waste!)
   
   // GOOD: Reorder fields
   typedef struct {
       double b;  // 8-byte aligned
       char a;
       char c;
   } GoodStruct;  // Size = 16 bytes (25% waste)
   ```
---

_**Platform-Specific Alignment**_

**x86/x86-64**
- Minimum alignment: 1 byte (but unaligned access is slow)
- Recommended: 16 bytes for SSE, 32 for AVX, 64 for AVX-512
- Cache line: 64 bytes

**ARM (32-bit)**
- Minimum alignment: 4 bytes for words
- Unaligned access may cause faults
- Recommended: 8 bytes for doubles

**ARM64**
- Minimum alignment: 8 bytes
- Supports unaligned access but with performance penalty
- Cache line: 64 bytes

**PowerPC**
- Minimum alignment: 4 bytes
- Unaligned access causes alignment exceptions
- Cache line: 128 bytes (but Arena uses 64 for compatibility)

---

_**Common Alignment Patterns**_

**Pattern 1: SIMD Data Structures**

```c
// Structure-of-Arrays (SoA) for SIMD
typedef struct ParticleSystem {
    // Each array separately aligned for SIMD
    float *position_x;    // SIMD aligned
    float *position_y;    // SIMD aligned
    float *velocity_x;    // SIMD aligned
    float *velocity_y;    // SIMD aligned
    float *mass;          // SIMD aligned
    int count;
} ParticleSystem;

ParticleSystem ps_create(Arena *arena, int capacity) {
    ParticleSystem ps = {0};
    ps.count = capacity;
    
    // Allocate with SIMD alignment
    ps.position_x = arena_alloc_raw(arena, capacity * sizeof(float), ARENA_ALIGN_SIMD_SSE);
    ps.position_y = arena_alloc_raw(arena, capacity * sizeof(float), ARENA_ALIGN_SIMD_SSE);
    ps.velocity_x = arena_alloc_raw(arena, capacity * sizeof(float), ARENA_ALIGN_SIMD_SSE);
    ps.velocity_y = arena_alloc_raw(arena, capacity * sizeof(float), ARENA_ALIGN_SIMD_SSE);
    ps.mass = arena_alloc_raw(arena, capacity * sizeof(float), ARENA_ALIGN_SIMD_SSE);
    
    return ps;
}
```

**Pattern 2: Thread-Local Storage**

```c
// Per-thread data aligned to prevent false sharing
typedef struct ThreadData {
    int thread_id;
    uint64_t local_counter;
    void *local_buffer;
    // ... other thread-local data
} ThreadData;

ArenaConfig thread_config = {
    .capacity = ARENA_CAPACITY_64KB,
    .flags = ARENA_FLAG_ENFORCE_ALIGNMENT  // Each thread gets own cache line
};

// Create per-thread arenas
Arena thread_arenas[MAX_THREADS];
for (int i = 0; i < MAX_THREADS; i++) {
    thread_arenas[i] = arena_create_ex(thread_config);
    ThreadData *td = arena_alloc_struct(&thread_arenas[i], ThreadData);
    td->thread_id = i;
}
```

**Pattern 3: Memory Pools with Different Alignments**

```c
typedef struct MemoryPool {
    Arena small_pool;    // 8-byte alignment
    Arena medium_pool;   // 16-byte alignment  
    Arena large_pool;    // 64-byte alignment
} MemoryPool;

MemoryPool pool_create() {
    MemoryPool pool = {0};
    
    pool.small_pool = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_64KB,
        .max_capacity = ARENA_CAPACITY_1MB
        // Default alignment (no flag)
    });
    
    pool.medium_pool = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_256KB,
        .max_capacity = ARENA_CAPACITY_4MB,
        .flags = ARENA_FLAG_ENFORCE_ALIGNMENT  // Force 64-byte
    });
    
    pool.large_pool = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_1MB,
        .max_capacity = ARENA_CAPACITY_16MB,
        .flags = ARENA_FLAG_ENFORCE_ALIGNMENT  // Force 64-byte
    });
    
    return pool;
}

void *pool_alloc(MemoryPool *pool, size_t size) {
    if (size <= 64) {
        return arena_alloc_raw(&pool->small_pool, size, 8);
    } else if (size <= 4096) {
        return arena_alloc_raw(&pool->medium_pool, size, 16);
    } else {
        return arena_alloc_raw(&pool->large_pool, size, 64);
    }
}
```
---

_**Debugging Alignment Issues**_

**Common Problems and Solutions**

1. **Segmentation Faults with SIMD:**
   ```c
   // CRASH: Unaligned access with SSE
   float *data = arena_alloc_raw(&arena, 100 * sizeof(float), 1);
   __m128 vec = _mm_load_ps(data);  // CRASH if data not 16-byte aligned
   
   // FIX: Use proper alignment
   float *data = arena_alloc_raw(&arena, 100 * sizeof(float), ARENA_ALIGN_SIMD_SSE);
   __m128 vec = _mm_load_ps(data);  // OK - properly aligned
   ```

2. **Performance Issues from False Sharing:**
   ```c
   // SLOW: Counters share cache line
   typedef struct {
       int counter_a;  // Thread 1
       int counter_b;  // Thread 2
   } Counters;
   
   // FIX: Align to cache line
   typedef struct {
       alignas(64) int counter_a;  // Thread 1
       alignas(64) int counter_b;  // Thread 2  
   } AlignedCounters;
   
   // Or use Arena's enforcement flag
   ArenaConfig config = {.flags = ARENA_FLAG_ENFORCE_ALIGNMENT};
   ```

3. **Excessive Memory Waste:**
   ```c
   // WASTEFUL: Many small allocations with large alignment
   for (int i = 0; i < 1000; i++) {
       char *name = arena_alloc_raw(&arena, 32, 64);  // 64-byte alignment
       // Wastes ~32 bytes per allocation
   }
   
   // BETTER: Batch allocations
   char *all_names = arena_alloc_raw(&arena, 1000 * 32, 1);
   for (int i = 0; i < 1000; i++) {
       char *name = &all_names[i * 32];
   }
   ```

**Debug Tools**

1. **Alignment Validation:**
   ```c
   void validate_alignment(void *ptr, size_t alignment, const char *name) {
       if (((uintptr_t)ptr & (alignment - 1)) != 0) {
           fprintf(stderr, "ERROR: %s not %zu-byte aligned! Address: %p\n",
                   name, alignment, ptr);
       }
   }
   
   float *data = arena_alloc_raw(&arena, 100 * sizeof(float), 16);
   validate_alignment(data, 16, "SIMD data");
   ```

2. **Memory Layout Visualization:**
   ```c
   void visualize_memory(Arena *arena) {
       printf("Arena memory layout:\n");
       for (ArenaChunk *chunk = arena->head_chunk; chunk; chunk = chunk->next) {
           printf("Chunk %p: capacity=%llu, offset=%llu\n",
                  chunk, chunk->capacity, chunk->offset);
           
           // Show alignment gaps
           uint8_t *base = chunk->base;
           for (arena_size_t i = 0; i < chunk->offset; i++) {
               if (i % 64 == 0) printf("\n[%04llx] ", i);
               printf("%02x ", base[i]);
           }
           printf("\n");
       }
   }
   ```

_**Best Practices Summary**_

1. **Use `alignof()`** for natural type alignment
2. **Use SIMD alignments** (16, 32, 64) for vector operations
3. **Enable `ARENA_FLAG_ENFORCE_ALIGNMENT`** for multi-threaded code
4. **Group allocations** by alignment to minimize waste
5. **Monitor alignment waste** with `ARENA_FLAG_DEBUG`
6. **Consider cache lines** (64 bytes) for performance-critical data
7. **Validate alignments** in debug builds
8. **Use appropriate alignment** - don't over-align unnecessarily

_**Complete Example**_

```c
#include <stdio.h>
#include <immintrin.h>  // For SIMD intrinsics
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main() {
    // Create arenas with different alignment strategies
    ArenaConfig simd_config = {
        .capacity = ARENA_CAPACITY_1MB,
        .max_capacity = ARENA_CAPACITY_16MB,
        .flags = ARENA_FLAG_ENFORCE_ALIGNMENT  // Force cache line
    };
    
    ArenaConfig general_config = {
        .capacity = ARENA_CAPACITY_4MB,
        .max_capacity = ARENA_CAPACITY_64MB
        // Default alignment
    };
    
    Arena simd_arena = arena_create_ex(simd_config);
    Arena general_arena = arena_create_ex(general_config);
    
    // SIMD data (properly aligned)
    float *vector_data = arena_alloc_raw(&simd_arena, 
                                         1024 * sizeof(float), 
                                         ARENA_ALIGN_SIMD_AVX);
    
    // Use AVX instructions (require 32-byte alignment)
    __m256 a = _mm256_load_ps(vector_data);      // Safe - properly aligned
    __m256 b = _mm256_load_ps(vector_data + 8);  // Safe - properly aligned
    
    // General data
    char *strings = arena_alloc_raw(&general_arena, 4096, 1);  // No alignment needed
    int *numbers = arena_alloc_raw(&general_arena, 1000 * sizeof(int), alignof(int));
    
    // Multi-threaded data (cache line aligned)
    typedef struct {
        alignas(64) long counter;
        char padding[64 - sizeof(long)];  // Explicit padding
    } ThreadCounter;
    
    ThreadCounter *counters = arena_alloc_array(&simd_arena, 
                                               8,  // One per CPU core
                                               ThreadCounter);
    
    // Verify alignments
    printf("Vector data alignment: %s\n", 
           ((uintptr_t)vector_data % 32 == 0) ? "OK" : "BAD");
    printf("Counters alignment: %s\n",
           ((uintptr_t)counters % 64 == 0) ? "OK" : "BAD");
    
    // Clean up
    arena_destroy(&simd_arena);
    arena_destroy(&general_arena);
    
    return 0;
}
```

