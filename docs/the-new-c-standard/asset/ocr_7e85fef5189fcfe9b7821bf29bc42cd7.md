The guideline recommendation dealing with assigning the address of an object to a pointer object, whose lifetime is greater than that of the addressed object, is applicable here.

```
#include <stdint.h>
extern int glob;
struct s_R {
    int mem;
};
void f(void)
{
    struct s_R *p_s_r;
    if (glob == 0) {
        p_s_r = &((struct s_R){1});
    }
    else
    {
        p_s_r = &((struct s_R){2});
    }
    /* The value of p_s_r is indeterminate here. */
    /* The iteration-statements all enclose their associated bodies in
       a block. The effect of this block is to start and terminate
       the lifetime of the contained compound literal.
    */
    p_s_r=NULL;
    while (glob < 10)
    {
        /*
        * In the following test the value of p_s_r is indeterminate
        * on the second and subsequent iterations of the loop.
        */
        if (p_s_r == NULL)
            p_s_r = &((struct s_R){1});
    }
}
```

All the semantic rules and constraints for initializer lists in 6.7.8 are applicable to compound literals.82)

# Commentary

They are the same except

+   * initializer lists don't create objects, they are simply a list of values with which to initialize an object; and
+   * the type is deduced from the object being initialized, not a type name.

# Coding Guidelines

Many of the coding guideline issues discussed for initializers also apply to compound literals.

String literals, and compound literals with const-qualified types, need not designate distinct objects.83)