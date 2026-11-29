pass information back to its caller is via a returned value, or by modifying file scope objects. The alternatives could be worse than what they are replacing.

# Usage

Pointer types are the most commonly occurring kind of parameter type (see Table 1831.1).

A parameter declared to have array or function type is adjusted to have a pointer type as described in 6.9.1.

# Commentary

This adjustment is made to the types of the parameters in a function definition. The arguments are similarly adjusted.

# Coding Guidelines

The benefit of defining parameters using array types rather than the equivalent pointer type comes from the additional information provided (the expected number of elements) to tools that analyze source code (enabling them to potentially be more effective in detecting likely coding faults). There is new functionality in C99 that allows developers to specify a lower bound on the number of elements in the object passed as an argument and to specify that after conversion, the pointer rather than the pointed-to object is qualified.

— one promoted type is a signed integer type, the other promoted type is the corresponding unsigned integer type, and the value is representable in both types;

# Commentary

Many argument expressions are integer constants, often having type signed int. A requirement that all such arguments be explicitly cast, or contain a suffix, in those cases where the corresponding parameter has type unsigned int was considered onerous. This exception allows unsuffixed integer constants to be used as arguments where the corresponding parameter has type unsigned int.

This exception requires that the rank of the signed and unsigned integer types be the same. It does not provide an exception for the case where an integer constant argument has a different type from the specified parameter type. but is representable in the parameter type. There are two requirements specified elsewhere that ensure implementations meet this requirement: (1) typical values of corresponding signed/unsigned integer types, and (2) storage and alignments requirement.

# Other Languages

Most languages do not contain both signed and unsigned integer types.

# Coding Guidelines

Most integer constants that appear in source code have small positive values (98% of decimal literals and 88% of hexadecimal literals are less than 32,768) of type signed int (only 2% of constants are suffixed). In these cases there is no obvious benefit to using a cast/suffix when the corresponding parameter has an unsigned type. For other kinds of arguments, more information on the cost/benefit of explicit casts/suffixes for arguments is needed before it is possible to estimate whether any guideline recommendation is worthwhile.

# Example

In the following values of type unsigned int and int are passed as arguments. Prior to C99, the C90 Standard specified that this was undefined behavior.

```
extern unsigned int ui;

extern void f(void);

void g(void)
{
    f(ui);
    f(22);
}
```