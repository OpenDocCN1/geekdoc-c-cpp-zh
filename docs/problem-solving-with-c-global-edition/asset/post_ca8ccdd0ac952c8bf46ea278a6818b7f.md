
- 7. Redo (or do for the first time) Programming Project 6 from Chapter 9. However, instead of a dynamic array to store the list of user names for each string use a linked list. The node for the lists should contain the individual name to be stored. Implement the functions addEntry which receives the string of a name to be added, and deleteEntry which receives the string of a name to be deleted from the list, and leave behind the changed list.

- 8. Modify or rewrite the Queue class (Display 13.21 through 13.23) to simulate customer arrivals at the Department of Motor Vehicles (DMV) counter. As customers arrive, they are given a ticket number starting at 1 and incrementing with each new customer. When a customer service agent is free, the customer with the next ticket number is called. This system results in a FIFO queue of customers ordered by ticket number. Write a program that implements the queue and simulates customers entering and leaving the queue. Input into the queue should be the ticket number and a timestamp when the ticket was entered into the queue. A ticket and its corresponding timestamp is removed when a customer service agent handles the next customer. Your program should save the length of time the last three customers spent waiting in the queue. Every time a ticket is removed from the queue, update these times and output the average of the last three customers as an estimate of how long it will take until the next customer is handled. If nobody is in the queue, output that the line is empty.

Code to compute a timestamp based on the computer's clock is given below. The time(NULL) function returns the number of seconds since January 1, 1970, on most implementations of C++:

```
#include <ctime>
...
int main()
{
   long seconds;
   seconds = static_cast<long>(time(NULL));
   cout << "Seconds since 1/1/1970: " << seconds << endl;
   return 0;
}
```

Sample execution is shown here:
The line is empty.
Enter '1' to simulate a customer's arrival, '2' to help the next customer, or '3' to quit.
1
Customer 1 entered the queue at time 100000044.
Enter '1' to simulate a customer's arrival, '2' to help the next customer, or '3' to quit.
1
Customer 2 entered the queue at time 100000049.
Enter '1' to simulate a customer's arrival, '2' to help the next customer, or '3' to quit.
1
Customer 3 entered the queue at time 100000055.
Enter '1' to simulate a customer's arrival, '2' to help the
next customer, or '3' to quit.
2

Customer 1 is being helped at time 100000069. Wait time = 25
seconds.
The estimated wait time for customer 2 is 25 seconds.
Enter '1' to simulate a customer's arrival, '2' to help the
next customer, or '3' to quit.
2

Customer 2 is being helped at time 100000076. Wait time = 27
seconds.
The estimated wait time for customer 3 is 26 seconds.
Enter '1' to simulate a customer's arrival, '2' to help the
next customer, or '3' to quit.
1

Customer 4 entered the queue at time 100000080.
Enter '1' to simulate a customer's arrival, '2' to help the
next customer, or '3' to quit.
2

Customer 3 is being helped at time 100000099. Wait time = 44
seconds.
The estimated wait time for customer 4 is 32 seconds.

- 9. The following figure is called a graph. The circles are called nodes, and the
lines are called edges. An edge connects two nodes. You can interpret the
graph as a maze of rooms and passages. The nodes can be thought of as
rooms, and an edge connects one room to another. Note that each node
has at most four edges in the graph.

![](img/c90b04008604404dac5baf37159858ca_816_0.png)

Write a program that implements the maze using nodes and pointers. Each node in the graph will correspond to a node in your code that is implemented in the form of a class or struct. The edges correspond to bidirectional links that point from one node to another. Start the user in node A. The user's goal is to reach the finish node L. The program should output possible moves in the north, south, east, or west direction. Sample execution is shown here.

```
You are in room A of a maze of twisty little passages, all alike.
You can go (E)ast, (S)outh, or (Q)uit.
E
You are in room B of a maze of twisty little passages, all alike.
You can go (W)est, (S)outh, or (Q)uit.
S
You are in room F of a maze of twisty little passages, all alike.
You can go (E)ast, (N)orth, or (Q)uit.
E
```

- 10. Reverse Polish Notation (RPN), or postfix notation, is a format to specify mathematical expressions. In RPN, the operator comes after the operands instead of the normal format in which the operator is between the operands (this is called infix notation). Starting with an empty stack, a RPN calculator can be implemented with the following rules:

- If a number is input, push it on the stack.
- If "+" is input, then pop the last two operands off the stack, add them, and push the result on the stack.
- If "-" is input then pop value1, pop value2, then push value2-value1 on the stack.
- If "*" is input, then pop the last two operands off the stack, multiply them, and push the result on the stack.
- If "/" is input then pop value1, pop value2, then push value2/value1 on the stack.
- If "q" is input, then stop inputting values, print out the top of the stack, and exit the program

Modify the Stack class given in Section 13.2 to store integers instead of characters. Use the modified stack to implement a RPN calculator. Output an appropriate error message if there are not two operands on the stack when given an operator. Here is a sample input and output that is equivalent to ((10 - (2 + 3)) * 2)/5:

```
10
2
3
+
-
2
*
5
/
q
The top of the stack is: 2
```

- 11. You should complete the Programming Project 10 before attempting this one. Write a program that converts a fully parenthesized mathematical infix expression into an equivalent postfix expression and then evaluates the postfix expression. A fully parenthesized expression is one in which parentheses surround every operator and its operands. Starting with an empty stack of strings to store operators and an empty queue of strings to store the postfix expression, the conversion can be implemented with the following rules:

- If "(" is input, then ignore it.
- If a number is input, then add it to the queue.
- If an operator (either "*", "+", "-", or "/") is input, then push it on the stack.
- If ")" is input, then pop the operator from the stack and add it to the queue.
- If "q" is input, then exit.

When the final operator is popped from the stack, the queue contains the equivalent postfix expression. Use your solution from Programming Project 10 to evaluate it. You will need to convert a string object to an integer. Use the c_str() function to convert the string to a C string, and then use the atoi function to convert the C string into an integer. Refer to Chapter 8 for details.

Sample output is shown below for ((10 - (2 + 3)) * 2), which translates to the postfix expression 10 2 3 + - 2 *:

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
)
*
2
)
q
The expression evaluates to 10
```

## 14.1 RECURSIVE FUNCTIONS FOR TASKS 821
- Case Study: Vertical Numbers 821
- A Closer Look at Recursion 827
- Pitfall: Infinite Recursion 829
- Stacks for Recursion 830
- Pitfall: Stack Overflow 832
- Recursion Versus Iteration 832

## 14.2 RECURSIVE FUNCTIONS FOR VALUES 834
- General Form for a Recursive Function That Returns a Value 834
- Programming Example: Another Powers Function 834

## 14.3 THINKING RECURSIVELY 839
- Recursive Design Techniques 839
- Case Study: Binary Search—An Example of Recursive Thinking 840
- Programming Example: A Recursive Member Function 848

> After a lecture on cosmology and the structure of the solar system, William James was accosted by a little old lady.
> "Your theory that the sun is the center of the solar system, and the earth is a ball which rotates around it has a very convincing ring to it, Mr. James, but it's wrong. I've got a better theory," said the little old lady.
> "And what is that, madam?" inquired James politely.
> "That we live on a crust of earth which is on the back of a giant turtle."
> Not wishing to demolish this absurd little theory by bringing to bear the masses of scientific evidence he had at his command, James decided to gently disabuse his opponent by making her see some of the inadequacies of her position.
> "If your theory is correct, madam," he asked, "what does this turtle stand on?"
> "You're a very clever man, Mr. James, and that's a very good question," replied the little old lady, "but I have an answer to it. And it is this: the first turtle stands on the back of a second, far larger, turtle, who stands directly under him."
> "But what does this second turtle stand on?" persisted James patiently.
> To this the little old lady crowed triumphantly. "It's no use, Mr. James—it's turtles all the way down."
> J. R. ROSS, Constraints on Variables in Syntax

## INTRODUCTION

You have encountered a few cases of circular definitions that worked out satisfactorily. The most prominent examples are the definitions of certain C++ statements. For example, the definition of a while statement says that it can contain other (smaller) statements. Since one of the possibilities for these smaller statements is another while statement, there is a kind of circularity in that definition. The definition of the while statement, if written out in complete detail, will contain a reference to while statements. In mathematics, this kind of circular definition is called a recursive definition. In C++, a function may be defined in terms of itself in the same way. To put it more precisely, a function definition may contain a call to itself. In such cases, the function is said to be recursive. This chapter discusses recursion in C++ and more generally discusses recursion as a programming and problem-solving technique.

## PREREQUISITES

Sections 14.1 and 14.2 use material only from Chapters 2 through 5. Section 14.3 uses material from Chapters 2 through 7 and 10.
