
- 12. The basic logic to adding a second object to a linked list that already contains a first object includes which of the following steps?
- a. Allocate memory for the new second object.
- b. Set the new second object's link to point to the first object.
- c. Set the first object's link to null.
- d. all of the above

- 13. In which of the following linked lists does each node have one reference that points to the next node, and the last node's reference points to the first node?
- a. noncircular, singly linked list   c. noncircular, doubly linked list
- b. circular, singly linked list      d. circular, doubly linked list

- 14. Which of the following is a specialized form of linked list in which nodes are added or removed only from the top?
- a. pile          c. stack
- b. heap          d. queue

- 15. A ______ is a FIFO structure.
- a. stack         c. both of the above
- b. queue         d. none of the above

- 16. The queue-related term that is closest in meaning to push is ______.
- a. peek          c. dequeue
- b. pop           d. enqueue

- 17. The queue-related term that is closest in meaning to pop is ______.
- a. peek          c. dequeue
- b. push          d. enqueue

- 18. A tree in which each node has just two children is a ______.
- a. branched tree   c. queue
- b. binary tree     d. stack

- 19. In a tree structure, a node with no branches extending from it is a ______.
- a. leaf          c. root
- b. nodeette      d. folio

- 20. Which of the following is a major advantage to using a tree structure, but not an advantage to using a linked list?
- a. You can store references in a tree.
- b. You can mix the data types stored in a tree.
- c. Searching a tree for a specified object is very fast.
- d. Tree memory is dynamically allocated.

## EXERCISES

1. Employees are frequently hired and fired on a LIFO basis; in other words, the employee hired last is the first one to be dismissed when layoffs are required. Create an Employee class that contains data for a last name and pay rate, and include a ToString() method to return a string that contains employee data. Write an application that contains a Stack in which to store employee objects. Prompt the user to enter employee data in chronological order by hire date; any number of employees can be entered until the user types a sentinel value. Then ask the user how many employees need to be dismissed. If the user enters a number that is greater than the number of employees in the list, display an error message. Otherwise, display the data for employees who must be dismissed. Save the application as HireAndFire.cs.

2. a. Open the AddStudentsToLinkedList program stored on your Student Disk and displayed in Figure 19-8 in this chapter. Modify the program so that when a user enters an ID number for a new student that is lower than any existing ID number, the new Student is still inserted into the correct position in the list and the program continues to function as expected. Save the file as AddStudentsToLinkedList2.cs.
b. Modify the AddStudentsToLinkedList2 program created in Exercise 2a so that no duplicate Student ID numbers are allowed. Save the file as AddStudentsToLinkedList3.cs.

3. You can access your computer’s current system time using the DateTime class and the Now property. For example, the following statement stores the current system time in a variable named time:
DateTime time = DateTime.Now;
You can subtract DateTime objects to find their difference, and you can use the TotalMilliseconds property of the resulting DateTime object to convert the time difference to milliseconds.
Create a program that includes an array of 20 integers. Load the integers into a stack. Display the integers from the array in reverse order and display the integers as they are popped from the stack. Calculate and display the difference in the amount of time needed for those operations. Save the application as ArrayVsStackTime.cs. Execute the program several times and notice the values that are displayed.

4. Create a simulation for a grocery store. Assume that the store has two checkout queues, that any number of customers from none to seven might be ready to check out while one customer is being served, and that it takes two minutes to check a customer out. Assume that each customer will always choose the shortest queue available. Display a record of customer activity in each queue for a 30-minute period. Display a message any time the clerks for both queues are idle. At the end of the program, display the average customer wait time. Save the file as CheckOutLine.cs.

5. Write a program that accepts a string from a user and determines whether it is a palindrome. A palindrome is a string that reads the same forward or backward. For example, the words “did,” “eye,” and “racecar” are palindromes. To determine whether a string is a palindrome, insert all the characters from the first half of the string into a stack (ignoring the middle character in strings with an odd number of letters), and all the characters from the second half into a queue (again, ignoring a middle character if there is one). If each character removed from the stack matches each character removed from the queue in order, the result is a palindrome. Save the file as PalindromeTester.cs.

## DEBUGGING EXERCISES

Each of the following files in the Chapter.19 folder on your Student Disk has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file using the same filename preceded with Fixed. For example, save DebugNineteen1.cs as FixedDebugNineteen1.cs.

- a. DebugNineteen1.cs
- b. DebugNineteen2.cs
- c. DebugNineteen3.cs
- d. DebugNineteen4.cs

## UP FOR DISCUSSION

- 1. An exercise in this chapter mentioned that employees are frequently hired and laid off on a LIFO basis. Describe some other everyday situations in which LIFO is used.
- 2. Describe some everyday situations in which tree structures are used.

## 20

## GENERICS

In this chapter you will:

- Understand the usefulness of generics
- Create generic methods
- Understand the compiler's role in creating generic methods
- Use multiple type parameters
- Overload generic methods
- Understand the need for type constraints and how to use them
- Create generic classes
- Use built-in generic classes

Object-oriented programming provides many benefits compared to traditional procedural programming. You have already used concepts such as inheritance and polymorphism that make a programmer's task easier. In this chapter, you will learn how to create generics. Understanding generics will make some future programming tasks easier because you will learn some techniques that promote code reusability. Generics allow you to define type-safe data structures without being committed to use specific data types with them.

## UNDERSTANDING THE USEFULNESS OF GENERICS

You learned to use variables when you first learned about C#. The concepts involved in the use of variables are basic to all programming languages, and the use of variable names makes programming manageable. If a program should process 1000 employee records, you don't need 1000 different variable names to hold the salaries. When you can label a computer memory location with a variable name such as employeeSalary, the variable can contain any number of unique values, one at a time, during each execution of the program that declares it.

Similarly, creating methods within programs is a helpful feature because methods can hold a single set of instructions that can operate on any values passed to them (as long as the values are of the correct type). A method that has the header void compute(int aNum) can receive any integer value, whether it is an unnamed constant (such as 15 or -2), a value stored in another integer variable, or a value in a named constant in the calling method. You can call the compute() method dozens of times from various locations in a program, and it can receive dozens of different integer values. Each integer value, however, will have the identifier aNum within the compute() method.

In your C# programs, you have created many methods with a variety of types in their parameter lists. Not only have you used scalar types such as int, double, and char in method parameter lists, you have also passed programmer-created class objects, such as Students or InventoryItems. In each case, the C# compiler determined the method's parameter types when the method was compiled. In your programs to this point, once a method was created, its parameter types remained fixed.

In Chapter 19, you learned about some data structures that manipulate object references. For example, Stacks and Queues hold object references, allowing any data type to be stored. This can be an advantage because once you learn to use Stack and Queue structures, you can use them to hold ints, doubles, strings, Students, InventoryItems, or any other data type. If the creators of C# had not made Stacks and Queues to hold objects, they could have made many specific structures with names such as IntegerStack, DoubleStack, and so on, and you would have had to write your own code to manipulate DoubleStacks or InventoryItemStacks.

There are some inconveniences to using structures that hold objects. For example, when a Student or InventoryItem object is removed from a Stack or a Queue, you usually
