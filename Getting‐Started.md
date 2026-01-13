_**Getting‐Started**_

**What You'll Learn:**
* How to install the arena allocator in 30 seconds
* Basic memory allocation and deallocation
* Practical examples for common use cases
* Best practices and patterns

_**Why Arena Allocator?**_

Traditional ``` malloc() ``` and ``` free() ``` are slow for batch operations. Arena allocator gives you:
* 70-100x faster allocations
* Zero memory fragmentation
* One-call cleanup for all allocations
* Perfect for games, parsers, servers, and real-time systems

# _**Installation**_

**Quick Start**
```C
# Download the file
curl -O https://raw.githubusercontent.com/yourusername/arena/master/arena.h

# Test it works
echo '#define ARENA_IMPLEMENTATION
#include "arena.h"
int main(){Arena a=arena_create(1024);return 0;}' > test.c
gcc -std=c99 test.c && echo "Installed successfully"
```
**Installation Methods**

1. Single File (Recommended)
* Download: [arena.h](https://raw.githubusercontent.com/yourusername/arena/master/arena.h)
* Place in your project directory
* That's it

Project Layout:
```C
my_project/
├── main.c
├── arena.h      # <-- Only file needed
└── other_files.c
```
2. Git Submodule
```C
# In your project directory
git submodule add https://github.com/yourusername/arena.git
```
Result:
```C
project/
├── arena/       # Submodule
│   └── arena.h
└── src/
    └── main.c
```
3. Manual Copy
* Open [arena.h](https://github.com/yourusername/arena/blob/master/arena.h)
* Copy entire file content
* Create new file arena.h in your project
* Paste the content

**Usage in Your Code**

In ONE Source File:
```C
#define ARENA_IMPLEMENTATION  // <-- ONLY in one file
#include "arena.h"

// Your code here
```
In Other Files:
```C
#include "arena.h"  // <-- NO ARENA_IMPLEMENTATION here

// Use arena functions
```
**Compilation**
```C
# Basic compilation
gcc -std=c99 myfile.c -o myprogram

# With arena.h in include directory
gcc -std=c99 -Iinclude src/main.c -o program
```
Compiler flags:

* ``` -std=c99``` or ``` -std=c11``` (required)
* ``` -I/path/to/arena``` (if not in same directory)


**Requirements**

* C Compiler: GCC, Clang, MSVC, or any C99+ compiler
* Standard: C99 or newer
* Memory: None (header-only)
* Dependencies: None

# Basic Usage

**First Arena - Hello World**

```C
#define ARENA_IMPLEMENTATION
#include "arena.h"
#include <stdio.h>

int main() {
    // Create a 1KB arena
    Arena arena = arena_create(1024);
    
    // Allocate an integer
    int* my_number = arena_alloc_raw(&arena, sizeof(int), alignof(int));
    *my_number = 42;
    printf("Number: %d\n", *my_number);
    
    // Allocate an array
    int* numbers = arena_alloc_raw(&arena, 10 * sizeof(int), alignof(int));
    for (int i = 0; i < 10; i++) {
        numbers[i] = i * 10;
    }
    
    // Clean up everything
    arena_destroy(&arena);
    return 0;
}
```
**Creating an Arena**

Simple Creation
```C
// Create with default settings (debug enabled)
Arena arena = arena_create(4096);  // 4KB arena

// Check if creation succeeded
if (!arena.base) {
    printf("Failed to create arena!\n");
    return 1;
}
```
Using Predefined Sizes
```C
Arena small = arena_create(ARENA_CAPACITY_4KB);     // 4KB
Arena medium = arena_create(ARENA_CAPACITY_1MB);    // 1MB
Arena large = arena_create(ARENA_CAPACITY_16MB);    // 16MB
```
**Basic Allocation**

Raw Allocation (Manual)
```C
// Allocate memory with specific alignment
void* allocate_something(Arena* arena, size_t size) {
    return arena_alloc_raw(arena, size, 8);  // 8-byte aligned
}

// Usage:
int* data = arena_alloc_raw(&arena, sizeof(int), alignof(int));
float* values = arena_alloc_raw(&arena, 100 * sizeof(float), alignof(float));
char* buffer = arena_alloc_raw(&arena, 256, 1);  // 1-byte alignment for chars
```
**Type-Safe Allocation (Recommended)**
```C
// For structures
typedef struct {
    int x, y;
    float health;
} Player;

Player* player = arena_alloc_struct(&arena, Player);
player->x = 100;
player->health = 50.0f;

// For arrays
int* scores = arena_alloc_array(&arena, 50, int);
for (int i = 0; i < 50; i++) {
    scores[i] = i * 10;
}
```
**Zero-Initialized Allocation**
```C
// Get zeroed memory (all bytes = 0)
int* zeros = arena_alloc_zero_raw(&arena, 100 * sizeof(int), alignof(int));
// zeros[0..99] are all 0

// Type-safe zero initialization
Player* new_player = arena_alloc_struct_zero(&arena, Player);
// new_player->x = 0, new_player->health = 0.0f, etc.

float* zeroed_floats = arena_alloc_array_zero(&arena, 20, float);
// All 20 floats are 0.0f
```
**String Operations**
```C
// Duplicate a string into arena
char* message = arena_strdup(&arena, "Hello, Arena!");
printf("%s\n", message);  // "Hello, Arena!"

// Strings are automatically null-terminated
// No need to free - managed by arena
```

**Memory Management**
Reset (Bulk Free)

```C
// Free ALL allocations at once
arena_reset(&arena);

// After reset, you can reuse the same arena
int* new_data = arena_alloc_array(&arena, 100, int);  // Works fine
```
Destroy (Complete Cleanup)
```C
// Free arena and all its memory
arena_destroy(&arena);

// arena is now empty, cannot be used
// Must recreate if needed again
``` 

**Common Patterns**
Temporary Scratch Space
```C
void process_data() {
    Arena temp = arena_create(ARENA_CAPACITY_1MB);
    
    // Temporary allocations
    Buffer* buf = process_in_temp_memory(&temp);
    
    // Use results...
    
    // Everything freed automatically
    arena_destroy(&temp);
}
```
Frame-Based Allocation (Games)
```C
Arena frame_arena;

void begin_frame() {
    arena_reset(&frame_arena);  // Clear previous frame
}

GameObject* create_game_object() {
    return arena_alloc_struct(&frame_arena, GameObject);
}

void render_frame() {
    begin_frame();
    
    // All frame allocations go here
    GameObject* obj1 = create_game_object();
    GameObject* obj2 = create_game_object();
    
    // Next frame: arena_reset clears everything
}
```
Parsing/Processing
```C
Arena parse_arena;

Document* parse_file(const char* filename) {
    arena_reset(&parse_arena);  // Clear previous parse
    
    // All AST nodes allocated here
    Node* root = parse_expression(&parse_arena);
    
    return create_document(&parse_arena, root);
    // Document lives until next parse or arena_destroy
}
```
**Error Handling**
```C
Arena arena = arena_create(1024);

// Try to allocate
void* ptr = arena_alloc_raw(&arena, 2000, 8);  // Too big for 1KB

if (!ptr) {
    // Check error
    switch (arena.error) {
        case ARENA_ERROR_OOM:
            printf("Out of memory!\n");
            break;
        case ARENA_ERROR_INVALID_ALIGNMENT:
            printf("Invalid alignment!\n");
            break;
    }
}
```
**Complete Example Program**
```C
#define ARENA_IMPLEMENTATION
#include "arena.h"
#include <stdio.h>
#include <string.h>

typedef struct {
    char name[50];
    int score;
    float position[3];
} Entity;

int main() {
    // 1. Create arena
    Arena arena = arena_create(ARENA_CAPACITY_1MB);
    printf("Created %zu byte arena\n", arena.capacity);
    
    // 2. Allocate entities
    Entity* player = arena_alloc_struct(&arena, Entity);
    strcpy(player->name, "Hero");
    player->score = 100;
    player->position[0] = 10.5f;
    
    Entity* enemies = arena_alloc_array(&arena, 5, Entity);
    for (int i = 0; i < 5; i++) {
        snprintf(enemies[i].name, 50, "Enemy%d", i);
        enemies[i].score = i * 10;
    }
    
    // 3. Allocate string
    char* greeting = arena_strdup(&arena, "Welcome to the game!");
    printf("%s\n", greeting);
    
    // 4. Show usage
    printf("Memory used: %zu bytes\n", arena.offset);
    
    // 5. Reset and reuse
    printf("Resetting arena...\n");
    arena_reset(&arena);
    
    // 6. Allocate fresh data
    int* fresh_numbers = arena_alloc_array_zero(&arena, 20, int);
    printf("Fresh numbers[0] = %d (should be 0)\n", fresh_numbers[0]);
    
    // 7. Clean up
    arena_destroy(&arena);
    printf("Done!\n");
    
    return 0;
}
```

**Quick Reference**
| Operation       | Code                                                    |
|:----------------|:--------------------------------------------------------|
| Create          | ``` Arena a = arena_create(size);```                    |
| Allocate struct | ``` Type* p = arena_alloc_struct(&a, Type);```          |
| Allocate array  | ``` Type* arr = arena_alloc_array(&a, count, Type);```  |
| Zero init       | ``` Type* z = arena_alloc_struct_zero(&a, Type);```     |
| String copy     | ``` char* s = arena_strdup(&a, "text");```              |
| Reset all       | arena_reset(&a);                                        |
| Destroy         | arena_destroy(&a);                                      |

# _**Simple examples**_

**Basic Allocation Example**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main() {
    // Create a 64KB arena (default growth: fixed)
    Arena arena = arena_create(ARENA_CAPACITY_64KB);
    
    // Allocate an integer array
    int *numbers = (int*)arena_alloc_raw(&arena, 100 * sizeof(int), alignof(int));
    
    // Allocate a structure
    typedef struct {
        float x, y, z;
        int id;
    } Point;
    
    Point *point = arena_alloc_struct(&arena, Point);
    point->x = 1.0f;
    point->y = 2.0f;
    point->z = 3.0f;
    point->id = 42;
    
    // Clean up
    arena_destroy(&arena);
    return 0;
}
```
String Operations Example
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main() {
    Arena arena = arena_create(ARENA_CAPACITY_8KB);
    
    // Allocate and build a string
    char *greeting = (char*)arena_alloc_raw(&arena, 50, alignof(char));
    snprintf(greeting, 50, "Hello, %s!", "World");
    
    // Using arena_strdup (custom implementation)
    char *copy = arena_strdup(&arena, greeting);
    
    // Allocate multiple strings
    char *strings[3];
    strings[0] = arena_strdup(&arena, "First");
    strings[1] = arena_strdup(&arena, "Second");
    strings[2] = arena_strdup(&arena, "Third");
    
    for (int i = 0; i < 3; i++) {
        printf("%s\n", strings[i]);
    }
    
    arena_destroy(&arena);
    return 0;
}
```
**Array of Structures Example**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

typedef struct {
    char name[32];
    int age;
    float score;
} Student;

int main() {
    Arena arena = arena_create(ARENA_CAPACITY_1MB);
    
    // Allocate array of 100 students
    Student *class = arena_alloc_array(&arena, 100, Student);
    
    // Initialize some students
    for (int i = 0; i < 10; i++) {
        snprintf(class[i].name, 32, "Student%d", i + 1);
        class[i].age = 18 + (i % 5);
        class[i].score = 75.0f + (i * 2.5f);
    }
    
    // Print first few students
    for (int i = 0; i < 3; i++) {
        printf("%s: Age %d, Score %.1f\n", 
               class[i].name, class[i].age, class[i].score);
    }
    
    arena_destroy(&arena);
    return 0;
}
```
**Memory Reuse with Reset Example**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

void process_frame(Arena *scratch, int frame_number) {
    // Allocate temporary data for this frame
    float *temperatures = arena_alloc_array(scratch, 1000, float);
    int *indices = arena_alloc_array(scratch, 500, int);
    
    // Simulate some processing
    for (int i = 0; i < 500; i++) {
        indices[i] = i * frame_number;
        temperatures[i] = indices[i] * 0.5f;
    }
    
    printf("Frame %d processed\n", frame_number);
}

int main() {
    // Create a scratch arena for temporary data
    Arena scratch = arena_create(ARENA_CAPACITY_2MB);
    
    // Process multiple frames, reusing the same memory
    for (int frame = 0; frame < 10; frame++) {
        process_frame(&scratch, frame);
        arena_reset(&scratch); // Reset for next frame
    }
    
    arena_destroy(&scratch);
    return 0;
}
```
**Mark and Restore Example**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main() {
    Arena arena = arena_create(ARENA_CAPACITY_1MB);
    
    // Mark starting point
    ArenaMark start = arena_mark(&arena);
    
    // Allocate some persistent data
    int *global_data = arena_alloc_array(&arena, 10, int);
    for (int i = 0; i < 10; i++) {
        global_data[i] = i * 10;
    }
    
    // Mark before temporary operation
    ArenaMark temp_mark = arena_mark(&arena);
    
    // Allocate temporary data
    char *temp_buffer = arena_alloc_raw(&arena, 1024, alignof(char));
    snprintf(temp_buffer, 1024, "Temporary data");
    
    printf("Before restore: %s\n", temp_buffer);
    
    // Restore to temp_mark (free temporary data)
    arena_restore(&arena, temp_mark, true);
    
    // temp_buffer is now invalid, but global_data is still valid
    printf("Global data[5] = %d\n", global_data[5]);
    
    // Allocate different temporary data
    float *new_temp = arena_alloc_array(&arena, 20, float);
    
    // Finally restore to beginning
    arena_restore(&arena, start, false);
    
    arena_destroy(&arena);
    return 0;
}
```
**Zero-Initialized Allocation Example**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

typedef struct {
    int data[100];
    float matrix[4][4];
    char name[64];
} ComplexStruct;

int main() {
    Arena arena = arena_create(ARENA_CAPACITY_1MB);
    
    // Allocate and zero-initialize a complex structure
    ComplexStruct *zero_struct = arena_alloc_struct_zero(&arena, ComplexStruct);
    
    // All members are guaranteed to be zero
    printf("First element: %d\n", zero_struct->data[0]);  // 0
    printf("Matrix[0][0]: %.2f\n", zero_struct->matrix[0][0]);  // 0.00
    printf("First char: %d\n", zero_struct->name[0]);  // 0 (null terminator)
    
    // Compare with non-zero-initialized allocation
    ComplexStruct *non_zero = arena_alloc_struct(&arena, ComplexStruct);
    // non_zero contains garbage/uninitialized data
    
    arena_destroy(&arena);
    return 0;
}
```
**Mixed Data Types Example**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main() {
    Arena arena = arena_create(ARENA_CAPACITY_256KB);
    
    // Allocate different types of data
    int *scores = arena_alloc_array(&arena, 50, int);
    float *positions = arena_alloc_array(&arena, 100, float);
    char *name = arena_alloc_raw(&arena, 32, alignof(char));
    
    // Initialize
    for (int i = 0; i < 50; i++) {
        scores[i] = i * 10;
    }
    
    for (int i = 0; i < 100; i++) {
        positions[i] = i * 0.1f;
    }
    
    snprintf(name, 32, "Player1");
    
    printf("Score[25] = %d\n", scores[25]);
    printf("Position[75] = %.2f\n", positions[75]);
    printf("Name: %s\n", name);
    
    // All are freed together when arena is destroyed
    arena_destroy(&arena);
    return 0;
}
```
**Simple Game Entity Example**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

typedef struct {
    float x, y;
    float velocity_x, velocity_y;
    int health;
    char name[32];
} Entity;

int main() {
    Arena game_arena = arena_create(ARENA_CAPACITY_4MB);
    
    // Create game entities
    Entity *player = arena_alloc_struct(&game_arena, Entity);
    player->x = 100.0f;
    player->y = 200.0f;
    player->health = 100;
    snprintf(player->name, 32, "Hero");
    
    // Create enemies array
    int enemy_count = 20;
    Entity *enemies = arena_alloc_array(&game_arena, enemy_count, Entity);
    
    for (int i = 0; i < enemy_count; i++) {
        enemies[i].x = i * 50.0f;
        enemies[i].y = 300.0f;
        enemies[i].health = 50;
        snprintf(enemies[i].name, 32, "Enemy%d", i + 1);
    }
    
    // Create projectiles
    typedef struct {
        float x, y;
        float angle;
        float speed;
    } Projectile;
    
    int projectile_count = 100;
    Projectile *projectiles = arena_alloc_array(&game_arena, projectile_count, Projectile);
    
    printf("Game initialized with:\n");
    printf("  - 1 player\n");
    printf("  - %d enemies\n", enemy_count);
    printf("  - %d projectiles\n", projectile_count);
    
    // All memory managed by arena
    arena_destroy(&game_arena);
    return 0;
}
```
**Configuration Examples**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main() {
    // Example 1: Fixed-size arena (no growth)
    Arena fixed_arena = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_256KB,
        .max_capacity = ARENA_CAPACITY_256KB,  // Same as capacity = fixed
        .growth_contract = ARENA_GROWTH_CONTRACT_FIXED,
        .flags = ARENA_FLAG_FILLZEROES
    });
    
    // Example 2: Chunky growth (adds chunks when full)
    Arena chunky_arena = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_4KB,
        .max_capacity = ARENA_CAPACITY_16MB,
        .growth_contract = ARENA_GROWTH_CONTRACT_CHUNKY,
        .growth_factor = ARENA_GROWTH_FACTOR_CHUNKY_4KB,  // Grow by 4KB chunks
        .flags = ARENA_FLAG_DEBUG  // Enable debug info
    });
    
    // Example 3: Realloc growth (doubles size when full)
    Arena realloc_arena = arena_create_ex((ArenaConfig){
        .capacity = ARENA_CAPACITY_8KB,
        .max_capacity = ARENA_CAPACITY_64MB,
        .growth_contract = ARENA_GROWTH_CONTRACT_REALLOC,
        .growth_factor = ARENA_GROWTH_FACTOR_REALLOC_2X,  // Double each time
        .flags = ARENA_FLAG_NONE
    });
    
    // Clean up
    arena_destroy(&fixed_arena);
    arena_destroy(&chunky_arena);
    arena_destroy(&realloc_arena);
    
    return 0;
}
```
**Error Handling Example**
```C
#include <stdio.h>
#define ARENA_IMPLEMENTATION
#include "arena.h"

int main() {
    // Create a small fixed arena
    Arena arena = arena_create(ARENA_CAPACITY_1KB);
    
    // Try to allocate more than capacity
    void *data1 = arena_alloc_raw(&arena, 512, alignof(char));
    if (data1) printf("First allocation successful\n");
    
    void *data2 = arena_alloc_raw(&arena, 1024, alignof(char));  // Too large!
    if (!data2) {
        printf("Second allocation failed (expected)\n");
        if (arena.error == ARENA_ERROR_OOM) {
            printf("Error: Out of memory\n");
        }
    }
    
    // Try with invalid alignment (not power of 2)
    void *data3 = arena_alloc_raw(&arena, 100, 3);  // 3 is not power of 2
    if (!data3 && arena.error == ARENA_ERROR_INVALID_ALIGNMENT) {
        printf("Error: Invalid alignment (must be power of 2)\n");
    }
    
    arena_destroy(&arena);
    return 0;
}
```
# _**Common patterns**_

Arena excels at certain memory allocation patterns. Here are the most common and effective ways to use it:

**Pattern 1: Frame-Based Allocation (Games & Simulations)**
Perfect for games where you need temporary memory each frame that gets cleared at the end.
```C
// Game loop structure
typedef struct {
    Arena frame_arena;      // Reset every frame
    Arena level_arena;      // Reset each level
    Arena persistent_arena; // Never reset
} GameMemory;

void init_game(GameMemory *mem) {
    mem->frame_arena = arena_create(ARENA_CAPACITY_2MB);
    mem->level_arena = arena_create(ARENA_CAPACITY_16MB);
    mem->persistent_arena = arena_create(ARENA_CAPACITY_64MB);
}

void update_frame(GameMemory *mem) {
    // Allocate temporary frame data
    Particle *particles = arena_alloc_array(&mem->frame_arena, 1000, Particle);
    SoundEffect *sounds = arena_alloc_array(&mem->frame_arena, 50, SoundEffect);
    char *debug_text = arena_alloc_raw(&mem->frame_arena, 1024, alignof(char));
    
    // Process game logic...
    
    // Reset for next frame (O(1) operation!)
    arena_reset(&mem->frame_arena);
}

void load_level(GameMemory *mem, const char *level_name) {
    // Clear previous level data
    arena_reset(&mem->level_arena);
    
    // Load new level into level arena
    LevelData *level = arena_alloc_struct(&mem->level_arena, LevelData);
    level->entities = arena_alloc_array(&mem->level_arena, 200, Entity);
    level->textures = arena_alloc_array(&mem->level_arena, 50, Texture);
    
    // Persistent data stays across levels
    GameSettings *settings = arena_alloc_struct(&mem->persistent_arena, GameSettings);
    PlayerProfile *profile = arena_alloc_struct(&mem->persistent_arena, PlayerProfile);
}
```
**Pattern 2: Scratch Memory for Algorithms**

Use for temporary computations without heap fragmentation.
```C
// Matrix multiplication with scratch space
Matrix* matrix_multiply(Arena *scratch, const Matrix *a, const Matrix *b) {
    ArenaMark mark = arena_mark(scratch);
    
    // Allocate temporary buffers
    float *temp1 = arena_alloc_array(scratch, a->rows * b->cols, float);
    float *temp2 = arena_alloc_array(scratch, a->cols, float);
    
    // Perform computation...
    for (int i = 0; i < a->rows; i++) {
        // Use temp buffers
    }
    
    // Allocate result in persistent arena (not scratch)
    Matrix *result = malloc(sizeof(Matrix));
    result->data = malloc(sizeof(float) * a->rows * b->cols);
    
    // Copy result out
    
    // Free scratch memory (either reset or restore)
    arena_restore(scratch, mark, false);
    
    return result;
}

// Usage
Arena scratch = arena_create(ARENA_CAPACITY_1MB);
Matrix *result = matrix_multiply(&scratch, &mat_a, &mat_b);
arena_destroy(&scratch);
```
**Pattern 3: Builder/Accumulator Pattern**
Build complex data structures incrementally.
```C
// String builder using arena
typedef struct {
    Arena arena;
    char *buffer;
    size_t length;
```



