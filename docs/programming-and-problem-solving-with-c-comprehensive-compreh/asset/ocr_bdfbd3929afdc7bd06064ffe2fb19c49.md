((4 + 5) - 3) * 2. As you can see, the postfix form does not require parentheses because the order of operations is made explicit. It turns out that evaluating postfix expressions is quite easy when combined with a stack data structure. We read a postfix expression from left to right pushing values onto the stack when a number is encountered and popping numbers from the stack when an operator is encountered. For example, the expression 4 5 + would require the following operations: 1. Push 4 onto the stack.

+   2. Push 5 onto the stack.

+   3. Pop the top two values of the stack, add them, and then push the result back onto the stack.

Your program should support the basic arithmetic operators such as +, -, *, and / for addition, subtraction, multiplication, and division. It should also provide the operator ^ that pops the top value off the stack and prints it to the console.

+   2. Extend Problem 1 above to allow multiline postfix expressions that may include variables. For example, we would like to evaluate the following postfix expression:

```
$ 4 5 + X
$ X 3 *
^ X
```

The result of evaluating these expressions would be the value 27 printed to the console. You should continue to use a stack to implement your postfix evaluator. To implement variables you should use the map data structure from the STL to map variable names (e.g., X) to integer values. You should extend your postfix evaluator to support variables such that when a variable is encountered from the input it should pop the current value off the top of the stack and associate it with that variable in the map. If the variable is preceded by a '$' the postfix evaluator should simply retrieve the variable's associated value from the map and push it onto the stack. You should use exceptions to handle erroneous input from the user.

+   3. You are registering people for a campus club that charges dues. New members receive a discount, and returning members pay the full fee. You have a file that contains the ID numbers (which are integers) of existing members, and a file containing the ID numbers for people who have signed up for this year. Write an application that determines which of the people who have signed up for this year are new members and which are returning members. The application should combine the two files so that there are no duplicates and write the result out as a new file of existing members. It