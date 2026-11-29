if the definition occurs prior to the inclusion of any library header). The presence of such a definition requires that readers substitute their existing, default response, knowledge of behavior for a new behavior (assuming that they had noticed the definition of the macro). Experience suggests that the short-term benefit of defining and using such macro names is less than the longer term (which may be only a few days) costs associated with comprehension and miscomprehension of the affected source.

# Cg 1931.1

A source file shall not define a macro name to have the spelling of a keyword.

Replacement lists may look innocuous enough when viewed in isolation. However, in the context in which they occur the expanded form may interact in unexpected ways with adjacent tokens. For instance, looking at the components of the following source in isolation:

```
#define SUM a + b

extern int glob;

void f(void)
{
    int loc = glob + SUM;
}
```

the appearance of the replacement list of SUM suggests that a will be added to b and looking at the use of SUM in the initialization of loc suggests that it will be multiplied by the value of glob. However, the token sequence after macro replacement is glob+a+b, which has a very different interpretation.

The visual appearance of a replacement list containing statements can also be misleading. For instance, in:

```
#define INIT c=0; d=0;

extern int glob;

void f(void)
{
    if (glob == 0)
        INIT;
}
```

the assignment to d is not dependent on the value of glob. Which is counter to what the visual appearance of the source suggests.

A general solution to both of these problems is to bracket the replacement list, ensuring that the visually expected behavior is the same as the behavior that occurs after macro replacement.

# Cg 1931.2

A replacement list having the form of an expression containing one or more binary operators shall be bracketed with parentheses, unless the binary operators are only those included in the production of a postfix-expr.

# Cg 1931.3

A replacement list consisting of more than one statement shall be completely enclosed in a pair of braces (which make the form of a do statement).

The visual appearance of declarations can also be deceptive when macro replacements are involved. For instance, in: