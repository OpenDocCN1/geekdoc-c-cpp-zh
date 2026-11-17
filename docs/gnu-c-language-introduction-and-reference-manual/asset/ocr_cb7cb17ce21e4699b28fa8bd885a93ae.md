```
double a = __real__ foo; /* a is now 4.0. */
double b = __imag__ foo; /* b is now 3.0. */
```

Standard C does not include keywords, and instead relies on functions defined in complex.h for accessing the real and imaginary parts of a complex number: crealf, creal, and creall extract the real part of a float, double, or long double complex number, respectively; cimagf, cimag, and cimagl extract the imaginary part.

GNU C also defines “~” as an operator for complex conjugation, which means negating the imaginary part of a complex number:

```
_-Complex double foo = 4.0 + 3.0i;
_-Complex double bar = ~foo; /* bar is now 4 - 3i. */
```

For standard C compatibility, you can use the appropriate library function: conjf, conj, or conjl.

# 11.4 The Void Type

The data type void is a dummy—it allows no operations. It really means “no value at all.” When a function is meant to return no value, we write void for its return type. Then return statements in that function should not specify a value (see Section 19.5 [return Statement], page 104). Here is an example:

```
void
print_if_positive (double x, double y)
{
 if (x <= 0)
 return;
 if (y <= 0)
 return;
 printf ("Next point is (%f,%f)\\n", x, y);
}
```

A void-returning function is comparable to what some other languages (for instance, Fortran and Pascal) call a “procedure” instead of a “function.”

# 11.5 Other Data Types

Beyond the primitive types, C provides several ways to construct new data types. For instance, you can define pointers, values that represent the addresses of other data (see Chapter 14 [Pointers], page 62). You can define structures, as in many other languages (see Chapter 15 [Structures], page 74), and unions, which define multiple ways to interpret the contents of the same memory space (see Section 15.14 [Unions], page 83). Enumerations are collections of named integer codes (see Chapter 17 [Enumeration Types], page 98).

Array types in C are used for allocating space for objects, but C does not permit operating on an array value as a whole. See Chapter 16 [Arrays], page 91.

# 11.6 Type Designators

Some C constructs require a way to designate a specific data type independent of any particular variable or expression which has that type. The way to do this is with a type