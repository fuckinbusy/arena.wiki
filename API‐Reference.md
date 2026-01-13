# _**Complete function list**_
_**Arena Creation and Destruction**_
```_** arena_create_ex()**_ ```
```C
static inline Arena arena_create_ex(ArenaConfig config);
```
Creates a new arena with custom configuration.

**Parameters:**
``` config: ArenaConfig ``` structure containing arena settings

**Returns:**
``` Arena ```: Initialized arena instance, or ARENA_EMPTY on failure
```C
ArenaConfig config = arena_config_create(
    ARENA_CAPACITY_4KB,
    ARENA_CAPACITY_16MB,
    ARENA_GROWTH_CONTRACT_CHUNKY,
    ARENA_GROWTH_FACTOR_CHUNKY_4KB,
    ARENA_FLAG_FILLZEROES | ARENA_FLAG_DEBUG
);
Arena arena = arena_create_ex(config);
```
``` _**arena_create()**_ ```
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
``` _**arena_config_create()**_ ```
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
``` capacity ```: Initial capacity
``` max_capacity ```: Maximum capacity (0 for no limit)
``` contract ```: Growth strategy (``` ARENA_GROWTH_CONTRACT_* ```)
``` growth_factor ```: How much to grow (depends on contract)
``` flags ```: Arena behavior flags (``` ARENA_FLAG_* ```)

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
``` **_arena_destroy()_** ```
```C
static inline void arena_destroy(Arena *arena);
```
Destroys an arena and frees all associated memory.

**Parameters:**
``` arena ```: Pointer to arena to destroy

Note: After destruction, the arena should not be used.
``` arena_destroy(&arena); ```

_**Memory Allocation Functions**_

``` _**arena_alloc_raw()**_ ```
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
``` _**arena_alloc()**_ ```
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

Returns:
``` ArenaMemory ```: Structure containing allocation metadata
```C
ArenaMemory mem = arena_alloc(&arena, sizeof(Matrix4x4), 16);
Matrix4x4 *matrix = (Matrix4x4*)mem.data;
```
``` _**arena_alloc_zero_raw()**_ ```
```C
static inline void *arena_alloc_zero_raw(
    Arena *arena,
    arena_size_t size,
    size_t alignment
);
```
Allocates and zero-initializes memory.

Parameters:
``` arena ```: Pointer to arena
``` size ```: Number of bytes to allocate
``` alignment ```: Memory alignment requirement

Returns:
``` void* ```: Pointer to zero-initialized memory
```C
// Allocate and zero an array
float *zeroed_floats = (float*)arena_alloc_zero_raw(
    &arena, 
    1000 * sizeof(float), 
    alignof(float)
);
```
``` _**arena_alloc_zero()**_ ```
```C
static inline ArenaMemory arena_alloc_zero(
    Arena *arena,
    arena_size_t size,
    size_t alignment
);
```
Allocates, zero-initializes memory and returns metadata.

Parameters: Same as ``` arena_alloc() ```

Returns:
``` ArenaMemory ```: Structure containing allocation metadata
```C
ArenaMemory mem = arena_alloc_zero(&arena, sizeof(ComplexStruct), 16);
ComplexStruct *data = (ComplexStruct*)mem.data; // All zeros
```
_**Arena Management Functions**_
``` _**arena_reset()**_ ```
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
``` _**arena_grow()**_ ```
```C
static inline bool arena_grow(
    Arena *arena,
    arena_size_t required_capacity
);
```
Manually grows the arena to accommodate more memory.

Parameters:
``` arena ```: Pointer to arena
``` required_capacity ```: Minimum new capacity needed

Returns:
``` bool ```: ``` true ``` if growth successful, ``` false ``` otherwise
```C
// Double the arena size
if (!arena_grow(&arena, arena.reserved * 2)) {
    printf("Failed to grow arena\n");
}
```
``` _**arena_mark()**_ ```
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
``` _**arena_restore()**_ ```
```C
static inline bool arena_restore(
    Arena *arena,
    ArenaMark mark,
    bool poison_memory
);
```
Restores arena to a previously marked position.

**Parameters**:
``` arena ```: Pointer to arena
``` mark ```: Mark to restore to
``` poison_memory ```: If ```true```, fills freed memory with poison value

**Returns**:
```bool```: ```true``` on success, ```false``` on failure
```C
ArenaMark mark = arena_mark(&arena);
// Allocate temporary data
char *temp = arena_alloc_raw(&arena, 1024, alignof(char));
// Restore to mark (free temp memory)
arena_restore(&arena, mark, true);
```
```_**arena_memory_resolve()**_```
```C
static inline void *arena_memory_resolve(
    Arena *arena,
    ArenaMemory *memory
);
```
Resolves an ```ArenaMemory``` structure to a valid pointer after arena growth.

**Parameters**:
```arena```: Pointer to arena
```memory```: Pointer to ```ArenaMemory``` structure

**Returns**:
```void*```: Valid pointer to the memory, or ```NULL``` if invalid
```C
ArenaMemory mem = arena_alloc(&arena, sizeof(Data), 8);
// ... arena grows
Data *data = (Data*)arena_memory_resolve(&arena, &mem);
```
_**Utility Functions**_

```**_arena_memcpy()_**```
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
```_**arena_memset()**_```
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
```_**arena_strdup()**_```
```C
static inline char *arena_strdup(
    Arena *arena,
    const char *src
);
```
Duplicates a string using arena memory.

**Parameters**:
```arena```: Pointer to arena
```src```: Source string to duplicate

**Returns**:
```char*```: Duplicated string, or ```NULL``` on failure

Note: Only available if ```ARENA_USE_STD_STRING``` is not defined.
```C
char *copy = arena_strdup(&arena, "Hello, World!");
```
```_**arena_strlen()**_```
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
```**_arena_strlen_fast()_**```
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
_**Helper Functions**_
```_**arena_capacity_str()**_```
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
_**arena_platform_str()**_
```C
static inline const char *arena_platform_str();
```
Returns current platform as string.

Returns:
```const char*```: Platform name ("WIN32", "WIN64", "UNIX", "LIBC", "UNKNOWN")
```C
printf("Platform: %s\n", arena_platform_str());
```
```_**arena_abs()**_```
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
_**Internal Functions (Exported but Internal Use)**_

```_**_arena_sadd()**_```
```C
_ARENA_FORCE_INLINE arena_size_t _arena_sadd(
    arena_size_t a,
    arena_size_t b,
    arena_size_t max
);
```
Safe addition with overflow protection.

```_**_arena_smul()**_```
```C
_ARENA_FORCE_INLINE arena_size_t _arena_smul(
    arena_size_t a,
    arena_size_t b,
    arena_size_t max
);
```
Safe multiplication with overflow protection.

```_**_arena_is_pow2()**_```
```C
_ARENA_FORCE_INLINE bool _arena_is_pow2(size_t value);
```
Checks if value is power of two.

``` _**_arena_is_aligned_to()**_ ```
```C
_ARENA_FORCE_INLINE bool _arena_is_aligned_to(
    arena_size_t value,
    size_t alignment
);
```
Checks if value is aligned to given alignment.

```_**_arena_align_up()**_```
```C
_ARENA_FORCE_INLINE arena_size_t _arena_align_up(
    arena_size_t value,
    size_t alignment
);
```
Aligns value up to nearest multiple of alignment.

```_**_arena_downcast_size()**_```
```C
_ARENA_FORCE_INLINE size_t _arena_downcast_size(
    arena_size_t value,
    bool *overflow
);
```
Safely downcasts ```arena_size_t``` to ```size_t```.

```_**_arena_get_platform_page_size()**_```
```C
_ARENA_FORCE_INLINE size_t _arena_get_platform_page_size();
```
Returns platform page size.

```_**_arena_set_error()**_```
```C
_ARENA_FORCE_INLINE void _arena_set_error(
    Arena *arena,
    ArenaError flag
);
```
Sets arena error flag.

`````_arena_calc_chunk_real_size()```
```C
_ARENA_FORCE_INLINE size_t _arena_calc_chunk_real_size(
    arena_size_t capacity
);
```
Calculates real allocation size including metadata.

```**_arena_alloc_chunk()**```
```C
static inline void *_arena_alloc_chunk(
    size_t chunk_capacity,
    uint32_t alloc_type
);
```
Allocates a new chunk (internal use).

```**_arena_calc_realloc_size()**```
```C
static inline size_t _arena_calc_realloc_size(
    Arena *arena,
    arena_size_t required_chunk_capacity
);
```
Calculates reallocation size for growth.

```**_arena_realloc()**```
```C
static inline ArenaChunk *_arena_realloc(
    Arena* arena,
    size_t required_chunk_capacity
);
```
Reallocates arena chunk (internal use).

```**__arena_calc_alloc_data()_**```
```C
static inline void _arena_calc_alloc_data(
    ArenaChunk *last_chunk,
    arena_size_t size,
    size_t alignment,
    arena_ptr_t *address,
    arena_ptr_t *aligned_address,
    arena_size_t *new_offset,
    arena_size_t *lost_bytes
);
```
Calculates allocation parameters (internal use).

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

_**Function Availability Matrix**_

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


# Macros and constants


# Usage examples for each function