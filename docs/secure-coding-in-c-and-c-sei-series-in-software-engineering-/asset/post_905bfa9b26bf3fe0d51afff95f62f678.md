
| Flag | Description |
|---|---|
| A | Abort. Memory allocation functions will terminate the process rather than tolerate failure. The core file will represent the time of failure rather than when the null pointer was accessed. |
| X | Instead of returning an error for any allocation function, display a diagnostic message on stderr and call abort(). |
| J | Junk. Fill some junk into the area allocated. Currently, junk is bytes of 0xd0. |
| Z | Zero. Fill some junk into the area allocated (see J) except for the exact length the user asked for, which is zeroed. |

After the Concurrent Versions System (CVS) double-free vulnerability (see “CVS Server Double-Free”), the A option was made automatic and mandatory for sensitive processes (which were somewhat arbitrarily defined as setuid, setgid, root, or wheel processes):

```
if (malloc_abort || issetugid() ||
    getuid() == 0 || getgid() == 0)
```

A more complete description of the CVS server vulnerability and the security implications on phkmalloc are documented in “BSD Heap Smashing” [Smashing 2005].

Because of the success of pointer checks, the J (junk) and Z (zero) options were added to find even more memory management defects. The J option fills the allocated area with the value 0xd0 because when 4 of these bytes are turned into a pointer (0xd0d0d0d0), it references the kernel's protected memory so that the process will abnormally terminate. The Z option also fills the memory with junk except for the exact length the user asked for, which is zeroed. FreeBSD's version of phkmalloc can also provide a trace of all memory allocation and deallocation requests using the ktrace() facility with the U option.

phkmalloc has been used to discover memory management defects in fsck, ypserv, cvs, mountd, inetd, and other programs. phkmalloc determines which options are set by scanning for flags in the following locations:

- 1. The symbolic link /etc/malloc.conf
- 2. The environment variable MALLOC_OPTIONS
- 3. The global variable malloc_options

Flags are single letters; uppercase means on, lowercase means off.

## Randomization

Randomization works on the principle that it is harder to hit a moving target than a still target. Addresses of memory allocated by malloc() are fairly predictable. Randomizing the addresses of blocks of memory returned by the memory manager can make it more difficult to exploit a heap-based vulnerability.

Randomizing memory addresses can occur in multiple locations. For both the Windows and UNIX operating systems, the memory manager requests memory pages from the operating system, which are then broken up into small chunks and managed as required by the application process. It is possible to randomize both the pages returned by the operating system and addresses of chunks returned by the memory manager.

The OpenBSD kernel, for example, uses mmap() to allocate or map additional memory pages. The mmap() function returns a random address each time an allocation is performed as long as the MAP_FIXED flag is not specified. The malloc() function can also be configured to return random chunks. The result is that each time a program is run, it exhibits different address space behavior, making it harder for an attacker to guess the location of memory structures that must be overwritten to exploit a vulnerability. Because randomization can make debugging difficult, it can usually be enabled or disabled at runtime. Also, randomization adds an unpredictable but often significant performance overhead.

## OpenBSD

The OpenBSD UNIX variant was designed with an additional emphasis on security. OpenBSD adopted phkmalloc and adapted it to support randomization and guard pages—unmapped pages placed between all allocations of memory the size of one page or larger to detect overflow. Table 4.3 shows some of the additional security options added for the OpenBSD version of phkmalloc. The default options are AJ.

### Table 4.3. Security Options for OpenBSD phkmalloc

| Flag | Description |
|---|---|
| F | Freeguard. Enables use after free protection. Unused pages on the free list are read- and write-protected to cause a segmentation fault upon access. |
| G | Guard. Enables guard pages and chunk randomization. Each page size or larger allocation is followed by a guard page that causes a segmentation fault upon any access. Smaller-than-page-size chunks are returned in a random order. |

## The jemalloc Memory Manager

The jemalloc memory manager was written by Jason Evans for FreeBSD because there was a need for a high-performance, symmetric multiprocessing (SMP)-enabled memory allocator for libc. The jemalloc memory manager was designed after phkmalloc with an additional emphasis on scalability and fragmentation behavior. jemalloc was integrated into FreeBSD and supports many of the same security features as phkmalloc. It scales in performance with the number of threads up to the number of processors. Afterward, performance remains constant [Evans 2006].

To deal with synchronization of multiple threads, jemalloc divides the heap into multiple subheaps called arenas. The probability of concurrent access to any single arena can be reduced by using four times as many arenas as processors, aiding scalability.

Several versions of jemalloc are available, from the canonical distribution for FreeBSD, Linux, Windows, and Mac OS to the default memory managers for Mozilla Firefox and NetBSD.

The jemalloc memory manager does not implement unlinking or front linking, which have proven to be catalytic for the exploitation of dlmalloc and Microsoft Windows allocators. Exploits have been demonstrated that focus instead on how to force memory allocation functions to return a chunk that is likely to point to an already initialized memory region in hope that the region in question may hold objects important for the functionality of the target application, such as virtual pointers (VPTRs), function pointers, and buffer sizes [huku 2012]. Considering the various anti-exploitation mechanisms present in modern operating systems (for example, address space layout randomization [ASLR] and data execution prevention [DEP]), such an outcome might be far more useful than an arbitrary memory write for an attacker [argp 2012].

## Static Analysis

ISO/IEC TS 17961 [Seacord 2012a] defines C secure coding rules that require analysis engines to diagnose violations of these rules as a matter of conformance to this specification. These rules provide a minimum coverage guarantee to customers of any and all conforming static analysis implementations and are being adopted by numerous analyzer vendors.

ISO/IEC TS 17961 includes a number of rules meant to detect security flaws using standard C library functions, including the following:

- [accfree] Accessing freed memory: After an allocated block of dynamic storage is deallocated by a memory management function, the evaluation of any pointers into the freed memory, including being dereferenced or acting as an operand of an arithmetic operation, type cast, or right-hand side of an assignment, shall be diagnosed.
- [nullref] Dereferencing an out-of-domain pointer: Dereferencing a tainted or out-of-domain pointer shall be diagnosed.
- [fileclose] Failing to close files or free dynamic memory when they are no longer needed: A call to a standard memory allocation function shall be diagnosed after the lifetime of the last pointer object that stores the return value of the call has ended without a call to a standard memory deallocation function with that pointer value.
- [liberr] Failing to detect and handle standard library errors: Failure to branch conditionally on detection or absence of a standard library error condition shall be diagnosed. Table 4.4 lists standard C memory allocation functions and their return values on success and error.

### Table 4.4. Library Functions and Returns

| Function | Successful Return | Error Return |
|---|---|---|
| aligned_alloc | Pointer to space | NULL |
| calloc | Pointer to space | NULL |
| malloc | Pointer to space | NULL |
| realloc | Pointer to space | NULL |

- [libptr] Forming invalid pointers by library function: A call to a standard memory allocation function is presumed to be intended for type T * when it appears in any of the following contexts:

  - In the right operand of an assignment to an object of type T *
  - In an initializer for an object of type T *
  - In an expression that is passed as an argument of type T *
  - In the expression of a return statement for a function returning type T *

A call to a standard memory allocation function taking a size integer argument n and presumed to be intended for type T * shall be diagnosed when n < sizeof(T).

- [dblfree] Freeing memory multiple times: Freeing memory multiple times shall be diagnosed.

- [uninitref] Referencing uninitialized memory: Accessing uninitialized memory by an lvalue of a type other than unsigned char shall be diagnosed.

To the greatest extent feasible, a static analysis should be both sound and complete with respect to enforceable rules. An analyzer is considered sound (with respect to a specific rule) if it does not give a false-negative result, meaning it is able to find all violations of a rule within the entire program. An analyzer is considered complete if it does not issue false-positive results, or false alarms. There are frequently trade-offs between false negatives and false positives for automated tools that require minimal human input and that scale to large code bases.

## Runtime Analysis Tools

Runtime analysis tools that can detect memory violations are extremely helpful in eliminating memory-related defects that can lead to heap-based vulnerabilities. These tools typically have high runtime overheads that prevent their use in deployed systems. Instead, these tools are generally used during testing. To be effective, the tools must be used with a test suite that evaluates failure modes as well as handled user scenarios.

## Purity

Purify and PurifyPlus are runtime analysis tools from IBM (formerly Rational). Purify performs memory corruption and memory leak detection functions and is available for both Windows and Linux platforms [IBM 2012a]. It detects at runtime when a program reads or writes freed memory or frees nonheap or unallocated memory, and it identifies writes beyond the bounds of an array. It labels memory states by color depending on what read, write, and free operations are legal, as shown in Figure 4.21.
