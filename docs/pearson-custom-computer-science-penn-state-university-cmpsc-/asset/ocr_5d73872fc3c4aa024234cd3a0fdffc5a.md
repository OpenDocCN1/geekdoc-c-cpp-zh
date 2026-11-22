# Checkpoint

+   18 Yes or No: Is there an unsigned floating point data type? If so, what is it?

+   19 How would the following number in scientific notation be represented in E notation? 6.31 x 10^7

+   20 Write a program that defines an integer variable named age and a float variable named weight. Store your age and weight, as literals, in the variables. The program should display these values on the screen in a manner similar to the following:

# Program Output

My age is 26 and my weight is 180 pounds.

(Feel free to lie to the computer about your age and your weight— it'll never know!)

# 12 Variable Assignments and Initialization

CONCEPT: An assignment operation assigns, or copies, a value into a variable. When a value is assigned to a variable as part of the variable's definition, it is called an initialization.

As you have already seen in several examples, a value is stored in a variable with an assignment statement. For example, the following statement copies the value 12 into the variable unitsSold.

```
unitsSold = 12;
```

The = symbol is called the assignment operator. Operators perform operations on data. The data that operators work with are called operands. The assignment operator has two operands. In the previous statement, the operands are unitsSold and 12.

In an assignment statement, C++ requires the name of the variable receiving the assignment to appear on the left side of the operator. The following statement is incorrect.

```
12 = unitsSold; // Incorrect
```

In C++ terminology, the operand on the left side of the = symbol must be an lvalue. It is called an lvalue because it is a value that may appear on the left side of an assignment operator. An lvalue is something that identifies a place in memory whose contents may be changed. Most of the time this will be a variable name. The operand on the right side of the = symbol must be an rvalue. An rvalue is any expression that has a value. The assignment statement takes the value of the rvalue and puts it in the memory location of the object identified by the lvalue.

You may also assign values to variables as part of the definition. This is called initialization. Program 19 shows how it is done.