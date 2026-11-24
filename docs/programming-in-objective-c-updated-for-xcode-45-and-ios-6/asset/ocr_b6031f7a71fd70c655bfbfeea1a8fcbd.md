# Arithmetic Operators

Given that
a, b are expressions of any basic data type except void;
i, j are expressions of any integer data type;
the expression

+   -a negates the value of a;
+   +a gives the value of a;
+   a + b adds a with b;
+   a - b subtracts b from a;
+   a * b multiplies a by b;
+   a / b divides a by b;
+   i % j gives the remainder of i divided by j.

In each expression, the usual arithmetic conversions are performed on the operands (see the section “Conversion of Basic Data Types”). If a is unsigned, -a is calculated by first applying integral promotion to it, subtracting the result from the largest value of the promoted type, and adding 1 to the result.

If two integral values are divided, the result is truncated. If either operand is negative, the direction of the truncation is not defined (that is, -3 / 2 can produce -1 on some machines and -2 on others); otherwise, truncation is always toward 0 (3 / 2 always produces 1). See the section “Basic Operations with Pointers” for a summary of arithmetic operations with pointers.

# Logical Operators

Given that
a, b are expressions of any basic data type except void, or are both pointers;
the expression

+   a && b has the value 1 if both a and b are nonzero and 0 otherwise (and b is evaluated only if a is nonzero);
+   a || b has the value 1 if either a or b is nonzero and 0 otherwise (and b is evaluated only if a is 0);
+   ! a has the value 1 if a is 0, and 0 otherwise.