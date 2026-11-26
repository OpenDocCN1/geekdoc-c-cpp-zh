

## 4.9 EXP40-C. 不要修改常量对象

The C Standard, 6.7.3, paragraph 6 [ISO/IEC 9899:2011], states

> If an attempt is made to modify an object defined with a `const`-qualified type through use of an lvalue with non-`const`-qualified type, the behavior is undefined.

See also undefined behavior 64.

There are existing compiler implementations that allow `const`-qualified objects to be modified without generating a warning message.

Avoid casting away `const` qualification because doing so makes it possible to modify `const`-qualified objects without issuing diagnostics. (See EXP05-C. Do not cast away a const qualification and STR30-C. Do not attempt to modify string literals for more details.)

### 4.9.1 Noncompliant Code Example

This noncompliant code example allows a constant object to be modified:

```c
const int **ipp;
int *ip;
const int i = 42;

void func(void) {
    ipp = &ip; /* Constraint violation */
    *ipp = i; /* Valid */
    *ip = 0; /* Modifies constant i (was 42) */
}
```

The first assignment is unsafe because it allows the code that follows it to attempt to change the value of the `const` object `i`.

### 4.9.1.1 Implementation Details

If `ipp`, `ip`, and `i` are declared as automatic variables, this example compiles without warning with Microsoft Visual Studio 2013 when compiled in C mode (`/tc`) and the resulting program changes the value of `i`. GCC 4.8.1 generates a warning but compiles, and the resulting program changes the value of `i`.

If `ipp`, `ip`, and `i` are declared with static storage duration, this program compiles without warning and terminates abnormally with Microsoft Visual Studio 2013, and compiles with warning and terminates abnormally with GCC 4.8.1.

### 4.9.2 Compliant Solution

The compliant solution depends on the intent of the programmer. If the intent is that the value of `i` is modifiable, then it should not be declared as a constant, as in this compliant solution:

```c
int **ipp;
int *ip;
int i = 42;

void func(void) {
    ipp = &ip; /* Valid */
    *ipp = i; /* Valid */
    *ip = 0; /* Valid */
}
```

If the intent is that the value of `i` is not meant to change, then do not write noncompliant code that attempts to modify it.

### 4.9.3 Risk Assessment

Modifying constant objects through nonconstant references is undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| EXP40-C | Low | Unlikely | Medium | P2 | L3 |

### 4.9.4 Related Guidelines

| CERT C Secure Coding Standard | EXP05-C. Do not cast away a const qualification STR30-C. Do not attempt to modify string literals |
|---|---|

### 4.9.5 Bibliography

| [ISO/IEC 9899:2011] | Subclause 6.7.3, “Type Qualifiers” |
|---|---|

## 4.10 EXP42-C. Do not compare padding data

The C Standard, 6.7.2.1 [ISO/IEC 9899:2011], states

> There may be unnamed padding within a structure object, but not at its beginning. . . .
> There may be unnamed padding at the end of a structure or union.

Subclause 6.7.9, paragraph 9, states that

> unnamed members of objects of structure and union type do not participate in initialization. Unnamed members of structure objects have indeterminate value even after initialization.

The only exception is that padding bits are set to zero when a static or thread-local object is implicitly initialized (paragraph 10):

> If an object that has automatic storage duration is not initialized explicitly, its value is indeterminate. If an object that has static or thread storage duration is not initialized explicitly, then:
> * if it is an aggregate, every member is initialized (recursively) according to these rules, and any padding is initialized to zero bits;
> * if it is a union, the first named member is initialized (recursively) according to these rules, and any padding is initialized to zero bits;

Because these padding values are unspecified, attempting a byte-by-byte comparison between structures can lead to incorrect results [Summit 1995].

### 4.10.1 Noncompliant Code Example

In this noncompliant code example, memcmp() is used to compare the contents of two structures, including any padding bytes:

```c
#include <string.h>

struct s {
  char c;
  int i;
  char buffer[13];
};

void compare(const struct s *left, const struct s *right) {
  if (0 == memcmp(left, right, sizeof(struct s))) {
    /* ... */
  }
}
```

### 4.10.2 Compliant Solution

In this compliant solution, all of the fields are compared manually to avoid comparing any padding bytes:

```c
#include <string.h>

struct s {
    char c;
    int i;
    char buffer[13];
};

void compare(const struct s *left, const struct s *right) {
    if ((left && right) &&
        (left->c == right->c) &&
        (left->i == right->i) &&
        (0 == memcmp(left->buffer, right->buffer, 13))) {
        /* ... */
    }
}
```

### 4.10.3 Exceptions

EXP42-C-EX1: A structure can be defined such that the members are aligned properly or the structure is packed using implementation-specific packing instructions. This is true only when the members' data types have no padding bits of their own and when their object representations are the same as their value representations. This frequently is not true for the _Bool type or floating-point types and need not be true for pointers. In such cases, the compiler does not insert padding, and use of functions such as memcmp() is acceptable.

This compliant example uses the #pragma pack compiler extension from Microsoft Visual Studio to ensure the structure members are packed as tightly as possible:

```c
#include <string.h>

#pragma pack (push, 1)
struct s {
    char c;
    int i;
    char buffer[13];
};

#pragma pack (pop)

void compare(const struct s *left, const struct s *right) {
    if (0 == memcmp(left, right, sizeof(struct s))) {
        /* ... */
    }
}
```

### 4.10.4 Risk Assessment

Comparing padding bytes, when present, can lead to unexpected program behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EXP42-C | Medium | Probable | Medium | P8 | L2 |

### 4.10.5 Related Guidelines

| ISO/IEC TS 17961 | Comparison of padding data [padcomp] |
| SEI CERT C++ Coding Standard | EXP62-CPP. Do not access the bits of an object representation that are not part of the object's value representation |

### 4.10.6 Bibliography

| [ISO/IEC 9899:2011] | 6.7.2.1, “Structure and Union Specifiers” 6.7.9, “Initialization” |
| [Summit 1995] | Question 2.8 Question 2.12 |

## 4.11 EXP43-C. Avoid undefined behavior when using restrict-qualified pointers

An object that is accessed through a `restrict`-qualified pointer has a special association with that pointer. This association requires that all accesses to that object use, directly or indirectly, the value of that particular pointer. The intended use of the `restrict` qualifier is to promote optimization, and deleting all instances of the qualifier from a program does not change its meaning (that is, observable behavior). In the absence of this qualifier, other pointers can alias this object. Caching the value in an object designated through a `restrict`-qualified pointer is safe at the beginning of the block in which the pointer is declared because no preexisting aliases may also be used to reference that object. The cached value must be restored to the object by the end of the block, where preexisting aliases again become available. New aliases may be formed within the block, but these must all depend on the value of the `restrict`-qualified pointer so that they can be identified and adjusted to refer to the cached value. For a `restrict`-qualified pointer at file scope, the block is the body of each function in the file [Walls 2006]. Developers should be aware that C++ does not support the `restrict` qualifier, but some C++ compiler implementations support an equivalent qualifier as an extension.

The C Standard [ISO/IEC 9899:2011] identifies the following undefined behavior:

> A restrict-qualified pointer is assigned a value based on another restricted pointer whose associated block neither began execution before the block associated with this pointer, nor ended before the assignment (6.7.3.1).

This is an oversimplification, however, and it is important to review the formal definition of `restrict` in subclause 6.7.3.1 of the C Standard to properly understand undefined behaviors associated with the use of `restrict`-qualified pointers.

### 4.11.1 Overlapping Objects

The `restrict` qualifier requires that the pointers do not reference overlapping objects. If the objects referenced by arguments to functions overlap (meaning the objects share some common memory addresses), the behavior is undefined.

### 4.11.1.1 Noncompliant Code Example

This code example is noncompliant because an assignment is made between two `restrict`-qualified pointers in the same scope:

```c
int * restrict a;
int * restrict b;

extern int c[];

int main(void) {
c[0] = 17;
c[1] = 18;
```

