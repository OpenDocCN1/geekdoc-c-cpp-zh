

6. A program is a set of _______.
7. Since computers can’t be programmed in natural human language, algorithms must be written in a(n) _______ language.
8. _______ is the only language computers really process.
9. _______ languages are close to the level of humans in terms of readability.
10. _______ languages are close to the level of the computer.
11. A program’s ability to run on several different types of computer systems is called _______.
12. Words that have special meaning in a programming language are called _______ words.
13. Words or names defined by the programmer are called _______.
14. _______ are characters or symbols that perform operations on one or more operands.
15. _______ characters or symbols mark the beginning or ending of programming statements, or separate items in a list.
16. The rules that must be followed when constructing a program are called _______.
17. A(n) _______ is a named storage location.
18. A variable must be _______ before it can be used in a program.
19. The three primary activities of a program are _______, _______, and _______.
20. _______ is information a program gathers from the outside world.
21. _______ is information a program sends to the outside world.
22. A(n) _______ is a diagram that graphically illustrates the structure of a program.
23. Both main memory and secondary storage are types of memory. Describe the difference between the two.
24. What is the difference between system software and application software?
25. What is the difference between a syntax error and a logical error?

## Algorithm Workbench

### 26. Available Credit

Design a hierarchy chart for a program that calculates a customer’s available credit. The program should carry out the following steps:

- Display the message “Enter the customer’s maximum credit.”
- Wait for the user to enter the customer’s maximum credit.
- Display the message “Enter the amount of credit used by the customer.”
- Wait for the user to enter the customer’s credit used.
- Subtract the used credit from the maximum credit to get the customer’s available credit.
- Display a message that shows the customer’s available credit.

### 27. Account Balance

Write high-level and detailed pseudocode for a program that calculates the current balance in a bank account. The program must ask the user for

- The starting balance
- The total dollar amount of deposits made
- The total dollar amount of withdrawals made

Once the program calculates the current balance, display it on the screen.

Designing the Account Balance Program

### 28. Sales Tax

Write high-level and detailed pseudocode for a program that calculates the total of a retail sale. The program should ask the user for

- The retail price of the item being purchased
- The sales tax rate

Once these items have been entered, the program should calculate and display the sales tax for the purchase and the total of the sale.

### Predict the Output

Questions 29–32 are programs expressed as English statements. What would each display on the screen if they were actual programs?

29. The variable sum starts with the value 0.
Add 10 to sum.
Add 15 to sum.
Add 20 to sum.
Display the value of sum on the screen.

Predicting the Output of Problem 30

30. The variable x starts with the value 0.
The variable y starts with the value 5.
Add 1 to x.
Add 1 to y.
Add x and y, and store the result in y.
Display the value in y on the screen.

31. The variable j starts with the value 10.
The variable k starts with the value 2.
The variable m starts with the value 4.
Store the value of j times k in j.
Store the value of k times m in m.
Add j and m, and store the result in k.
Display the value in k on the screen.

32. The variable a starts with the value 1.
The variable b starts with the value 10.
The variable c starts with the value 100.
The variable x starts with the value 0.
Store the value of c times 3 in x.
Add the value of b times 6 to the value already in x.
Add the value of a times 5 to the value already in x.
Display the value in x on the screen.

### Find the Error

33. The following pseudocode algorithm has an error. It is supposed to use values input for a rectangular room’s length and width to calculate and display its area. Find the error.

```
area = width × length.
Display "What is the room’s width?".
Input width.
Display "What is the room’s length?".
Input length.
Display area.
```

### Soft Skills

Before a programmer can design a program he or she must have some basic knowledge about the domain, or area, the program will deal with and must understand exactly what it is that the client wants the program to do. Otherwise the final program may not work correctly or may not meet the client’s needs.

34. Suppose one of your friends, who paints the insides of houses, has asked you to develop a program that determines and displays how much paint is needed to paint a room if the length and width of the room are input. What information are you lacking that you need to write this program? Write at least three questions that you would need to ask your friend before starting the project.

### Programming Challenges

![](img/b0fd593dc94af7459b788a558d2ae110_60_0.png)

### 1. Candy Bar Sales

Using Program 1-1 as an example, write a program that calculates how much a student organization earns during its fund-raising candy sale. The program should prompt the user to enter the number of candy bars sold and the amount the organization earns for each bar sold. It should then calculate and display the total amount earned.

### 2. Baseball Costs

Using Program 1-1 as an example, write a program that calculates how much a Little League baseball team spent last year to purchase new baseballs. The program should prompt the user to enter the number of baseballs purchased and the cost of each baseball. It should then calculate and display the total amount spent to purchase the baseballs.

### 3. Flower Garden

Write a program that calculates how much a garden center spent to make a flower garden display. The program should prompt the user to enter the cost of the soil, the flower seeds, and the fence. It should then calculate and display the total amount spent.

## Introduction to C++

| 2.1 The Parts of a C++ Program | 2.10 The C++ string Class |
| 2.2 The cout Object | 2.11 The bool Data Type |
| 2.3 The #include Directive | 2.12 Determining the Size of a Data Type |
| 2.4 Variables and the Assignment Statement | 2.13 More on Variable Assignments and Initialization |
| 2.5 Literals | 2.14 Scope |
| 2.6 Identifiers | 2.15 Arithmetic Operators |
| 2.7 Integer Data Types | 2.16 Comments |
| 2.8 Floating-Point Data Types | 2.17 Programming Style |
| 2.9 The char Data Type | 2.18 Tying It All Together: Smile! |

### The Parts of a C++ Program

**CONCEPT:** C++ programs have parts and components that serve specific purposes.

Every C++ program has an anatomy. Unlike human anatomy, the parts of C++ programs are not always in the same place. Nevertheless, the parts are there, and your first step in learning C++ is to learn what they are. We will begin by looking at Program 2-1.

```cpp
1 // A simple C++ program
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7     cout << "Programming is great fun!";
8     return 0;
9 }
```

**Program Output**
Programming is great fun!

Let's examine the program line by line. Here's the first line:

```
// A simple C++ program
```

The // marks the beginning of a comment. The compiler ignores everything from the double-slash to the end of the line. That means you can type anything you want on that line, and the compiler will never complain! Although comments are not required, they are very important to programmers. Most programs are much more complicated than the example in Program 2-1, and comments help explain what's going on.

Line 2 looks like this:

```
#include <iostream>
```

When a line begins with a # it indicates it is a preprocessor directive. The preprocessor reads your program before it is compiled and only executes those lines beginning with a # symbol. Think of the preprocessor as a program that “sets up” your source code for the compiler.

The #include directive causes the preprocessor to include the contents of another file in the program. The word inside the brackets, iostream, is the name of the file that is to be included. The iostream file contains code that allows a C++ program to display output on the screen and read input from the keyboard. Because the cout statement (on line 7) prints output to the computer screen, we need to include this file. Its contents will be placed in the program at the point the #include statement appears. The iostream file is called a header file, so it should be included at the head, or top, of the program.

Line 3 reads

```
using namespace std;
```

Programs usually contain various types of items with unique names. In this chapter you will learn to create variables. In Chapter 6 you will learn to create functions. In Chapter 7 you will learn to create objects. Variables, functions, and objects are examples of program entities that must have names. C++ uses namespaces to organize the names of program entities. The statement using namespace std; declares that the program will be accessing entities whose names are part of the namespace called std. (Yes, even namespaces have names.) The program needs access to the std namespace because every name created by the iostream file is part of that namespace. In order for a program to use the entities in iostream, it must have access to the std namespace.

NOTE: More information on namespaces can be found in Appendix J on this book’s companion website at pearsonhighered.com/gaddis.

