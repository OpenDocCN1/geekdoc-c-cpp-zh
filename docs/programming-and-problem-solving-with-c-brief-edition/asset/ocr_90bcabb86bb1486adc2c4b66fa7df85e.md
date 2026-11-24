address. Because the NULL pointer does not point to anything, we diagram the NULL pointer as follows, instead of using an arrow to point somewhere:

![](bbox=[0.21, 0.13, 0.33, 0.18])

Instead of using the constant 0, many programmers prefer to use the named constant NULL that is supplied by the standard header file cstddef.²

```
#include <cstddef>

.
.
.
intPtr = NULL;
```

As with any named constant, the identifier NULL makes a program more self-documenting. Its use also reduces the chance of confusing the NULL pointer with the integer constant 0. It is an error to dereference the NULL pointer, as it does not point to anything. The NULL pointer is used only as a special value that a program can test for:

```
if (intPtr == NULL)
    DoSomething();
```

We have now seen three C++ operators that are valid for pointers: =, *, and ->. In addition, the relational operators may be applied to pointers. For example, we can ask if a pointer points to anything with the following test:

```
if (ptr1 == NULL)
    DoSomething();
```

It is important to keep in mind that the operations are applied to pointers, not to the pointed-to variables. For example, if intPtr1 and intPtr2 are variables of type int*, the test

```
if (intPtr1 == intPtr2)
```

compares the pointers, not the variables to which they point. In other words, we are comparing memory addresses, not int values. To compare the integers that intPtr1 and intPtr2 point to, we would need to write

```
if (*intPtr1 == *intPtr2)
```

![](bbox=[0.06, 0.79, 0.98, 0.91])