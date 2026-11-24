
Use functional decomposition to solve this problem. Be sure to use good coding style and documenting comments. The prompts and error messages that are output should be clear and informative.

- 4. The educational program that you wrote for Problem 3 was a big success. Now the geology professor wants you to write another program to help teach geologic time. In this program, the computer picks a date in geologic time and presents it to the student. The student then guesses which period corresponds to the date. The student is allowed to continue guessing until he or she gets the right answer. Then the program asks the student whether he or she wants to try again, and repeats the process if the answer is “yes.” To solve this problem, you should again use an enumeration type consisting of the names of the periods. In this case, you’ll probably want to make a function that returns the period corresponding to a string containing the name of a period (the program should work with any style of capitalization of the names). You also may want a function that returns the period for a given date.

Use functional design to solve this problem. Be sure to use good coding style and include helpful documenting comments. The prompts and error messages that are output should be clear and informative. You may want to add some interest to the program by keeping track of the number of guesses taken by the user, and offering differing levels of praise and encouragement depending on how well the user is doing.

- 5. Write a C++ program that determines the largest number that your computer can represent its factorial exactly using the `long double` type. A factorial is the product of all numbers from 1 to the given number. For example, 10 factorial (written 10!) is

```
1 x 2 x 3 x 4 x 5 x 6 x 7 x 8 x 9 x 10 = 3,628,800
```

As you can see, the factorial grows to be a large number very quickly. Your program should keep multiplying the prior factorial by the next integer, then subtract 1 and check whether the difference between the factorial and the factorial minus 1 is less than 1—an error tolerance. When the maximum precision of the type is reached, and least significant digits are truncated to allow the most significant digits of the product to be stored, then subtracting 1 should have no effect on the value. Because floating-point representations may not be exact, however, the expression

```
abs((number - 1) - number)
```

may not exactly equal 1. That’s why you need to include a small error tolerance in the comparison.

Use functional decomposition to solve this problem. Code the program using good style and include helpful documenting comments. To keep the user informed of progress, you may wish to output all of the intermediate factorial values. The greatest number and its factorial should be clearly labeled.

## Case Study Follow-Up

- 1. How could you determine whether a hyphen should be counted as an end-of-word symbol or a break in the word due to spacing issues?
- 2. Implement the change outlined in your answer to Exercise 1.
- 3. The endOfWord variable is reset to false every time an alphanumeric character is read. Thus it is set to itself over and over again. Can you think of a scheme that would allow you to set it only once?
- 4. Should error detection be added to program Style? Explain.

## 11 Arrays

- To understand the structure of a one-dimensional array.
- To know how to use a one-dimensional array in solving a problem.
- To understand the structure of arrays of records.
- To know how index values can be made to have semantic content.
- To understand the structure of a two-dimensional array.
- To understand the structure of a multidimensional array.

- To be able to:
- Declare a one-dimensional array, with and without Initialization.
- Perform fundamental operations on one-dimensional arrays.
- Apply subarray processing to a one-dimensional array.
- Declare a two-dimensional array.
- Perform fundamental operations on a two-dimensional array.
- Use arrays as parameters and arguments.
- Declare and process a multidimensional array.

Data structures play an important role in the design process. The choice of data structure directly affects the design because it determines the algorithms used to process the data. In Chapter 10, we saw how the record (struct) gave us the ability to refer to an entire group of components by one name. This approach simplifies the design of many programs.

In many problems, however, a data structure has so many components that it is difficult to process them if each one must have a unique member name. For example, suppose we needed to represent a collection of 100 integer values, such as the male and female population figures for each state in the United States. If we used a struct to hold these values, we would have to invent 100 different member names. Then we would have to write 100 input statements to read the values and 100 output statements to display them—an incredibly tedious task! An array—the third of the structured data types supported by C++—allows us to program operations of this kind with ease.

In this chapter, we examine array data types as provided by the C++ language.

### 11.1 One-Dimensional Arrays

If we want to input 1000 integer values and print them in reverse order, we could write a program of this form:

```
//************************************************
// ReverseNumbers program
//************************************************
#include <iostream>
using namespace std;
int main()
{
int value0;
int value1;
int value2;
...
int value999;
cin >> value0;
cin >> value1;
cin >> value2;
...
cin >> value999;
cout << value999 << endl;
cout << value998 << endl;
cout << value997 << endl;
...
cout << value0 << endl;
return 0;
}
```

This program is more than 3000 lines long, and we have to use 1000 separate variables. Note that all the variables have the same name except for an appended number that distinguishes them. Wouldn’t it be convenient if we could put the number into a counter variable and use for loops to go from 0 through 999, and then from 999 back down to 0? For example, if the counter variable is number, we could replace the 2000 original input/output statements with the following four lines of code (as highlighted below, we enclose number in brackets to set it apart from value):

```
for (number = 0; number < 1000; number++)
    cin >> value[number];
for (number = 999; number >= 0; number--)
    cout << value[number] << endl;
```

This code fragment is correct in C++ if we declare value to be a one-dimensional array, which is a collection of variables—all of the same type—where the first part of each variable name is the same and the last part is an index value enclosed in square brackets. In our example, the value stored in number is called the index.

The declaration of a one-dimensional array is similar to the declaration of a simple variable (a variable of a simple data type), with one exception: You also declare the size of the array—that is, the number of values it can hold. To do so, you indicate within brackets the number of components in the array:

```
int value[1000];
```

This declaration creates an array with 1000 components, all of type int. The first component has index value 0, the second component has index value 1, and the last component has index value 999.

Here is the complete ReverseNumbers program, using array notation. The revised version is certainly much shorter than our first version of the program.

![](img/2f70687b46b1c97cd2f65c31b526af4b_550_0.png)

Here is the input and the output. We changed the array to be just 10 numbers long to keep from having to enter 1000 data values! Note that we show the input and output in two columns to save space.

| Input | Output |
|---|---|
| 1 | 10 |
| 2 | 9 |
| 3 | 8 |
| 4 | 7 |
| 5 | 6 |
| 6 | 5 |
| 7 | 4 |
| 8 | 3 |
| 9 | 2 |
| 10 | 1 |

As a data structure, an array differs from a struct in two fundamental ways:

- An array is a homogeneous data structure (all components are of the same data type), whereas structs are heterogeneous types (their components may be of different types).
- A component of an array is accessed by its position in the structure, whereas a component of a struct is accessed by an identifier (the member name).

Let's now define arrays formally and look at the rules for accessing individual components.

Declaring Arrays

![](img/2f70687b46b1c97cd2f65c31b526af4b_551_0.png)

A one-dimensional array is a structured collection of components (often called array elements) that can be accessed individually by specifying the position of a component with a single index value. (Later in the chapter, we introduce multidimensional arrays, which are arrays that have more than one index value.)

Here is a syntax template describing the simplest form of a one-dimensional array declaration:

ArrayDeclaration

```
DataType ArrayName [ ConstIntExpression ] ;
```

In the syntax template, DataType describes what is stored in each component of the array. Array components may be of almost any type, although for now we will limit our discussion to atomic components.

ConstIntExpression is an integer expression composed only of literal or named constants.

This expression, which specifies the number of components in the array, must have a value greater than 0. If the value is n, the range of index values is 0 through n – 1, not 1 through n. For example, the declarations

```
float angle[4];
int testScore[10];
```
