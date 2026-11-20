
The following programming examples demonstrate the using of function pointer variables:

## Program # 4

| Write a program that invokes or calls a function using a function pointer variable. |
|---|
| #include<iostream> |
| #include<conio.h> |
| using namespace std; |
| void display(void); |
| int main() |
| { |
| void (*p)(); //Declare a function pointer variable p |
| //Assign memory address of the function display() in pointer p |
| p = display; |
| //Call the function display() in two ways |
| (*p)(); // using pointer variable p with asterisk |
| p(); // using pointer variable p without asterisk |
| getch(); |
| return 0; |
| } |
| void display() |
| { |
| cout<<"Welcome\n"; |
| } |

In the above program we declared a function display that does not return any value and does not take any arguments or parameters. A function pointer variable p is declared to store the memory address of the function display and invoke it from the main function. The declaration of the function pointer variable p is similar to the declaration of the function display because the function pointer variable p also does not return any value and does not take any arguments or parameters. The above program prints “Welcome” on the screen two times because we called the function display two times. We called the function display two times by using the two syntaxes of the function pointer variables that are (*p)() and p().

## Program # 5

Write a program that invokes or calls a function using a function pointer variable and passes two integer values to the function and display their sum.

```
#include<iostream>
#include<conio.h>
using namespace std;
void display(int, int);
int main()
{
int a, b;
cout<<"Enter two integer values = ";
cin>>a>>b;
void (*p)(int, int); //Declare a function pointer variable p
//Assign the memory address of function display() in pointer p
p = display;
p(a, b); //Call the function display and pass two integer values
getch();
return 0;
}
void display(int a, int b)
{
cout<<"The sum of two integer values = "<<a+b;
}
```

## Program # 6

Write a program that invokes or calls a function using a function pointer variable and passes two integer values to the function and return their sum back to the main function.

```
#include<iostream>
#include<conio.h>
using namespace std;
int display(int, int);
int main()
{
int a, b, sum;
cout<<"Enter two integer values = ";
cin>>a>>b;
int (*p)(int, int);
p = display;
sum = p(a, b);
cout<<"The sum of two integer values = "<<sum;
getch();
return 0;
}
int display(int a, int b)
{
return a+b;
}
```

A function pointer variable is similar to the delegates in C# programming language but the main difference is that a delegate is a type safe while a function pointer variable is not a type safe.

## Void Pointers

The C++ programming language provides the facility to declare a pointer variable as void type. A void pointer is a pointer variable that can store the memory address of any type of variable with proper type casting. The void pointer variable is also called generic pointer variable. It acts like a container in which we can place the memory address of any type of variable such as the memory address of int, long int, float, double, and the memory address of a char variable etc. The void pointer variable can store the memory address of a single variable at a time. A void pointer variable is declared like a normal pointer variable using a keyword void. The void keyword is used as a data type for the void pointer variable. Following is the general syntax to declare a void pointer:

```
void *Pointer_name;
```

## Arrays

An array is the collection of different values of the same data type stored in the contiguous memory locations and they are arranged in the form of rows and columns like a table. The entire array is represented by a single name and it is declared by a single data type. An array can be declared like an ordinary variable but the main difference is that an ordinary variable only can store a single value at a time while an array contains one or more memory locations that can store one or more values of the same data type at the same time. Each memory location of an array behaves like an ordinary variable that store a single value at a time. When we declare an array as an integer then we can store only integer values in that array similarly, when we declare an array as a float then we can store only float values in that array etc.

Therefore, we can also say that an array is a variable that contains one or more contiguous memory locations to store one or more different values of the same data type under a single name. Each memory location of an array is capable of storing only one value at a time like an ordinary variable. The memory locations of an array depend on its size specified at the time of the declaration. The values in an array are called elements of array. Each memory location of an array has its own memory address and they are distinguished from each other by a subscript or index. An index is an integer number that starts from zero and it differentiates one element of an array from another element. The index number of the first element of an array is 0, the index number of the second element of an array is 1, and the index number of the third element of an array is 2 and so on.

## Why we use Arrays?

When we declare an ordinary variable then it can store only a single value at a time. If we want to store more than one value then we declare a separate variable for each value. Suppose, if we want to add ten integer values then first we have to store these ten values in the memory using variables and then add them with each other. To store these ten values in the memory we can follow the following two approaches:

- 1. We have to declare ten individual variables to store these ten values in the computer memory.
- 2. We have to declare an array of size ten to store these ten values in the computer memory.

We can use both the approaches to store values in the computer memory but the second approach is the best because if we need to add 100, 1000, or more values then it is very difficult to declare 1000 or more individual variables because in a program no two variables can have identical names so, it is very difficult to find out 1000, or more different identifiers or names to declare these variables. The declaration of such amount of variables consumes the time and also increases the program size and the program becomes ambiguous to understand and read.

Therefore, to remove these drawbacks of ordinary variables we declare an array to store more values in a single entity under a single name. An array provides a separate room or a separate memory location for each value. Each memory location of an array has the same memory space and each value or element in an array occupies the same amount of memory space for example, when we declare an integer array of size 10 then 40 bytes memory space is reserved for it because it is the collection of 10 integer memory locations or integer variables and each integer variable occupies 4 bytes memory space in C++ programming language, so 10 * 4 = 40 bytes similarly, if we declare a floating point array of size 10 as a float then 40 bytes memory space is reserved for it because in this case it is the collection of 10 float variables and each float variable occupies 4 bytes memory space, so 10 * 4 = 40 bytes.

When we declare an array then a memory address is assigned to it. The memory address is usually assigned to the starting index of an array and it is called base address of an array. The index number of an array always starts from 0. The element of index 0 is the first element of an array, the element of index 1 is the second element of an array, and the element of index 2 is the third element of an array and so on.

An array can have one or more dimensions. A dimension is a direction in which we can vary the specification of an array’s elements. The dimensions of an array are specified at the time of its declaration.

## Types of Arrays

There are the following two types of arrays:

- Single Dimensional Arrays
- Multiple Dimensional Arrays

## Single Dimensional Arrays

A single dimensional array contains multiple columns and a single row. It stores all the values or elements in a linear form. A single dimensional array has always only one dimension and each element of a single dimensional array has a single index number. A single dimensional array same as a set in mathematics but the main difference is that a set contains unique values while an array may store unique or repeating both type of values of the same data type. For example a single dimensional array is used to store the number of days of a year, names of the months of a year, or names of the students in a class and so on. Following is the general declaration of a single or one dimensional array:

```
Datatype_name Array_name [Array_size];
```

In the above declaration of an array the Datatype_name specifies the data type of an array, the Array_name specifies the name of an array, and the Array_size specifies the size of an array. For
