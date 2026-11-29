be of interest to some researchers, they don't have an obvious mapping to C language usage (apart from the obvious one that negating a sentence involves an additional operator, the negation, which itself needs usage resources to process).

# Usage

The visible form of the .c files contain 95,024 instances of the operator ! (see Table 912.2 for information on punctuation frequencies) and 27,008 instances of the token sequence == 0 plus 309 instances of the form == 0x0). Integer constants appearing as the operand of a binary operator occur 28 times more often as the right operand as the left operand.

1114 84) Thus, &*E is equivalent to E (even if E is a null pointer), and &(*E1[E2]) to ((*E1)+(*E2)).

# Commentary

This footnote sentence should really have been referenced from a different paragraph, where these equivalences are discussed.

# C90

This equivalence was not supported in C90, as discussed in the response to DR #012, #076, and #106.

# C++

At the moment the C++ Standard specifies no such equivalence, explicitly or implicitly. However, this situation may be changed by the response to DR #232.

1115 It is always true that if E is a function designator or an lvalue that is a valid operand of the unary & operator, *&E is a function designator or an lvalue equal to E.

# Commentary

This statement can be deduced from the specifications of the two operators concerned.

1116 If *P is an lvalue and T is the name of an object pointer type, *(T)P is an lvalue that has a type compatible with that to which T points.

# Commentary

The result of the cast operator is not an lvalue. However, if the operand is a pointer, the pointed-to object does not lose its lvalue-ness. This sentence simply points out the type of the result of the operations and its lvalue-ness; it does not give any additional semantics to the cast or dereference.

# C++

The C++ Standard makes no such observation.

1117 Among the invalid values for dereferencing a pointer by the unary * operator are a null pointer, an address inappropriately aligned for the type of object pointed to, and the address of an object after the end of its lifetime.

# Commentary

This list contains some examples of invalid values that may appear directly in the source; it is not exhaustive (another example is dereferencing a pointer-to-function). The invalid values may also be the result of an operation that has undefined behavior. For instance, using pointer arithmetic to create an address that does not correspond to any physical memory location supported by a particular computing system. (In virtual memory systems this case would correspond to an unmapped address.)

# C90

The wording in the C90 Standard only dealt with the address of objects having automatic storage duration.

# C++

The C++ Standard does not call out a list of possible invalid values that might be dereferenced.