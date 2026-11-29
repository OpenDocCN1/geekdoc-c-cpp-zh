If the result of an additive operator is the immediate operand of another additive operator, and the operands have different promoted types, then the two operators shall be separated by at least one parenthesis in the source.

# Example

In the following the fact that j is added to i before k is added to the result is not of obvious interest until it is noticed that their types are all different.

```
extern float i;
extern short j;
extern unsigned long k;

void f(void)
{
int x, y;

x = i + j + k;

y = i / j / k; /* associates to the left: (i / j) / k */

i /= j /= k; /* /= associates to the right: i /= (j /= k) */
}
```

Associativity requires that j be added to i, after being promoted to type float. The result type of i+j (float) causes k to be converted to float before it is added. The sequence of implicit conversions would have been different had the operators associated differently, or the use of parentheses created a different operand grouping. Dividing i by j, before dividing the result by k, gives a very different answer than dividing i by the result of dividing j by k.

73) Allocated objects have no declared type.

# Commentary

The library functions that create such objects (malloc and calloc) are declared to return the type pointer to void.

# C90

The C90 Standard did not point this fact out.

# C++

The C++ operator new allocates storage for objects. Its usage also specifies the type of the allocated object. The C library is also included in the C++ Standard, providing access to the malloc and calloc library functions (which do not contain a mechanism for specifying the type of the object created).

# Other Languages

Some languages require type information to be part of the allocation request used to create allocated objects. The allocated object is specified to have this type. Other languages provide library functions that return the requested amount of storage, like C.

DR287) A floating-point status flag is not an object and can be set more than once within an expression.

# Commentary

Processors invariably set various flags after each arithmetic operation, be it floating-point or integer. For instance, in w*x + y*z after each multiplication flags status flags denoting result is zero or result overflows may be set. Floating-point status flags differ from integer status flags in that Standard library functions are available for accessing and setting their value, which makes visible the order in which operations take place.