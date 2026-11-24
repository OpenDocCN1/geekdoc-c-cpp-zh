# v op= exp;

Where v is a variable, exp is an expression and op is a C binary arithmetic operator. The operator op= is known as the shorthand assignment operator.

The assignment statement v op= exp; is equivalent to v = v op (exp); with v evaluated only once. Consider an example x *= y+1; This is same as the statement x = x * (y+1);

The shorthand operator += means 'add y+1 to x or increment x by y+1'. For y = 2, the above statement becomes x += 3;

and when this statement is executed, 3 is added to x. If the old value of x is say 5, then the new value of x is 8. Some of the commonly used shorthand assignment operators are illustrated in Table 3.4.

| Statement with simple assignment operator | Statement with shorthand operator |
|---|---|
| a = a + 1 | a += 1 |
| a = a - 1 | a -= 1 |
| a = a * (n+1) | a *= n+1 |
| a = a / (n+1) | a /= n+1 |
| a = a % b | a %= b |

+   The use of shorthand assignment operators has three advantages:
+   1. What appears on the left-hand side need not be repeated and therefore it becomes easier to write.
+   2. The statement is more concise and easier to read.
+   3. The statement is more efficient.

These advantages may be appreciated if we consider a slightly more involved statement like value[5*j-2] = value[5*j-2] + delta;

With the help of the += operator, this can be written as follows: value[5*j-2] += delta;

It is easier to read and understand and is more efficient because the expression 5*j-2 evaluated only once.

# Example 3.2 Program of Fig. 3.2 prints a sequence of squares of numbers. Note the use of the shorthand operator *= .

The program attempts to print a sequence of squares of numbers starting from 2. The statement a *= a; which is identical to a = a*a; replaces the current value of a by its square. When the value of a becomes equal or greater than N (=100) the while is terminated. Note that the output contains only three values 2, 4 and 16.

![](bbox=[0.52, 0.3, 0.95, 0.65])

Fig. 3.2 Use of shorthand operator *=

# 3.6 INCREMENT AND DECREMENT OPERATORS

C allows two very useful operators not generally found in other languages. These are the increment and decrement operators: ++ and --

The operator ++ adds 1 to the operand, while -- subtracts 1. Both are unary operators and takes the following form: