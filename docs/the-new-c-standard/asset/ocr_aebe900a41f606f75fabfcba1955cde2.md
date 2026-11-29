surprising and the reader may invest additional effort investigating it ). However, in practice many redundant casts exist for a good reason. But, providing a definition for an unnecessary redundant cast is likely to be a complex task. A guideline recommending against some form of redundant casts does not appear to be worthwhile.

While a cast operation may not specify any conversion based on the requirements contained in the C Standard, it may specify a conceptual conversion based on the representation of the application domain (i.e., the types of the cast and its operand are specified using different typedef names which happen to use the same underlying type). Checking that the rules behind these conceptual conversions are followed requires support from a static analysis tool (at the translator level these conversions appear to be redundant code).

# Example

```
typedef int TYPE_A;
typedef int TYPE_B;

extern signed int i_1;
extern TYPE_A t_1;

#include "stuff.h"

void f(void)
{
    int loc_1 = i_1;
    int loc_2 = (int)i_1;
    int loc_3 = (TYPE_B)i_1;
    int loc_4 = c_1;
    int loc_5 = (TYPE_B)EXPR;
    int loc_6 = (int)COMPLEX_EXPR;
    int loc_7 = (int)loc_1;

    TYPE_B toc_1 = i_1;
    TYPE_B toc_2 = (int)t_1;
    TYPE_B toc_3 = (TYPE_B)t_1;
    TYPE_B toc_4 = i_1;
    TYPE_B toc_5 = COMPLEX_EXPR;
    TYPE_B toc_6 = (TYPE_B)COMPLEX_EXPR;
    TYPE_B toc_7 = (TYPE_B)toc_1;
}
```

Forward references: equality operators (6.5.9), function declarators (including prototypes) (6.7.5.3), simple assignment (6.5.16.1), type names (6.7.6).

# 86) A cast does not yield an lvalue.

# Commentary

The idea behind the cast operator is to convert values, not the types of objects. A cast of a value having a point type may not be an lvalue, but the result can be dereferenced to yield an lvalue.

```
extern int *p_i;

void f(void)
{
    (int)*p_i = 3;    /* Constraint violation, left operand not an lvalue. */
    *(int *)p_i = 3;  /* Does not affect the conformance status of the program. */
}
```