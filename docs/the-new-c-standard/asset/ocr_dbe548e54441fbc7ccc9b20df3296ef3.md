# Coding Guidelines

The guideline recommendation dealing with expression evaluation is applicable here.

# 1698 EXAMPLE 6 The declaration

```
short q[4][3][2] = {
    { 1 },
    { 2 },
    { 2, 3 },
    { 4, 5, 6 }
};
```

contains an incompletely but consistently bracketed initialization. It defines a three-dimensional array object: q[0][0][0] is 1, q[1][0][0] is 2, q[1][0][1] is 3, and 4, 5, and 6 initialize a[2][0][0], a[2][0][1], and q[2][1][0], respectively; all the rest are zero. The initializer for q[0][0] does not begin with a left brace, so up to six items from the current list may be used. There is only one, so the values for the remaining five elements are initialized with the first five elements of the list. The initializers for q[1][0] and q[2][0] do not begin with a left brace, so each uses up to six items, initializing their respective two-dimensional subaggregates. If there had been more than six items in any of the lists, a diagnostic message would have been issued. The same initialization result could have been achieved by:

```
short q[4][3][2] = {
    1, 0, 0, 0, 0, 0,
    0, 0, 0, 0, 0,
    2, 3, 0, 0, 0, 0,
    4, 5, 6
};
```

or by:

```
short q[4][3][2] = {
    { 1 },
    ,
    ,
    { 2, 3 },
    ,
    ,
    {
        { 4, 5 },
        { 6 },
    },
};
```

in a fully bracketed form.

Note that the fully bracketed and minimally bracketed forms of initialization are, in general, less likely to cause confusion.

# Coding Guidelines

The use of braces to delimit designator lists reduces the probability that changes to the size of any array will cause a fault to be generated (because the change is not reflected in the number of initializer values needed). Developers are familiar with non-initialized elements implicitly being assigned a value of zero. Explicitly specifying trailing zeros in a designator list requires effort from readers to visually process them.

# 1699 EXAMPLE 7

One form of initialization that completes array types involves typedef names. Given the declaration

```
typedef int A[]; // OK - declared with block scope
```

the declaration

```
A a = { 1, 2 }, b = { 3, 4, 5 };
```

is identical to

```
int a[] = { 1, 2 }, b[] = { 3, 4, 5 };
```

due to the rules for incomplete types.