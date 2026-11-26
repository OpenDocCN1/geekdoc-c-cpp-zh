
Because the expression is not evaluated as part of the generic selection, the use of a macro in this solution is guaranteed to evaluate the macro parameter v only once.

```c
#include <complex.h>
#include <math.h>

static inline long llabs(long long v) {
    return v < 0 ? -v : v;
}

static inline long labs(long v) {
    return v < 0 ? -v : v;
}

static inline int iabs(int v) {
    return v < 0 ? -v : v;
}

static inline int sabs(short v) {
    return v < 0 ? -v : v;
}

static inline int scabs(signed char v) {
    return v < 0 ? -v : v;
}

#define ABS(v) _Generic(v, signed char : scabs, \
    short : sabs, \
    int : iabs, \
    long : labs, \
    long long : llabs, \
    float : fabsf, \
    double : fabs, \
    long double : fabsl, \
    double complex : cabs, \
    float complex : cabsf, \
    long double complex : cabsl)(v)

void func(int n) {
    /* Validate that n is within the desired range */
    int m = ABS(++n);
    /* ... */
}
```

Generic selections were introduced in C11 and are not available in C99 and earlier editions of the C Standard.

### 2.2.5 Compliant Solution (GCC)

GCC's __typeof extension makes it possible to declare and assign the value of the macro operand to a temporary of the same type and perform the computation on the temporary, consequently guaranteeing that the operand will be evaluated exactly once. Another GCC extension, known as statement expression, makes it possible for the block statement to appear where an expression is expected:

```c
#define ABS(x) __extension__ ({ __typeof (x) tmp = x; \
 tmp < 0 ? -tmp : tmp; })
```

Relying on such extensions makes code nonportable and violates MSC14-C. Do not introduce unnecessary platform dependencies.

### 2.2.6 Noncompliant Code Example (assert())

The assert() macro is a convenient mechanism for incorporating diagnostic tests in code. (See MSC11-C. Incorporate diagnostic tests using assertions.) Expressions used as arguments to the standard assert() macro should not have side effects. The behavior of the assert() macro depends on the definition of the object-like macro NDEBUG. If the macro NDEBUG is undefined, the assert() macro is defined to evaluate its expression argument and, if the result of the expression compares equal to 0, call the abort() function. If NDEBUG is defined, assert() is defined to expand to ((void)0). Consequently, the expression in the assertion is not evaluated, and no side effects it may have had otherwise take place in non-debugging executions of the code.

This noncompliant code example includes an assert() macro containing an expression (index++) that has a side effect:

```c
#include <assert.h>
#include <stddef.h>
void process(size_t index) {
assert(index++ > 0); /* Side effect */
/* ... */
}
```

### 2.2.7 Compliant Solution (assert())

This compliant solution avoids the possibility of side effects in assertions by moving the expression containing the side effect outside of the assert() macro.

```c
#include <assert.h>
#include <stddef.h>
void process(size_t index) {
assert(index > 0); /* No side effect */
++index;
}
```

```c
/* ... */
}
```

### 2.2.8 Exceptions

**PRE31-C-EX1**: An exception can be made for invoking an `unsafe` macro with a function call argument provided that the function has no side effects. However, it is easy to forget about obscure side effects that a function might have, especially library functions for which source code is not available; even changing `errno` is a side effect. Unless the function is user-written and does nothing but perform a computation and return its result without calling any other functions, it is likely that many developers will forget about some side effect. Consequently, this exception must be used with great care.

### 2.2.9 Risk Assessment

Invoking an unsafe macro with an argument that has side effects may cause those side effects to occur more than once. This practice can lead to `unexpected` program behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| PRE31-C | Low | Unlikely | Low | P3 | L3 |

### 2.2.10 Related Guidelines

| SEI CERT C Coding Standard | PRE00-C. Prefer inline or static functions to function-like macros<br>PRE12-C. Do not define unsafe macros<br>MSC14-C. Do not introduce unnecessary platform dependencies<br>DCL37-C. Do not declare or define a reserved identifier |
| SEI CERT C++ Coding Standard | PRE31-CPP. Avoid side-effects in arguments to unsafe macros |
| CERT Oracle Secure Coding Standard for Java | EXP06-J. Expressions used in assertions must not produce side effects |
| ISO/IEC TR 24772:2013 | Pre-processor Directives [NMP] |
| MISRA C:2012 | Rule 20.5 (advisory) |

### 2.2.11 Bibliography

| [Dewhurst 2002] | Gotcha #28, "Side Effects in Assertions" |
| [ISO/IEC 9899:2011] | Subclause 6.5.1.1, "Generic Selection" |
| [Plum 1985] | Rule 1-11 |

### 2.3 PRE32-C. Do not use preprocessor directives in invocations of function-like macros

The arguments to a macro must not include preprocessor directives, such as `#define`, `#ifdef`, and `#include`. Doing so results in undefined behavior, according to the C Standard, 6.10.3, paragraph 11 [ISO/IEC 9899:2011]:

> The sequence of preprocessing tokens bounded by the outside-most matching parentheses forms the list of arguments for the function-like macro. The individual arguments within the list are separated by comma preprocessing tokens, but comma preprocessing tokens between matching inner parentheses do not separate arguments. If there are sequences of preprocessing tokens within the list of arguments that would otherwise act as preprocessing directives, the behavior is undefined.

See also undefined behavior 93.

This rule also applies to the use of preprocessor directives in arguments to a function where it is unknown whether or not the function is implemented using a macro. For example, standard library functions, such as `memcpy()`, `printf()`, and `assert()`, may be implemented as macros.

### 2.3.1 Noncompliant Code Example

In this noncompliant code example [GCC Bugs], the programmer uses preprocessor directives to specify platform-specific arguments to `memcpy()`. However, if `memcpy()` is implemented using a macro, the code results in undefined behavior.

```c
#include <string.h>

void func(const char *src) {
    /* Validate the source string; calculate size */
    char *dest;
    /* malloc() destination string */
    memcpy(dest, src,
    #ifdef PLATFORM1
        12
    #else
        24
    #endif
    );
    /* ... */
}
```

### 2.3.2 Compliant Solution

In this compliant solution [GCC Bugs], the appropriate call to memcpy() is determined outside the function call:

```c
#include <string.h>

void func(const char *src) {
    /* Validate the source string; calculate size */
    char *dest;

    /* malloc() destination string */
    #ifdef PLATFORM1
        memcpy(dest, src, 12);
    #else
        memcpy(dest, src, 24);
    #endif
    /* ... */
}
```

### 2.3.3 Risk Assessment

Including preprocessor directives in macro arguments is undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PRE32-C | Low | Unlikely | Medium | P2 | L3 |

### 2.3.4 Bibliography

| [GCC Bugs] | "Non-bugs" |
| :--- | :--- |
| [ISO/IEC 9899:2011] | 6.10.3, "Macro Replacement" |

## 3 Declarations and Initialization (DCL)

### 3.1 DCL30-C. Declare objects with appropriate storage durations

Every object has a storage duration that determines its lifetime: static, thread, automatic, or allocated.

According to the C Standard, 6.2.4, paragraph 2 [ISO/IEC 9899:2011],

> > The lifetime of an object is the portion of program execution during which storage is guaranteed to be reserved for it. An object exists, has a constant address, and retains its last-stored value throughout its lifetime. If an object is referred to outside of its lifetime, the behavior is undefined. The value of a pointer becomes indeterminate when the object it points to reaches the end of its lifetime.

Do not attempt to access an object outside of its lifetime. Attempting to do so is undefined behavior and can lead to an exploitable vulnerability. (See also undefined behavior 9 in the C Standard, Annex J.)

### 3.1.1 Noncompliant Code Example (Differing Storage Durations)

In this noncompliant code example, the address of the variable `c_str` with automatic storage duration is assigned to the variable `p`, which has static storage duration. The assignment itself is valid, but it is invalid for `c_str` to go out of scope while `p` holds its address, as happens at the end of `dont_do_this()`.

```c
#include <stdio.h>

const char *p;
void dont_do_this(void) {
    const char c_str[] = "This will change";
    p = c_str; /* Dangerous */
}

void innocuous(void) {
    printf("%s\n", p);
}

int main(void) {
    dont_do_this();
    innocuous();
    return 0;
}
```
