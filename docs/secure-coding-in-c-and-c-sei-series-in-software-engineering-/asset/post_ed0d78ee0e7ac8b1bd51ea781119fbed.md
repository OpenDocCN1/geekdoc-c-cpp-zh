
applying the `alignof` operator to the appropriate type.

One issue with allocating more strictly aligned memory involves reallocation. If you call the `realloc()` function on a pointer returned from `aligned_alloc()`, the C Standard does not require that the stricter-than-normal alignment be preserved. This issue is described further by *The CERT C Secure Coding Standard* [Seacord 2008], "MEM36-C. Check for alignment of memory space before calling `realloc()` function."

## alloca() and Variable-Length Arrays

The `alloca()` function allocates memory in the stack frame of the caller. This memory is automatically freed when the function that called `alloca()` returns. The `alloca()` function returns a pointer to the beginning of the allocated space.

The `alloca()` function is not defined in POSIX or C but can be found on a number of BSD systems, GCC, and Linux distributions. The `alloca()` function is often implemented as an inline function, often consisting of a single instruction to adjust the stack pointer. As a result, `alloca()` does not return a null error and can make allocations that exceed the bounds of the stack.

Because memory allocated by the standard C memory allocation functions must be freed, programmers often get confused and free the memory returned by `alloca()`, which must not be freed. Calling `free()` on a pointer not obtained by calling a memory allocation function is a serious error and undefined behavior. Specifically, the C Standard states that the behavior is undefined if the pointer argument to the `free()` or `realloc()` function does not match a pointer earlier returned by a memory management function or if the space has been deallocated by a call to `free()` or `realloc()`.

Although it has some advantages, the use of `alloca()` is discouraged. In particular, it should not be used with large or unbounded allocations because using this function will exhaust the memory allocated to the stack.

The C99 standard introduced a better `alloca()` function in the form of variable-length arrays (VLAs). VLAs are a conditional feature that may not be supported by your implementation. The `__STDC_NO_VLA__` macro will be defined as the integer constant 1 if your implementation does not support VLAs.

VLAs are essentially the same as traditional C arrays except that they are declared with a size that is not a constant integer expression. VLAs can be declared only at block scope or function prototype scope and no linkage. A VLA can be declared as follows:

```
int f(size_t size) {
    char vla[size];
    /* ... */
}
```

The lifetime of a VLA extends from its declaration until execution of the program leaves the scope of the declaration.

Leaving the innermost block containing the declaration or jumping to a point in that block or to an embedded block before the declaration are all examples of leaving the scope of the declaration.

Undefined behavior occurs if the size does not evaluate to a positive value. In addition, if the magnitude of the argument is excessive, the program may behave in an unexpected way, for example, by making allocations that exceed the bounds of the stack. An attacker may be able to leverage this behavior to overwrite critical program data [Griffiths 2006]. The programmer must ensure that size arguments to VLAs, especially those derived from untrusted data, are in a valid range. The size of each instance of a VLA type does not change during its lifetime. See *The CERT C Secure Coding Standard* [Seacord 2008], "ARR32-C. Ensure size arguments for variable length arrays are a valid range," for more information.

A full declarator is a declarator that is not part of another declarator. If there is a declarator specifying a VLA type in the nested sequence of declarators in a full declarator, the type specified by the full declarator is variably modified. For example, in the following declarator:

```
int *a[n]; // variable length array of pointers to ints
```

the full declarator is `*a[n]`. The inner declarator is `a[n]`, which is variably modified, so the outer one is too. Additionally, any type derived by declarator type derivation from a variably modified type is itself variably modified.

## 4.2. Common C Memory Management Errors

Dynamic memory management in C programs can be extremely complicated and consequently prone to defects. Common programming defects related to memory management include initialization errors, failing to check return values, dereferencing null or invalid pointers, referencing freed memory, freeing the same memory multiple times, memory leaks, and zero-length allocations.

indeterminate. A common error is incorrectly assuming that `malloc()` initializes this memory to all bits zero. This problem is further described by *The CERT C Secure Coding Standard* [Seacord 2008], “MVO9-C. Do not assume memory allocation functions initialize memory.” Failure to follow this recommendation can result in violations of “EXP33-C. Do not reference uninitialized memory.”

## Example 4.1. Reading Uninitialized Memory

Click here to view code image

```
01 /* return y = Ax */
02 int *matvec(int **A, int *x, int n) {
03   int *y = malloc(n * sizeof(int));
04   int i, j;
05
06   for (i = 0; i < n; i++)
07     for (j = 0; j < n; j++)
08       y[i] += A[i][j] * x[j];
09
10   return y;
11 }
```

Initializing large blocks of memory can degrade performance and is not always necessary. The decision by the C standards committee to not require `malloc()` to initialize this memory reserves this decision for the programmer. If required, you can initialize memory using `memset()` or by calling `calloc()`, which zeros the memory. When calling `calloc()`, ensure that the arguments, when multiplied, do not wrap. *The CERT C Secure Coding Standard* [Seacord 2008], “MEM07-C. Ensure that the arguments to `calloc()`, when multiplied, can be represented as a `size_t`,” further describes this problem.

Failing to initialize memory when required can also create a confidentiality or privacy risk. An example of this risk is the Sun tarball vulnerability [Graff 2003]. The tar program is used to create archival files on UNIX systems. In this case, the tar program on Solaris 2.0 systems inexplicably included fragments of the `/etc/passwd` file, an example of an information leak that could compromise system security.

The UNIX tar (tape archive) command was originally designed to copy blocks of disk storage to magnetic tape. Today, tar is the predominant method of grouping files for transfer between UNIX systems.

The problem in this case was that the `tar` utility failed to initialize the dynamically allocated memory it was using to read a block of data from the disk. Unfortunately, before allocating this block, the `tar` utility invoked a system call to look up user information from the `/etc/passwd` file. This memory chunk was deallocated by `free()` and then reallocated to the `tar` utility as the read buffer. The `free()` function is similar to `malloc()` in that neither is required to clear memory, and it would be unusual to find an implementation that did so. Sun fixed the Sun tarball vulnerability by replacing the call to `malloc()` with a call to `calloc()` in the `tar` utility. The existing solution is extremely fragile because any changes may result in the sensitive information being reallocated elsewhere in the program and leaked again, resulting in a *déjà vu* (a vulnerability that has “already been seen”).

In cases like the Sun tarball vulnerability, where sensitive information is used, it is important to clear or overwrite the sensitive information before calling `free()`, as recommended by MEM03-C of *The CERT C Secure Coding Standard* [Seacord 2008]: “Clear sensitive information stored in reusable resources.” Clearing or overwriting memory is typically accomplished by calling the C Standard `memset()` function. Unfortunately, compiler optimizations may silently remove a call to `memset()` if the memory is not accessed following the write. To avoid this possibility, you can use the `memset_s()` function defined in Annex K of the C Standard (if available). Unlike `memset()`, the `memset_s()` function assumes that the memory being set may be accessed in the future, and consequently the function call cannot be optimized away. See *The CERT C Secure Coding Standard* [Seacord 2008], “MSC06-C. Be aware of compiler optimization when dealing with sensitive data,” for more information.

## Failing to Check Return Values

Memory is a limited resource and can be exhausted. Available memory is typically bounded by the sum of the amount of physical memory and the swap space allocated to the operating system by the administrator. For example, a system with 1GB of physical memory configured with 2GB of swap space may be able to allocate, at most, 3GB of heap space to all running processes (minus the size of the operating system itself and the text and data segments of all running processes). Once all virtual memory is allocated, requests for more memory will fail. AIX and Linux have (nonconforming) behavior whereby
