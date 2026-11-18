Types bool, char, char16_t, char32_t, wchar_t, and the signed and unsigned integer types are collectively called integral types.48 A synonym for integral type is integer type. The representations of integral types shall define values by use of a pure binary numeration system.49 [Example: this International Standard permits 2's complement, 1's complement and signed magnitude representations for integral types. —end example]

There are three floating point types: float, double, and long double. The type double provides at least as much precision as float, and the type long double provides at least as much precision as double. The set of values of the type float is a subset of the set of values of the type double; the set of values of the type double is a subset of the set of values of the type long double. The value representation of floating-point types is implementation-defined. Integral and floating types are collectively called arithmetic types. Specializations of the standard template std::numeric_limits (18.3) shall specify the maximum and minimum values of each arithmetic type for an implementation.

The void type has an empty set of values. The void type is an incomplete type that cannot be completed. It is used as the return type for functions that do not return a value. Any expression can be explicitly converted to type cv void (5.4). An expression of type void shall be used only as an expression statement (6.2), as an operand of a comma expression (5.18), as a second or third operand of ?: (5.16), as the operand of typeid or decltype, as the expression in a return statement (6.6.3) for a function with the return type void, or as the operand of an explicit conversion to type cv void.

A value of type std::nullptr_t is a null pointer constant (4.10). Such values participate in the pointer and the pointer to member conversions (4.10, 4.11). sizeof(std::nullptr_t) shall be equal to sizeof(void*).

[Note: Even if the implementation defines two or more basic types to have the same value representation, they are nevertheless different types. —end note]

# 3.9.2 Compound types

Compound types can be constructed in the following ways:

+   - arrays of objects of a given type, 8.3.4;
+   - functions, which have parameters of given types and return void or references or objects of a given type, 8.3.5;
+   - pointers to void or objects or functions (including static members of classes) of a given type, 8.3.1;
+   - references to objects or functions of a given type, 8.3.2. There are two types of references:
+     - lvalue reference
+     - rvalue reference
+   - classes containing a sequence of objects of various types (Clause 9), a set of types, enumerations and functions for manipulating these objects (9.3), and a set of restrictions on the access to these entities (Clause 11);
+   - unions, which are classes capable of containing objects of different types at different times, 9.5;
+   - enumerations, which comprise a set of named constant values. Each distinct enumeration constitutes a different enumerated type, 7.2;
+   - pointers to non-static 50 class members, which identify members of a given type within objects of a

48) Therefore, enumerations (7.2) are not integral; however, enumerations can be promoted to integral types as specified in 4.5.
49) A positional representation for integers that uses the binary digits 0 and 1, in which the values represented by successive bits are additive, begin with 1, and are multiplied by successive integral power of 2, except perhaps for the bit with the highest position. (Adapted from the American National Dictionary for Information Processing Systems.)
50) Static class members are objects or functions, and pointers to them are ordinary pointers to objects or functions.