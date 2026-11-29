pointer fedqualified 599

# Commentary

Specifying that the result has all the qualifiers of both operands requires that a translator make worst-case assumptions about subsequent operations. Type qualifiers on a pointed-to type do not affect the representation or alignment requirements of the pointer type, which means subsequent operators are able to treat either operand in the same way.

In subsequent C sentences, in this C Standard paragraph, the term appropriately qualified refers to all the type qualifiers specified here (as is shown by the EXAMPLE).

EXAMPLE 1287 Common pointer type

# Commentary

Furthermore, if both operands are pointers to compatible types or to differently qualified versions of compatible types, the result type is a pointer to an appropriately qualified version of the composite type;

compos-442 ile type

# Commentary

The specification for forming composite types lists a set of properties the result must have. The previous C sentence ensured that the resulting pointed-to type has all the qualifiers of the two operands (two types that are pointers to differently qualified compatible types are not compatible). The composite type will contain at least as much, if not more, information than either of the types separately and will therefore be as restrictive (with regard to type checking).

# C90

> Furthermore, if both operands are pointers to compatible types or differently qualified versions of a compatible type, the result has the composite type;

The C90 wording did not specify that the appropriate qualifiers were added after forming the composite type.
In:

```
```
extern int glob;
const enum {E1, E2} *p_ce;
volatile int *p_vi;

void f(void)
{
    glob = (*p_1e == p_1i ? p_vi : p_ce);
}
```
```

the pointed-to-type, which is the composite type of the enum and int types, is also qualified with const and volatile.

if one operand is a null pointer constant, the result has the type of the other operand;

# Commentary

This places a requirement on the implementation to implicitly convert the operand that is a null pointer constant to the type of the other operand (different pointer types may use different representations for the null pointer). The discussion on the equality operators is applicable here.

null pointer conversion yields 326 equality operators 1230 constant converted 1231

otherwise, one operand is a pointer to void or a qualified version of void, in which case the result type is a pointer to an appropriately qualified version of void.

# Commentary

Although the null pointer constant may be represented by a value having a pointer to void type, the previous C sentence takes precedence. The discussion on the equality operators is applicable here.

null pointer constant 438 equality operators 1231 pointer to void

# C90