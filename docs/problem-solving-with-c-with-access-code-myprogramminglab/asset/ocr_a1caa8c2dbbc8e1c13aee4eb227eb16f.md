```
-
2
*
5
/
q
The top of the stack is: 2
```

11. You should complete the Programming Project 10 before attempting this one. Write a program that converts a fully parenthesized mathematical infix expression into an equivalent postfix expression and then evaluates the postfix expression. A fully parenthesized expression is one in which parentheses surround every operator and its operands. Starting with an empty stack of strings to store operators and an empty queue of strings to store the postfix expression, the conversion can be implemented with the following rules:

+   - If "(" is input, then ignore it.
+   - If a number is input, then add it to the queue.
+   - If an operator (either "*", "+", "-", or "/") is input, then push it on the stack.
+   - If ")" is input, then pop the operator from the stack and add it to the queue.
+   - If "q" is input, then exit.

When the final operator is popped from the stack, the queue contains the equivalent postfix expression. Use your solution from Programming Project 10 to evaluate it. You will need to convert a string object to an integer. Use the c_str() function to convert the string to a C string, and then use the atoi function to convert the C string into an integer. Refer to Chapter 8 for details.

Sample output is shown below for ((10 - (2 + 3)) * 2), which translates to the postfix expression 10 2 3 + - 2 * :

```
(
(
10
-
(
2
+
3
)
*
2
)
q
The expression evaluates to 10
```