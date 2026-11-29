Rudolph[241] found a great deal of variability over different applications, with multimedia applications having hit rates of 50% (using a 32 entry, 4-way associative cache).

% operator result

the result of the % operator is the remainder.

# Commentary

The character % is one of the few characters not already used as an operator in other programming languages that appears on most keyboards. It also is also visually similar to the character used to represent the divide operator token.

# Common Implementations

In some processors the division instruction also calculates the remainder, putting it in a separate register. While a few processors have instructions that only perform the remainder operation, many more do not support this operation in hardware.

binary / 1148 result

The reciprocal-multiplication algorithm listed as a possible replacement for division by a constant can also be used to calculate the remainder when the right operand is constant.

# Coding Guidelines

binary / 1148 result

Like the divide operator, the performance of the remainder operator is generally poor and there are a number of well-known special cases that can be optimized. For instance, when the first operand has an unsigned type and the value of the second operand is a power of two, a bitwise-AND operation can zero out the top bits.

bitwise op- 1145 errors

Replacing an arithmetic operator by equivalent bitwise operations is discussed elsewhere.

The result of this operator, when the left operand is positive, will range from zero to one less than the value of the right operand. Sometimes a value that varies between one and the value of the right operand is required. This can lead to off-by-one mistakes like those commonly seen in array subscripting.

divide by zero result by zero

# Commentary

The usual mathematical convention (for divide) is to say that the result is infinity. The C integer types do not support a representation for infinity; however, the IEC 60559 representation does. The IEC 60559 Standard defines three possible results, depending on the value of the left operand: +∞, -∞, and NaN.

IEC 60559 19

The behavior can also depend on the setting of the FENV_ACCESS pragma.

# Other Languages

Some languages regard a second operand of zero for this operator as being more serious than undefined behavior (e.g., Ada requires an exception to be raised).

# Common Implementations

Many processors raise an exception if the second operand is zero and has an integer type. This exception may be catchable within a program via a signal handler.

# Coding Guidelines

guidelines not faults

Having a zero value for the second operand rarely makes any sense, algorithmically. It is unusual for a developer to intend it to occur. These coding guidelines are not intended to recommend against the use of constructs that are obviously faults.

When integers are divided, the result of the / operator is the algebraic quotient with any fractional part discarded.

[88]

# Commentary

C99 reflects almost universal processor behavior (as does the Fortran Standard). This definition truncates toward zero and the expression (-(a/b)) == (-(a/b)) && (-(a/b)) == a/(-b)) is always true. It also means that the absolute value of the result does not depend on the signs of the operands; for example: