# ## 4.1.2 Compliant Solution

These examples are independent of the order of evaluation of the operands and can be interpreted in only one way:

```
```c
#include <stdio.h>

void func(int i, int *b) {
  int a;
  ++i;
  a = i + b[i];
  printf("%d, %d\n", a, i);
}
```
```

Alternatively:

```
```c
#include <stdio.h>

void func(int i, int *b) {
  int a = i + b[i + 1];
  ++i;
  printf("%d, %d\n", a, i);
}
```
```

# ## 4.1.3 Noncompliant Code Example

The call to `func()` in this noncompliant code example has undefined behavior because there is no sequence point between the argument expressions:

```
```c
extern void func(int i, int j);

void f(int i) {
  func(++i, i);
}
```
```

The first (left) argument expression reads the value of `i` (to determine the value to be stored) and then modifies `i`. The second (right) argument expression reads the value of `i` between the same pair of sequence points as the first argument, but not to determine the value to be stored in `i`. This additional attempt to read the value of `i` has undefined behavior.

# ## 4.1.4 Compliant Solution

This compliant solution is appropriate when the programmer intends for both arguments to `func()` to be equivalent:

```
```c
extern void func(int i, int j);
```
```