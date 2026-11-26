# 4.8.2 Compliant Solution

In this compliant solution, the standard C function `nextafterf()` is used to round toward the highest representable floating-point value:

```
#include <float.h>
#include <math.h>
#include <stdio.h>

void f(void) {
  float f = 0.0f;
  f = nextafterf(f, FLT_MAX);
  printf("float is %f\n", f);
}
```

# 4.8.3 Noncompliant Code Example

In this noncompliant code example, an array of two values of type `short` is treated as an integer and assigned an integer value. The resulting values are indeterminate.

```
#include <stdio.h>

void func(void) {
  short a[2];
  a[0]=0x1111;
  a[1]=0x1111;

  *(int *)a = 0x22222222;

  printf("%s %x\n", a[0], a[1]);
}
```

When translating this code, an implementation can assume that no access through an integer pointer can change the array a, consisting of shorts. Consequently, `printf()` may be called with the original values of `a[0]` and `a[1]`.

# 4.8.3.1 Implementation Details

Recent versions of GCC turn on the option `-fstrict-aliasing` (which allows alias-based optimizations) by default by `-O2`. Some architectures then print “1111 1111” as a result. Without optimization, the executable generates the _expected_ output “2222 2222.”

To disable optimizations based on alias analysis for faulty legacy code, the option `-fno-strict-aliasing` can be used as a workaround. The option `-Wstrict-aliasing` (which is included in `-Wall`) warns about some, but not all, violations of aliasing rules when `-fstrict-aliasing` is active.