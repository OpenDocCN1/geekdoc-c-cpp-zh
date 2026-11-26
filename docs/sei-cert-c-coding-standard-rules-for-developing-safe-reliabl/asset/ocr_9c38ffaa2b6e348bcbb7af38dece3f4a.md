# 4.10 EXP42-C. Do not compare padding data

The C Standard, 6.7.2.1 [ISO/IEC 9899:2011], states

> There may be unnamed padding within a structure object, but not at its beginning. . . .
> There may be unnamed padding at the end of a structure or union.

Subclause 6.7.9, paragraph 9, states that

> unnamed members of objects of structure and union type do not participate in initialization. Unnamed members of structure objects have indeterminate value even after initialization.

The only exception is that padding bits are set to zero when a static or thread-local object is implicitly initialized (paragraph10):

> If an object that has automatic storage duration is not initialized explicitly, its value is indeterminate. If an object that has static or thread storage duration is not initialized explicitly, then:
> * if it is an aggregate, every member is initialized (recursively) according to these rules, and any padding is initialized to zero bits;
> * if it is a union, the first named member is initialized (recursively) according to these rules, and any padding is initialized to zero bits;

Because these padding values are unspecified, attempting a byte-by-byte comparison between structures can lead to incorrect results [Summit 1995].

# 4.10.1 Noncompliant Code Example

In this noncompliant code example, memcmp() is used to compare the contents of two structures, including any padding bytes:

```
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