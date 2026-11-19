# Section 12.8

**12.13. (Evaluate expression) Modify Listing 12.11 EvaluateExpression.cpp to add operators ^ for exponent and % for modulus. For example, 3 ^ 2 is 9 and 3 % 2 is 1. The ^ operator has the highest precedence and the & operator has the same precedence as the * and / operators. Here is a sample run of the program:

![](bbox=[0.26, 0.18, 0.9, 0.23])

*12.14. (Closest pair) Listing 8.3 finds a closest pair of two points. The program prompts the user to enter 8 points. The number 8 is fixed. Rewrite the program. First, prompt the user to enter the number of points, and then prompt the user to enter all the points.

**12.15. (Match grouping symbols) A C++ program contains various pairs of grouping symbols, such as the following:
Parentheses: ( and ).
Braces: { and }.
Brackets: [ and ].
Note that the grouping symbols cannot overlap. For example, (a{b}) is illegal. Write a program that checks whether a C++ source-code file has correct pairs of grouping symbols. The file is read by the program using input redirection using the following command:
Exercise12_15 < file.cpp

**12.16. (Postfix notation) Postfix notation is a way of writing expressions without using parentheses. For example, the expression (1 + 2) * 3 would be written as 1 2 + 3 *. A postfix expression is evaluated using a stack. Scan a postfix expression from left to right. A variable or constant is pushed to the stack. When an operator is encountered, apply the operator with the top two operands in the stack and replace the two operands with the result. The following diagram shows how to evaluate 1 2 + 3 *.

![](bbox=[0.35, 0.64, 0.85, 0.75])

Write a program that prompts the user to enter a postfix expression and evaluates it.

***12.17. (Test 24) Write a program that prompts the user to enter four numbers between 1 and 13 and tests whether these four numbers can form an expression that yields 24. The expression can use the operators (addition, subtraction, multiplication, and division) and parentheses in any combination. Each number must be used once and only once. Here is a sample run of the program:

![](bbox=[0.26, 0.89, 0.9, 0.94])