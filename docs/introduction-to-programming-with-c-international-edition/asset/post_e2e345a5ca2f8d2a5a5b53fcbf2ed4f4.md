
For example, 5 / 4 is 1 (not 1.25) and 10 / 4 is 2 (not 2.5). To get an accurate result with the fractional part, one of the values involved in the division must be a number with a decimal point. For example, 5.0 / 4 is 1.25 and 10 / 4.0 is 2.5.

- 1.12 (Average sales in kilograms) Assume a vendor sells 5533 grams of grocery in 2 hours, 9 minutes and 30 seconds. Write a program that displays the average sale in kilograms per hour (Note that 1 kilogram is 1000 grams).

## ELEMENTARY PROGRAMMING

### Objectives

- To write C++ programs that perform simple computations (§2.2).
- To read input from the keyboard (§2.3).
- To use identifiers to name elements such as variables and functions (§2.4).
- To use variables to store data (§2.5).
- To program using assignment statements and assignment expressions (§2.6).
- To name constants using the const keyword (§2.7).
- To declare variables using numeric data types (§2.8.1).
- To write integer literals, floating-point literals, and literals in scientific notation (§2.8.2).
- To perform operations using operators +, -, *, /, and % (§2.8.3).
- To perform exponent operations using the pow(a, b) function (§2.8.4).
- To write and evaluate expressions (§2.9).
- To obtain the current system time using time(0) (§2.10).
- To use augmented assignment operators (+=, -=, *=, /=, %=) (§2.11).
- To distinguish between postincrement and preincrement and between postdecrement and predecrement (§2.12).
- To convert numbers to a different type using casting (§2.13).
- To describe the software development process and apply it to develop the loan payment program (§2.14).
- To write a program that converts a large amount of money into smaller units (§2.15).
- To avoid common errors in elementary programming (§2.16).

![](img/a3e51f581794c1a71fc8822a36605679_53_0.png)

## 2.1 Introduction

This chapter focuses on learning elementary programming techniques to solve problems.

In Chapter 1, you learned how to create, compile, and run basic programs. Now you will learn how to solve problems by writing programs. Through these problems, you will learn elementary programming using primitive data types, variables, constants, operators, expressions, and input and output.

Suppose, for example, that you want to apply for a student loan. Given the loan amount, loan term, and annual interest rate, how do you write a program to compute your monthly payment and total payment? This chapter shows you how to write such programs. Along the way, you will learn the basic steps involved when analyzing a problem, designing a solution, and implementing the solution by creating a program.

## 2.2 Writing a Simple Program

Writing a program involves designing a strategy for solving a problem and then using a programming language to implement that strategy.

First, let's consider the simple problem of computing the area of a circle. How do we write a program for solving this?

Writing a program involves designing algorithms and translating them into programming instructions, or code. An algorithm describes how a problem is solved by listing the actions that must be taken and the order of their execution. Algorithms can help the programmer plan a program before writing it in a programming language. Algorithms can be described in natural languages or in pseudocode (natural language mixed with some programming code). The algorithm for calculating the area of a circle can be described as follows:

- Read in the circle's radius.
- Compute the area using the following formula: area = radius x radius x π
- Display the result.

> **Tip**
> It's good practice to outline your program (or its underlying problem) in the form of an algorithm before you begin coding.

When you code—that is, when you write a program—you translate an algorithm into a program. You already know that every C++ program begins its execution from the main function. Here, the outline of the main function would look like this:

```
int main()
{
    // Step 1: Read in radius

    // Step 2: Compute area

    // Step 3: Display the area
}
```

The program needs to read the radius entered by the user from the keyboard. This raises two important issues:

- Reading the radius
- Storing the radius in the program

Let's address the second issue first. In order to store the radius, the program needs to declare a symbol called a variable. A variable represents a value stored in the computer's memory. Rather than using x and y as variable names, choose descriptive names: in this case, radius for radius, and area for area. To let the compiler know what radius and area are, specify their data types. That is the kind of the data stored in a variable, whether integer, floating-point number, or something else. This is known as declaring variables. C++ provides simple data types for representing integers, floating-point numbers (i.e., numbers with a decimal point), characters, and Boolean types. These types are known as primitive data types or fundamental types.

Declare radius and area as double-precision floating-point numbers. The program can be expanded as follows:

```
int main()
{
    double radius;
    double area;

    // Step 1: Read in radius

    // Step 2: Compute area

    // Step 3: Display the area
}
```

The program declares radius and area as variables. The reserved word double indicates that radius and area are double-precision floating-point values stored in the computer.

The first step is to prompt the user to designate the circle's radius. You will learn how to prompt the user for information shortly. For now, to learn how variables work, you can assign a fixed value to radius in the program. As you write the code, later, you will modify the program to prompt the user for this value.

The second step is to compute area by assigning the result of the expression radius * radius * 3.14159 to area.

In the final step, the program will display the value of area on the console by using cout << area.

The complete program is shown in Listing 2.1.

### LISTING 2.1 ComputeArea.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6     double radius;
7     double area;
8
9     // Step 1: Read in radius
10    radius = 20;
11
12    // Step 2: Compute area
13    area = radius * radius * 3.14159;
14
15    // Step 3: Display the area
16    cout << "The area is " << area << endl;
17
18    return 0;
19 }
```

```
The area is 1256.64
```

Variables such as radius and area correspond to memory locations. Every variable has a name, a type, a size, and a value. Line 6 declares that radius can store a double value. The value is not defined until you assign a value. Line 10 assigns 20 into radius. Similarly, line 7 declares variable area and line 13 assigns a value into area. If you comment out line 10, the program will compile and run, but the result is unpredictable, because radius is not assigned a proper value. In Visual C++, referencing an uninitialized variable would cause a runtime error. The table below shows the value in the memory for area and radius when the program is executed. Each row in the table shows the new values of variables after the statement in the corresponding line in the program is executed. This method of reviewing how a program works is called tracing a program. Tracing programs can help you understand how programs work and find program errors.

| Line# | radius | area |
|---|---|---|
| 6 | undefined value | |
| 7 | | undefined value |
| 10 | 20 | |
| 13 | | 1256.64 |

Line 16 sends a string “The area is ” to the console. It also sends the value in variable area to the console. Note that quotation marks are not placed around area. If they were, the string “area” would be sent to the console.

### 2.1 Show the output of the following code:

```
double area = 5.2;
cout << "area";
cout << area;
```

## 2.3 Reading Input from the Keyboard

Reading input from the keyboard enables the program to accept input from the user.

In Listing 2.1, the radius is fixed in the source code. To use a different radius, you have to modify the source code and recompile it. Obviously, this is not convenient. You can use the cin object to read input from the keyboard, as shown in Listing 2.2.

### LISTING 2.2 ComputeAreaWithConsoleInput.cpp

```
#include <iostream>
using namespace std;
int main()
{
    // Step 1: Read in radius
    double radius;
    cout << "Enter a radius: ";
```
