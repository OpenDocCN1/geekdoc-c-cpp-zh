Don't use these names as identifiers in C, or your code will not be portable to C++. If you use one of these names in a header file, that header won't be useful from C++.

Some C++ keywords are macros in C:

| C++ keywords that are C macros |
| :--- |
| and and_eq bitand bitor bool compl false |
| not not_eq or or_eq true wchar_t xor xor_eq |

In C, they are defined in <iso646.h> and <stdbool.h> (bool, true, false). Don't take advantage of the fact that they are macros in C.

# ## 27.3.3 Definitions

C++ allows definitions in more places than C. For example:

```
```c
for (int i = 0; i<max; ++i) x[i] = y[i]; // definition of i not allowed in C

while (struct S* p = next(q)) {
    /* ... */
} // definition of p not allowed in C

void f(int i)
{
    if (i<0 || max<=i) error("range error");
    int a[max]; // error: declaration after statement not allowed in C
    /* ... */
}
```
```

C (C89) doesn't allow declarations as initializers in for-statements, as conditions, or after a statement in a block. We have to write something like

```
```c
int i;
for (i = 0; i<max; ++i) x[i] = y[i];

struct S* p;
while (p = next(q)) {
    /* ... */
}

void f(int i)
{
    if (i<0 || max<=i) error("range error");
```
```