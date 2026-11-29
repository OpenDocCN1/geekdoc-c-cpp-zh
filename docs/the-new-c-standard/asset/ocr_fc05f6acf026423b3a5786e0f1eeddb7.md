# ## Commentary

For instance, the bits making up an object could be interpreted as an integer value, a pointer value, or a floating-point value. The definition of the type determines how the contents are to be interpreted.

A literal also has a value. Its type is determined by both the lexical form of the token and its numeric value.

# ## C++

> > The value representation of an object is the set of bits that hold the value of type T.

3.9p4 declaration interpretation of integer constant, type first in list

# ## Coding Guidelines

This definition separates the ideas of representation and value. A general principle behind many guidelines is that making use of representation information is not cost effective. The C Standard does not provide many guarantees that any representation is fixed (in places it specifies that two representations are the same).

6.9p4 representation of floating-point values

# ## Example

```
```c
#include <stdio.h>

union {
    float mem_1;
    int mem_2;
    char *mem_3;
} x = {1.234567};

int main(void)
{
    /* Interpret the same bit pattern using various types.
       The values output might be: 1.234567, 1067320907, 0x3f9e064b
    */
    printf("%f, %d, %p\n", x.mem_1, x.mem_2, x.mem_3);
}
```
```

# # 3.17.1

# ## 74 Implementation-defined value

unspecified value where each implementation documents how the choice is made

implementation-defined value

# ### Commentary

Implementations are not required to document any unspecified value unless it has been specified as being implementation-defined. The semantic attribute denoted by an implementation-defined value might be applicable during translation (e.g., FLT_EVAL_METHOD), or only during program execution (e.g., the values assigned to argv on program startup).

3.9p4 unspecified value

5.1.2.2.1 FLT_EVAL_METHOD argv values

# ### C90

Although C90 specifies that implementation-defined values occur in some situations, it never formally defines the term.

# ### C++

The C++ Standard follows C90 in not explicitly defining this term.