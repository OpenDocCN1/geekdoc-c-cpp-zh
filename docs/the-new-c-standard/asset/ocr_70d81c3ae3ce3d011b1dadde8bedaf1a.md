+   * Enumeration constants. The purpose of an enumerated type is to associate a list of constants with each other. This is not to say the definition of an enumerated type containing a single enumeration constant should not occur, but this usage would be unusual. Enumeration constants share the same unvoiced developer bias as macro names—perceived efficiency.

+   * Objects initialized with the constant. This approach is advocated by some coding guideline documents for C++. The extent to which this is because an object declared with the const qualifier really is constant and a translator need not allocate storage for it, or because use of the preprocessor (often called the C preprocessor, as if it were not also in C++) is frowned on in the C++ community and is left to the reader to decide.

The enumeration constant versus macro name issue is discussed in detail elsewhere.

What name to choose? The constant 6.621E-34 illustrates another pitfall. Planck's constant is almost universally represented, within the physics community, using the letter h (a closely related constant is h, the reduced Planck constant). A developer might be tempted to make use of this idiom to name the value, perhaps even trying to find a way of using UCNs to obtain the appropriate h. The single letter h probably gives no more information than the value. The name PLANCK_CONSTANT is self-evident. The developer attitude—anybody who does not know what 6.621E-34 represents has no business reading the source—is not very productive or helpful.

Table 822.1: Occurrence of different kinds of constants (as a percentage of all tokens). Based on the visible form of the .c and .h files.

| Kind of Constant | .c files | .h files |
|---|---|---|
| character-constant | 0.16 | 0.06 |
| integer-constant | 6.70 | 20.79 |
| floating-constant | 0.02 | 0.20 |
| string-literal | 1.02 | 0.74 |

# Constraints

823 The value of a constant shall be in the range of representable values for its type.

# Commentary

This is something of a circular definition in that a constant's value is also used to determine its type. The lexical form of a constant is also a factor in determining which of a number of possible types it may take. An unsuffixed constant that is too large to be represented in the type `long long`, or a suffixed constant that is larger than the type with the greatest rank applicable to that suffix, violates this requirement (unless there is some extended integer type supported by the implementation into whose range the value falls).

It can be argued that all floating constants are in range if the implementation supports ±∞.

There is a similar constraint for enumeration constants

# C++

The C++ Standard has equivalent wording covering `integer-literals` (2.13.1p3), `character-literals` (2.13.2p3) and `floating-literals` (2.13.3p1). For `enumeration-literals` their type depends on the context in which the question is asked:

> Following the closing brace of an enum-specifier, each enumerator has the type of its enumeration. Prior to the closing brace, the type of each enumerator is the type of its initializing value.