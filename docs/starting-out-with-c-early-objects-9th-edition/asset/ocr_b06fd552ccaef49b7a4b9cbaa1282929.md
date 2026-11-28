# # 18.8 Tying It All Together: Converting Postfix Expressions to Infix

Stacks can be used to evaluate postfix expressions. Let’s see how this can be done. We confine ourselves to postfix expressions that contain only numbers and the binary operators +, -, *, and /.

Recall from Chapter 14 that a postfix expression is either a single number or two postfix expressions followed by an operator. Evaluation of a single-number postfix expression is easy: we just return the number. For the nonsimple case, we must evaluate the two postfix expressions in order and save their values. Then, when we come to the operator, we retrieve the two previously saved values and apply the operator.

To see how the method works consider the example

```
2 5 -
```

Because 2 and 5 are single-number postfix expressions, we simply save their values for later use. Then, when we encounter the minus operator, we retrieve the two saved values and apply the operator, yielding –3 as the value of the entire expression. In general, any postfix expression can be evaluated by reading it in left to right order. Whenever a value is encountered, it is pushed onto the stack to await application by an operator at a later stage. Whenever an operator is encountered, its two operands are popped off the stack, and the operator is applied to them to yield a value. This value is in turn pushed onto the stack. The procedure ends when all of the input expression has been read. At that time, there should be only one value on the stack. The value on the stack is the value of the postfix expression.

This same idea can be used to convert postfix expressions to infix. Again, we read the input postfix expression from left to right. This time, though, we use a stack of strings instead of a stack of integers. Any number that is read must be an operand: It is converted to a string and pushed onto the stack. If an operator is encountered, the two strings at the top of the stack are popped and the operator is placed between them. Parentheses are then placed around the resulting string, and the parenthesized string is pushed back onto the stack. Thus, for example, the above input postfix expression would result in the following sequence of pushes of strings onto the stack:

```
"2"
"2" "5"
"(2 - 5)"
```

These ideas are used in Program 18–10.

```
Program 18-10
1 // This program converts postfix expressions to infix.
2 #include <stdio.h>
3 #include <cstdlib>
4 #include <string>
5 #include <iostream>
```