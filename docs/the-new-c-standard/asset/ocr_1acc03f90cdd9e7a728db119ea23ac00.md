# **C++**

The C++ Standard does not make this observation.

# **Other Languages**

Some languages include a `typeof` operator, which returns the type of its operand.

# **Common Implementations**

Some implementations include a `typeof` operator. This returns the type of its operand. The availability of such an operator means that no types never need be truly anonymous.

Of course, when the declaration is of a typedef name, subsequent declarations can make use of that typedef name to declare objects having the specified structure, union, or enumerated type.

# **Commentary**

Use of a typedef name does not alter the requirements on the type not being an incomplete type in some contexts.

```
struct S;
typedef struct S t_1;
extern t_1 f(void);

struct S {
    int mem;
};
typedef struct S t_2;
t_2 glob;

t_1 f(void)
{
    return glob;
}
```

# **C90**

This observation is new in the C90 Standard.

# **C++**

The C++ Standard does not make this observation.

# **Example**

In the following both a and b have the same type. The typedef name T_S provides a method of referring to the anonymous structure type.

```
typedef struct {
    int m2;
} T_S;
T_S a;
T_S b;
```

111) A similar construction with `enum` does not exist.

# **Commentary**

The need for mutual recursion between different enumerated types is almost unheard of. One possible use of such a construct might be to support the hiding of enumeration values. For instance, an object of such an enumeration type might be passed as a parameter which only ever appeared as an argument to function cells. However, C99 considers the following usage to contain a number of constraint violations.