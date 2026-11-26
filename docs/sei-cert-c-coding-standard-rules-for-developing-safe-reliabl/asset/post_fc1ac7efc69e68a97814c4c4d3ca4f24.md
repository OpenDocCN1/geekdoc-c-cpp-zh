
```c
printf("%s, %s!\n", salutation().a, addressee().a);
return 0;
}
```

### 4.5.2 Compliant Solution

This compliant solution stores the structures returned by the call to `addressee()` before calling the `printf()` function. Consequently, this program conforms to both C99 and C11.

```c
#include <stdio.h>

struct X { char a[8]; };

struct X salutation(void) {
    struct X result = { "Hello" };
    return result;
}

struct X addressee(void) {
    struct X result = { "world" };
    return result;
}

int main(void) {
    struct X my_salutation = salutation();
    struct X my_addressee = addressee();

    printf("%s, %s!\n", my_salutation.a, my_addressee.a);
    return 0;
}
```

### 4.5.3 Noncompliant Code Example

This noncompliant code example attempts to retrieve an array and increment the array's first value. The array is part of a struct that is returned by a function call. Consequently, the array has temporary lifetime, and modifying the array is undefined behavior.

```c
#include <stdio.h>

struct X { int a[6]; };

struct X addressee(void) {
    struct X result = { 1, 2, 3, 4, 5, 6 };
    return result;
}

int main(void) {
    printf("%*x", ++(addressee().a[0]));
    return 0;
}
```

### 4.5.4 Compliant Solution

This compliant solution stores the structure returned by the call to `addressee()` as `my_x` before calling the `printf()` function. When the array is modified, its lifetime is no longer temporary but matches the lifetime of the block in `main()`.

```c
#include <stdio.h>

struct X { int a[6]; };

struct X addressee(void) {
    struct X result = { 1, 2, 3, 4, 5, 6 };
    return result;
}

int main(void) {
    struct X my_x = addressee();
    printf("%d", ++(my_x.a[0]));
    return 0;
}
```

### 4.5.5 Risk Assessment

Attempting to modify an array or access it after its lifetime expires may result in erroneous program behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| EXP35-C | Low | Probable | Medium | P4 | L3 |

### 4.5.6 Related Guidelines

- ISO/IEC TR 24772:2013
- Dangling References to Stack Frames [DCM]
- Side-effects and Order of Evaluation [SAM]

### 4.5.7 Bibliography

- [ISO/IEC 9899:2011]
- 6.2.4, “Storage Durations of Objects”

## 4.6 EXP36-C. Do not cast pointers into more strictly aligned pointer types

Do not convert a pointer value to a pointer type that is more strictly aligned than the referenced type. Different alignments are possible for different types of objects. If the type-checking system is overridden by an explicit cast or the pointer is converted to a void pointer (void *) and then to a different type, the alignment of an object may be changed.

The C Standard, 6.3.2.3, paragraph 7 [ISO/IEC 9899:2011], states

> A pointer to an object or incomplete type may be converted to a pointer to a different object or incomplete type. If the resulting pointer is not correctly aligned for the referenced type, the behavior is undefined.

See undefined behavior 25.

If the misaligned pointer is dereferenced, the program may terminate abnormally. On some architectures, the cast alone may cause a loss of information even if the value is not dereferenced if the types involved have differing alignment requirements.

### 4.6.1 Noncompliant Code Example

In this noncompliant example, the char pointer c is converted to the more strictly aligned int pointer ip. On some implementations, cp will not match sc. As a result, if a pointer to one object type is converted to a pointer to a different object type, the second object type must not require stricter alignment than the first.

```c
#include <assert.h>

void func(void) {
    char c = 'x';
    int *ip = (int *)&c; /* This can lose information */
    char *cp = (char *)ip;

    /* Will fail on some conforming implementations */
    assert(cp == &c);
}
```

### 4.6.2 Compliant Solution (Intermediate Object)

In this compliant solution, the char value is stored into an object of type int so that the pointer's value will be properly aligned:

```c
#include <assert.h>

void func(void) {
    char c = 'x';
    int i = c;
    int *ip = &i;
    assert(ip == &i);
}
```

### 4.6.3 Noncompliant Code Example

The C Standard allows any object pointer to be cast to and from `void *`. As a result, it is possible to silently convert from one pointer type to another without the compiler diagnosing the problem by storing or casting a pointer to `void *` and then storing or casting it to the final type. In this noncompliant code example, `loop_function()` is passed the `char` pointer `loop_ptr` but returns an object of type `int` pointer:

```c
int *loop_function(void *v_pointer) {
/* ... */
return v_pointer;
}

void func(char *loop_ptr) {
int *int_ptr = loop_function(loop_ptr);
/* ... */
}
```

This example compiles without warning using GCC 4.8 on Ubuntu Linux 14.04. However, `v_pointer` can be more strictly aligned than an object of type `int *`.

### 4.6.4 Compliant Solution

Because the input parameter directly influences the return value, and `loop_function()` returns an object of type `int *`, the formal parameter `v_pointer` is redeclared to accept only an object of type `int *`:

```c
int *loop_function(int *v_pointer) {
/* ... */
return v_pointer;
}

void func(int *loop_ptr) {
int *int_ptr = loop_function(loop_ptr);
/* ... */
}
```

### 4.6.5 Noncompliant Code Example

Some architectures require that pointers are correctly aligned when accessing objects larger than a byte. However, it is common in system code that unaligned data (for example, the network stacks) must be copied to a properly aligned memory location, such as in this noncompliant code example:

```c
#include <string.h>

struct foo_header {
    int len;
    /* ... */
};

void func(char *data, size_t offset) {
    struct foo_header *tmp;
    struct foo_header header;

    tmp = (struct foo_header *)(data + offset);
    memcpy(&header, tmp, sizeof(header));

    /* ... */
}
```

Assigning an unaligned value to a pointer that references a type that needs to be aligned is undefined behavior. An implementation may notice, for example, that tmp and header must be aligned and use an inline memcpy() that uses instructions that assume aligned data.

### 4.6.6 Compliant Solution

This compliant solution avoids the use of the foo_header pointer:

```c
#include <string.h>

struct foo_header {
    int len;
    /* ... */
};

void func(char *data, size_t offset) {
    struct foo_header header;
    memcpy(&header, data + offset, sizeof(header));

    /* ... */
}
```

### 4.6.7 Exceptions

EXP36-C-EX1: Some hardware architectures have relaxed requirements with regard to pointer alignment. Using a pointer that is not properly aligned is correctly handled by the architecture, although there might be a performance penalty. On such an architecture, improper pointer alignment is permitted but remains an efficiency problem.

EXP36-C-EX2: If a pointer is known to be correctly aligned to the target type, then a cast to that type is permitted. There are several cases where a pointer is known to be correctly aligned to the target type. The pointer could point to an object declared with a suitable alignment specifier. It could point to an object returned by `aligned_alloc()`, `calloc()`, `malloc()`, or `realloc()`, as per the C standard, section 7.22.3, paragraph 1 [ISO/IEC 9899:2011].

This compliant solution uses the alignment specifier, which is new to C11, to declare the `char` object `c` with the same alignment as that of an object of type `int`. As a result, the two pointers reference equally aligned pointer types:

```c
#include <stdalign.h>
#include <assert.h>

void func(void) {
  /* Align c to the alignment of an int */
  alignas(int) char c = 'x';
  int *ip = (int *)&c;
  char *cp = (char *)ip;
  /* Both cp and &c point to equally aligned objects */
  assert(cp == &c);
}
```

### 4.6.8 Risk Assessment

Accessing a pointer or an object that is not properly aligned can cause a program to crash or give erroneous information, or it can cause slow pointer accesses (if the architecture allows misaligned accesses).

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| EXP36-C | Low | Probable | Medium | P4 | L3 |

### 4.6.9 Related Guidelines

| SEI CERT C++ Coding Standard | EXP56-CPP. Do not cast pointers into more strictly aligned pointer types |
|---|---|
| ISO/IEC TR 24772:2013 | Pointer Casting and Pointer Type Changes [HFC] |
| ISO/IEC TS 17961 | Converting pointer values to more strictly aligned pointer types [alignconv] |
