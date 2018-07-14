One of the features of the larger ST Micro parts is that they have quite a bit of RAM. Using this RAM effectively can be difficult if you are trying to keep track of where each piece, and how much, you are using for various buffers. The solution to this for C programmers has been to use `malloc` (which is done automatically for you if you are using C++). 

The C library that is part of the [GCC ARM embedded](https://launchpad.net/gcc-arm-embedded) uses newlib for its C library implementation. Newlib implements an effective memory allocator based on chunks or block allocation. This allocator initially gives itself one chunk of approximately 4K bytes. This provides enough space for other C functions that assume the existence of `malloc`, such as `printf`, have enough memory to function. In some initial tests there was about 1K of that left over for uses by the program. If you try to use more than that, and you haven't implemented a local version of `sbrk`, then `malloc` will return `ENOMEM`.

The function `sbrk` is the function that gives more memory to the memory allocator use for dynamic memory requests. In newlib there is a weak binding to the function `_sbrk_r` which is where the "platform" (this means your code), needs to tell the allocator what memory is available for it to give away. Below is an implemnentation of `_sbrk_r` that will enable `malloc` to use all of the unallocated memory on the system as dynamic memory.

```C
/*
 * sbrk.c
 *
 * This code written July 2018 by Chuck McManis (cmcmanis@mcmanis.com)
 * it may be freely used, reused, and modified with our without accrediting the
 * author.
 * 
 * This implements a larger heap than you get by default
 * in newlib. It uses the RAM between the end of the declared
 * data and the bottom of the "largest" stack for the heap.
 *
 * The only user interface to this code is the weakly bound
 * local_heap_setup() which is called the first time malloc
 * has to get more memory for the heap. This function passes
 * pointers to its two controls, the start address and end
 * address of the heap. Once called those are not changed.
 *
 * If the user does not define local_heap_setup in their code,
 * the RAM between _ebss and _stack - MAX_STACK_SIZE is used
 * for the heap. Typically this is RAM that is internal to the
 * SoC.
 *
 * On other processors, additional ram might become available
 * after reset and some peripheral setup (like PSRAM or SDRAM
 * on parts with the FMC peripheral). In that case the user
 * can define their own function local_heap_setup and put
 * the start and end address of heap into that external RAM.
 *
 * Note that memory MUST be contiguous between the start and
 * end point of the heap. If there are gaps in that memory
 * then malloc() will hard fault when it tries to use
 * memory from the gap.
 */
#include <stdint.h>
#include <errno.h>
#include <malloc.h>
#include "../util/util.h"

#define MAX_STACK_SIZE  8192

void local_heap_setup(uint8_t **start, uint8_t **end);

#pragma weak local_heap_setup = __local_ram

/* these are defined by the linker script */
extern uint8_t _ebss, _stack;

static uint8_t *_cur_brk = NULL;
static uint8_t *_heap_end = NULL;

/*
 * If not overridden, this puts the heap into the left
 * over ram between the BSS section and the stack while
 * preserving MAX_STACK_SIZE bytes for the stack itself.
 */
static void
__local_ram(uint8_t **start, uint8_t **end)
{
    *start = &_ebss;
    *end = (uint8_t *)(&_stack - MAX_STACK_SIZE);
}


/* prototype to make gcc happy */
void *_sbrk_r(struct _reent *, ptrdiff_t );

void *_sbrk_r(struct _reent *reent, ptrdiff_t diff)
{
    uint8_t *_old_brk;

    if (_heap_end == NULL) {
        local_heap_setup(&_cur_brk, &_heap_end);
    }

    _old_brk = _cur_brk;
    if (_cur_brk + diff > _heap_end) {
        reent->_errno = ENOMEM;
        return (void *)-1;
    }
    _cur_brk += diff;
    return _old_brk;
}
```
## How this code works

When you compile and link your code with `gcc` and `libopencm3` the resulting ELF file contains all the information you need to load it into FLASH. Additionally, during the linking process, the compiler keeps track of the address which is just beyond the last declared variables in RAM. That address is `_ebss` or the end of the BSS segment.

Since the stack grows "down", which is to say that it starts at a high address, and each time you push something on to the stack it uses a lower address in memory, it is placed at the end of RAM. Since `_ebss` represents the first address above the last defined use of RAM, the two points, `_ebss` and the end of RAM, represents all available unallocated space.

That said, you do need to reserve some space for the stack to grow into, so in the code that is defined by `MAX_STACK_SIZE` to be 8192 or 8K bytes.

So these two numbers, the first available address in RAM, and the last available address in RAM are stored into two static variables in the code, and when `_sbrk_r` is called and asked for more memory, they are used to decide if there is memory available or not.

If you read carefully though you noticed that there is another weak symbol definition in **this** code for the function `local_stack_setup`. We'll talk about that next.

## Using other memory for the heap

Sometimes there is a another chunk of RAM available that you can use for the heap. How can you use that RAM instead of the RAM between `_ebss` and the stack? That is where `local_heap_setup` comes in. The function `local_heap_setup` is called with pointers to the two pointers that define the beginning and end of the heap.

On some of the ST discovery boards there is an SDRAM chip that provides 8MB and sometimes 16MB of memory. These are boards that typically have video displays as well and so consume large chunks of memory with frame buffers and other graphics. So lets say you were using the STM32F469I-DISCO board which has a 16MB SDRAM chip on it. Once the SDRAM chip is configured and brought up, it makes 16MB of memory, starting at address `0xC0000000` appear in the processors address space. In this situation you could write the following function and put it into your code. Because the symbol is weakly linked the `_sbrk_r` function will call your code rather than its local version when it needs more memory. At that time your version of `local_heap_setup` can give it addresses that give it a 10MB heap size as shown. 
 
```C
/*
 * allocate the heap to the DRAM, 10MB at 0xC0000000
 */
void
local_heap_setup(uint8_t **start, uint8_t **end)
{
    *start = (uint8_t *)(0xc0000000);
    *end = (uint8_t *)(0xc0000000 + (10 * 1024 * 1024));
}
```
Allocations you will will be appearing in this space of memory after that call.

## Summary and usage

To use this code in your application, you will need to put the above `_sbrk_r` code into a file and link it with your program. If you wish to use define your own heap space then you will need to write your own version of `local_heap_setup` and have it put the addresses you want into the `start` and `end` pointers.