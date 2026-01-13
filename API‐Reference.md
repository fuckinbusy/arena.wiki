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








# Type definitions


# Macros and constants


# Usage examples for each function