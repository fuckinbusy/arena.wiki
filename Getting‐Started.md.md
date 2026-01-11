# _**Installation**_

**Quick Start**
```C
# Download the file
curl -O https://raw.githubusercontent.com/yourusername/arena/master/arena.h

# Test it works
echo '#define ARENA_IMPLEMENTATION
#include "arena.h"
int main(){Arena a=arena_create(1024);return 0;}' > test.c
gcc -std=c99 test.c && echo "✅ Installed successfully"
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

* ```C -std=c99``` or ```C -std=c11``` (required)
* ```C -I/path/to/arena``` (if not in same directory)

**Verify Installation**
```C
// test_install.c
#define ARENA_IMPLEMENTATION
#include "arena.h"
#include <stdio.h>

int main() {
    Arena a = arena_create(1024);
    if (a.base) {
        printf("✅ Arena installed correctly!\n");
        arena_destroy(&a);
        return 0;
    }
    printf("❌ Installation failed\n");
    return 1;
}
```
**Common Issues & Fixes**

| Problem | КSolution | 
|:---------:|:---------:|
| "multiple definition" error      | ```C ARENA_IMPLEMENTATION``` in only ONE file|
| "file not found"                 | Use ```C -I/path/to/dir``` flag              |
| C89/C90 compiler error           | Use C99 or newer (```C-std=c99```)           |
| Works on one OS, fails on another|   Platform detection issue - check includes  |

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
// Duplicate a string into arena
char* message = arena_strdup(&arena, "Hello, Arena!");
printf("%s\n", message);  // "Hello, Arena!"

// Strings are automatically null-terminated
// No need to free - managed by arena

**Memory Management**
Reset (Bulk Free)
```C
// Free ALL allocations at once
arena_reset(&arena);

// After reset, you can reuse the same arena
int* new_data = arena_alloc_array(&arena, 100, int);  // Works fine
```
Destroy (Complete Cleanup)
// Free arena and all its memory
arena_destroy(&arena);

// arena is now empty, cannot be used
// Must recreate if needed again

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

**Quick Reference**
| Operation       | Code                                                    |
|:----------------|:--------------------------------------------------------|
| Create          | ```C Arena a = arena_create(size);```                   |
| Allocate struct | ```C Type* p = arena_alloc_struct(&a, Type);```         |
| Allocate array  | ```C Type* arr = arena_alloc_array(&a, count, Type);``` |
| Zero init       | ```C Type* z = arena_alloc_struct_zero(&a, Type);```    |
| String copy     | ```C char* s = arena_strdup(&a, "text");```             |
| Reset all       | arena_reset(&a);                                        |
| Destroy         | arena_destroy(&a);                                      |






