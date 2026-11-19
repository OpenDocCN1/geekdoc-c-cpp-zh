
c++;
}

All three components in the parentheses of a for-loop are optional. A for-loop with all three components absent creates an infinite loop:

```
for(;;) <block>
```

In some programming languages (e.g., Pascal), the loop iteration variable k and the loop boundary variable n may not be modified in the loop body, which means that the for-loop can only iterate a fixed number of times. In C/C++, both variables can be modified and thus the for-loop can iterate a variable number of times. However, it is not a good programming practice to modify any of the two variables even if we are allowed to modify them. Normally, we use a while-loop or a do-while-loop if the number of iterations is unknown and we use a for-loop if the number of iterations is fixed.

## 2.3 Data and basic data types in C/C++

The key concepts of data in a programming language include:

- Type: What values and operations are allowed on the type of data?
- Location: Where is data stored in memory?
- Address/Reference (of location in memory): How do we find the location where a particular piece of data is stored?
- Name: How do we conveniently access the locations of data?
- Value: What is stored in a memory location?
- Scope (visibility and lifetime): Where and when is a piece of data visible or accessible?

We will look at these concepts while studying basic data types in C/C++.

### 2.3.1 Declaration of variables and functions

At machine level, all data and instructions are stored in memory locations in sequences of binary bits: 001011. It is up to the programmer to manage and interpret the bit patterns.

A variable declaration in a high-level programming language binds a name to a location in memory and describes the attributes of the value in the location, so that the programmer can use the name to access the memory location and the value stored in the location conveniently. A variable declaration describes the following attributes of the value:

- type
- scope
- qualifier (modifiability, e.g., constant)
- variable initialization

Typically, the compiler allocates memory for the variable and binds the name to that location when a variable is declared.

The general form of variable declaration in C/C++ is

```
qualifier typename variable_names separated by a comma.
```

For example:

```
int i = 0, j, k;
const double pi = 3.1415926;
float x = 3.0, y, z = 2.5;
```

The general form of function declaration in C/C++ is

```
typename function_name(typename name, ..., typename name) { <body> }
```

The typename before the function_name specifies the return-value type of the function. The list in the parentheses is the list of parameters with their types. If a function does not return a value, we can either write the type name void or write nothing. Similarly, if a function does not have any parameter, we can either write void or nothing in the parentheses.

For example, the following program declares a max() function that returns the larger value between two parameter values. The function is called twice in the main() function.

```
#include <stdio.h>
int max(int first, int second) { // function declaration
    if (first > second)
        return first;
    else return second;
}
void main (void) { // main function
    int i = 7, j = 5, k = 12, f;
    f = max(i, j); // function call
    f = max(k, f); // call the function again with different parameters
}
```

### 2.3.2 Scope rule

The scope rule of a C/C++ declaration: The scope of a variable is from its declaration to the end of the block defined by a pair of curly braces. The idea of the scope rule is declare-before-use: any variables or functions must be declared before they can be used. For example:

```
{
    int height = 6; int width = 6;
    int area = height*width;
    . . .
} // block ends
```

In this example, the variable area is initialized to height*width, which are declared just before the area is declared. According to the scope rule, the declaration is correct. On the other hand, if we swap the order of the first two lines

```
{
    int area = height*width;
    int height = 6; int width = 6;
    . . .
} // block ends
```

we will have a compilation error complaining that `height` and `width` are not declared when their values are used.

There is a subtle difference between the scope rules of an imperative language and a functional language. In a functional language, the scope rule normally says that “the scope of a variable is within the block in which the variable is declared/defined.” Should the scope of C/C++ say that “the scope of a variable is within the block in which the variable is declared,” no compilation error would occur if the declaration of variable `area` is placed before `height` and `width`.

The declare-before-use principle is simple to understand and use for variables, but may cause problems for declarations of mutually recursive functions. For example, a function `F` calls function `G` and function `G` calls function `F`. In this case, which function should be declared first?

There are two possible solutions to this dilemma:

**Multi-scan compilation**: The compiler scans the program multiple times. For example, in the first round of scan, all names (variables and functions) are stored in a name table, and in the second round of scan, binding between names and memory locations is made.

**Forward declaration**: Each function is declared in two steps: a forward declaration and a genuine declaration. The forward declaration makes a name known in advance (before it is used) and thus needs to specify only the return type, function name, parameter types, and parameter names (parameter names are optional). In the following program segment, for example, function `bar` calls function `foo` and function `foo` calls function `bar`. In such a case, we cannot satisfy the declare-before-use requirement without using forward declaration.

```
void bar(float, char); // forward declaration to satisfy scope rule
int foo(void); // forward declare all functions
...
int foo(void) { // genuine declaration
    ...
    bar(2.5, '+'); // call function bar()
    ...
}
void bar(float f, char c) { // genuine declaration
    ...
    k = foo(); // call function foo()
    ...
}
```

Most C/C++ compilers today use the multi-scan technique and thus forward declaration is not necessary for mutually recursive functions. However, forward declaration is still frequently used for two reasons:

- To make the program independent of the compiler
- Better readability: The forward declarations serve as an index to (overview of) all functions

### 2.3.3 Basic data types

C defines five basic data types, sometimes called value types. They are:

- Character (char)
- Integer (int)
- Floating-point (float)
- Double-precision floating-point (double)
- Valueless (void)

C++ adds two more basic data types:

- Boolean (bool)
- Wide-character (wchar_t)

There is no Boolean type in C. The logic values are represented by integer: 0 for `false` and any other value will be interpreted as `true`. The character type in C is based on the 7-bit ASCII code, which allows 128 characters. C++'s wide-character type is based on the 16-bit Unicode, which allows 2^16 = 65,536 characters. Java's character type is also based on the Unicode.

Several of these basic types can be modified using one or more of these modifiers:

```
signed, unsigned, short, long, register
```

The type modifiers `signed` and `unsigned` explicitly specify that the integer type is signed and unsigned, respectively, although by default an integer type without any modifier is signed. For a signed integer, a "1" at the most significant bit indicates a negative number, while for an unsigned integer, no bit is used for the sign and only nonnegative numbers can be represented. Thus a "1" at the most significant bit indicates a large positive number. The type modifiers `short` and `long` indicate the data ranges of the integers of these types. It is more efficient to specify a short integer if you know your integer will not be very large. The type modifier `register` suggests to the compiler that the programmer wants to access the variable as fast as possible. Obviously, a variable can be accessed in the fastest way if it is put in a register. Since a processor has a very limited number of registers, you should use the `register` modifier sparingly. The `register` modifier is normally used for variables that need to be accessed frequently in a short period of time, such as loop variables. Please note that the `register` modifier is only a suggestion to the compiler. The compiler will take it into consideration where it is possible. However, there is no guarantee that the compiler can keep the variable in a register longer than the other variables.

Table 2.2 summarizes the basic data types available in C/C++. Since C/C++ can be implemented on machines of different sizes (e.g., word length = 8, 16, 32, and 64), the number of bits used to implement a particular data type can vary. However, the language requires that a minimum number of bits must be guaranteed for each data type. The larger machines can use more bits to provide extra data range and/or higher precision. The second and third columns of the table list the guaranteed minimum number of bits and the minimum data range for each of the data types.

To find the exact size of each type on a particular machine, you can call the `sizeof` function using the type name as the parameter `sizeof(type_name)`. For example:

```
printf("size of long type = %d\n", sizeof(long));
```

will print the "size of long type = 4" if the machine uses 4 bytes to store a `long` integer. If we call

```
printf("bool-size = %d, true = %d, false = %d\n", sizeof(bool), true, false);
```

The output would be

```
bool-size = 1, true = 1, false = 0
```

which means C++ uses one byte to store a `bool` type variable, the internal value of `true` is 1 and the internal value of `false` is 0.
