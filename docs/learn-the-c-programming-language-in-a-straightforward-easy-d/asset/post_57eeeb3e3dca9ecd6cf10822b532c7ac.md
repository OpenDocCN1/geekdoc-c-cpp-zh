
// function definition
int mysquarednumber(int x) {
    return x * x;
}

We called a function mysquarednumber by its name and supplied a value of 2 in place of function parameter and assigned the result of a function to our myresult variable.

What we pass into a function is often referred to as a function argument.

To call a function that accepts two or more arguments, we use the function name followed by an opening parenthesis, followed by a list of arguments separated by commas and finally closing parentheses. Example:

```cpp
#include <iostream>
int mysum(int x, int y);
```

```cpp
int main()
{
    int myresult = mysum(5, 10);
    std::cout << "The sum of 5 and 10 is: " << myresult;
}

int mysum(int x, int y) {
    return x + y;
}
```

## 19.4 Return Statement

Functions are of a certain type, also referred to as a return type, and they must return a value. The value returned is specified by a return-statement. Functions of type void do not need a return statement. Example:

```cpp
#include <iostream>
void voidfn();
```

```cpp
int main()
{
    voidfn();
}

void voidfn()
{
    std::cout << "This is void function and needs no return.";
}
```

Functions of other types (except function main) need a return-statement:

```cpp
#include <iostream>
int intfn();
int main()
{
    std::cout << "The value of a function is: " << intfn();
}
```

## CHAPTER 19 FUNCTIONS

```cpp
int intfn()
{
    return 42; // return statement
}
```

A function can have multiple return-statements if required. Once any of the return-statement is executed, the function stops, and the rest of the code in the function is ignored:

```cpp
#include <iostream>
int multipleReturns(int x);
int main()
{
    std::cout << "The value of a function is: " << multipleReturns(25);
}
int multipleReturns(int x)
{
    if (x >= 42)
    {
        return x;
    }
    return 0;
}
```

## 19.5 Passing Arguments

There are different ways of passing arguments to a function. Here, we will describe the three most used.

## 19.5.1 Passing by Value/Copy

When we pass an argument to a function, a copy of that argument is made and passed to the function if the function parameter type is not a reference. This means the value of the original argument does not change. A copy of the argument is made. Example:

```cpp
#include <iostream>
void myfunction(int byvalue)
{
    std::cout << "Argument passed by value: " << byvalue;
}
int main()
{
    myfunction(123);
}
```

This is known as passing an argument by value or passing an argument by copy.

## 19.5.2 Passing by Reference

When a function parameter type is a reference type, then the actual argument is passed to the function. The function can modify the value of the argument. Example:

```cpp
#include <iostream>
void myfunction(int& byreference)
{
    byreference++; // we can modify the value of the argument
    std::cout << "Argument passed by reference: " << byreference;
}

int main()
{
    int x = 123;
    myfunction(x);
}
```

Here we passed an argument of a reference type int&, so the function now works with the actual argument and can change its value. When passing by reference, we need to pass the variable itself; we can't pass in a literal representing a value. Passing by reference is best avoided.

## CHAPTER 19 FUNCTIONS

## 19.5.3 Passing by Const Reference

What is preferred is passing an argument by const reference, also referred to as a reference to const. It can be more efficient to pass an argument by reference, but to ensure it is not changed, we make it of const reference type. Example:

```cpp
#include <iostream>
#include <string>

void myfunction(const std::string& byconstreference)
{
    std::cout << "Arguments passed by const reference: " <<
    byconstreference;
}

int main()
{
    std::string s = "Hello World!";
    myfunction(s);
}
```

We use passing by const reference for efficiency reasons, and the const modifier ensures the value of an argument will not be changed.

In the last three examples, we omitted the function declarations and only supplied the function definitions. Although a function definition is also a declaration, you should provide both the declaration and a definition as in:

```cpp
#include <iostream>
#include <string>

void myfunction(const std::string& byconstreference);

int main()
{
    std::string s = "Hello World!";
    myfunction(s);
}
```

```cpp
void myfunction(const std::string& byconstreference)
{
    std::cout << "Arguments passed by const reference: " <<
    byconstreference;
}
```

## 19.6 Function Overloading

We can have multiple functions with the same name but with different parameter types. This is called function overloading. A simple explanation: when the function names are the same, but the parameter types differ, then we have overloaded functions. Example of a function overload declarations:

```cpp
void myprint(char param);
void myprint(int param);
void myprint(double param);
```

Then we implement function definitions and call each one:

```cpp
#include <iostream>

void myprint(char param);
void myprint(int param);
void myprint(double param);

int main()
{
    myprint('c');    // calling char overload
    myprint(123);    // calling integer overload
    myprint(456.789); // calling double overload
}

void myprint(char param)
{
    std::cout << "Printing a character: " << param << '\n';
}
```

## CHAPTER 19 FUNCTIONS

```cpp
void myprint(int param)
{
    std::cout << "Printing an integer: " << param << '\n';
}

void myprint(double param)
{
    std::cout << "Printing a double: " << param << '\n';
}
```

When calling our functions, a proper overload is selected based on the type of argument we supply. In the first call to myprint('c'), a char overload is selected because literal 'c' is of type char. In a second function call myprint(123), an integer overload is selected because the type of an argument 123 is int. And lastly, in our last function call myprint(456.789), a double overload is selected by a compiler as the argument 456.789 is of type double.

Yes, literals in C++ also have types, and the C++ Standard precisely defines what type that is. Some of the literals and their corresponding types:

- 'c' - char
- 123 - int
- 456.789 - double
- true - boolean
- "Hello" - const char[6]

## CHAPTER 20

## Exercises

## 20.1 Function Definition

Write a program that defines a function of type void called printmessage(). The function outputs a "Hello World from a function." message on the standard output. Call the function in main.

```cpp
#include <iostream>
void printmessage()
{
    std::cout << "Hello World from a function.";
}
int main()
{
    printmessage();
}
```

## 20.2 Separate Declaration and Definition

Write a program that declares and defines a function of type void called printmessage(). The function outputs a "Hello World from a function." message on the standard output. Call the function from main.

CHAPTER 20 EXERCISES

```cpp
#include <iostream>

void printmessage(); // function declaration

int main()
{
    printmessage();
}

// function definition
void printmessage()
{
    std::cout << "Hello World from a function.";
}
```

## 20.3 Function Parameters

Write a program which has a function of type int called multiplication accepting two int parameters by value. The function multiplies those two parameters and returns a result to itself. Invoke the function in main and assign a result of the function to a local int variable. Print the result in the console.

```cpp
#include <iostream>
int multiplication(int x, int y)
{
    return x * y;
}
int main()
{
    int myresult = multiplication(10, 20);
    std::cout << "The result is: " << myresult;
}
```

## 20.4 Passing Arguments

Write a program which has a function of type void called custommessage. The function accepts one parameter by reference to const of type std::string and outputs a custom message on the standard output using that parameter's value. Invoke the function in main with a local string.

```cpp
#include <iostream>
#include <string>
void custommessage(const std::string& message)
{
    std::cout << "The string argument you used is: " << message;
}
int main()
{
    std::string mymessage = "My Custom Message.";
```
