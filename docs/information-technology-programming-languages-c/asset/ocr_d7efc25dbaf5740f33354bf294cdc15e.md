# # 6.9.2 Compound types

Compound types can be constructed in the following ways:

+   (1.1) — arrays of objects of a given type, 11.3.4;
+   (1.2) — functions, which have parameters of given types and return void or references or objects of a given type, 11.3.5;
+   (1.3) — pointers to cv void or objects or functions (including static members of classes) of a given type, 11.3.1;
+   (1.4) — references to objects or functions of a given type, 11.3.2. There are two types of references:
+   (1.4.1) — lvalue reference
+   (1.4.2) — rvalue reference
+   (1.5) — classes containing a sequence of objects of various types (Clause 12), a set of types, enumerations and functions for manipulating these objects (12.2.1), and a set of restrictions on the access to these entities (Clause 14);
+   (1.6) — unions, which are classes capable of containing objects of different types at different times, 12.3;
+   (1.7) — enumerations, which comprise a set of named constant values. Each distinct enumeration constitutes a different enumerated type, 10.2;
+   (1.8) — pointers to non-static class members, which identify members of a given type within objects of a given class, 11.3.

These methods of constructing types can be applied recursively; restrictions are mentioned in 11.3.1, 11.3.4, 11.3.5, and 11.3.2. Constructing a type such that the number of bytes in its object representation exceeds the maximum value representable in the type std::size_t (21.2) is ill-formed.

The type of a pointer to cv void or a pointer to an object type is called an object pointer type. [Note: A pointer to void does not have a pointer-to-object type, however, because void is not an object type. — end note] The type of a pointer that can designate a function is called a function pointer type. A pointer to objects of type T is referred to as a "pointer to T". [Example: A pointer to an object of type int is referred to as "pointer to int" and a pointer to an object of class X is called a "pointer to X." — end example] Except for pointers to static members, text referring to "pointers" does not apply to pointers to members. Pointers to incomplete types are allowed although there are restrictions on what can be done with them (6.11). Every value of pointer type is one of the following:

+   (3.1) — a pointer to an object or function (the pointer is said to point to the object or function), or
+   (3.2) — a pointer past the end of an object (8.7), or
+   (3.3) — the null pointer value (7.11) for that type, or
+   (3.4) — an invalid pointer value.

A value of a pointer type that is a pointer to or past the end of an object represents the address of the first byte in memory (4.4) occupied by the object or the first byte in memory after the end of the storage occupied by the object, respectively. [Note: A pointer past the end of an object (8.7) is not considered to point to an unrelated object of the object’s type that might be located at that address. A pointer value becomes invalid when the storage it denotes reaches the end of its storage duration; see 6.7. — end note] For purposes of pointer arithmetic (8.7) and comparison (8.9, 8.10), a pointer past the end of the last element of an array x of n elements is considered to be equivalent to a pointer to a hypothetical element x[n]. The value representation of pointer types is implementation-defined. Pointers to layout-compatible types shall have the same value representation and alignment requirements (6.11). [Note: Pointers to over-aligned types (6.11) have no special representation, but their range of valid values is restricted by the extended

53) Static class members are objects and functions, and pointers to them are ordinary pointers to functions.
54) For an object that is not within its lifetime, this is the first byte in memory that it will occupy or used to occupy.