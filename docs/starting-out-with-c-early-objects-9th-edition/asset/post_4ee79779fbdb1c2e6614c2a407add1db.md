
## Review Questions and Exercises

### Short Answer

- 1. What does LIFO mean?
- 2. What element is retrieved from a stack by the pop operation?
- 3. What is the difference between a static stack and a dynamic stack?
- 4. Describe two operations that all stacks perform.
- 5. The STL stack is considered a container adapter. What does that mean?
- 6. What types may the STL stack be based on? By default, what type is an STL stack based on?
- 7. What does FIFO mean?
- 8. When an element is added to a queue, where is it added?
- 9. When an element is removed from a queue, where is it removed from?
- 10. Describe two operations that all queues perform.
- 11. What two queue-like containers does the STL offer?

12. Suppose the following operations were performed on an empty stack:

```
push(0);
push(9);
push(12);
push(1);
```

Insert numbers in the following diagram to show what will be stored in the static stack after the operations have executed.

![](img/b0fd593dc94af7459b788a558d2ae110_1154_0.png)

13. Suppose the following operations were performed on an empty stack:

```
push(8);
push(7);
pop();
push(19);
push(21);
pop();
```

Insert numbers in the following diagram to show what will be stored in the static stack after the operations have executed.

![](img/b0fd593dc94af7459b788a558d2ae110_1155_0.png)

14. Suppose the following operations are performed on an empty queue:

enqueue(5);
enqueue(7);
enqueue(9);
enqueue(12);

Insert numbers in the following diagram to show what will be stored in the static queue after the operations have executed.

![](img/b0fd593dc94af7459b788a558d2ae110_1155_1.png)

15. Suppose the following operations are performed on an empty queue:

enqueue(5);
enqueue(7);
dequeue();
enqueue(9);
enqueue(12);
dequeue();
enqueue(10);

Insert numbers in the following diagram to show what will be stored in the static queue after the operations have executed.

![](img/b0fd593dc94af7459b788a558d2ae110_1155_2.png)

16. What problem is overcome by using a circular array for a static queue?

### Algorithm Workbench

17. Give pseudocode that implements a queue using two stacks. The queue operations enqueue, dequeue, and empty must be implemented in terms of the push, pop, and empty stack operations.

### Soft Skills

18. A common real-life example used to explain stacks is the stack of plates in a cafeteria. Find at least two other real-life examples in which items are added and removed from a container in last-in-first-out order, and use these examples to explain the concept of a stack.

## Programming Challenges

### 1. Static Stack Template

In this chapter you studied IntStack, a class that implements a static stack of integers. Write a template that will create a static stack of any data type. Demonstrate the class with a driver program.

### 2. Dynamic Stack Template

In this chapter you studied DynIntStack, a class that implements a dynamic stack of integers. Write a template that will create a dynamic stack of any data type. Demonstrate the class with a driver program.

### 3. Static Queue Template

In this chapter you studied IntQueue, a class that implements a static queue of integers. Write a template that will create a static queue of any data type. Demonstrate the class with a driver program.

### 4. Dynamic Queue Template

In this chapter you studied DynIntQueue, a class that implements a dynamic queue of integers. Write a template that will create a dynamic queue of any data type. Demonstrate the class with a driver program.

### 5. Error Testing

The DynIntStack and DynIntQueue classes shown in this chapter are abstract data types using a dynamic stack and dynamic queue, respectively. The classes do not currently test for memory allocation errors. Modify the classes so they determine if new nodes cannot be created, and handle the error condition in an appropriate way. (You will need to catch the predefined exception bad_alloc.)

NOTE: If you have already done Programming Challenges 2 and 4, modify the templates you created.

### 6. Dynamic String Queue

Design a class that stores strings on a dynamic queue. The strings should not be fixed in length. Demonstrate the class with a driver program.

### 7. Queue Exceptions

Modify the static queue class used in Program 18-5 as follows.

- 1. Make the isFull member private.
- 2. Define a queue overflow exception and modify enqueue so that it throws this exception when the queue runs out of space.
- 3. Define a queue underflow exception and modify dequeue so that it throws this exception when the queue is empty.
- 4. Rewrite the main program so that it catches overflow exceptions when they occur. The exception handler for queue overflow should print an appropriate error message and then terminate the program.

### 8. Stack Copy Operations

Modify the IntStack class of Section 18.2 by adding a copy constructor and a copy assignment operator. Test your code in a program that creates a stack, pushes some values onto it, and then copies the stack two different ways, one using a copy constructor and one using copy assignment. Your program should include code that demonstrates the correctness of the new operations.

### 9. File Reverser

![](img/b0fd593dc94af7459b788a558d2ae110_1157_0.png)

Write a program that opens a text file and reads its contents into a stack of characters. The program should then pop the characters from the stack and save them in a second text file. The order of the characters saved in the second file should be the reverse of their order in the first file.

### 10. Balanced Parentheses

A string of characters has balanced parentheses if each right parenthesis occurring in the string is matched with a preceding left parenthesis in the same way each right brace in a C++ program is matched with a preceding left brace. Write a program that uses a stack to determine whether a string entered at the keyboard has balanced parentheses.

### 11. Balanced Multiple Delimiters

A string may use more than one type of delimiter to bracket information into “blocks.” For example, a string may use braces { }, parentheses ( ), and brackets [ ] as delimiters. A string is properly delimited if each right delimiter is matched with a preceding left delimiter of the same type in such a way that either the resulting blocks of information are disjoint or one of them is completely nested within the other. Write a program that uses a single stack to check whether a string containing braces, parentheses, and brackets is properly delimited.

### 12. Stack-based Binary Search

Imitate the technique of Section 18.7 and use a stack to remove recursion from the binary search algorithm.

### 13. Stack-based Fibonacci Function

Use a stack to remove recursion from the implementation of the Fibonacci function discussed in Section 14.4.

### 14. Stack-based Evaluation of Postfix Expressions

Write a program that reads postfix expressions and prints their values. Each input expression should be entered on its own line, and the program should terminate when the user enters a blank line. Assume that there are only binary operators and that the expressions contain no variables. Your program should use a stack. Here are sample input-output pairs:

```
78                      78
78 6 +                  84
78 6 + 9 2 - /          12
```

### 15. Stack-based Evaluation of Prefix Expressions

Write a program that reads prefix expressions and prints their values. Each input expression should be entered on its own line, and the program should terminate when the user enters a blank line. Assume that there are only binary operators and that the expressions contain no variables. Your program should use a stack. Here are sample input-output pairs:

```
78                      78
+ 78 6                  84
/ + 78 6 - 9 2          12
```

Hint: Go through the prefix expression from left to right, pushing operators and values onto a stack. Whenever you have two values on the stack with an operator just underneath them, pop the two values, pop the operator, apply the operator to the value, and push the result (which is a value) onto the stack. The tricky part is how to store both operators of type char and values of type int on the same stack. Think about a type such as the following:

```
struct StackElement
{
    bool is_value;
    int value;
    char op;
    StackElement(int number)
    {
        is_value = true;
        value = number;
    }
    StackElement(char ch)
    {
        is_value = false;
        op = ch;
    }
};
```

You might consider using a vector as a stack to make it easier to get at the three elements at the top of the stack.
