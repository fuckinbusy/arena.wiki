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

Technical Highlights
<html>
<body>
<!--StartFragment--><h3 style="font: 700 20px / 30px quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; margin: 32px 0px 16px; color: rgb(249, 250, 251); letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="font-weight: inherit;"><span>Performance Characteristics:</span></strong></h3><div class="ds-scroll-area _1210dd7 c03cafe9" style="z-index: 0; --ds-scroll-area-gutters-disappear-delay: 1s; position: relative; overflow-x: auto; scrollbar-width: none; color: rgb(249, 250, 251); font-family: quote-cjk-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, Cantarell, &quot;Open Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(21, 21, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="ds-scroll-area__gutters" style="--scrollbar-bg: #3c3c3d; --scrollbar-hover: #545557; pointer-events: none; z-index: 1000; display: block; transition: opacity 0.1s ease-out; opacity: 1; position: sticky; top: 0px; left: 0px; right: 0px; height: 0px; --container-height: 229px;"><div class="ds-scroll-area__horizontal-gutter" style="position: absolute; padding: 2px 0px; left: 0px; right: 0px; display: block; top: 215px; height: 10px;"></div><div class="ds-scroll-area__vertical-gutter" style="position: absolute; padding: 0px 2px; right: 0px; top: 8px; bottom: -221px; width: 10px;"></div></div>
Operation | Time Complexity | Notes
-- | -- | --
Allocation | O(1) | Just bump pointer
Deallocation | O(1) | Reset entire arena
Memory Access | Cache-friendly | Contiguous layout
Fragmentation | Zero | No gaps between allocations

</div><!--EndFragment-->
</body>
</html>