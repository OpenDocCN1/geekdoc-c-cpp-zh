no recursion breaking, is not known. Neither is it known whether an alternative set of macros, that did not depend on recursion breaking, would require less effort. Without this information it is not possible to estimate the cost/benefit of any guideline recommendations and none are made here.

# Example

```
extern int M_1,
       M_2;

#define M_1 M_2
#define M_2 M_1

void f(void)
{
    M_1 = M_2; /* Macros do not alter the behavior, i.e., M_2 is still assigned to M_1 */
}
```

```
#define short static short

short si; /* Expands to static short si;*/
```

Also see elsewhere for examples.

# 1971 Furthermore, if any nested replacements encounter the name of the macro being replaced, it is not replaced.

# Commentary

Indirect recursion, via other macro definitions, is treated the same as direct recursion.

# Coding Guidelines

The reasoning here is the same as for the case of direct recursion.

# Example

```
static int M_0 = 0;

#define M_0(x)    M_ # x
#define M_1(x) x  * M_0(0)
#define M_2(x) x  * M_1(1)
#define M_3(x) x  * M_2(2)
#define M_4(x) x  * M_3(3)
#define M_5(x) x  * M_4(4)

int f_1(void)
{
    return M_0(1)(2)(3)(4)(5); /* Expands to:
                                2 + M_0(3)(4)(5)
                                or
                                2 + M_0(0)(3)(4)(5) */
}

int f_2(void)
{
    return M_0(5)(4)(3)(2)(1); /* Expands to: 4 + 4 + 3 + 2 + 1 + M_0(3)(2)(1) */
}
```

# 1972 These nonreplaced macro name preprocessing tokens are no longer available for further replacement even if they are later (reexamined in contexts in which that macro name preprocessing token would otherwise have been replaced.