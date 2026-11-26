
```
25: int main ()
26: {
27:     cout << "This program multiplies two numbers" << endl;
28:
29:     // Call the function that does all the work
30:     MultiplyNumbers();
31:
32:     cout << "Displaying from main(): ";
33:
34:     // This line will now compile and work!
35:     cout << firstNumber << " x " << secondNumber;
36:     cout << " = " << multiplicationResult << endl;
37:
38:     return 0;
39: }
```

### Output

This program multiplies two numbers
Enter the first number: 65
Enter the second number: -3
Displaying from MultiplyNumbers(): 65 x -3 = -195
Displaying from main(): 65 x -3 = -195

### Analysis

Listing 3.3 displays the result of multiplication in two functions, neither of which has declared the variables firstNumber, secondNumber, and multiplicationResult. These variables are global because they have been declared in Lines 5–7, outside the scope of any function. Note Lines 22–23 and 35–36, which use these variables and display their values. Pay special attention to how multiplicationResult is first assigned in MultiplyNumbers() yet is effectively reused in main().

### Caution

> Indiscriminate use of global variables is considered poor programming practice. This is because global variables can be assigned values in any/every function and can contain an unpredictable state, especially when functions that modify them run in different threads or are programmed by different programmers in a team.

> An elegant version of Listing 3.3 would not use global variables but would instead have the function MultiplyNumbers() return the integer result of the multiplication to main().

## Naming Conventions

In case you haven't noticed, we named the function MultiplyNumbers() where every word in the function name starts with a capital letter (called PascalCase), while variables firstNumber, secondNumber, and multiplicationResult were given names where the first word starts with a lowercase letter (called camelCase). This book follows a convention where variable names follow camel casing, while other artifacts, such as function names, follow Pascal casing.

You may come across C++ code wherein a variable name is prefixed with characters that convey the type of the variable. This convention is called the Hungarian notation. So, firstNumber in Hungarian notation would be iFirstNumber, where the prefix i stands for integer. A global integer would be called g_iFirstNumber. Hungarian notation has lost popularity in recent years in part due to improvements in integrated development environments (IDEs) that display the type of a variable—on mouse hover, for instance.

Examples of commonly found bad variable names follow:

```
int i = 0;
bool b = false;
```

These variables are considered to be poorly named because their names do not convey their purpose. They would be better named as follows:

```
int totalCash = 0;
bool isLampOn = false;
```

### Caution

> Naming conventions are used to make code readable to programmers, not to compilers. Therefore, choose a convention and use it consistently.

> When working as part of a team, it is a good idea to align on the convention to be used before starting a new project. When working on an existing project, adopt the established convention so that your new code remains readable to others.

## Common Compiler-Supported C++ Variable Types

In most of the examples thus far, you have defined variables of type int—that is, integers. However, C++ programmers can choose from a variety of fundamental variable types supported directly by the compiler. Choosing the right type is important. An integer cannot be used to store values that contain decimals without loss of decimal data. If your program needs to store the value of pi, for instance, you can use the type float or double. Table 3.1 lists the various variable types and the data values they can contain.

### Table 3.1 Variable Types

| Type | Values |
|---|---|
| bool | true or false |
| char | 256 character values |
| unsigned short int | 0 to 65,535 |
| short int | -32,768 to 32,767 |
| unsigned long int | 0 to 4,294,967,295 |
| long int | -2,147,483,648 to 2,147,483,647 |
| unsigned long long | 0 to 18,446,744,073,709,551,615 |
| long long | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| int (16 bit) | -32,768 to 32,767 |
| int (32 bit) | -2,147,483,648 to 2,147,483,647 |
| unsigned int (16 bit) | 0 to 65,535 |
| unsigned int (32 bit) | 0 to 4,294,967,295 |
| float | 1.2e-38 to 3.4e38 |
| double | 2.2e-308 to 1.8e308 |
| long double | 2.2e-308 to 1.8e308 (This is the same as a double variable type on Microsoft Visual C++ [MSVC] but is supported differently on other platforms.) |

The following sections explain the important variable types in greater detail.

## Using Type bool to Store Boolean Values

C++ provides a type bool that is specially created for containing Boolean values true or false, both of which are reserved words.

> **Note**
> 
> Words such as bool are called reserved because you cannot use them in naming variables and functions.

Type bool is particularly useful for storing settings and flags that can be on or off, present or absent, available or unavailable, and the like.

A sample declaration of an initialized Boolean variable is

```
bool alwaysOn = true;
```

An expression that evaluates to a Boolean type is

```
bool deleteFile = (userSelection == "yes");
// evaluates to true if userSelection contains "yes", else to false
```

Conditional expressions are explained in Lesson 5, “Working with Expressions, Statements, and Operators.”

## Using Type char to Store Character Values

You use type char to store a single character. A sample declaration is

```
char userInput = 'Y'; // initialized char to 'Y'
```

Memory is composed of bits and bytes. Bits evaluate to either state 0 or state 1. Bytes are the smallest unit of memory and comprise bits: 1 byte contains 8 bits. Thus bytes contain numeric data in binary format. When a program uses character data as shown in the example above, the compiler converts the character into a numeric representation that can be placed into memory. The numeric representation of Latin characters A–Z, a–z, numbers 0–9, some special keystrokes (for example, DEL), and special characters (such as backspace) has been standardized by the American Standard Code for Information Interchange, also called ASCII.

You can look up the table in Appendix D, “ASCII Codes,” to see that the character Y assigned to variable userInput has the ASCII value 89 in decimal or 01011001 in binary. Thus, the compiler stores 01011001 in the memory space allocated for userInput.

> **Tip**
> 
> Visit Appendix A, “Working with Numbers: Binary and Hexadecimal,” to

## The Concept of Signed and Unsigned Integers

Sign implies positive or negative. All numbers you work with using a computer are stored in memory in the form of bits and bytes. A memory location that is 1 byte in size contains 8 bits. Each bit can either be a 0 or 1 (that is, carry one of these two values, at best). Thus, a memory location that is 1 byte in size can contain a maximum of 2 to the power 8 values—that is, 256 unique values. Similarly, a memory location that is 16 bits in size can contain 2 to the power 16 values—that is, 65,536 unique values.

If these values were to be unsigned—that is, assumed to be only positive—then 1 byte could contain integer values ranging from 0 through 255, and 2 bytes could contain values ranging from 0 through 65,535. Referring to Table 3.1, you’ll note that unsigned short is the type that supports this range and comprises 16 bits. Thus, it is quite easy to model positive values in bits and bytes (see Figure 3.1).

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_57_0.png)

Figure 3.1 Organization of bits in a 16-bit unsigned short integer.

How do you model negative numbers in this space? One way is to “sacrifice” a bit as the sign bit that indicates whether the values contained in the other bits are positive or negative (see Figure 3.2). The sign bit needs to be the most-significant bit (MSB) as the least-significant-bit is required for storing odd numbers. So, when the MSB contains sign information, it is assumed that 0 is positive and 1 means negative, and the other bytes contain the absolute value.
