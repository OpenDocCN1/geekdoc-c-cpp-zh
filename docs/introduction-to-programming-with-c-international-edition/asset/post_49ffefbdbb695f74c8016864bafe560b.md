
- The constant accessor functions and mutator functions for all data fields.
- The constant function getPerimeter() that returns the perimeter of the polygon.
- The constant function getArea() that returns the area of the polygon. The formula for computing the area of a regular polygon is

Area = \frac{n \times s^2}{4 \times \tan(\frac{\pi}{n})}

Draw the UML diagram for the class. Implement the class. Write a test program that creates three RegularPolygon objects, using the no-arg constructor, using RegularPolygon(6, 4), and using RegularPolygon(10, 4, 5.6, 7.8). For each object, display its perimeter and area.

### 10.14 (Display the non-prime numbers)
Write a program that displays all the non-prime numbers less than 100 in decreasing order. Use the StackIntegers class to store the non-prime numbers (e.g., 4, 6, 8...) and retrieve and display them in reverse order.

### 10.15 (Game: hangman)
Write a hangman game that randomly generates a word and prompts the user to guess one letter at a time, as shown in the sample run. Each letter in the word is displayed in an asterisk. When the user makes a correct guess, the actual letter is then displayed. When the user finishes a word, display the number of misses and ask the user whether to continue for another word. Declare an array to store words, as follows:

```
// Use any words you wish
String words[] = {"write", "that", ...};
```

![](img/a3e51f581794c1a71fc8822a36605679_433_0.png)

Do you want to guess for another word? Enter y or n>

### 10.16 (Display the multiples)
Write a program that receives an integer and displays its first ten multiples in decreasing order. For example, if the integer is 5, the first ten multiples are displayed as 50, 45, 40, 35, 30, 25, 20, 15, 10, 5. Use the StackIntegers class to store the multiples (e.g., 5, 10, ..., 50) and retrieve and display the multiples in reverse order.

### 10.17 (The Location class)
Design a class named Location for locating a maximal value and its location in a two-dimensional array. The class contains public data fields row, column, and maxValue that store the maximal value and its indices in a two-dimensional array with row and column as int type and maxValue as double type.

Write the following function that returns the location of the largest element in a two-dimensional array. Assume that the column size is fixed.

```
const int ROW_SIZE = 3;
const int COLUMN_SIZE = 4;
Location locateLargest(const double a[][COLUMN_SIZE]);
```

The return value is an instance of Location. Write a test program that prompts the user to enter a two-dimensional array and displays the location of the largest element in the array. Here is a sample run:

```
Enter a 3-by-4 two-dimensional array:
23.5 35 2 10 <Enter>
4.5 3 45 3.5 <Enter>
35 44 5.5 9.6 <Enter>
The location of the largest element is 45 at (1, 2)
```

## POINTERS AND DYNAMIC MEMORY MANAGEMENT

### Objectives

- To describe what a pointer is (§11.1).
- To learn how to declare a pointer and assign a memory address to it (§11.2).
- To access values via pointers (§11.2).
- To define synonymous types using the typedef keyword (§11.3).
- To declare constant pointers and constant data (§11.4).
- To explore the relationship between arrays and pointers and access array elements using pointers (§11.5).
- To pass pointer arguments to a function (§11.6).
- To learn how to return a pointer from a function (§11.7).
- To use array functions with pointers (§11.8).
- To use the new operator to create dynamic arrays (§11.9).
- To create objects dynamically and access objects via pointers (§11.10).
- To reference the calling object using the this pointer (§11.11).
- To implement the destructor for performing customized operations (§11.12).
- To design a class for students registering courses (§11.13).
- To create an object using the copy constructor that copies data from another object of the same type (§11.14).
- To customize the copy constructor for performing a deep copy (§11.15).

![](img/a3e51f581794c1a71fc8822a36605679_435_0.png)

### 11.1 Introduction

Pointer variables are also known as pointers. You can use a pointer to reference the address of an array, an object, or any variable.

Pointer is one of the most powerful features in C++. It is the heart and soul of the C++ programming language. Many of the C++ language features and libraries are built using pointers. To see why pointers are needed, let us consider writing a program that processes an unspecified number of integers. You would use an array to store the integers. But how do you create the array if you don't know its size? The size may change as you add or remove integers. To deal with this, your program needs the ability to allocate and release the memory for the integers on the fly at runtime. This can be accomplished using pointers.

### 11.2 Pointer Basics

A pointer variable holds the memory address. Through the pointer, you can use the dereference operator * to access the actual value at a specific memory location.

Pointer variables, simply called pointers, are declared to hold memory addresses as their values. Normally, a variable contains a data value—e.g., an integer, a floating-point value, and a character. However, a pointer contains the memory address of a variable that in turn contains a data value. As shown in Figure 11.11, pointer pCount contains the memory address for variable count. Each byte of memory has a unique address. A variable's address is the address of the first byte allocated to that variable. Suppose three variables count, status, and letter are declared as follows:

```
int count = 5;
short status = 2;
char letter = 'A';
string s("ABC");
```

As shown in Figure 11.11, variable count is declared as an int type which contains four bytes, variable status is declared as a short type which contains two bytes, and variable letter is declared as a char type which contains one byte. Note that the ASCII code for 'A' is hex 55. Variable s is declared as a string type whose memory size may change, depending on the number of the characters in the string, but the memory address for the string is fixed, once string is declared.

Like any other variables, pointers must be declared before they can be used. To declare a pointer, use the following syntax:

```
dataType* pVarName;
```

Each variable being declared as a pointer must be preceded by an asterisk (*). For example, the following statements declare pointers named pCount, pStatus, and pLetter, which can point to an int variable, a short variable, a char variable, and a string, respectively.

```
int* pCount;
short* pStatus;
char* pLetter;
string* pString;
```

You can now assign the address of a variable to a pointer. For example, the following code assigns the address of variable count to pCount:

```
pCount = &count;
```

The ampersand (&) symbol is called the address operator when placed in front of a variable. It is a unary operator that returns the variable's address. So, you may pronounce &count as the address of count.

```
int count = 5;
short status = 2;
char letter = 'A';
string s = "ABC";
int* pCount = &count;
short* pStatus = &status;
char* pLetter = &letter;
string* pString = &s;
pCount = &count;
// address operator
// &count means the address of count
*: dereferencing operator
*pCount means the value pointed by pCount is assigned to v.
```

![](img/a3e51f581794c1a71fc8822a36605679_437_0.png)

FIGURE 11.1 pCount contains the memory address of variable count.

Listing 11.1 gives a complete example that demonstrates the use of pointers.

### LISTING 11.1 TestPointer.cpp

```
1 #include <iostream>
2 #include <string>
3
4 int main()
5 {
6   int count = 5;          // declare variable
7   int* pCount = &count;   // declare pointer
```

- accessing count
- accessing &count
- accessing pCount
- accessing *pCount

```
8     cout << "The value of count is " << count << endl;
9     cout << "The address of count is " << &count << endl;
10    cout << "The address of count is " << pCount << endl;
11    cout << "The value of count is " << *pCount << endl;
12
13    return 0;
14
15  }
```

```
The value of count is 5
The address of count is 0013FF60
The address of count is 0013FF60
The value of count is 5
```

Line 6 declares a variable named count with an initial value 5. Line 7 declares a pointer variable named pCount and initialized with the address of variable count. Figure 11.1 shows the relationship between count and pCount.

A pointer can be initialized when it is declared or by using an assignment statement. However, if you assign an address to a pointer, the syntax is

```
pCount = &count; // Correct
```

rather than

```
*pCount = &count; // Wrong
```

Line 10 displays the address of count using &count. Line 11 displays the value stored in pCount, which is same as &count. The value stored in count is retrieved directly from count in line 9 and indirectly through a pointer variable using *pCount in line 12.

- indirect referencing

Referencing a value through a pointer variable is often called indirection. The syntax for referencing a value from a pointer is

```
*pointer
```

For example, you can increase count using

```
count++; // Direct reference
```

or

```
(*pCount)++; // Indirect reference
```

- indirection operator
- dereference operator
- dereferenced

The asterisk (*) used in the preceding statement is known as the indirection operator or dereference operator (dereference means indirect reference). When a pointer is dereferenced, the value at the address stored in the pointer is retrieved. You may pronounce *pCount as the value indirectly pointed by pCount, or simply pointed by pCount.

The following points on pointers are worth noting:

- * in three forms

- The asterisk (*) can be used in three different ways in C++:
  - As a multiplication operator, such as

```
double area = radius * radius * 3.14159;
```

  - To declare a pointer variable, such as

```
int* pCount = &count;
```
