Here is an example of how each of these operators works.

The addition operator returns the sum of its two operands.

`total = 4 + 8; // total is assigned the value 12`

The subtraction operator returns the value of its right operand subtracted from its left operand.

`candyBars = 8 - 3; // candyBars is assigned the value 5`

The multiplication operator returns the product of its two operands.

`points = 3 * 7; // points is assigned the value 21`

The division operator returns the quotient of its left operand divided by its right operand.

`double points = 5.0 / 2; // points is assigned the value 2.5`

However, the division operator works differently depending on whether its operands are integer or floating-point numbers. When either operand is a floating-point number, it performs the “normal” type of division you are familiar with, as shown above. On the other hand, when both operands are integers, the result of the division will also be an integer. If the result has a fractional part, it will be thrown away. This type of division is known as integer division.

Here is an example of integer division.

`double fullBoxes = 26 / 8; // fullBoxes is assigned 3.0, not 3.25`

The result of the integer divide is 3 because 8 goes into 26 three whole times with a remainder of 2. The remainder is discarded. When the 3 is assigned to the floating-point variable fullBoxes, it is changed into the floating-point value 3.0. The fractional part of the division is discarded even though the result is being assigned to a floating-point variable because the division takes place before the assignment.

If you want the division operator to perform regular division, you must make sure at least one of the operands is a floating-point number.

The modulus operator computes the remainder of doing an integer divide.

`leftOver = 26 % 8; // leftOver is assigned the value 2`

Figure 2-8 illustrates the use of the integer divide and modulus operations.

# Figure 2-8 Integer Divide and Modulus Operations

![](bbox=[0.38, 0.74, 0.62, 0.785])

In Chapter 3 you will learn how to use these operators in more complex mathematical formulas. For now we will concentrate on their basic usage. Here is a program that does that. It uses two arithmetic operators, the addition operator and the multiplication operator.

Suppose we need to write a program to calculate and display an employee’s wages for the week. The regular hours for the week are 40, and any hours worked over 40 are considered overtime. The employee earns $18.25 per hour for regular hours and $27.38 per hour for overtime hours. The employee worked 50 hours this week.