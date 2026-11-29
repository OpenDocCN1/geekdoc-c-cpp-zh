1227 in other words, "if a is less than b, compare 1 to c; otherwise, compare 0 to c".

# Commentary

As discussed elsewhere, the evaluation order of the operands is not guaranteed to be a, b, and c.

1228 90) Because of the precedences, a<b == c<d is 1 whenever a<b and c<d have the same truth-value.

# Commentary

The grouping here is (a<b) == (c<d).

# Coding Guidelines

This issue is covered by the guideline recommendation dealing with the use of parentheses.

1229 otherwise, at least one operand is a pointer.

# Commentary

The case where only one operand is a pointer is when the other operand is the integer constant 0 (which is interpreted as a null pointer constant).

# C++

The C++ Standard does not break its discussion down into the nonpointer and pointer cases.

1230 If one operand is a pointer and the other is a null pointer constant, the null pointer constant is converted to the type of the pointer.

# Commentary

If different pointer types use different representations for the null pointer, this implicit conversion ensures that the equality test is performed against the appropriate representation.

# C90

> If a null pointer constant is assigned to or compared for equality to a pointer, the constant is converted to a pointer of that type.

In the case of the expression (void *)0 == 0 both operands are null pointer constants. The C90 wording permits the left operand to be converted to the type of the right operand (type int). The C99 wording does not support this interpretation.

# C++

The C++ Standard supports this combination of operands but does not explicitly specify any sequence of operations that take place prior to the comparison.

# Other Languages

Other languages do not always go into this level of detail. They usually simply specify that two null pointers compare equal, irrespective of the pointer types involved.

# Coding Guidelines

The issue of using explicit casts in this case is discussed elsewhere.

1231 If one operand is a pointer to an object or incomplete type and the other is a pointer to a qualified or unqualified version of void, the former is converted to the type of the latter.