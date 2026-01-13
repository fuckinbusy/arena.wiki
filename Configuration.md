# Arena Configuration

---

**_ArenaConfig Explained_**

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
