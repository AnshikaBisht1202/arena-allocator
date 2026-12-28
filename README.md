# Arena Allocator

A lightweight **arena (region-based) memory allocator** written in C using virtual memory reservation and on-demand page commitment. Instead of relying on `malloc`/`free` for individual objects, the arena reserves a large, contiguous block of virtual address space and hands out memory from it with a simple bump-pointer, committing physical pages only as they are actually needed.

> **Note:** This project is intended as a reusable library for other projects.

## Overview

An arena allocator is a way of memory management where allocations are taken out of one large, pre-reserved block of memory by simply advancing a pointer. Rather than tracking every allocation individually, the allocator only tracks how far into the block it has allocated. Freeing is done in bulk, either by rewinding the pointer to an earlier position or by resetting it back to the start, rather than by freeing individual objects.

**Why arenas exist:** `malloc` and `free` are general-purpose allocation where objects can be created and destroyed in any order. Their flexibility requires additional bookkeeping and can lead to fragmentation over time. Arena allocators while being less flexible provide speed by assuming many allocations share the same lifetime.

**Comparison with `malloc`/`free`:**

| | `malloc` / `free` | Arena Allocator |
|---|---|---|
| Granularity | Per-object allocation and deallocation | Bulk allocation, bulk deallocation |
| Bookkeeping | Free lists / metadata per allocation | Single position counter |
| Allocation cost | Variable (search, splitting, locking) | Constant time (pointer bump) |
| Fragmentation | Possible over time | None (linear, sequential) |
| Freeing individual objects | Yes | No — freed as a group or not at all until reset |
| Typical lifetime model | Arbitrary | Scoped (per-frame, per-request, per-parse, etc.) |

**Common use cases:**
- Game engines — per-frame arenas that are reset every tick, avoiding allocator churn
- Compilers and parsers — allocating AST nodes, tokens, and symbol tables that all live and die together with a compilation unit
- Entity-Component-Systems (ECS) — bulk allocation of component data with predictable lifetimes
- Temporary / scratch allocations — short-lived buffers used within a function or scope, freed together instead of individually

## Features

- Virtual memory reservation
- On-demand page commitment
- Constant-time bump allocation
- Constant-time reset
- Zero-initialization control
- Linux backend (`mmap`, `mprotect`, `madvise`)
- C11

## Project Structure

```
arena-allocator/
├── include/
│   ├── arena.h      
│   └── base.h      
├── src/
│   └── arena.c       
├── examples/
│   └── main.c         
├── Makefile            
├── README.md           
└── LICENSE      

```

## Build Instructions

### Requirements

- Linux
- GCC or Clang with C11 support

**Using `make`:**

```bash
make        
./arena
make clean  
```

**Using `gcc` directly:**

```bash
gcc -Wall -Wextra -std=c11 -Iinclude src/arena.c examples/main.c -o arena
./arena
```

**Building just the library object file** (for integrating into another project):

```bash
gcc -Wall -Wextra -std=c11 -Iinclude -c src/arena.c -o arena.o
```

Then compile and link your own source files against `arena.o` with `-Iinclude` in your include path.

## Usage Example

```c
#include <stdio.h>
#include "arena.h"

typedef struct {
    float x, y, z;
} vec3;

int main(void) {
    // Reserve 64 MiB of virtual address space, committing 4 MiB up front.
    mem_arena* arena = arena_create(MiB(64), MiB(4));
    if (!arena) {
        fprintf(stderr, "failed to create arena\n");
        return 1;
    }

    // Allocate an array of 1000 vec3s, zero-initialized.
    vec3* points = arena_push(arena, sizeof(vec3) * 1000, false);

    // Allocate a scratch buffer without zeroing (non_zero = true).
    u8* scratch = arena_push(arena, KiB(16), true);

    points[0] = (vec3){1.0f, 2.0f, 3.0f};
    scratch[0] = 0xFF;

    printf("point: (%.1f, %.1f, %.1f)\n", points[0].x, points[0].y, points[0].z);

    arena_pop(arena, KiB(16));

    arena_reset(arena);

    // Release all reserved memory back to the OS.
    arena_destroy(arena);
    return 0;
}
```

## API

| Function | Description |
|----------|-------------|
| arena_create | Creates an arena by reserving virtual memory and committing an initial region. |
| arena_destroy | Releases the arena. |
| arena_push | Allocates memory from the arena. |
| arena_pop | Rewinds the arena by a number of bytes. |
| arena_pop_to | Rewinds the arena to a saved position. |
| arena_reset | Resets the arena to its initial state. |

## Memory Layout

The `mem_arena` header lives at the very start of the arena's own reserved memory — there is no separate allocation for bookkeeping. Usable memory begins immediately after the header.

```
byte offset:   0              ARENA_BASE_POS         current_pos        commit_pos                reserve_size
               |                    |                      |                 |                          |
               v                    v                      v                 v                          v
               +--------------------+----------------------+-----------------+--------------------------+
               |   mem_arena        |    allocated data     |  committed, free |   reserved, uncommitted  |
               |   (header)         |                        |  (unused)        |   (no physical backing)  |
               +--------------------+----------------------+-----------------+--------------------------+

               |<------------------- committed region (commit_pos bytes) ------------------->|<--- reserved only --->|
```

- **`reserve_size`** — total size of the virtual address range reserved via `mmap`; the hard upper bound on the arena's growth.
- **`commit_size`** — the granularity (in bytes) used both for the initial commit and for each subsequent commit as the arena grows.
- **`current_pos`** — the offset of the next free byte; everything before it (starting after the header) is live, allocated data.
- **`commit_pos`** — the offset up to which physical memory has actually been committed; everything between `current_pos` and `commit_pos` is committed but not yet allocated, and everything past `commit_pos` is reserved address space with no physical backing yet.

## How It Works

1. **Reserve address space** — `arena_create` calls the platform backend to reserve `reserve_size` bytes of contiguous virtual address space (`mmap` with `PROT_NONE`), without committing any physical memory.
2. **Commit an initial region** — the first `commit_size` bytes are committed (`mprotect` with read/write permissions) so the arena — including space for its own header — is immediately usable.
3. **Allocate by advancing a pointer** — `arena_push` aligns the current position, computes where the allocation would end, and simply moves `current_pos` forward. There is no search, no free list, and no fragmentation.
4. **Commit additional pages when necessary** — if an allocation would extend past `commit_pos`, the arena commits more pages, rounded up to the next multiple of `commit_size`, before completing the allocation.
5. **Free by rewinding the pointer** — `arena_pop`, `arena_pop_to`, and `arena_reset` all work by moving `current_pos` backward. This is a pure bookkeeping operation: no memory is unmapped or decommitted, so previously committed pages stay ready for immediate reuse on the next allocation.

## Reserving vs. Committing Memory

Modern operating systems separate virtual memory into two distinct concepts:

- **Reserving** address space marks a range as unavailable for other mappings, without consuming physical RAM or swap. It's essentially free — reserving a gigabyte costs almost nothing.
- **Committing** memory tells the OS that a range may actually be read from or written to, which is what causes physical pages to be backed and accounted for.

This allocator takes advantage of this separation by reserving a large virtual address range while committing physical memory only as allocations grow. `arena_create` reserves a *large* amount of address space (e.g. a gigabyte) but only commits a small slice of it up front. As allocations grow, the arena commits more physical memory in fixed increments, only ever paying for what's actually used.

This is beneficial for a few reasons:

- Pointer stability — because the full address range is reserved from the start, the arena's base pointer never has to move, unlike `realloc`, which may relocate memory and invalidate existing pointers into it.
- No fragmentation — allocations are always sequential within one contiguous range.
- Predictable, bounded memory use — physical memory usage tracks actual allocation volume, not the size chosen for `reserve_size`.
- Cheap upper bounds — arenas can be created with generous reserve sizes "just in case" without any real memory cost unless that space is actually used.

## Platform Implementation

The allocator's virtual memory operations are implemented on Linux using the following APIs:

| API | Role |
|---|---|
| `sysconf(_SC_PAGESIZE)` | Queries the OS page size, used to align `reserve_size` and `commit_size` to page boundaries. |
| `mmap` (`PROT_NONE`, `MAP_PRIVATE \| MAP_ANONYMOUS`) | Reserves a range of virtual address space without backing it with physical memory. |
| `mprotect` (`PROT_READ \| PROT_WRITE`) | Commits pages by granting read/write access, causing the kernel to back them with physical memory as they're touched. |
| `mprotect` (`PROT_NONE`) + `madvise` (`MADV_DONTNEED`) | Decommits pages: strips access permissions and advises the kernel to discard the physical backing for that range. |
| `munmap` | Releases a reservation entirely, returning both committed and reserved address space to the OS. |


## Allocation Flow

```
Initial state (after arena_create):
base -> [ header | . . . . . . . . . . . . . . . . . . . . . ]
                  ^current_pos = ARENA_BASE_POS

arena_push(arena, 64, false):
base -> [ header | AAAA . . . . . . . . . . . . . . . . . . . ]
                       ^current_pos advances by 64

arena_push(arena, 128, false):
base -> [ header | AAAA BBBBBBBBBBBBBBBB . . . . . . . . . . ]
                                        ^current_pos advances by 128

arena_pop(arena, 128):
base -> [ header | AAAA . . . . . . . . . . . . . . . . . . . ]
                       ^current_pos rewinds by 128 (frees B)

arena_reset(arena):
base -> [ header | . . . . . . . . . . . . . . . . . . . . . ]
                  ^current_pos back to ARENA_BASE_POS (frees everything)
```
## Performance Characteristics

The common allocation path consists of pointer alignment, a bounds check, and advancing the current position, making allocations O(1).

When an allocation crosses the current committed boundary, additional pages are committed through the operating system. Since memory is committed in fixed-size chunks, this cost is amortized across many subsequent allocations.

## Complexity

| Operation | Time Complexity | Notes |
|---|---|---|
| `arena_create` | O(1) | Cost depends only on `commit_size`, not `reserve_size`; reservation is virtual and effectively free. |
| `arena_destroy` | O(1) | A single `munmap` call regardless of how much was allocated. |
| `arena_push` (within committed region) | O(1) | Pure pointer arithmetic and bounds check. |
| `arena_push` (crossing commit boundary) | O(1) amortized | Triggers one bounded `mprotect` call to commit the next chunk of `commit_size` bytes. |
| `arena_pop` | O(1) | Pointer arithmetic only. |
| `arena_pop_to` | O(1) | Pointer arithmetic only. |
| `arena_reset` | O(1) | Resets the position counter regardless of prior allocation volume. |

## Limitations

- **Linux-only** — the backend is implemented entirely with Linux/POSIX APIs (`mmap`, `mprotect`, `madvise`); there is no Windows or macOS backend.
- **Not thread-safe** — the arena has no internal locking or atomics; concurrent use from multiple threads requires external synchronization.
- **No individual frees or `realloc`** — memory can only be freed in bulk, from the top of the arena down (`arena_pop` / `arena_pop_to` / `arena_reset`); there is no way to free or resize an arbitrary allocation in the middle of the arena.
- **Linear allocator** — allocations must be freed in roughly the reverse order they were made (stack discipline), consistent with arena/region-based allocation.
- **Fixed alignment** — allocations are always aligned to `sizeof(void*)`; there is no per-allocation custom alignment (e.g. for SIMD types).

## Future Improvements

- Windows backend
- Temporary allocation scopes
- Allocation statistics
- Thread-safe arenas
- Debug features

## References

- Casey Muratori's Handmade Hero series
- Linux man pages (`mmap`, `mprotect`, `madvise`, `munmap`, `sysconf`)

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Author

Anshika Bisht
GitHub: [@AnshikaBisht1202](https://github.com/AnshikaBisht1202)