# **let's start**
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



