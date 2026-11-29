# Other Languages

Some languages (e.g., Ada and Extended Pascal) require the initializer to have a form similar to the first declaration and do not support a form equivalent to the second.

# Coding Guidelines

The guideline recommendation that might be applicable to this example is the use braces to delimit initializers for members having an aggregate type.

# EXAMPLE 4 The declaration

```
int z[4][3] = {
    { 1 }, { 2 }, { 3 }, { 4 }
};
```

initializes the first column of z as specified and initializes the rest with zeros.

# Other Languages

Some languages (e.g., Ada and Extended Pascal) require that initializers be specified for all subobjects.

# EXAMPLE 5 The declaration

```
struct { int a[3], b; } w[] = { { 1 }, 2 };
```

is a definition with an inconsistently bracketed initialization. It defines an array with two element structures: w[0].a[0] is 1 and w[1].a[0] is 2; all the other elements are zero.

# Commentary

An additional pair of braces is needed for the declaration:

```
struct { int a[3], b; } w[] = { { { 1 }, 2 } };
```

to define an array having a single element (i.e., b is initialized to 2). An example of an alternative form of initializer is given elsewhere.

131) In particular, the evaluation order need not be the same as the order of subobject initialization.

# Commentary

In the following:

```
#include <stdio.h>
void f(void)
{
    int loc_1[] = {2, loc_1[0]+1};
    int loc_2[] = {2, loc_2[0]+1};
}
```

the element loc_1[1] is not guaranteed to be initialized with a value that is one greater than loc_1[0].

The initializer for loc_2 exhibits undefined behavior because the same object is modified more than once between sequence points.

# C++

The C++ Standard does explicitly specify the ordering of side effects among the expressions contained in an initialization list.

# Common Implementations

While some implementations might evaluate each designator in an initializer in a first to last order, others might treats it as a sequence of independent simple assignments (relying on existing optimization routines within the translator to generate the best quality machine code).