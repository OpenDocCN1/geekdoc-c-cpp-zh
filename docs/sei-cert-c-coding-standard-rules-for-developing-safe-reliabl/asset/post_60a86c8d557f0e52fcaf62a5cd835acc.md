
const char *first = s->buf;
const char *last = s->buf + s->len;
while (first != last) { /* Avoid incrementing here */
    if (**first == (unsigned char)c) {
        return first;
    }
}
return NULL;
}
void g(void) {
    struct S *s = (struct S *)malloc(sizeof(struct S));
    if (s == NULL) {
        /* Handle error */
    }
    s->len = 0;
    find(s, 'a');
}

### 7.1.12 Noncompliant Code Example (Null Pointer Arithmetic)

This noncompliant code example is similar to an Adobe Flash Player vulnerability that was first exploited in 2008. This code allocates a block of memory and initializes it with some data. The data does not belong at the beginning of the block, which is left uninitialized. Instead, it is placed offset bytes within the block. The function ensures that the data fits within the allocated block.

```
#include <string.h>
#include <stdlib.h>
char *init_block(size_t block_size, size_t offset,
                 char *data, size_t data_size) {
    char *buffer = malloc(block_size);
    if (data_size > block_size || block_size - data_size < offset) {
        /* Data won't fit in buffer, handle error */
    }
    memcpy(buffer + offset, data, data_size);
    return buffer;
}
```

This function fails to check if the allocation succeeds, which is a violation of ERR33-C. Detect and handle standard library errors. If the allocation fails, then malloc() returns a null pointer. The null pointer is added to offset and passed as the destination argument to memcpy(). Because a null pointer does not point to a valid object, the result of the pointer arithmetic is undefined behavior 46.

An attacker who can supply the arguments to this function can exploit it to execute arbitrary code. This can be accomplished by providing an overly large value for block_size, which causes malloc() to fail and return a null pointer. The offset argument will then serve as the destination address to the call to memcpy(). The attacker can specify the data and data_size arguments to provide the address and length of the address, respectively, that the attacker wishes to write into the memory referenced by offset. The overall result is that the call to memcpy() can be exploited by an attacker to overwrite an arbitrary memory location with an attacker-supplied address, typically resulting in arbitrary code execution.

### 7.1.13 Compliant Solution (Null Pointer Arithmetic)

This compliant solution ensures that the call to malloc() succeeds:

```c
#include <string.h>
#include <stdlib.h>

char *init_block (size_t block_size, size_t offset,
                  char *data, size_t data_size) {
  char *buffer = malloc(block_size);
  if (NULL == buffer) {
    /* Handle error */
  }
  if (data_size > block_size || block_size - data_size < offset) {
    /* Data won't fit in buffer, handle error */
  }
  memcpy(buffer + offset, data, data_size);
  return buffer;
}
```

### 7.1.14 Risk Assessment

Writing to out-of-range pointers or array subscripts can result in a buffer overflow and the execution of arbitrary code with the permissions of the vulnerable process. Reading from out-of-range pointers or array subscripts can result in unintended information disclosure.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ARR30-C | High | Likely | High | P9 | L2 |

### 7.1.14.1 Related Vulnerabilities

CVE-2008-1517 results from a violation of this rule. Before Mac OS X version 10.5.7, the XNU kernel accessed an array at an unverified user-input index, allowing an attacker to execute arbitrary code by passing an index greater than the length of the array and therefore accessing outside memory [xorl 2009].

### 7.1.15 Related Guidelines

| ISO/IEC TR 24772:2013 | Arithmetic Wrap-Around Error [FIF] Unchecked Array Indexing [XYZ] |
| --- | --- |
| ISO/IEC TS 17961 | Forming or using out-of-bounds pointers or array subscripts [invptr] |
| MITRE CWE | CWE-119, Improper Restriction of Operations within the Bounds of a Memory Buffer<br>CWE-122, Heap-based Buffer Overflow<br>CWE-123, Write-what-where Condition<br>CWE-125, Out-of-bounds Read<br>CWE-129, Improper Validation of Array Index<br>CWE-788, Access of Memory Location after End of Buffer |
| MISRA C:2012 | Rule 18.1 (required) |

### 7.1.16 Bibliography

| [Finlay 2003] | |
| --- | --- |
| [Microsoft 2003] | |
| [Pethia 2003] | |
| [Seacord 2013b] | Chapter 1, “Running with Scissors” |
| [Viega 2005] | Section 5.2.13, “Unchecked Array Indexing” |
| [xorl 2009] | “CVE-2008-1517: Apple Mac OS X (XNU) Missing Array Index Validation” |

## 7.2 ARR32-C. Ensure size arguments for variable length arrays are in a valid range

Variable length arrays (VLAs), a conditionally supported language feature, are essentially the same as traditional C arrays except that they are declared with a size that is not a constant integer expression and can be declared only at block scope or function prototype scope and no linkage. When supported, a variable length array can be declared

```
{ /* Block scope */
    char vla[size];
}
```

where the integer expression size and the declaration of vla are both evaluated at runtime. If the size argument supplied to a variable length array is not a positive integer value, the behavior is undefined. (See undefined behavior 75.) Additionally, if the magnitude of the argument is excessive, the program may behave in an unexpected way. An attacker may be able to leverage this behavior to overwrite critical program data [Griffiths 2006]. The programmer must ensure that size arguments to variable length arrays, especially those derived from untrusted data, are in a valid range.

Because variable length arrays are a conditionally supported feature of C11, their use in portable code should be guarded by testing the value of the macro __STDC_NO_VLA__. Implementations that do not support variable length arrays indicate it by setting __STDC_NO_VLA__ to the integer constant 1.

### 7.2.1 Noncompliant Code Example

In this noncompliant code example, a variable length array of size is declared. The size is declared as size_t in compliance with INT01-C. Use rsize_t or size_t for all integer values representing the size of an object.

```
#include <stddef.h>

extern void do_work(int *array, size_t size);

void func(size_t size) {
    int vla[size];
    do_work(vla, size);
}
```

However, the value of size may be zero or excessive, potentially giving rise to a security vulnerability.

### 7.2.2 Compliant Solution

This compliant solution ensures the size argument used to allocate `vla` is in a valid range (between 1 and a programmer-defined maximum); otherwise, it uses an algorithm that relies on dynamic memory allocation. The solution also avoids unsigned integer wrapping that, given a sufficiently large value of `size`, would cause `malloc` to allocate insufficient storage for the array.

```
#include <stdint.h>
#include <stdlib.h>

enum { MAX_ARRAY = 1024 };
extern void do_work(int *array, size_t size);

void func(size_t size) {
    if (0 == size || SIZE_MAX / sizeof(int) < size) {
        /* Handle error */
        return;
    }

    if (size < MAX_ARRAY) {
        int vla[size];
        do_work(vla, size);
    } else {
        int *array = (int *)malloc(size * sizeof(int));
        if (array == NULL) {
            /* Handle error */
        }
        do_work(array, size);
        free(array);
    }
}
```

### 7.2.3 Noncompliant Code Example (sizeof)

The following noncompliant code example defines `A` to be a variable length array and then uses the `sizeof` operator to compute its size at runtime. When the function is called with an argument greater than `SIZE_MAX / (NI * sizeof(int))`, the runtime `sizeof` expression may wrap around, yielding a result that is smaller than the mathematical product `NI * n2 * sizeof(int)`. The call to `malloc()`, if successful, will then allocate storage for fewer than `n2` elements of the array, causing one or more of the final `memset()` calls in the `for` loop to write past the end of that storage.

```
#include <stdint.h>
#include <string.h>

enum { NI = 4096 };

void *func(size_t n2) {
    typedef int A[n2][NI];
}
```
