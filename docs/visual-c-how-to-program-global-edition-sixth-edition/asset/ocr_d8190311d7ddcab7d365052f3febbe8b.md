only a single left-to-right pass of the expression. Each algorithm uses a stack object in support of its operation, and in each algorithm the stack is used for a different purpose. Here, you'll implement the infix-to-postfix conversion algorithm. In the next exercise, you'll implement the postfix-expression evaluation algorithm.

Write class InfixToPostfixConverter to convert an ordinary infix arithmetic expression (assume a valid expression is entered), with single-digit integers, such as

(6 + 2) * 5 - 8 / 4

to a postfix expression. The postfix version of the preceding infix expression is

6 2 + 5 * 8 4 / -

The program should read the expression into StringBuilder infix, then use class StackInheritance (implemented in Fig. 19.13) to help create the postfix expression in StringBuilder postfix. The algorithm for creating a postfix expression is as follows:

+   a) Push a left parenthesis '(' on the stack.
+   b) Append a right parenthesis ')' to the end of infix.
+   c) While the stack is not empty, read infix from left to right and do the following:
+      - If the current character in infix is a digit, append it to postfix.
+      - If the current character in infix is a left parenthesis, push it onto the stack.
+      - If the current character in infix is an operator:
+        - Pop operators (if there are any) at the top of the stack while they have equal or higher precedence than the current operator, and append the popped operators to postfix.
+        - Push the current character in infix onto the stack.
+      - If the current character in infix is a right parenthesis:
+        - Pop operators from the top of the stack and append them to postfix until a left parenthesis is at the top of the stack.
+        - Pop (and discard) the left parenthesis from the stack.

The following arithmetic operations are allowed in an expression:

+   + addition
+   - subtraction
+   * multiplication
+   / division
+   ^ exponentiation
+   % modulus

Some of the methods you may want to provide in your program follow:

+   a) Method ConvertToPostfix, which converts the infix expression to postfix notation.
+   b) Method IsOperator, which determines whether c is an operator.
+   c) Method Precedence, which determines whether the precedence of operator1 (from the infix expression) is less than, equal to or greater than the precedence of operator2 (from the stack). The method returns true if operator1 has lower precedence than or equal precedence to operator2. Otherwise, false is returned.

# 19.7 (Evaluating a Postfix Expression with a Stack) Write class PostfixEvaluator, which evaluates a postfix expression (assume it is valid) such as

6 2 + 5 * 8 4 / -

The program should read a postfix expression consisting of digits and operators into a StringBuilder. Use the stack class from Exercise 19.6, the program should scan the expression and evaluate it. The algorithm (for single-digit numbers) is as follows:

+   a) Append a right parenthesis ')' to the end of the postfix expression. When the right-parenthesis character is encountered, no further processing is necessary.