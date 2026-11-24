# 3.6 Numerical operations

When shopping, we need to execute all kinds of operations on prices and quantities to get the result. To do numerical computations in C, we have to define the representation and rules of common mathematical entities, including arithmetic operators, numbers, and character operands as shown in Figure 3.48.

| Mathematical expressions |
| :--- |
| ab-c |
| 1/x² |
| a+b c+d |
| b²-4ac |

Figure 3.48: Operations and their representations.

# 3.6.1 Arithmetic operators and expressions

# 3.6.1.1 Arithmetic operators and expressions

An arithmetic operation involves arithmetic operators and expressions as shown in Figure 3.49. An arithmetic expression is a statement that connects operands using arithmetic operators. Addition, subtraction, multiplication, and division operators are familiar to us, whereas operators of multiplication and division are represented by "**" and "/" in C due to limitation of keyboards. It is worth noting that division of integers yields integer as well. We can use this rule to simplify algorithms in many cases.

| Operator | Meaning | Notes |
| :--- | :--- | :--- |
| + | Addition operator or positive sign | |
| - | Subtraction operator or negative sign | |
| * | Multiplication operator | |
| / | Division operator | Division of integers yields integer, the fraction part is discarded |
| % | Remainder operator | Remainder operation requires operands to be integers |

Figure 3.49: Arithmetic operators and expressions.

In addition, C defines a remainder operation, which is used to calculate the remainder in integer division. Essentially, division is merely repeated subtraction. We repeat