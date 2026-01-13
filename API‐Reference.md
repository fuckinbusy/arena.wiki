# Complete Data Structures List

_**Core Structures**_

```Arena```

The main arena structure that manages all memory allocations.

```C
typedef struct Arena {
    arena_size_t        reserved;        // Memory reserved for user data
    arena_size_t        max_capacity;    // Maximum arena capacity
    arena_size_t        growth_factor;   // Growth factor (depends on contract)
    ArenaGrowthContract growth_contract; // Growth strategy
    ArenaFlag           flags;           // Arena behavior flags
    ArenaError          error;           // Current error state
    uint32_t            alloc_type;      // How arena memory was allocated
    arena_size_t        epoch;           // Incremented on reset for invalidation
    
    ArenaChunk          *head_chunk;     // First chunk in list
    ArenaChunk          *last_chunk;     // Current/last chunk in list
    
    ArenaDebugInfo      debug;           // Debug information
} Arena;
```
**Fields**:

* ```reserved```: Total memory reserved across all chunks (bytes available for user data)
* ```max_capacity```: Maximum allowed capacity (0 = unlimited)
* ```growth_factor```: How much to grow when needed (depends on ```growth_contract```)
* ```growth_contract```: Growth strategy (```ARENA_GROWTH_CONTRACT_*```)
* ```flags```: Behavior flags (```ARENA_FLAG_*```)
* ```error```: Last error that occurred (```ARENA_ERROR_*```)
* ```alloc_type```: Allocation method (```ARENA_ALLOC_TYPE_*```)
* ```epoch```: Incremented on reset to invalidate old pointers
* ```head_chunk```: Pointer to first memory chunk
* ```last_chunk```: Pointer to current/last memory chunk
* ```debug```: Debug information (only valid when ```ARENA_FLAG_DEBUG``` is set)
---

```ArenaChunk```

Represents a single block of memory in the arena.

```C
typedef struct ArenaChunk {
    struct ArenaChunk  *next;      // Pointer to next chunk (NULL for last)
    arena_size_t       capacity;   // Total capacity of this chunk
    arena_size_t       offset;     // Current allocation offset
    uint8_t            base[];     // Flexible array member for actual memory
} ArenaChunk;
```
**Fields**:

* ```next```: Linked list pointer to next chunk (NULL if this is the last chunk)
* ```capacity```: Total size of usable memory in this chunk (bytes)
* ```offset```: Current allocation position within this chunk
* ```base```: Start of usable memory (zero-length array at end of struct)

---
```ArenaMemory```

Metadata structure returned by arena_alloc() to track allocations.
```C
typedef struct ArenaMemory {
    ArenaChunk   *chunk;    // Pointer to containing chunk
    void         *data;     // Pointer to allocated data
    size_t       alignment; // Alignment used for allocation
    arena_size_t offset;    // Offset from chunk base to data
    arena_size_t size;      // Size of allocated memory
    arena_size_t epoch;     // Arena epoch when allocated
} ArenaMemory;
```
**Fields**:

* ```chunk```: Pointer to chunk containing this allocation
* ```data```: Pointer to allocated memory (may be invalid after arena growth)
* ```alignment```: Alignment requirement used
* ```offset```: Byte offset from ```chunk->base``` to data
* ```size```: Size of allocation in bytes
* ```epoch```: Arena epoch at allocation time (for validation)

**Note**: Use ```arena_memory_resolve()``` to get valid pointer after arena growth.

---

```ArenaMark```

Bookmark for saving and restoring arena state.
```C
typedef struct ArenaMark {
    ArenaChunk   *chunk;    // Chunk pointer at mark time
    arena_size_t offset;    // Offset within chunk at mark time
    arena_size_t epoch;     // Arena epoch at mark time
} ArenaMark;
```
**Fields**:

* ```chunk```: Chunk pointer when mark was created
* ```offset```: Allocation offset when mark was created
* ```epoch```: Arena epoch when mark was created
* ```Purpose```: Used with arena_mark() and arena_restore() for temporary allocations.

**Purpose**: Used with ```arena_mark()``` and ```arena_restore()``` for temporary allocations.
---

```ArenaConfig```

Configuration structure for arena creation.
```C
typedef struct ArenaConfig {
    arena_size_t        capacity;        // Initial capacity
    arena_size_t        max_capacity;    // Maximum capacity (0 = unlimited)
    ArenaGrowthContract growth_contract; // Growth strategy
    size_t              growth_factor;   // Growth factor (contract-specific)
    ArenaFlag           flags;           // Arena behavior flags
} ArenaConfig;
```
**Fields**:

* ```capacity```: Initial arena capacity (use ```ARENA_CAPACITY_*``` macros)
* ```max_capacity```: Maximum allowed capacity (0 = no limit)
* ```growth_contract```: Growth strategy (```ARENA_GROWTH_CONTRACT_*```)
* ```growth_factor```: How much to grow (interpretation depends on contract)
* ```flags```: Behavior flags (```ARENA_FLAG_*```)
---
```ArenaDebugInfo```

Debug information structure (only populated when ```ARENA_FLAG_DEBUG``` is set).
```C
typedef struct ArenaDebugInfo {
    uint8_t      *end;              // Address to end of last allocated block
    arena_size_t bytes_lost;        // Total bytes lost to alignment
    size_t       total_allocations; // Total number of allocations made
} ArenaDebugInfo;
```
**Fields**:

* end: Pointer to end of most recent allocation
* bytes_lost: Cumulative bytes lost due to alignment padding
* total_allocations: Count of all arena_alloc* calls
---
**_Enumeration Types_**

```ArenaGrowthContract```

Defines how the arena grows when full.
```C
typedef enum ArenaGrowthContract : uint32_t {
    ARENA_GROWTH_CONTRACT_FIXED       = 0,  // Fixed size, no growth
    ARENA_GROWTH_CONTRACT_REALLOC     = 2,  // Reallocate single chunk
    ARENA_GROWTH_CONTRACT_CHUNKY      = 4,  // Add new chunks
} ArenaGrowthContract;
```
**Values**:

* ```ARENA_GROWTH_CONTRACT_FIXED```: Arena cannot grow (returns NULL when full)
* ```ARENA_GROWTH_CONTRACT_REALLOC```: Single chunk grows via realloc()
* ```ARENA_GROWTH_CONTRACT_CHUNKY```: Adds new chunks when needed
---
```ArenaGrowthFactor```

Defines growth factors for different contracts.
```C
typedef enum ArenaGrowthFactor : uint32_t {
    ARENA_GROWTH_FACTOR_NONE          = 0x0,    // No growth (fixed)
    
    // For REALLOC contract (multiplication factors)
    ARENA_GROWTH_FACTOR_REALLOC_2X    = 0x2,    // Double size
    ARENA_GROWTH_FACTOR_REALLOC_4X    = 0x4,    // Quadruple size
    ARENA_GROWTH_FACTOR_REALLOC_8X    = 0x8,    // 8x size
    
    // For CHUNKY contract (chunk sizes)
    ARENA_GROWTH_FACTOR_CHUNKY_512B   = 0x200,
    ARENA_GROWTH_FACTOR_CHUNKY_1KB    = 0x400,
    ARENA_GROWTH_FACTOR_CHUNKY_2KB    = 0x800,
    ARENA_GROWTH_FACTOR_CHUNKY_4KB    = 0x1000,
    ARENA_GROWTH_FACTOR_CHUNKY_8KB    = 0x2000,
    ARENA_GROWTH_FACTOR_CHUNKY_16KB   = 0x4000,
    ARENA_GROWTH_FACTOR_CHUNKY_32KB   = 0x8000,
    ARENA_GROWTH_FACTOR_CHUNKY_64KB   = 0x10000,
    ARENA_GROWTH_FACTOR_CHUNKY_128KB  = 0x20000,
    ARENA_GROWTH_FACTOR_CHUNKY_256KB  = 0x40000,
    ARENA_GROWTH_FACTOR_CHUNKY_512KB  = 0x80000,
    ARENA_GROWTH_FACTOR_CHUNKY_1MB    = 0x100000,
    ARENA_GROWTH_FACTOR_CHUNKY_2MB    = 0x200000,
    ARENA_GROWTH_FACTOR_CHUNKY_MAX    = ARENA_GROWTH_FACTOR_CHUNKY_2MB,
    ARENA_GROWTH_FACTOR_CHUNKY_MIN    = ARENA_GROWTH_FACTOR_CHUNKY_512B,
} ArenaGrowthFactor;
```
---
```ArenaAlignment```

Predefined alignment constants.
```C
typedef enum ArenaAlignment : uint32_t {
    // Standard alignments
    ARENA_ALIGN_2B      = 2,
    ARENA_ALIGN_4B      = 4,
    ARENA_ALIGN_8B      = 8,
    ARENA_ALIGN_16B     = 16,
    ARENA_ALIGN_32B     = 32,
    ARENA_ALIGN_64B     = 64,
    ARENA_ALIGN_128B    = 128,
    ARENA_ALIGN_256B    = 256,
    ARENA_ALIGN_512B    = 512,
    ARENA_ALIGN_DEFAULT = ARENA_ALIGN_16B,
    
    // SIMD alignments
    ARENA_ALIGN_SIMD_MMX       = 8,
    ARENA_ALIGN_SIMD_SSE       = 16,
    ARENA_ALIGN_SIMD_AVX       = 32,
    ARENA_ALIGN_SIMD_CACHELINE = 64,
    ARENA_ALIGN_SIMD_AVX512    = 512,

    // Cache line alignment
    ARENA_ALIGN_CACHELINE = 64,
} ArenaAlignment;
```
---
```ArenaFlag```

Behavior flags for arena configuration.

```C
typedef enum ArenaFlag {
    ARENA_FLAG_NONE              = 0,      // No special behavior
    ARENA_FLAG_FILLZEROES        = 1,      // Fill new memory with zeros
    ARENA_FLAG_DEBUG             = 1 << 1, // Enable debug information
    ARENA_FLAG_ENFORCE_ALIGNMENT = 1 << 2, // Force cache line alignment
    ARENA_FLAG_RESET_AFTER_GROW  = 1 << 3, // Reset after automatic growth
} ArenaFlag;
```
**Values**:

* ```ARENA_FLAG_NONE```: Default behavior
* ```ARENA_FLAG_FILLZEROES```: All new allocations are zero-initialized
* ```ARENA_FLAG_DEBUG```: Collect debug statistics
* ```ARENA_FLAG_ENFORCE_ALIGNMENT```: Force all allocations to cache line alignment
* ```ARENA_FLAG_RESET_AFTER_GROW```: Automatically reset arena after it grows

---

```ArenaError```

Error codes for arena operations.
```C
typedef enum ArenaError {
    ARENA_ERROR_NONE = 0,               // No error
    ARENA_ERROR_OOM,                    // Out of memory
    ARENA_ERROR_INVALID_ALIGNMENT,      // Alignment not power of 2
} ArenaError;
```

---

_**Typedefs and Type Aliases**_

```arena_size_t```

Type used for size measurements throughout the arena.
```C
typedef uint64_t arena_size_t;
#define ARENA_SIZE_FMT "%llu"  // Format specifier for printf
```
---
```arena_ptr_t```

Type for pointer arithmetic and alignment calculations.
```C
typedef uintptr_t arena_ptr_t;
```

Purpose: Used internally for safe pointer arithmetic.

---

_**Platform Configuration**_

Platform Detection Macros
```C
#define _ARENA_PLATFORM_LIBC  0x0
#define _ARENA_PLATFORM_WIN32 0x2
#define _ARENA_PLATFORM_WIN64 0x4
#define _ARENA_PLATFORM_UNIX  0x8

// Automatically detected unless manually defined
#ifndef ARENA_PLATFORM
    #if defined(_WIN32)
        #define ARENA_PLATFORM _ARENA_PLATFORM_WIN32
    #elif defined(_WIN64)
        #define ARENA_PLATFORM _ARENA_PLATFORM_WIN64
    #elif defined(__unix__) || defined(__linux__)
        #define ARENA_PLATFORM _ARENA_PLATFORM_UNIX
    #else
        #define ARENA_PLATFORM _ARENA_PLATFORM_LIBC
    #endif
#endif
```

**Values**:

* _ARENA_PLATFORM_WIN32: 32-bit Windows
* _ARENA_PLATFORM_WIN64: 64-bit Windows
* _ARENA_PLATFORM_UNIX: Unix/Linux systems
* _ARENA_PLATFORM_LIBC: Fallback using standard C library

---

_**Memory Allocation Types**_

**Allocation Type Constants**
``C
#define ARENA_ALLOC_TYPE_SMALL 0x0  // Heap allocation (malloc/free)
#define ARENA_ALLOC_TYPE_BIG   0x1  // Page allocation (mmap/VirtualAlloc)
```
Determination: Based on ```ARENA_PAGE_ALIGN_THRESHOLD``` (default 8192 bytes)

* Smaller than threshold: ```ARENA_ALLOC_TYPE_SMALL``` (malloc)
* Larger than threshold: ```ARENA_ALLOC_TYPE_BIG``` (platform-specific)

---
_**Structure Relationships**_

```C
ArenaConfig
    │
    ▼
Arena
 ├── config : ArenaConfig
 ├── head   ───────────────▶ ArenaChunk ───────▶ ArenaChunk ───────▶ ... (linked list)
 │                             │                     │
 │                             ▼                     ▼
 │                         uint8_t base[]        uint8_t base[]
 │
 ├── debug_info ───────────▶ ArenaDebugInfo
 │                             │
 │                             └── tracks allocations inside ArenaChunk.base[]
 │
 └── current_memory ───────▶ ArenaMemory
                               │
                               ▼
                     points to ArenaChunk.base[] + offset

```
---
_**Size and Alignment Information**_

**Structure Sizes (typical 64-bit system)**:

```Arena```: 80 bytes
```ArenaChunk```: 24 bytes + flexible arra
```ArenaMemory```: 48 bytes
```ArenaMark```: 24 bytes
```ArenaConfig```: 32 bytes
```ArenaDebugInfo```: 24 bytes

**Alignment Requirements:**

* All structures are naturally aligned
* ```ArenaChunk``` is aligned to ```max_align_t```
* ```ArenaMemory.data``` respects requested alignment

---

# _**Complete function list**_

_**Arena Creation and Destruction**_

---

**```arena_create_ex() ```**
```C
static inline Arena arena_create_ex(ArenaConfig config);
```
Creates a new arena with custom configuration.

**Parameters:**

``` config: ArenaConfig ``` structure containing arena settings

**Returns:**

``` Arena ```: Initialized arena instance, or ```ARENA_EMPTY``` on failure
```C
Arena arena = arena_create_ex(arena_config_create(
    ARENA_CAPACITY_1KB,
    ARENA_CAPACITY_8KB,
    ARENA_GROWTH_CONTRACT_FIXED,
    ARENA_GROWTH_FACTOR_NONE,
    ARENA_FLAG_DEBUG
));
```

---

**```arena_create()```**
```C
static inline Arena arena_create(arena_size_t capacity);
```
Creates a new arena with default settings.

**Parameters:**

``` capacity ```: Initial arena capacity in bytes (use ``` ARENA_CAPACITY_* ``` macros)

**Returns:**

``` Arena ```: Initialized  arena instance
```C
// Create a 1MB arena with default settings
Arena arena = arena_create(ARENA_CAPACITY_1MB);
```

---



**```arena_config_create()```**

```C
static inline ArenaConfig arena_config_create(
    arena_size_t capacity,
    arena_size_t max_capacity,
    ArenaGrowthContract contract,
    size_t growth_factor,
    ArenaFlag flags
);
```
Creates an arena configuration structure.

**Parameters:**

* ``` capacity ```: Initial capacity
* ``` max_capacity ```: Maximum capacity (0 for no limit)
* ``` contract ```: Growth strategy (``` ARENA_GROWTH_CONTRACT_* ```)
* ``` growth_factor ```: How much to grow (depends on contract)
* ``` flags ```: Arena behavior flags (``` ARENA_FLAG_* ```)

**Returns**:

``` ArenaConfig ```: Configuration structure
```C
ArenaConfig config = arena_config_create(
    ARENA_CAPACITY_8KB,
    ARENA_CAPACITY_64MB,
    ARENA_GROWTH_CONTRACT_REALLOC,
    ARENA_GROWTH_FACTOR_REALLOC_2X,
    ARENA_FLAG_ENFORCE_ALIGNMENT
);
```
---

**```arena_destroy()```**

```C
static inline void arena_destroy(Arena *arena);
```
Destroys an arena and frees all associated memory.

**Parameters:**

``` arena ```: Pointer to arena to destroy

**Note**: After destruction, the arena should not be used.

``` arena_destroy(&arena); ```

---

_**Memory Allocation Functions**_

---

**```arena_alloc_raw()```**
```C
static inline void *arena_alloc_raw(
    Arena *arena,
    arena_size_t size,
    size_t alignment
);
```
Allocates raw, uninitialized memory from the arena.

**Parameters:**

* ``` arena ```: Pointer to arena
* ``` size ```: Number of bytes to allocate
* ``` alignment ```: Memory alignment requirement (must be power of 2)

**Returns:**

``` void* ```: Pointer to allocated memory, or ``` NULL ``` on failure

```C
// Allocate 100 integers with proper alignment
int *numbers = (int*)arena_alloc_raw(&arena, 100 * sizeof(int), alignof(int));
```

---

**```arena_alloc()```**

```C
static inline ArenaMemory arena_alloc(
    Arena *arena,
    arena_size_t size,
    size_t alignment
);
```

Allocates memory and returns metadata in an ``` ArenaMemory ``` structure.

**Parameters:**

* ``` arena ```: Pointer to arena
* ``` size ```: Number of bytes to allocate
* ``` alignment ```: Memory alignment requiremen

**Returns**:

``` ArenaMemory ```: Structure containing allocation metadata

```C
ArenaMemory mem = arena_alloc(&arena, sizeof(Matrix4x4), 16);
Matrix4x4 *matrix = (Matrix4x4*)mem.data;
```

---



**```arena_alloc_zero_raw()```**

```C
static inline void *arena_alloc_zero_raw(
    Arena *arena,
    arena_size_t size,
    size_t alignment
);
```
Allocates and zero-initializes memory.

**Parameters**:

* ``` arena ```: Pointer to arena
* ``` size ```: Number of bytes to allocate
* ``` alignment ```: Memory alignment requirement

**Returns**:

``` void* ```: Pointer to zero-initialized memory

```C
// Allocate and zero an array
float *zeroed_floats = (float*)arena_alloc_zero_raw(
    &arena, 
    1000 * sizeof(float), 
    alignof(float)
);
```

---

**```arena_alloc_zero()```**

```C
static inline ArenaMemory arena_alloc_zero(
    Arena *arena,
    arena_size_t size,
    size_t alignment
);
```

Allocates, zero-initializes memory and returns metadata.

**Parameters**: 
Same as ``` arena_alloc() ```

**Returns**:

``` ArenaMemory ```: Structure containing allocation metadata

```C
ArenaMemory mem = arena_alloc_zero(&arena, sizeof(ComplexStruct), 16);
ComplexStruct *data = (ComplexStruct*)mem.data; // All zeros
```

---

_**Arena Management Functions**_

---

```arena_reset()```

```C
static inline bool arena_reset(Arena *arena);
```
Resets arena to initial state without freeing memory.

**Parameters**:

``` arena ```: Pointer to arena

**Returns**:

``` bool ```: ``` true ``` on success, ``` false ``` on failure

Note: Invalidates all previous allocations
```C
// Reuse arena for new data
arena_reset(&scratch_arena);
```
---


```arena_grow()```

```C
static inline bool arena_grow(
    Arena *arena,
    arena_size_t required_capacity
);
```
Manually grows the arena to accommodate more memory.

**Parameters**:

* ``` arena ```: Pointer to arena
* ``` required_capacity ```: Minimum new capacity needed

**Returns**:

``` bool ```: ``` true ``` if growth successful, ``` false ``` otherwise

```C
// Double the arena size
if (!arena_grow(&arena, arena.reserved * 2)) {
    printf("Failed to grow arena\n");
}
```
---


**```arena_mark()```**

```C
_ARENA_FORCE_INLINE ArenaMark arena_mark(Arena *arena);
```
Creates a mark at current arena position.

**Parameters**:

``` arena ```: Pointer to arena

Returns:

``` ArenaMark ```: Mark structure for later restoration

```C
ArenaMark start = arena_mark(&arena);
// ... allocations
arena_restore(&arena, start, false); // Roll back
```
---


**``` arena_restore() ```**

```C
static inline bool arena_restore(
    Arena *arena,
    ArenaMark mark,
    bool poison_memory
);
```
Restores arena to a previously marked position.

**Parameters**:

* ```arena```: Pointer to arena
* ```mark```: Mark to restore to
* ```poison_memory```: If ```true```, fills freed memory with poison value


**Returns**:

```bool```: ```true``` on success, ```false``` on failure

```C
ArenaMark mark = arena_mark(&arena);
// Allocate temporary data
char *temp = arena_alloc_raw(&arena, 1024, alignof(char));
// Restore to mark (free temp memory)
arena_restore(&arena, mark, true);
```
---


**```arena_memory_resolve()```**

```C
static inline void *arena_memory_resolve(
    Arena *arena,
    ArenaMemory *memory
);
```
Resolves an ```ArenaMemory``` structure to a valid pointer after arena growth.

**Parameters**:

* ```arena```: Pointer to arena
* ```memory```: Pointer to ```ArenaMemory``` structure

**Returns**:

```void*```: Valid pointer to the memory, or ```NULL``` if invalid

```C
ArenaMemory mem = arena_alloc(&arena, sizeof(Data), 8);
// ... arena grows
Data *data = (Data*)arena_memory_resolve(&arena, &mem);
```

---
_**Utility Functions**_

---

**```arena_memcpy()```**

```C
static inline void *arena_memcpy(
    void *dst,
    const void *src,
    size_t count
);
```
Optimized memory copy function.

**Parameters**:

* ```dst```: Destination buffer
* ```src```: Source buffer
* ```count```: Number of bytes to copy

**Returns**:

```void*```:``` dst ```

Note: Only available if ```ARENA_USE_STD_STRING``` is not defined.

```C
char *dest = arena_alloc_raw(&arena, 100, alignof(char));
arena_memcpy(dest, source_string, 100);
```
---


**```arena_memset()```**

```C
static inline void *arena_memset(
    void *dst,
    int value,
    size_t size
);
```
Optimized memory set function.

**Parameters**:

* ```dst```: Destination buffer
* ```value```: Byte value to set
* ```size```: Number of bytes to set

**Returns**:

```void*```: ```dst```

Note: Only available if ```ARENA_USE_STD_STRING``` is not defined

```C
int *array = arena_alloc_array(&arena, 100, int);
arena_memset(array, 0, 100 * sizeof(int));
```
---


**```arena_strdup()```**

```C
static inline char *arena_strdup(
    Arena *arena,
    const char *src
);
```
Duplicates a string using arena memory.

**Parameters**:

* ```arena```: Pointer to arena
* ```src```: Source string to duplicate

**Returns**:

```char*```: Duplicated string, or ```NULL``` on failure

Note: Only available if ```ARENA_USE_STD_STRING``` is not defined.

```C
char *copy = arena_strdup(&arena, "Hello, World!");
```

---

```arena_strlen()```

```C
static inline size_t arena_strlen(const char *str);
```
Calculates string length.

**Parameters**:

```str```: Null-terminated string

**Returns**:

```size_t```: Length of string

Note: Only available if ```ARENA_USE_STD_STRING``` is not defined

```C
size_t len = arena_strlen("Hello");
```

---

**```arena_strlen_fast()```**

```C
static inline size_t arena_strlen_fast(const char *str);
```
Fast string length calculation using word-sized operations.

**Parameters**:

```str```: Null-terminated string

**Returns**:

```size_t```: Length of string

Note: Optimized version of ```arena_strlen()```

```C
size_t len = arena_strlen_fast(long_string);
```
---

_**Helper Functions**_
---

```arena_capacity_str()```

```C
static inline const char *arena_capacity_str(size_t capacity);
```
Converts capacity value to human-readable string.

**Parameters**:

```capacity```: Capacity in bytes

**Returns**:

```const char*```: Human-readable string (e.g., "1MB", "4KB")
```C
printf("Arena capacity: %s\n", arena_capacity_str(arena.reserved));
```

---

**```arena_platform_str()```**

```C
static inline const char *arena_platform_str();
```
Returns current platform as string.

Returns:

```const char*```: Platform name ("WIN32", "WIN64", "UNIX", "LIBC", "UNKNOWN")

```C
printf("Platform: %s\n", arena_platform_str());
```
---


**```arena_abs()```**

```C
_ARENA_FORCE_INLINE long long arena_abs(long long value);
```
Absolute value function.

**Parameters**:

```value```: Integer value

**Returns**:

```long long```: Absolute value

```C
long long abs_val = arena_abs(-42); // Returns 42
```

```C
long long abs_val = arena_abs(-42); // Returns 42
```
---

_**Helper Macros for Common Operations**_


**Allocation Macros**
```C
#define arena_alloc_struct(pArena, type) \
    ((type*)arena_alloc_raw((pArena), sizeof(type), alignof(type)))

#define arena_alloc_array(pArena, size, type) \
    ((size) == 0 ? NULL : (type*)arena_alloc_raw((pArena), sizeof(type)*(size), alignof(type)))

#define arena_alloc_struct_zero(pArena, type) \
    ((type*)arena_alloc_zero((pArena), sizeof(type), alignof(type)))

#define arena_alloc_array_zero(pArena, size, type) \
    ((size) == 0 ? NULL : (type*)arena_alloc_zero((pArena), sizeof(type)*(size), alignof(type)))
```
Example:
```C
// Allocate single struct
Player *player = arena_alloc_struct(&arena, Player);

// Allocate array of 100 structs
Enemy *enemies = arena_alloc_array(&arena, 100, Enemy);

// Allocate and zero single struct
Settings *settings = arena_alloc_struct_zero(&arena, Settings);

// Allocate and zero array
float *zeros = arena_alloc_array_zero(&arena, 1000, float);
```
_**Function Categories Quick Reference**_

| Category | Functions |
|:--------|:------------|
| Creation/Destruction | ```arena_create_ex```, ```arena_create```, ```arena_config_create```, ```arena_destroy``` |
| Basic Allocation | ```arena_alloc_raw```, ```arena_alloc``` |
| Zero Allocation | ```arena_alloc_zero_raw```, ```arena_alloc_zero``` |
| Arena Management | ```arena_reset```, ```arena_grow```, ```arena_mark```, ```arena_restore``` |
| Memory Operations | ```arena_memcpy```, ```arena_memset```, ```arena_strdup``` |
| String Operations | ```arena_strlen```, ```arena_strlen_fast``` |
| Utility | ```arena_capacity_str```, ```arena_platform_str```, ```arena_abs``` |
| Helper Macros | ```arena_alloc_struct```, ```arena_alloc_array```, ```arena_alloc_struct_zero```, ```arena_alloc_array_zero``` |

_**Function Availability**_

| Function | Available When |
|:--------|:------------|
| Standard memory functions | When ```ARENA_USE_STD_STRING``` is not defined |
| ```arena_strdup``` | When ```ARENA_USE_STD_STRING``` is not defined |
| ```arena_strlen``` |  When ```ARENA_USE_STD_STRING``` is not defined |
| ```arena_strlen_fast``` | When ```ARENA_USE_STD_STRING``` is not defined |
| All other functions | Always available |

_**Error Handling**_

Functions that can fail return:
```NULL``` for pointer-returning functions
```ARENA_EMPTY``` for ```arena_create_ex()```
```false``` for boolean-returning functions
Check ```arena->error``` after failure:
```C
void *ptr = arena_alloc_raw(&arena, size, alignment);
if (!ptr) {
    switch (arena.error) {
        case ARENA_ERROR_OOM:
            printf("Out of memory\n");
            break;
        case ARENA_ERROR_INVALID_ALIGNMENT:
            printf("Invalid alignment (must be power of 2)\n");
            break;
        case ARENA_ERROR_NONE:
        default:
            printf("Unknown error\n");
            break;
    }
}
```


# Type definitions

_**Core Types**_

```arena_size_t```

Type used for all size and capacity measurements in the arena.

```c
typedef uint64_t arena_size_t;
#define ARENA_SIZE_FMT "%llu"
```

**Description:**  
A 64-bit unsigned integer type used to represent memory sizes, capacities, and offsets throughout the arena system. Using a 64-bit type ensures the arena can handle large memory allocations even on 32-bit systems.

**Format Specifier:** `ARENA_SIZE_FMT` expands to `"%llu"` for use with `printf()` family functions.

**Platform Considerations:**
* On 64-bit systems: Full 64-bit range (0 to 18.4 exabytes)
* On 32-bit systems: Limited by available address space (0 to 4GB)

---

`arena_ptr_t`

Type for safe pointer arithmetic and alignment calculations.

```c
typedef uintptr_t arena_ptr_t;
```

**Description:**  
An unsigned integer type that can hold any pointer value. Used internally for pointer arithmetic to avoid undefined behavior and ensure correct alignment calculations.

**Purpose:**

- Safe casting between pointers and integers
- Alignment calculations
- Offset computations
- Address comparisons

**Note:** This type is primarily used internally. Users typically work with regular `void*` pointers.

---

_**Enumeration Types**_

`ArenaGrowthContract`
Defines the strategy for arena growth when more memory is needed.

```c
typedef enum ArenaGrowthContract : uint32_t {
    ARENA_GROWTH_CONTRACT_FIXED       = 0,  // Fixed size, cannot grow
    ARENA_GROWTH_CONTRACT_REALLOC     = 2,  // Reallocate single chunk
    ARENA_GROWTH_CONTRACT_CHUNKY      = 4,  // Add new chunks
} ArenaGrowthContract;
```

**Values:**

- **`ARENA_GROWTH_CONTRACT_FIXED` (0)**: Arena has fixed size. Allocation fails when full.
  - Best for: Known maximum size, embedded systems, safety-critical applications
  - Performance: Fastest, no allocation overhead after creation
  
- **`ARENA_GROWTH_CONTRACT_REALLOC` (2)**: Single chunk grows via `realloc()`.
  - Best for: Simple growth patterns, when contiguous memory is important
  - Performance: Medium, may copy memory when growing
  
- **`ARENA_GROWTH_CONTRACT_CHUNKY` (4)**: Adds new chunks when needed.
  - Best for: Large allocations, unpredictable growth patterns
  - Performance: Fast growth, but allocations may be non-contiguous


---

`ArenaGrowthFactor`

Defines how much an arena grows when expansion is needed.

```c
typedef enum ArenaGrowthFactor : uint32_t {
    // No growth (for FIXED contract)
    ARENA_GROWTH_FACTOR_NONE          = 0x0,
    
    // For REALLOC contract (multiplication factors)
    ARENA_GROWTH_FACTOR_REALLOC_2X    = 0x2,    // Double each time
    ARENA_GROWTH_FACTOR_REALLOC_4X    = 0x4,    // Quadruple each time
    ARENA_GROWTH_FACTOR_REALLOC_8X    = 0x8,    // 8x each time
    
    // For CHUNKY contract (chunk sizes in bytes)
    ARENA_GROWTH_FACTOR_CHUNKY_512B   = 0x200,   // 512 bytes
    ARENA_GROWTH_FACTOR_CHUNKY_1KB    = 0x400,   // 1 KB
    ARENA_GROWTH_FACTOR_CHUNKY_2KB    = 0x800,   // 2 KB
    ARENA_GROWTH_FACTOR_CHUNKY_4KB    = 0x1000,  // 4 KB
    ARENA_GROWTH_FACTOR_CHUNKY_8KB    = 0x2000,  // 8 KB
    ARENA_GROWTH_FACTOR_CHUNKY_16KB   = 0x4000,  // 16 KB
    ARENA_GROWTH_FACTOR_CHUNKY_32KB   = 0x8000,  // 32 KB
    ARENA_GROWTH_FACTOR_CHUNKY_64KB   = 0x10000, // 64 KB
    ARENA_GROWTH_FACTOR_CHUNKY_128KB  = 0x20000, // 128 KB
    ARENA_GROWTH_FACTOR_CHUNKY_256KB  = 0x40000, // 256 KB
    ARENA_GROWTH_FACTOR_CHUNKY_512KB  = 0x80000, // 512 KB
    ARENA_GROWTH_FACTOR_CHUNKY_1MB    = 0x100000, // 1 MB
    ARENA_GROWTH_FACTOR_CHUNKY_2MB    = 0x200000, // 2 MB
    
    // Range limits
    ARENA_GROWTH_FACTOR_CHUNKY_MAX    = ARENA_GROWTH_FACTOR_CHUNKY_2MB,
    ARENA_GROWTH_FACTOR_CHUNKY_MIN    = ARENA_GROWTH_FACTOR_CHUNKY_512B,
} ArenaGrowthFactor;
```

**Interpretation by Contract:**

**For `ARENA_GROWTH_CONTRACT_REALLOC`:**
- Multiplicative factor: `new_size = old_size * growth_factor`
- Only `_2X`, `_4X`, `_8X` values are valid
- Example: With `_2X`, arena doubles each time it grows

**For `ARENA_GROWTH_CONTRACT_CHUNKY`:**
- Size of new chunks to add
- Example: With `_4KB`, adds 4KB chunks when needed

**For `ARENA_GROWTH_CONTRACT_FIXED`:**
- Must be `ARENA_GROWTH_FACTOR_NONE`


---

`ArenaAlignment`

Predefined alignment constants for common use cases.

```c
typedef enum ArenaAlignment : uint32_t {
    // Standard power-of-two alignments
    ARENA_ALIGN_2B      = 2,
    ARENA_ALIGN_4B      = 4,
    ARENA_ALIGN_8B      = 8,
    ARENA_ALIGN_16B     = 16,
    ARENA_ALIGN_32B     = 32,
    ARENA_ALIGN_64B     = 64,
    ARENA_ALIGN_128B    = 128,
    ARENA_ALIGN_256B    = 256,
    ARENA_ALIGN_512B    = 512,
    ARENA_ALIGN_DEFAULT = ARENA_ALIGN_16B,  // Recommended default
    
    // SIMD/vector alignments
    ARENA_ALIGN_SIMD_MMX       = 8,    // MMX (64-bit)
    ARENA_ALIGN_SIMD_SSE       = 16,   // SSE (128-bit)
    ARENA_ALIGN_SIMD_AVX       = 32,   // AVX (256-bit)
    ARENA_ALIGN_SIMD_AVX512    = 512,  // AVX-512 (512-bit)
    ARENA_ALIGN_SIMD_CACHELINE = 64,   // Common cache line size
    
    // Cache optimization
    ARENA_ALIGN_CACHELINE = 64,        // Same as SIMD_CACHELINE
} ArenaAlignment;
```

**Usage Guidelines:**

1. **Basic Types:**
   ```c
   char *str = arena_alloc_raw(&arena, 100, ARENA_ALIGN_2B);
   int *nums = arena_alloc_raw(&arena, 100 * sizeof(int), ARENA_ALIGN_4B);
   double *vals = arena_alloc_raw(&arena, 100 * sizeof(double), ARENA_ALIGN_8B);
   ```

2. **SIMD Operations:**
   ```c
   // For SSE instructions
   float *sse_data = arena_alloc_raw(&arena, 1024, ARENA_ALIGN_SIMD_SSE);
   
   // For AVX instructions  
   double *avx_data = arena_alloc_raw(&arena, 1024, ARENA_ALIGN_SIMD_AVX);
   ```

3. **Cache Optimization:**
   ```c
   // Align to cache line to prevent false sharing
   int *shared_data = arena_alloc_raw(&arena, sizeof(int) * 100, 
                                      ARENA_ALIGN_CACHELINE);
   ```

4. **Using `alignof()` (C11/C++11):**
   ```c
   typedef struct {
       double x, y, z;
       int id;
   } Vec3;
   
   // Get natural alignment of type
   Vec3 *vec = arena_alloc_raw(&arena, sizeof(Vec3), alignof(Vec3));
   ```

**Default Alignment:** `ARENA_ALIGN_DEFAULT` (16 bytes) is recommended for most use cases as it provides good performance for both general and SIMD operations.

---

 `ArenaFlag`
Bit flags that control arena behavior.

```c
typedef enum ArenaFlag {
    ARENA_FLAG_NONE              = 0,      // No special behavior
    ARENA_FLAG_FILLZEROES        = 1,      // Fill allocated memory with zeros
    ARENA_FLAG_DEBUG             = 1 << 1, // Enable debug information collection
    ARENA_FLAG_ENFORCE_ALIGNMENT = 1 << 2, // Force cache line alignment on all allocs
    ARENA_FLAG_RESET_AFTER_GROW  = 1 << 3, // Auto-reset arena after growth
} ArenaFlag;
```

**Flag Details:**

1. **`ARENA_FLAG_FILLZEROES`**
   - **Effect:** All allocated memory is initialized to zero
   - **Use Case:** Security, deterministic behavior, avoiding uninitialized reads
   - **Performance:** Slight overhead on allocation
   - **Alternative:** Use `arena_alloc_zero()` for selective zeroing

2. **`ARENA_FLAG_DEBUG`**
   - **Effect:** Enables collection of debug statistics in `Arena.debug`
   - **Use Case:** Development, profiling, memory usage analysis
   - **Performance:** Minimal overhead, tracks allocations and alignment loss
   - **Data Collected:**
     - `total_allocations`: Number of allocation calls
     - `bytes_lost`: Total bytes wasted due to alignment
     - `end`: Pointer to end of last allocation

3. **`ARENA_FLAG_ENFORCE_ALIGNMENT`**
   - **Effect:** Forces all allocations to cache line alignment (64 bytes)
   - **Use Case:** Multi-threaded applications, preventing false sharing
   - **Performance:** May waste memory but improves cache performance
   - **Note:** Overrides any alignment passed to allocation functions

4. **`ARENA_FLAG_RESET_AFTER_GROW`**
   - **Effect:** Automatically calls `arena_reset()` after arena grows
   - **Use Case:** Temporary arenas that should reset on growth
   - **Behavior:** Invalidates all previous allocations after growth
   - **Warning:** Use with caution - can cause use-after-free if not expected

**Combining Flags:**
```c
// Common combinations
ArenaFlag dev_flags = ARENA_FLAG_FILLZEROES | ARENA_FLAG_DEBUG;
ArenaFlag perf_flags = ARENA_FLAG_ENFORCE_ALIGNMENT;
ArenaFlag safe_flags = ARENA_FLAG_FILLZEROES | ARENA_FLAG_ENFORCE_ALIGNMENT;

// Creating arena with combined flags
Arena arena = arena_create_ex((ArenaConfig){
    .capacity = ARENA_CAPACITY_1MB,
    .flags = ARENA_FLAG_FILLZEROES | ARENA_FLAG_DEBUG
});
```

---

`ArenaError`

**Error codes returned by arena operations.**

```c
typedef enum ArenaError {
    ARENA_ERROR_NONE = 0,               // No error occurred
    ARENA_ERROR_OOM,                    // Out of memory
    ARENA_ERROR_INVALID_ALIGNMENT,      // Alignment not power of 2
} ArenaError;
```

**Error Handling Pattern:**
```c
Arena arena = arena_create(ARENA_CAPACITY_1MB);

// Attempt allocation
void *ptr = arena_alloc_raw(&arena, size, alignment);

if (!ptr) {
    // Check error type
    switch (arena.error) {
        case ARENA_ERROR_OOM:
            fprintf(stderr, "Out of memory! Requested: %llu, Available: %llu\n",
                    size, arena.reserved);
            // Handle OOM: grow arena, free resources, or exit
            break;
            
        case ARENA_ERROR_INVALID_ALIGNMENT:
            fprintf(stderr, "Invalid alignment: %zu (must be power of 2)\n",
                    alignment);
            // Fix alignment or use different value
            alignment = 1 << (sizeof(alignment) * 8 - __builtin_clz(alignment));
            break;
            
        case ARENA_ERROR_NONE:
            // Should not happen - NULL ptr but no error
            fprintf(stderr, "Unknown allocation failure\n");
            break;
    }
}

// Clear error after handling
arena.error = ARENA_ERROR_NONE;
```

**Common Error Scenarios:**

1. **Out of Memory (OOM):**
   ```c
   // Fixed arena is full
   Arena fixed = arena_create(ARENA_CAPACITY_64KB);
   void *large = arena_alloc_raw(&fixed, ARENA_CAPACITY_128KB, 8);
   // large == NULL, arena.error == ARENA_ERROR_OOM
   ```

2. **Invalid Alignment:**
   ```c
   // Alignment must be power of 2
   void *ptr = arena_alloc_raw(&arena, 100, 3);  // 3 is not power of 2
   // ptr == NULL, arena.error == ARENA_ERROR_INVALID_ALIGNMENT
   ```

3. **Success Case:**
   ```c
   void *ptr = arena_alloc_raw(&arena, 100, 8);  // Valid alignment
   if (ptr) {
       // Success - arena.error remains ARENA_ERROR_NONE
   }
   ```

**Error Propagation:** The error state persists until explicitly cleared or until the next successful operation that would set it.

---

_**Structure Type Definitions**_

 `Arena`
Main arena type - see [Complete Data Structures List](#complete-data-structures-list) for details.

`ArenaConfig`
Configuration structure - see [Complete Data Structures List](#complete-data-structures-list) for details.

 `ArenaMemory`
Allocation metadata structure - see [Complete Data Structures List](#complete-data-structures-list) for details.

 `ArenaMark`
Bookmark structure - see [Complete Data Structures List](#complete-data-structures-list) for details.

 `ArenaChunk`
Memory chunk structure - see [Complete Data Structures List](#complete-data-structures-list) for details.

`ArenaDebugInfo`
Debug information structure - see [Complete Data Structures List](#complete-data-structures-list) for details.

---

_**Platform-Specific Types**_

**Platform Identifier**

```c
#define _ARENA_PLATFORM_LIBC  0x0  // Standard C library fallback
#define _ARENA_PLATFORM_WIN32 0x2  // 32-bit Windows
#define _ARENA_PLATFORM_WIN64 0x4  // 64-bit Windows  
#define _ARENA_PLATFORM_UNIX  0x8  // Unix/Linux systems
```

**Automatic Detection:** The `ARENA_PLATFORM` macro is automatically defined based on compiler definitions:

- `_WIN32` → `_ARENA_PLATFORM_WIN32`
- `_WIN64` → `_ARENA_PLATFORM_WIN64`
- `__unix__` or `__linux__` → `_ARENA_PLATFORM_UNIX`
- Otherwise → `_ARENA_PLATFORM_LIBC`

**Manual Override:** You can define `ARENA_PLATFORM` before including `arena.h` to force a specific platform.

**Allocation Type**
```c
#define ARENA_ALLOC_TYPE_SMALL 0x0  // Heap allocation (malloc/free)
#define ARENA_ALLOC_TYPE_BIG   0x1  // Page allocation (mmap/VirtualAlloc)
```

**Determination:** Based on size threshold (`ARENA_PAGE_ALIGN_THRESHOLD`, default 8192 bytes):
- Smaller allocations: Use `malloc()`/`free()` (`ARENA_ALLOC_TYPE_SMALL`)
- Larger allocations: Use platform-specific page allocation (`ARENA_ALLOC_TYPE_BIG`)

---

_**Helper Type Macros**_

**Minimum/Maximum Macros**
```c
#ifndef ARENA_NOMINAX
    #define ARENA_MAX(a, b) ((a) - (((a) - (b)) & (((a) - (b)) >> 31)))
    #define ARENA_MIN(a, b) ((b) + (((a) - (b)) & (((a) - (b)) >> 31)))
#endif
```

**Description:** Branchless min/max implementations for 32-bit signed integers.

**Usage:** Internal use only. Define `ARENA_NOMINAX` to use your own implementations.

**Size Limits**
```c
#define ARENA_U64_MAX  0xffffffffffffffffull  // Maximum 64-bit unsigned
#define ARENA_U32_MAX  0xffffffffu           // Maximum 32-bit unsigned
#define ARENA_SIZE_MAX SIZE_MAX              // Maximum size_t value
#define ARENA_PTR_MAX  MAXINT_PTR            // Maximum uintptr_t value
```

**Purpose:** Used internally for bounds checking and overflow prevention.

---

_**String Conversion Functions**_

`arena_capacity_str()`
```c
static inline const char *arena_capacity_str(size_t capacity);
```

**Description:** Converts a capacity value to a human-readable string.

**Supported Values:** All `ARENA_CAPACITY_*` macros plus "Custom" for other values.

 `arena_platform_str()`
```c
static inline const char *arena_platform_str();
```

**Description:** Returns the current platform as a string.

**Possible Returns:** "WIN32", "WIN64", "UNIX", "LIBC", or "UNKNOWN".


---

_**Type Summary Table**_

| Type | Base Type | Purpose | Common Values |
|------|-----------|---------|---------------|
| `arena_size_t` | `uint64_t` | Sizes, capacities, offsets | `ARENA_CAPACITY_*` macros |
| `arena_ptr_t` | `uintptr_t` | Pointer arithmetic | Internal use only |
| `ArenaGrowthContract` | `uint32_t` | Growth strategy | `FIXED`, `REALLOC`, `CHUNKY` |
| `ArenaGrowthFactor` | `uint32_t` | Growth amount | `REALLOC_2X`, `CHUNKY_4KB`, etc. |
| `ArenaAlignment` | `uint32_t` | Memory alignment | `ALIGN_16B`, `ALIGN_SIMD_SSE`, etc. |
| `ArenaFlag` | Bit field | Behavior flags | `FILLZEROES`, `DEBUG`, etc. |
| `ArenaError` | `uint32_t` | Error codes | `NONE`, `OOM`, `INVALID_ALIGNMENT` |

This comprehensive type documentation covers all type definitions in the Arena library, their purposes, valid values, and usage patterns. Understanding these types is crucial for effective use of the arena allocator.

--- 

# Macros and constants

_**Arena Capacity Constants**_

**Standard Capacity Macros**
Predefined capacity values for easy arena sizing.

```c
#define ARENA_CAPACITY_CHOOSE_FOR_ME_PLS 0  // Let arena choose default

#define ARENA_CAPACITY_512B    (arena_size_t)0x200      // 512 bytes
#define ARENA_CAPACITY_1KB     (arena_size_t)0x400      // 1 kilobyte
#define ARENA_CAPACITY_2KB     (arena_size_t)0x800      // 2 kilobytes
#define ARENA_CAPACITY_4KB     (arena_size_t)0x1000     // 4 kilobytes
#define ARENA_CAPACITY_8KB     (arena_size_t)0x2000     // 8 kilobytes
#define ARENA_CAPACITY_16KB    (arena_size_t)0x4000     // 16 kilobytes
#define ARENA_CAPACITY_32KB    (arena_size_t)0x8000     // 32 kilobytes
#define ARENA_CAPACITY_64KB    (arena_size_t)0x10000    // 64 kilobytes
#define ARENA_CAPACITY_128KB   (arena_size_t)0x20000    // 128 kilobytes
#define ARENA_CAPACITY_256KB   (arena_size_t)0x40000    // 256 kilobytes
#define ARENA_CAPACITY_512KB   (arena_size_t)0x80000    // 512 kilobytes
#define ARENA_CAPACITY_1MB     (arena_size_t)0x100000   // 1 megabyte
#define ARENA_CAPACITY_2MB     (arena_size_t)0x200000   // 2 megabytes
#define ARENA_CAPACITY_4MB     (arena_size_t)0x400000   // 4 megabytes
#define ARENA_CAPACITY_8MB     (arena_size_t)0x800000   // 8 megabytes
#define ARENA_CAPACITY_16MB    (arena_size_t)0x1000000  // 16 megabytes
#define ARENA_CAPACITY_32MB    (arena_size_t)0x2000000  // 32 megabytes
#define ARENA_CAPACITY_64MB    (arena_size_t)0x4000000  // 64 megabytes
#define ARENA_CAPACITY_128MB   (arena_size_t)0x8000000  // 128 megabytes
#define ARENA_CAPACITY_256MB   (arena_size_t)0x10000000 // 256 megabytes
#define ARENA_CAPACITY_512MB   (arena_size_t)0x20000000 // 512 megabytes
#define ARENA_CAPACITY_1GB     (arena_size_t)0x40000000 // 1 gigabyte
#define ARENA_CAPACITY_2GB     (arena_size_t)0x80000000 // 2 gigabytes
#define ARENA_CAPACITY_4GB     (arena_size_t)0x100000000 // 4 gigabytes
#define ARENA_CAPACITY_8GB     (arena_size_t)0x200000000 // 8 gigabytes

#define ARENA_CAPACITY_DEFAULT ARENA_CAPACITY_4KB  // Default if not specified
#define ARENA_CAPACITY_MAX     ARENA_CAPACITY_8GB  // Maximum allowed capacity
#define ARENA_CAPACITY_MIN     ARENA_CAPACITY_512B // Minimum allowed capacity
```

**Usage Examples:**

```c
// Common use cases
Arena scratch = arena_create(ARENA_CAPACITY_64KB);     // Temporary memory
Arena frame = arena_create(ARENA_CAPACITY_2MB);        // Per-frame data
Arena level = arena_create(ARENA_CAPACITY_16MB);       // Level data
Arena persistent = arena_create(ARENA_CAPACITY_256MB); // Long-lived data

// Let arena choose (uses ARENA_CAPACITY_DEFAULT = 4KB)
Arena default_arena = arena_create(ARENA_CAPACITY_CHOOSE_FOR_ME_PLS);
```

**Capacity Guidelines:**

| Use Case | Recommended Capacity | Notes |
|----------|---------------------|-------|
| Scratch/temporary | 64KB-256KB | Reset frequently |
| Per-frame data | 1MB-4MB | Game development |
| File loading | 4MB-16MB | File buffers, parsing |
| Level data | 16MB-64MB | Game levels, scenes |
| Persistent data | 64MB-256MB | Long-term storage |

---

_**Format and Size Macros**_

**Format Specifier**
```c
#define ARENA_SIZE_FMT "%llu"
```
**Purpose:** Format specifier for printing `arena_size_t` values with `printf()`.

**Size Limits**
```c
#define ARENA_U64_MAX  0xffffffffffffffffull  // Maximum 64-bit unsigned
#define ARENA_U32_MAX  0xffffffffu            // Maximum 32-bit unsigned
#define ARENA_SIZE_MAX SIZE_MAX               // Maximum size_t value
#define ARENA_PTR_MAX  MAXINT_PTR             // Maximum uintptr_t value
```

**Internal Use:** These are used for bounds checking and overflow prevention within the library.

---

_**Platform Configuration Macros**_

**Platform Detection**
```c
#define _ARENA_PLATFORM_LIBC  0x0  // Standard C library fallback
#define _ARENA_PLATFORM_WIN32 0x2  // 32-bit Windows
#define _ARENA_PLATFORM_WIN64 0x4  // 64-bit Windows
#define _ARENA_PLATFORM_UNIX  0x8  // Unix/Linux systems
```

**Automatic Platform Detection:** The library automatically detects the platform:
```c
// Detection logic (in arena.h)
#ifndef ARENA_PLATFORM
    #if defined(_WIN32)
        #define ARENA_PLATFORM _ARENA_PLATFORM_WIN32
    #elif defined(_WIN64)
        #define ARENA_PLATFORM _ARENA_PLATFORM_WIN64
    #elif defined(__unix__) || defined(__linux__)
        #define ARENA_PLATFORM _ARENA_PLATFORM_UNIX
    #else
        #define ARENA_PLATFORM _ARENA_PLATFORM_LIBC
    #endif
#endif
```

**Manual Platform Override:** 

You can define the platform manually:
```c
#define ARENA_PLATFORM _ARENA_PLATFORM_UNIX  // Force Unix platform
#define ARENA_IMPLEMENTATION
#include "arena.h"
```

**Compiler-Specific Macros**
```c
#ifdef __GNUC__
    #define _ARENA_FORCE_INLINE static inline __attribute__((always_inline))
    #define _ARENA_PREFETCH(addr) __builtin_prefetch((addr))
#else
    #define _ARENA_FORCE_INLINE static inline
    #define _ARENA_PREFETCH(...)
#endif
```

**Purpose:**
- `_ARENA_FORCE_INLINE`: Forces function inlining for performance
- `_ARENA_PREFETCH`: CPU cache prefetch hint (GCC/Clang only)

---

**_Allocation Type Macros_**

**Memory Allocation Types**
```c
#define ARENA_ALLOC_TYPE_SMALL 0x0  // Heap allocation (malloc/free)
#define ARENA_ALLOC_TYPE_BIG   0x1  // Page allocation (mmap/VirtualAlloc)
```

**Determination:** Based on `ARENA_PAGE_ALIGN_THRESHOLD`:
```c
#define ARENA_PAGE_ALIGN_THRESHOLD 0x2000  // 8KB threshold
```
- Allocations ≤ 8KB: `ARENA_ALLOC_TYPE_SMALL` (uses `malloc()`)
- Allocations > 8KB: `ARENA_ALLOC_TYPE_BIG` (uses platform-specific page allocation)

**Platform-Specific Allocation:**
- Windows: `VirtualAlloc()` / `VirtualFree()`
- Unix: `mmap()` / `munmap()`
- Fallback: `malloc()` / `free()`

---

_**Page Size Constants**_

**System Page Configuration**
```c
#define ARENA_PAGE_ALIGN_THRESHOLD 0x2000  // 8KB - switch to page allocation
#define ARENA_PAGE_DEFAULT_SIZE    0x1000  // 4KB - default page size
```

**Purpose:**
- `ARENA_PAGE_ALIGN_THRESHOLD`: Size threshold for using page allocation vs heap allocation
- `ARENA_PAGE_DEFAULT_SIZE`: Fallback page size if system page size cannot be determined

**System Page Size Detection:** The library detects actual page size at runtime:
- Windows: `GetSystemInfo()` → `dwPageSize`
- Unix: `sysconf(_SC_PAGESIZE)`
- Fallback: `ARENA_PAGE_DEFAULT_SIZE` (4KB)

---

_**Memory Poisoning Constants**_

**Debug Memory Patterns**
```c
#define _ARENA_POISON_ALLOC 0xCD  // Clean memory pattern
#define _ARENA_POISON_RESET 0xDD  // Dead/freed memory pattern
```

**Purpose:** Memory poisoning helps detect use-after-free and uninitialized memory errors.

**Patterns:**
- `0xCD` ("Clean Memory"): Used when memory is allocated
- `0xDD` ("Dead Memory"): Used when memory is freed/reset

**Usage with `arena_restore()`:**
```c
ArenaMark mark = arena_mark(&arena);
// ... allocations
arena_restore(&arena, mark, true);  // true = poison freed memory with 0xDD
```

**Visualizing Poisoned Memory:**
```c
// After arena_restore(..., true):
// Memory layout:
// [0xDD][0xDD][0xDD][0xDD]...  // Freed memory is filled with 0xDD
// ^ If you read this memory, you'll see 0xDD pattern
```

---

_**Optimization Macros**_

**Branchless Min/Max**
```c
#ifndef ARENA_NOMINAX
    #define ARENA_MAX(a, b) ((a) - (((a) - (b)) & (((a) - (b)) >> 31)))
    #define ARENA_MIN(a, b) ((b) + (((a) - (b)) & (((a) - (b)) >> 31)))
#endif
```

**Purpose:** Branchless implementations of min/max for 32-bit integers.

**Performance:** Avoids branch prediction penalties.

**Disabling:** Define `ARENA_NOMINAX` to use your own min/max implementations:
```c
#define ARENA_NOMINAX
#include "arena.h"
// Your own min/max macros will be used instead
```

---

_**String Library Configuration**_

**Standard Library Integration**

```c
#ifdef ARENA_USE_STD_STRING
    #include <string.h>
    #define arena_memcpy      memcpy
    #define arena_memset      memset
    #define arena_strdup      strdup
    #define arena_strlen      strlen
    #define arena_strlen_fast strlen
#endif
```

**Purpose:** Allows using standard C library functions instead of arena's implementations.

**Enabling Standard Library:**
```c
#define ARENA_USE_STD_STRING
#define ARENA_IMPLEMENTATION
#include "arena.h"
// Now uses standard memcpy, memset, etc.
```

**Arena's Implementations (when `ARENA_USE_STD_STRING` not defined):**
- `arena_memcpy()`: Optimized memory copy
- `arena_memset()`: Optimized memory set
- `arena_strdup()`: Arena-based string duplication
- `arena_strlen()`: Simple string length
- `arena_strlen_fast()`: Word-optimized string length

---

_**Implementation Control Macros**_

**Library Implementation**
```c
#define ARENA_IMPLEMENTATION
```
**Purpose:** Must be defined in exactly one translation unit to include the implementation.

**Usage:**
```c
// In main.c or arena.c:
#define ARENA_IMPLEMENTATION
#include "arena.h"

// In other files (header inclusions):
#include "arena.h"  // Just declarations
```

**Logging Control**
```c
#ifdef ARENA_LOGGING
    #include <stdarg.h>
    #include <stdio.h>
    #define ARENA_LOG(fmt, ...) printf("[+] "fmt"\n", ##__VA_ARGS__)
#else
    #define ARENA_LOG(...)
#endif
```

**Enabling Logging:**
```c
#define ARENA_LOGGING
#define ARENA_IMPLEMENTATION
#include "arena.h"
```

---

_**Empty Arena Constant**_

**Initialization Constant**
```c
#define ARENA_EMPTY ((Arena){0})
```

**Purpose:** Represents an empty/uninitialized arena.

**Usage:**
```c
// Function returning arena might return ARENA_EMPTY on failure
Arena create_or_fail(void) {
    if (error) return ARENA_EMPTY;
    return arena_create(ARENA_CAPACITY_1MB);
}

// Check for empty arena
Arena arena = create_or_fail();
if (arena.reserved == 0) {  // Check if ARENA_EMPTY
    // Handle failure
}
```

---

_**Helper Allocation Macros**_

**Type-Safe Allocation Macros**
```c
#define arena_alloc_struct(pArena, type) \
    ((type*)arena_alloc_raw((pArena), sizeof(type), alignof(type)))

#define arena_alloc_array(pArena, size, type) \
    ((size) == 0 ? NULL : (type*)arena_alloc_raw((pArena), sizeof(type)*(size), alignof(type)))

#define arena_alloc_struct_zero(pArena, type) \
    ((type*)arena_alloc_zero((pArena), sizeof(type), alignof(type)))

#define arena_alloc_array_zero(pArena, size, type) \
    ((size) == 0 ? NULL : (type*)arena_alloc_zero((pArena), sizeof(type)*(size), alignof(type)))
```

**Usage Examples:**
```c
typedef struct {
    int x, y;
    float health;
} Entity;

// Single struct allocation
Entity *player = arena_alloc_struct(&arena, Entity);

// Array allocation
Entity *enemies = arena_alloc_array(&arena, 100, Entity);

// Zero-initialized struct
Entity *boss = arena_alloc_struct_zero(&arena, Entity);

// Zero-initialized array
float *zeros = arena_alloc_array_zero(&arena, 1000, float);

// Safe zero-size array (returns NULL)
int *empty = arena_alloc_array(&arena, 0, int);  // empty == NULL
```

**Benefits:**
- Type-safe: No need for casts
- Correct alignment: Uses `alignof(type)`
- Zero-size safety: Returns `NULL` for zero-sized arrays
- Clear intent: Self-documenting code

---

_**Internal Utility Macros**_

**Power of Two Detection**
```c
#define _ARENA_HAS_ZERO_BYTE(v) \
    (((v) - 0x0101010101010101ull) & ~(v) & 0x8080808080808080ull)
```

**Purpose:** Fast zero-byte detection in 64-bit words for `arena_strlen_fast()`.

**How it works:** Detects if any byte in a 64-bit word is zero without branching.

**Empty Initializer**
```c
#define ARENA_EMPTY ((Arena){0})
```

**Usage:** Represents a failed/empty arena initialization.

---

_**Platform-Specific Header Control (Windows)**_

**Windows Header Minimization**
```c
#if (ARENA_PLATFORM == _ARENA_PLATFORM_WIN32) || \
    (ARENA_PLATFORM == _ARENA_PLATFORM_WIN64)
    #define WIN32_LEAN_AND_MEAN
    #define NOGDI
    #define NOMINMAX
    #define NOUSER
    #define NOSERVICE
    #define NOMCX
    #define NOSOUND
    #define NOCOMM
    #define NORPC
    #include <windows.h>
#endif
```

**Purpose:** Minimizes Windows header bloat by excluding unnecessary APIs.

**Effect:** Reduces compilation time and binary size on Windows.

---

_**Complete Configuration Example**_

```c
// arena_config.h - Custom arena configuration
#define ARENA_LOGGING           // Enable debug logging
#define ARENA_USE_STD_STRING    // Use standard string functions
// #define ARENA_NOMINAX        // Uncomment to use custom min/max

// Force platform (optional)
// #define ARENA_PLATFORM _ARENA_PLATFORM_UNIX

// In one .c file:
#define ARENA_IMPLEMENTATION
#include "arena_config.h"  // Your config first
#include "arena.h"         // Then arena.h

// In other files:
#include "arena.h"         // Just declarations
```

---

_**Macro Reference Table**_

| Macro | Purpose | Default Value |
|-------|---------|---------------|
| **Capacity Macros** | | |
| `ARENA_CAPACITY_*` | Predefined sizes | Various |
| `ARENA_CAPACITY_DEFAULT` | Default size | `ARENA_CAPACITY_4KB` |
| `ARENA_CAPACITY_MAX` | Maximum size | `ARENA_CAPACITY_8GB` |
| `ARENA_CAPACITY_MIN` | Minimum size | `ARENA_CAPACITY_512B` |
| **Format Macros** | | |
| `ARENA_SIZE_FMT` | printf format | `"%llu"` |
| **Platform Macros** | | |
| `ARENA_PLATFORM` | Platform identifier | Auto-detected |
| `_ARENA_PLATFORM_*` | Platform constants | Platform-specific |
| **Allocation Macros** | | |
| `ARENA_ALLOC_TYPE_*` | Allocation method | Size-based |
| `ARENA_PAGE_ALIGN_THRESHOLD` | Page allocation threshold | `0x2000` (8KB) |
| `ARENA_PAGE_DEFAULT_SIZE` | Default page size | `0x1000` (4KB) |
| **Debug Macros** | | |
| `_ARENA_POISON_*` | Memory poisoning values | `0xCD`, `0xDD` |
| `ARENA_LOGGING` | Enable debug logging | Undefined |
| **Optimization Macros** | | |
| `ARENA_MAX` / `ARENA_MIN` | Branchless min/max | Defined |
| `_ARENA_FORCE_INLINE` | Force function inlining | Compiler-specific |
| **Implementation Control** | | |
| `ARENA_IMPLEMENTATION` | Include implementation | Undefined |
| `ARENA_USE_STD_STRING` | Use standard string functions | Undefined |
| `ARENA_NOMINAX` | Disable arena's min/max | Undefined |
| **Helper Macros** | | |
| `arena_alloc_struct` | Type-safe struct allocation | Macro |
| `arena_alloc_array` | Type-safe array allocation | Macro |
| `arena_alloc_*_zero` | Zero-initialized allocations | Macro |
| `ARENA_EMPTY` | Empty arena constant | `((Arena){0})` |

---

_**Memory Layout Visualization**_

```c
// Using constants to understand memory layout
#define CHUNK_HEADER_SIZE sizeof(ArenaChunk)  // Typically 24 bytes

// When you request ARENA_CAPACITY_4KB:
// Actual allocation = CHUNK_HEADER_SIZE + 4096 bytes
// User gets 4096 bytes, library uses 24 bytes for metadata

// Page-aligned allocation threshold:
// Request > ARENA_PAGE_ALIGN_THRESHOLD (8192 bytes)
// → Uses platform page allocation (mmap/VirtualAlloc)
// Request ≤ ARENA_PAGE_ALIGN_THRESHOLD
// → Uses heap allocation (malloc)
```













# Usage examples for each function