You can use parentheses to override the precedence and specify the order in which the operations should be performed. For example, in the expression (4 + 5) * 2, the parentheses indicate that the addition should be performed before the multiplication, so the expression is evaluated as (4 + 5) * 2, which is equal to 14.

# 3.2.2 Associativity

In Python, the associativity of an operator determines the order in which operations with the same precedence are performed. Most operators in Python are left-associative, which means that operations are performed from left to right.

For example, in the expression 2 + 3 - 4, the addition (+) and subtraction (-) operators have the same precedence, so they are performed from left to right. The expression is evaluated as (2 + 3) - 4, which is equal to 1.

However, some operators are right-associative. This means that operations are performed from right to left. The exponentiation operator (**) is an example of a right-associative operator in Python.

For example, in the expression 2 ** 3 ** 4, the exponentiation operator (**) has the same precedence, so it is performed from right to left. The expression is evaluated as 2 ** (3 ** 4), which is equal to 2 ** 81, or 43046721.

Here is a list of operators in Python, along with their associativity:

# Left-associative:

+   - + - Addition and subtraction
+   - * / % // Multiply, divide, modulo and floor division
+   - >> << Right and left bitwise shift
+   - & Bitwise 'AND'
+   - ^ | Bitwise exclusive OR and regular OR
+   - <= < > >= Comparison operators
+   - == != Equality operators
+   - = %= //= /= -= += *= **= Assignment operators
+   - is is not Identity operators
+   - in not in Membership operators
+   - not or and Boolean NOT, OR, and AND