1083 The result is the new value of the operand after incrementation.

# Other Languages

Pascal contains the succ operator. This returns the successor value (i.e., it adds one to its operand), but it does not modify the value of an object appearing as its operand.

1084 The expression ++E is equivalent to (E+=1).

# Commentary

The expression +E need not be equivalent to E=E+1 (e.g., the expression E may contain a side effect).

# C++

C++ lists an exception (5.3.2p1) for the case when E has type bool. This is needed because C++ does not define its boolean type in the same way as C. The behavior of this operator on operands is defined as a special case in C++. The final result is the same as in C.

1085 See the discussions of additive operators and compound assignment for information on constraints, types, side effects, and conversions and the effects of operations on pointers.

# Commentary

The same references are given for the postfix operators.

# C++

[Note: see the discussions of addition (5.7) and assignment operators (5.17) for information on conversions. ]

There is no mention that the conditions described in these clauses also apply to this operator.

1086 The prefix -- operator is analogous to the prefix ++ operator, except that the value of the operand is decremented.

# Commentary

The same Commentary and Coding Guidelines' issues also apply. See the discussion elsewhere for cases where the affects are not analogous.

# C++

The prefix -- operator is not analogous to the prefix ++ operator in that its operand may not have type bool.

# Other Languages

Pascal contains the pred reserved identifier. This returns the predecessor value, but does not modify the value of its operand.

# Coding Guidelines

The guideline recommendation for the prefix ++ operator has been worded to apply to either operator.

1087 Forward references: additive operators (6.5.6), compound assignment (6.5.16.2).

# 6.5.3.2 Address and indirection operators

# Constraints

1088 The operand of the unary & operator shall be either a function designator, the result of a [ or unary * operator, or an lvalue that designates an object that is not a bit-field and is not declared with the register storage-class specifier.