# Coding Guidelines

Experience shows that developers are often surprised by some behaviors that occur when a translator selects a type other than int for the compatible type. The two attributes that developers appear to assume an enumerated type are to have to be promoted to a signed type (rather than unsigned) and being able to represent all the values that type int can (if values other than those in the enumeration definition are assigned to the object).

If the following guideline recommendation on enumerated types being treated as not being compatible with any integer type is followed, these assumptions are harmless.

Experience with enumerated types in more strongly typed languages is shown that the diagnostics issued when objects having these types, or their members, are mismatched in operations with other types, are a very effective method of locating faults. Also a number of static analysis tools [502,694,1176] perform checks on the use of objects having an enumerated type and their associated enumeration constants[1447] .

Cg 1447.1 Objects having an enumerated type shall not be treated as being compatible with any integer type.

# Example

```
#include <stdio.h>

void f(void)
{
    enum T X;
    if ((enum T)-1 < 0)
        printf("The type of enum (X) is signed\n");
    if (sizeof(enum T) == sizeof(X))
        printf("The type of enum (X) occupies the same number of bytes as int\n");
}
```

1448 The choice of type is implementation-defined,[108] but shall be capable of representing the values of all the members of the enumeration.

# Commentary

This is a requirement on the implementation.

# C90

The requirement that the type be capable of representing the values of all the members of the enumeration was added by the response to DR #071.

# Other Languages

Languages that support enumeration types do not usually specify low level implementation details, such as the underlying representation.

# Common Implementations

Most implementations chose the type int. A few implementations attempt to minimize the amount of storage occupied by each enumerated type. They do this by selecting the compatible type to be the integer type with the lowest rank, that can represent all constant values used in the definition of the contained enumeration constants.

[1447] However, this is not necessarily evidence of a worthwhile benefit. Vendors do sometimes add features to a product because of a perceived rather actual benefit.