```
/* Handle error */
}
pen->vertices = malloc(
pen->num_vertices * sizeof(cairo_pen_vertex_t)
);
```

# 5.1.4 Exceptions

INT30-C-EX1: Unsigned integers can exhibit modulo behavior (wrapping) when necessary for the proper execution of the program. It is recommended that the variable declaration be clearly commented as supporting modulo behavior and that each operation on that integer also be clearly commented as supporting modulo behavior.

INT30-C-EX2: Checks for wraparound can be omitted when it can be determined at compile time that wraparound will not occur. As such, the following operations on unsigned integers require no validation:

+   - Operations on two compile-time constants
+   - Operations on a variable and 0 (except division or remainder by 0)
+   - Subtracting any variable from its type's maximum; for example, any unsigned int may safely be subtracted from UINT_MAX
+   - Multiplying any variable by 1
+   - Division or remainder, as long as the divisor is nonzero
+   - Right-shifting any type maximum by any number larger than the type precision; for example, UINT_MAX >> x is valid as long as 0 <= x < 32 (assuming that the precision of unsigned int is 32 bits)

INT30-C-EX3. The left-shift operator takes two operands of integer type. Unsigned left shift << can exhibit modulo behavior (wrapping). This exception is provided because of common usage, because this behavior is usually expected by the programmer, and because the behavior is well defined. For examples of usage of the left-shift operator, see INT34-C. Do not shift an expression by a negative number of bits or by greater than or equal to the number of bits that exist in the operand.

# 5.1.5 Risk Assessment

Integer wrap can lead to buffer overflows and the execution of arbitrary code by an attacker.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| INT30-C | High | Likely | High | P9 | L2 |