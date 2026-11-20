
## CHAPTER 5 TYPES

```
double z = 0.15;
```

```
double w = .15;
double d = 3.14e10;
}
```

### 5.1.5 Type void

Type void is a type with no values. Well, what is the purpose of such type if we can not objects of that type? Good question. While we can not have objects of type void, we can have functions of type void. Functions that do not return a value. We can also have a void pointer type marked with void*. More on this in later chapters when we discuss pointers and functions.

### 5.2 Type Modifiers

Types can have modifiers. Some of the modifiers are signed and unsigned. The signed (the default if omitted) means the type can hold both positive and negative values, and unsigned means the type has unsigned representation. Other modifiers are for the size: short - type will have the width of at least 16 bits, and long - type will have the width of at least 32 bits. Furthermore, we can now combine these modifiers:

```
#include <iostream>

int main()
{
    unsigned long int x = 4294967295;
    std::cout << "The value of an unsigned long integer variable is: " << x;
}
```

Type int is signed by default.

### 5.3 Variable Declaration, Definition, and Initialization

Introducing a name into a current scope is called a _declaration_. We are letting the world know there is a name (a variable, for example) of some type, from now on in the current scope. In a declaration, we prepend the variable name with a type name. Declaration examples:

```
int main()
{
    char c;
    int x;
    double d;
}
```

We can declare multiple names on the same line:

```
int main()
{
    int x, y, z;
}
```

If there is an initializer for an object present, then we call it an _initialization_. We are declaring and initializing an object to a specific value. We can initialize an object in various ways:

```
int main()
{
    int x = 123;
    int y{ 123 };
    int z = { 123 };
}
```

A variable definition is setting a value in memory for a name. The definition is making sure we can access and use the name in our program. Roughly speaking, it is a declaration followed by an initialization (for variables) followed by a semicolon. The definition is also a declaration. Definition examples:

```
int main()
{
    char c = 'a';
    int x = 123;
    double d = 456.78;
}
```

## CHAPTER 6

### Exercises

### 6.1 Hello World and Comments

Write a program that has a comment in it, outputs "Hello World." on one line, and "C++ rocks!" on a new line.

```
#include <iostream>

int main()
{
    // this is a comment
    std::cout << "Hello World." << "\n";
    std::cout << "C++ rocks!";
}
```

### 6.2 Declaration

Write a program that declares three variables inside the main function. Variables are of char, int, and type double. The names of the variables are arbitrary. Since we do not use any input or output, we do not need to include the <iostream> header.

```
int main()
{
    char mychar;
    int myint;
    double mydouble;
}
```

### 6.3 Definition

Write a program that defines three variables inside the main function. The variables are of char, int, and type double. The names of the variables are arbitrary. The initializers are arbitrary.

```
int main()
{
    char mychar = 'a';
    int myint = 123;
    double mydouble = 456.78;
}
```

### 6.4 Initialization

Write a program that defines three variables inside the main function. The variables are of char, int, and type double. The names of the variables are arbitrary. The initializers are arbitrary. The initialization is performed using the initializer list. Print the values afterward.

```
#include <iostream>

int main()
{
    char mychar{ 'a' };
    int myint{ 123 };
    double mydouble{ 456.78 };
    std::cout << "The value of a char variable is: " << mychar << '\n';
    std::cout << "The value of an int variable is: " << myint << '\n';
    std::cout << "The value of a double variable is: " << mydouble << '\n';
}
```

## CHAPTER 7

### Operators

### 7.1 Assignment Operator

The assignment operator = assigns a value to a variable / object:

```
int main()
{
    char mychar = 'c';    // define a char variable mychar
    mychar = 'd';         // assign a new value to mychar

    int x = 123;          // define an integer variable x
    x = 456;              // assign a new value to x
    int y = 789;          // define a new integer variable y
    y = x;                // assign a value of x to it
}
```

### 7.2 Arithmetic Operators

We can do arithmetic operations using arithmetic operators. Some of them are:

- + // addition
- - // subtraction
- * // multiplication
- / // division
- % // modulo

Example:

```
#include <iostream>

int main()
{
    int x = 123;
    int y = 456;
    int z = x + y; // addition
    z = x - y; // subtraction
    z = x * y; // multiplication
    z = x / y; // division
    std::cout << "The value of z is: " << z << '\n';
}
```

The integer division, in our example, results in a value of 0. It is because the result of the integer division where both operands are integers is truncated towards zeros. In the expression x / y, x and y are operands and / is the operator.

If we want a floating-point result, we need to use the type double and make sure at least one of the division operands is also of type double:

```
#include <iostream>

int main()
{
    int x = 123;
    double y = 456;
    double z = x / y;
    std::cout << "The value of z is: " << z << '\n';
}
```

Similarly, we can have:

```
#include <iostream>
int main()
{
    double z = 123 / 456.0;
    std::cout << "The value of z is: " << z << '\n';
}
```

and the result would be the same.

### 7.3 Compound Assignment Operators

Compound assignment operators allow us to perform an arithmetic operation and assign a result with one operator:

- += // compound addition
- -= // compound subtraction
- *= // compound multiplication
- /= // compound division
- %= // compound modulo

Example:

```
#include <iostream>
int main()
{
    int x = 123;
    x += 10; // the same as x = x + 10
    x -= 10; // the same as x = x - 10
    x *= 2; // the same as x = x * 2
    x /= 3; // the same as x = x / 3
    std::cout << "The value of x is: " << x;
```

### 7.4 Increment/Decrement Operators

Increment/decrement operators increment/decrement the value of the object. The operators are:

- ++x // pre-increment operator
- x++ // post-increment operator
- --x // pre-decrement operator
- x-- // post-decrement operator

A simple example:

```
#include <iostream>

int main()
{
    int x = 123;
    x++; // add 1 to the value of x
    ++x; // add 1 to the value of x
    --x; // decrement the value of x by 1
    x--; // decrement the value of x by 1
    std::cout << "The value of x is: " << x;
}
```

Both pre-increment and post-increment operators add 1 to the value of our object, and both pre-decrement and post-decrement operators subtract one from the value of our object. The difference between the two, apart from the implementation mechanism (very broadly speaking), is that with the pre-increment operator, a value of 1 is added first. Then the object is evaluated/accessed in expression. With the post-increment, the object is evaluated/accessed first, and after that, the value of 1 is added. To the next statement that follows, it does not make a difference. The value of the object is the same, no matter what version of the operator was used. The only difference is the timing in the expression where it is used.

## CHAPTER 8

### Standard Input

C++ provides facilities for accepting input from a user. We can think of the *standard input* as our keyboard. A simple example accepting one integer number and printing it out is:

```cpp
#include <iostream>

int main()
{
    std::cout << "Please enter a number and press enter: ";
    int x = 0;
    std::cin >> x;
    std::cout << "You entered: " << x;
}
```

The `std::cin` is the standard input stream, and it uses the `>>` operator to extract what has been read into our variable. The `std::cin >> x` statement means: *read from a standard input into a x variable*. The `cin` object resides inside the `std` namespace. So, `std::cout <<` is used for outputting data (to a screen) and `std::cin >>` is used for inputting the data (from the keyboard).
