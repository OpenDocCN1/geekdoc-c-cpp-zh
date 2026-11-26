
```
sizeof long long: 8
sizeof unsigned int: 4
sizeof float: 4
sizeof double: 8
The output changes with compiler, hardware and OS
```

### Analysis

The output of Listing 3.5 reveals sizes of various types, in bytes, and is specific to my platform: compiler, OS, and hardware. This output in particular is a result of running the program in 32-bit mode (compiled by a 32-bit compiler) on a 64-bit operating system. Note that a 64-bit compiler probably creates different results, and the reason I chose a 32-bit compiler was to be able to run the application on 32-bit as well as 64-bit systems. The output indicates that the size of a variable doesn't change between unsigned and signed types; the only difference in the two is the MSB, which carries sign information in signed types.

> **Tip**
>
> If you need to use fixed-width integer types, include header <cstdint>. It supplies types where the exact size is specified and assured. These are int8_t or uint8_t for 8-bit, int16_t and uint16_t for 16-bit, int32_t and uint32_t for 32-bit, and int64_t and uint64_t for 64-bit signed and unsigned integer types, respectively.

## Avoid Narrowing Conversion Errors by Using List Initialization

When you initialize a variable of a smaller integer type (say, short) by using another variable of a larger type (say, an int), you are risking a narrowing conversion error because the compiler has to fit data stored in a type that can potentially hold much larger numbers into a type that doesn't have the same capacity (that is, it is narrower). Here's an example:

```
int largeNum = 500000;
short smallNum = largeNum; // compiles OK, yet narrowing error
```

Narrowing isn't restricted to conversions between integer types only. You may face narrowing errors if you initialize a float using a double, a float (or double) using an int, or an int using a float. Some compilers may warn, but this warning will not cause an error that stops compilation. In such cases, you may be confronted by bugs that occur infrequently and at execution time.

To prevent errors due to narrowing, use list initialization techniques and insert initialization values/variables within braces (...). List initialization works as follows:

```
int largeNum = 500000;
short anotherNum{ largeNum }; // error! Amend types
int anotherNum{ largeNum }; // OK!
float someFloat{ largeNum }; // error! Type int being narrowed
```

```
float someFloat { 500000 }; // OK! 500000 can be accommodated
```

It might not be immediately apparent, but this feature has the potential to prevent bugs that occur when data stored in a type undergoes a narrowing conversion at execution time. These bugs occur implicitly during an initialization and are tough to solve.

## Automatic Type Inference Using auto

In some cases, the type of a variable is apparent, given the initialization value being assigned to it. For example, if a variable is being initialized with the value true, the type of the variable can be best estimated as bool. Compilers give you the option of not having to explicitly specify the variable type when using the keyword auto. In this example, we have left the task of defining an exact type for variable coinFlippedHeads to the compiler:

```
auto coinFlippedHeads = true;
```

The compiler checks the value the variable is being initialized to and then decides on the best possible type for this variable. In this particular case, it is clear that an initialization value of true best suits a variable that is of type bool. The compiler thus deduces bool as the type that best suits variable coinFlippedHeads and internally treats coinFlippedHeads as a bool, as also demonstrated in Listing 3.6.

### Input

### Listing 3.6 Using the auto Keyword and Relying on the Compiler’s Type-Inference Capabilities

```
1: #include <iostream>
2: using namespace std;
3:
4: int main()
5: {
6:     auto coinFlippedHeads = true;
7:     auto largeNumber = 25000000000000;
8:
9:     cout << "coinFlippedHeads = " << coinFlippedHeads << ", ";
10:    cout << "sizeof(coinFlippedHeads) = " << sizeof(coinFlippedHeads);
11:    cout << endl << "largeNumber = " << largeNumber << ", ";
12:    cout << "sizeof(largeNumber) = " << sizeof(largeNumber) << endl;
13:
14:    return 0;
15: }
```

### Output

```
coinFlippedHeads = 1, sizeof(coinFlippedHeads) = 1
largeNumber = 25000000000000, sizeof(largeNumber) = 8
```

### Analysis

Note the use of the `auto` keyword in Lines 6 and 7, where the two variables have been declared. By using `auto`, you delegate the decision on the type of variable to the compiler, which uses the initialization value as a ballpark. `sizeof()` is used in Lines 10 and 12 to check whether the compiler created the types it was expected to, and the output confirms that it really did.

> **Note**
>
> auto requires you to initialize the variable because the compiler uses this initial value in deciding what the type can be.
>
> When you don't initialize a variable of type `auto`, you get a compile error.

Even if `auto` seems to be a trivial feature at first sight, it makes programming a lot easier in cases where the variable is a complex type. The role of `auto` in writing simpler yet type-safe code is revisited in Lesson 15, “An Introduction to the Standard Template Library,” and later chapters.

## Using `typedef` to Substitute a Variable’s Type

C++ enables you to substitute variable types with something that you might find convenient. You use the keyword `typedef` for that. Here is an example where a programmer wants to call an `unsigned int` a descriptive `STRICTLY_POSITIVE_INTEGER`:

```
typedef unsigned int STRICTLY_POSITIVE_INTEGER;
STRICTLY_POSITIVE_INTEGER numEggsInBasket = 45;
```

When this code is compiled, the first line tells the compiler that a `STRICTLY_POSITIVE_INTEGER` is nothing but an `unsigned int`. At a later stage, when the compiler encounters the already defined type `STRICTLY_POSITIVE_INTEGER`, it substitutes it for `unsigned int` and continues compilation.

> **Note**
>
> typedef or type substitution is particularly convenient when dealing with complex types that can have cumbersome syntax, such as types that use templates. Templates are discussed in Lesson 14, “An Introduction to Macros and Templates.”

## What Is a Constant?

Imagine that you are writing a program to calculate the area and the circumference of a circle.

### The formulas are

```
area = pi * radius * radius;
circumference = 2 * pi * radius
```

In these formulas, pi is a constant of value 22 / 7. You don't want the value of pi to change anywhere in your program. You also want to avoid any accidental assignments of possibly incorrect values to pi. C++ enables you to define pi as a constant that cannot be changed after declaration. In other words, after it's defined, the value of a constant cannot be altered. Assignments to a constant in C++ cause compilation errors.

Thus, constants are like variables in C++ except that they cannot be changed. Much like a variable, a constant also occupies space in memory and has a name to identify the address where the space is reserved. However, the content of this space cannot be overwritten. Constants in C++ can be

- Literal constants
- Declared constants using the `const` keyword
- Constant expressions using the `constexpr` keyword
- Enumerated constants using the `enum` keyword
- Defined constants (although they are not recommended and have been deprecated)

### Literal Constants

Literal constants can be of many types: integer, string, and so on. In your first C++ program in Listing 1.1, you displayed "Hello World" using the following statement:

```
std::cout << "Hello World" << std::endl;
```

In this code, "Hello World" is a string literal constant. You literally have been using literal constants ever since then! When you declare an integer `someNumber`, like this:

```
int someNumber = 10;
```

the integer variable `someNumber` is assigned the initial value 10. Here decimal 10 is a part of the code, gets compiled into the application, is unchangeable, and is a literal constant, too. You can initialize the integer by using a literal in octal notation, like this:

```
int someNumber = 012 // octal 12 evaluates to decimal 10
```

You can also use binary literals, like this:

```
int someNumber = 0b1010; // binary 1010 evaluates to decimal 10
```

### Tip

C++ also allows you to define your own literals. For example, you can define temperature as `32.0_F` (Fahrenheit) or `0.0_C` (Celsius), distance as
