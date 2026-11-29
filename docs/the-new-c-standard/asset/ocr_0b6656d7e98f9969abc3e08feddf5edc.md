# C90

In C90 this wording did not appear within a Constraints clause. The requirement for the element type to be an object type appeared in the description of array types, which made violation of this requirement to be undefined behavior. The undefined behavior of all known implementations was to issue a diagnostic, so no actual difference in behavior between C90 and C99 is likely to occur.

# C++

T is called the array element type; this shall not be a reference type, the (possibly cv-qualified) type void, function type or an abstract class type.

The C++ Standard does not disallow incomplete element types (apart from the type void). This difference permits a program, written using only C constructs, to be acceptable to a conforming C++ implementation but not be acceptable to a C implementation.

# Other Languages

Few languages support arrays of functions (or pointers to functions).

# 1568

The optional type qualifiers and the keyword static shall appear only in a declaration of a function parameter with an array type, and then only in the outermost array type derivation.

# Commentary

The functionality provided by the appearance of type qualifiers and the keyword static in this context is not needed for declarations involving array types in other contexts (because function parameters are the only context where the declaration of an object having an array type is implicitly converted to a pointer type).

# C90

Support for use of type qualifiers and the keyword static in this context is new in C99.

# C++

Support for use of type qualifiers and the keyword static in this context is new in C99 is not supported in C++.

# Coding Guidelines

Support for these constructs is new in C99 and insufficient experience has been gained with their usage to know if any guideline recommendations are worthwhile.

# 1569

Only an ordinary identifier (as defined in 6.2.3) with both block scope or function prototype scope and no linkage shall have a variably modified type; that has a variably modified type shall have either block scope and no linkage or function prototype scope.

# Commentary

Ordinary identifiers do not include members of structure or union types. These members are prevented from having a variably modified type for practical implementation reasons. For instance, requirement on the relative ordering of storage allocated for members of a structure cannot be met without reserving impractically large amounts of storage for any member having a variably modified type (variably modified types are usually implemented via a pointer to the actual, variable sized, storage allocated).

Storage for objects having external or internal linkage is only allocated once and it makes no sense for such objects to have a variably modified type.

This wording was changed by the response to DR #320.

# C90

Support for variably modified types is new in C99.