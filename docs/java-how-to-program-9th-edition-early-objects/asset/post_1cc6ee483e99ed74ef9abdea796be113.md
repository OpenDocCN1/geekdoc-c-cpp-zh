
which the operator is written to the right of its two operands. The preceding infix expressions would appear in postfix notation as 3 4 + and 7 9 /, respectively.

To evaluate a complex infix expression, a compiler would first convert the expression to postfix notation and evaluate the postfix version. Each of these algorithms requires only a single left-to-right pass of the expression. Each algorithm uses a stack object in support of its operation, but each uses the stack for a different purpose.

In this exercise, you'll write a Java version of the infix-to-postfix conversion algorithm. In the next exercise, you'll write a Java version of the postfix expression evaluation algorithm. In a later exercise, you'll discover that code you write in this exercise can help you implement a complete working compiler.

Write class InfixToPostfixConverter to convert an ordinary infix arithmetic expression (assume a valid expression is entered) with single-digit integers such as

```
(6 + 2) * 5 - 8 / 4
```

to a postfix expression. The postfix version (no parentheses are needed) of this infix expression is

```
6 2 + 5 * 8 4 / -
```

The program should read the expression into StringBuffer infix and use one of the stack classes implemented in this chapter to help create the postfix expression in StringBuffer postfix. The algorithm for creating a postfix expression is as follows:

- a) Push a left parenthesis '(' onto the stack.
- b) Append a right parenthesis ')' to the end of infix.
- c) While the stack is not empty, read infix from left to right and do the following:
  - If the current character in infix is a digit, append it to postfix.
  - If the current character in infix is a left parenthesis, push it onto the stack.
  - If the current character in infix is an operator:
    - Pop operators (if there are any) at the top of the stack while they have equal or higher precedence than the current operator, and append the popped operators to postfix.
    - Push the current character in infix onto the stack.
  - If the current character in infix is a right parenthesis:
    - Pop operators from the top of the stack and append them to postfix until a left parenthesis is at the top of the stack.
    - Pop (and discard) the left parenthesis from the stack.

The following arithmetic operations are allowed in an expression:

- + addition
- - subtraction
- * multiplication
- / division
- ^ exponentiation
- % remainder

The stack should be maintained with stack nodes that each contain an instance variable and a reference to the next stack node. Some methods you may want to provide are as follows:

- a) Method convertToPostfix, which converts the infix expression to postfix notation.
- b) Method isOperator, which determines whether c is an operator.
- c) Method precedence, which determines whether the precedence of operator1 (from the infix expression) is less than, equal to or greater than that of operator2 (from the stack). The method returns true if operator1 has lower precedence than operator2. Otherwise, false is returned.
- d) Method peek (this should be added to the stack class), which returns the top value of the stack without popping the stack.

## 22.13 (Postfix Evaluator) Write class PostfixEvaluator that evaluates a postfix expression such as 6 2 + 5 * 8 4 / -

The program should read a postfix expression consisting of digits and operators into a StringBuffer. Using modified versions of the stack methods implemented earlier in this chapter, the program should scan the expression and evaluate it (assume it's valid). The algorithm is as follows:

- a) Append a right parenthesis ")" to the end of the postfix expression. When the right-parenthesis character is encountered, no further processing is necessary.
- b) Until the right parenthesis is encountered, read the expression from left to right. If the current character is a digit, do the following: Push its integer value onto the stack (the integer value of a digit character is its value in the Unicode character set minus the value of '0' in Unicode). Otherwise, if the current character is an operator: Pop the two top elements of the stack into variables x and y. Calculate y operator x. Push the result of the calculation onto the stack.
- c) When the right parenthesis is encountered in the expression, pop the top value of the stack. This is the result of the postfix expression.

[Note: In b) above (based on the sample expression at the beginning of this exercise), if the operator is '/', the top of the stack is 4 and the next element in the stack is 40, then pop 4 into x, pop 40 into y, evaluate 40 / 4 and push the result, 10, back on the stack. This note also applies to operator '%'. The arithmetic operations allowed in an expression are: + (addition), - (subtraction), * (multiplication), / (division), ^ (exponentiation) and % (remainder).]

The stack should be maintained with one of the stack classes introduced in this chapter. You may want to provide the following methods:

- a) Method evaluatePostfixExpression, which evaluates the postfix expression.
- b) Method calculate, which evaluates the expression op1 operator op2.

## 22.14 (Postfix Evaluator Modification) Modify the postfix evaluator program of Exercise 22.13 so that it can process operands larger than 9.

## 22.15 (Supermarket Simulation) Write a program that simulates a checkout line at a supermarket.

The line is a queue object (i.e., customer objects) arrive in random integer intervals of from 1 to 4 minutes. Also, each customer is serviced in random integer intervals of from 1 to 4 minutes. Obviously, the rates need to be balanced. If the average arrival rate is larger than the average service rate, the queue will grow infinitely. Even with "balanced" rates, randomness can still cause long lines. Run the supermarket for a 12-hour day (720 minutes), using the following algorithm:

- a) Choose a random integer between 1 and 4 to determine the minute at which the first customer arrives.
- b) At the first customer's arrival time, do the following: Determine customer's service time (random integer from 1 to 4). Begin servicing the customer. Schedule arrival time of next customer (random integer 1 to 4 added to the current time).
- c) For each simulated minute of the day, consider the following: If the next customer arrives, proceed as follows: Say so. Enqueue the customer. Schedule the arrival time of the next customer. If service was completed for the last customer, do the following: Say so. Dequeue next customer to be served. Determine customer's service completion time (random integer from 1 to 4 added to the current time).

- Now run your simulation for 720 minutes and answer each of the following:
- a) What is the maximum number of customers in the queue at any time?
- b) What is the longest wait any one customer experiences?
- c) What happens if the arrival interval is changed from 1 to 4 minutes to 1 to 3 minutes?

## 22.16 (Allowing Duplicates in a Binary Tree) Modify Figs. 22.17 and 22.18 to allow the binary tree to contain duplicates.

## 22.17 (Processing a Binary Search Tree of Strings) Write a program based on the program of Figs. 22.17 and 22.18 that inputs a line of text, tokenizes it into separate words, inserts the words in a binary search tree and prints the inorder, preorder and postorder traversals of the tree.

## 22.18 (Duplicate Elimination) In this chapter, we saw that duplicate elimination is straightforward when creating a binary search tree. Describe how you’d perform duplicate elimination when using only a one-dimensional array. Compare the performance of array-based duplicate elimination with the performance of binary-search-tree-based duplicate elimination.

## 22.19 (Depth of a Binary Tree) Modify Figs. 22.17 and 22.18 so the Tree class provides a method getDepth that determines how many levels are in the tree. Test the method in an application that inserts 20 random integers in a Tree.

## 22.20 (Recursively Print a List Backward) Modify the List<T> class of Fig. 22.3 to include method printListBackward that recursively outputs the items in a linked-list object in reverse order. Write a test program that creates a list of integers and prints the list in reverse order.

## 22.21 (Recursively Search a List) Modify the List<T> class of Fig. 22.3 to include method search that recursively searches a linked-list object for a specified value. The method should return a reference to the value if it’s found; otherwise, it should return null. Use your method in a test program that creates a list of integers. The program should prompt the user for a value to locate in the list.

## 22.22 (Binary Tree Delete) In this exercise, we discuss deleting items from binary search trees. The deletion algorithm is not as straightforward as the insertion algorithm. Three cases are encountered when deleting an item—the item is contained in a leaf node (i.e., it has no children), or in a node that has one child or in a node that has two children.

If the item to be deleted is contained in a leaf node, the node is deleted and the reference in the parent node is set to null. If the item to be deleted is contained in a node with one child, the reference in the parent node is set to reference the deleted child node and the node containing the data item is deleted. This causes the child node to take the place of the deleted node in the tree.

The last case is the most difficult. When a node with two children is deleted, another node in the tree must take its place. However, the reference in the parent node cannot simply be assigned to reference one of the children of the node to be deleted. In most cases, the resulting binary search tree would not embody the following characteristic of binary search trees (with no duplicate values): The values in any left subtree are less than the value in the parent node, and the values in any right subtree are greater than the value in the parent node.

Which node is used as a replacement node to maintain this characteristic? It’s either the node containing the largest value in the tree less than the value in the node being deleted, or the node containing the smallest value in the tree greater than the value in the node being deleted. Let’s consider the node with the smaller value. In a binary search tree, the largest value less than a parent’s value is located in the left subtree of the parent node and is guaranteed to be contained in the rightmost node of the subtree. This node is located by walking down the left subtree to the right until the reference to the right child of the current node is null. We’re now referencing the replacement node, which is either a leaf node or a node with one child to its left. If the replacement node is a leaf node, the steps to perform the deletion are as follows:

- a) Store the reference to the node to be deleted in a temporary reference variable.
