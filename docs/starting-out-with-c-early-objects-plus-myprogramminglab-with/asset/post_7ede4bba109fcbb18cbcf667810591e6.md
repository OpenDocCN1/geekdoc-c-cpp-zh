
## Find the Error

33. The following pseudocode algorithm has an error. It is supposed to use values input for a rectangular room's length and width to calculate and display its area. Find the error.

```
area = width x length
Display "What is the room's width?"
Input width
Display "What is the room's length?"
Input length
Display area
```

## Soft Skills

Before a programmer can design a program he or she must have some basic knowledge about the domain, or area, the program will deal with and must understand exactly what it is that the client wants the program to do. Otherwise the final program may not work correctly or may not meet the client's needs.

34. Suppose one of your friends, who paints the insides of houses, has asked you to develop a program that determines and displays how much paint is needed to paint a room if the length and width of the room is input. What information are you lacking that you need to write this program? Write at least three questions that you would need to ask your friend before starting the project.

## Programming Challenges

### 1. Candy Bar Sales

![](img/9245f44394d422ccff065269d9e9978e_52_0.png)

Using Program 1-1 as an example, write a program that calculates how much a student organization earns during its fund raising candy sale. The program should prompt the user to enter the number of candy bars sold and the amount the organization earns for each bar sold. It should then calculate and display the total amount earned.

### 2. Baseball Costs

Using Program 1-1 as an example, write a program that calculates how much a little league baseball team spent last year to purchase new baseballs. The program should prompt the user to enter the number of baseballs purchased and the cost of each baseball. It should then calculate and display the total amount spent to purchase the baseballs.

| 2.1 The Parts of a C++ Program | 2.10 The C++ string Class |
| 2.2 The cout Object | 2.11 The bool Data Type |
| 2.3 The #include Directive | 2.12 Determining the Size of a Data Type |
| 2.4 Standard and Prestandard C++ | 2.13 More on Variable Assignments and Initialization |
| 2.5 Variables, Literals, and the Assignment Statement | 2.14 Scope |
| 2.6 Identifiers | 2.15 Arithmetic Operators |
| 2.7 Integer Data Types | 2.16 Comments |
| 2.8 Floating-Point Data Types | 2.17 Programming Style |
| 2.9 The char Data Type | 2.18 Trying It All Together: Smile! |

## 2.1 The Parts of a C++ Program

**CONCEPT:** C++ programs have parts and components that serve specific purposes.

Every C++ program has an anatomy. Unlike human anatomy, the parts of C++ programs are not always in the same place. Nevertheless, the parts are there and your first step in learning C++ is to learn what they are. We will begin by looking at Program 2-1.

```
Program 2-1

1 // A simple C++ program
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7    cout << "Programming is great fun!";
8    return 0;
9 }
```

### Program Output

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

Programs usually contain various types of items with unique names. In this chapter you will learn to create variables. In Chapter 6 you will learn to create functions. In Chapter 7 you will learn to create objects. Variables, functions, and objects are examples of program entities that must have names. C++ uses namespaces to organize the names of program entities. The statement using namespace std; declares that the program will be accessing entities whose names are part of the namespace called std. (Yes, even namespaces have names.) The program needs access to the std namespace because every name created by the iostream file is part of that namespace. In order for a program to use the entities in iostream, it must have access to the std namespace. More information on namespaces can be found in Appendix J, which is available on the book's companion Web site.

Line 5 reads

```
int main()
```

This marks the beginning of a function. A _function_ can be thought of as a group of one or more programming statements that has a name. The name of this function is main, and the set of parentheses that follows the name indicates that it is a function. The word int stands for "integer." It indicates that the function sends an integer value back to the operating system when it is finished executing.

Although most C++ programs have more than one function, every C++ program must have a function called main. It is the starting point of the program. If you're ever reading someone else's program and want to find where it starts, just look for the function called main.

> NOTE: C++ is a case-sensitive language. That means it regards uppercase letters as being entirely different characters than their lowercase counterparts. In C++, the name of the function main must be written in all lowercase letters. C++ doesn't see "main" as "Main" or "MAIN."

Line 6 contains a single, solitary character:

```
{
```

This is called a left-brace, or an opening brace, and it is associated with the beginning of the function main. All the statements that make up a function are enclosed in a set of braces. If you look at the third line down from the opening brace you'll see the closing brace. Everything between the two braces is the contents of the function main.

> WARNING! Make sure you have a closing brace for every opening brace in your program.

After the opening brace you see the following statement in line 7:

```
cout << "Programming is great fun!";
```

This line displays a message on the screen. You will read more about cout and the << operator later in this chapter. The message "Programming is great fun!" is printed without the quotation marks. In programming terms, the group of characters inside the quotation marks is called a _string literal_, a _string constant_, or simply a string.

> NOTE: This is the only line in the program that causes anything to be printed on the screen. The other lines, like #include <iostream> and int main(), are necessary for the framework of your program, but they do not cause any screen output. Remember, a program is a set of instructions for the computer. If something is to be displayed on the screen, you must use a programming statement for that purpose.

Notice that line 7 ends with a semicolon. Just as a period marks the end of a sentence, a semicolon is required to mark the end of a complete statement in C++. But many C++ lines, such as comments, preprocessor directives, and the beginning of functions, are not complete statements. These do not end with semicolons. Here are some examples of when to use, and not use, semicolons.

```
// Statement examples             // This is a comment
#include <iostream>            // This is a preprocessor directive
int main()                      // This begins a function
{ cout << "Hello";              // This is a complete statement
```

As you spend more time working with C++ you will get a feel for where you should and should not use semicolons. For now don't worry about it. Just concentrate on learning the parts of a program.

Line 8 reads

```
return 0;
```

This sends the integer value 0 back to the operating system when the program finishes running. The value 0 usually indicates that a program executed successfully.

The last line of the program, line 9, contains the closing brace:

```
}
```

This brace marks the end of the main function. Because main is the only function in this program, it also marks the end of the program.

In the sample program you encountered several sets of special characters. Table 2-1 provides a short summary of how they were used.

### Table 2-1 Special Characters

| Character | Name | Description |
|---|---|---|
| // | Double slash | Marks the beginning of a comment. |
| # | Pound sign | Marks the beginning of a preprocessor directive. |
| < > | Opening and closing brackets | Encloses a filename when used with the #include directive. |
| ( ) | Opening and closing parentheses | Used in naming a function, as in int main(). |
| { } | Opening and closing braces | Encloses a group of statements, such as the contents of a function. |
| " " | Opening and closing quotation marks | Encloses a string of characters, such as a message that is to be printed on the screen. |
| ; | Semicolon | Marks the end of a complete programming statement. |
