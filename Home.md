## # Welcome to the arena wiki! Here you will find information about this library.

 **What is Arena Allocator?**

Arena Allocator is a high-performance, single-header C library for memory management that provides fast, predictable, and cache-friendly memory allocation. Unlike traditional malloc()/free(), it allocates memory in large contiguous blocks and frees everything at once, making it perfect for:

• Game engines (frame-based memory)

• Systems programming

• Parsers & compilers (AST allocation)

• Network servers (per-request memory)

• Real-time applications

• Scientific computing

• Embedded systems

**The Problem It Solves**

Traditional Allocation Pain Points:
```C
// Traditional approach - SLOW and FRAGMENTED
for (int i = 0; i < 10000; i++) {
    GameObject* obj = malloc(sizeof(GameObject));  // ❌ Slow
    // ... use object ...
    free(obj);  // ❌ Fragmentation
}
```

Arena Solution:
```C
// Arena approach - FAST and CONTIGUOUS
Arena arena = arena_create(ARENA_CAPACITY_16MB);

for (int i = 0; i < 10000; i++) {
    GameObject* obj = arena_alloc_struct(&arena, GameObject);  // ✅ Instant
    // ... use object ...
    // NO individual free needed!
}

arena_reset(&arena);  // ✅ Free ALL at once (instant)
arena_destroy(&arena);
```
**Core Philosophy**

Three Simple Rules:
1. Allocate fast - Just increment a pointer
2. Free instantly - Reset the entire arena
3. Stay predictable - No fragmentation, no surprises
```C
Traditional Heap:                    Arena Memory:
┌─────────────────┐                 ┌─────────────────────────────────┐
│ Block A (32B)   │                 │                                 │
├─────────────────┤                 │ All your allocations together:  │
│ Block B (128B)  │                 │ [Struct1][Array][String]...     │
├─────────────────┤                 │                                 │
│ ... fragmented  │                 │ Contiguous & cache-friendly!    │
└─────────────────┘                 └─────────────────────────────────┘
```

**Technical Highlights**

Performance Characteristics:
``
| Operation     | Time Complexity | Notes             |
|---------------|-----------------|-------------------|
| Allocation    | O(1)            | Just bump pointer |
| Deallocation  | O(1)            | Reset entire arena|

