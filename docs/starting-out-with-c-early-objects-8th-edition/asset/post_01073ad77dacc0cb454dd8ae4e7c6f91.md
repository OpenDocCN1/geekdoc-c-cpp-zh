
## Sometimes a Number Isn’t a Number

As shown in Program 2-7, placing quotation marks around a variable name makes it a string literal. When string literals are sent to cout, they are printed exactly as they appear inside the quotation marks. You’ve probably noticed by now that the endl stream manipulator is written with no quotation marks around it. If we put the following line in a program, it would print out the word endl, rather than cause subsequent output to begin on a new line.

```
cout << "endl"; // Wrong!
```

In fact, placing double quotation marks around anything that is not intended to be a string will create an error of some type. For example, in Program 2-7 the number 5 was assigned to the variable number. It would have been incorrect to write the assignment this way:

```
number = "5"; // Wrong!
```

In this line, 5 is no longer an integer. It is a string. Because number was defined to be an integer variable, you can only store integers in it. The integer 5 and the string “5” are not the same thing.

The fact that numbers can be represented as strings frequently confuses people who are new to programming. Just remember that strings are intended for humans to read. They are to be printed on computer screens or paper. Numbers, however, are intended primarily for mathematical operations. You cannot perform math on strings, and you cannot display numbers on the screen without first converting them to strings. Fortunately, cout handles this conversion automatically when you send a number to it.

## Literals

A variable is called a “variable” because its value may be changed. A literal, on the other hand, is a value that cannot change during the program’s execution. For this reason, literals are also called constants. Many programmers refer to them as literals when they hold strings or characters and as constants when they hold numbers, such as integers. Program 2-8 contains integer constants, string literals, and a variable.

### Program 2-8

```
// This program uses integer constants, string literals, and a variable.
#include <iostream>
using namespace std;

int main()
{
   int apples;

   apples = 20;
   cout << "On Sunday we sold " << apples << " bushels of apples. \n";

   apples = 15;
   cout << "On Monday we sold " << apples << " bushels of apples. \n";
   return 0;
}
```

Program Output
On Sunday we sold 20 bushels of apples.
On Monday we sold 15 bushels of apples.

Of course, the variable is apples. Table 2-3 lists the literals found in the program.

| Integer Constants | String Literals |
|---|---|
| 20 | "On Sunday we sold" |
| 15 | "On Monday we sold" |
| 0 | "bushels of apples. \n" |

What are literals used for? As you can see from Program 2-8, they are commonly used to store known values in variables and to display messages on the screen.

## Checkpoint

- 2.6 Which of the following are legal C++ assignment statements?
  - a. a = 7;
  - b. 7 = a;
  - c. 7 = 7;

- 2.7 List all the variables and literals that appear below.

```
int main()
{
    int little;
    int big;
    little = 2;
    big = 2000;
    cout << "The little number is " << little << endl;
    cout << "The big number is " << big << endl;
    return 0;
}
```

- 2.8 When the above main function runs, what will display on the screen?

- 2.9 When the following main function runs, what will display on the screen?

```
int main()
{
    int number;

    number = 712;
    cout << "The value is " << "number" << endl;
    return 0;
}
```

## 2.6 Identifiers

**CONCEPT:** A variable name should indicate what the variable is used for.

An *identifier* is a programmer-defined name that represents some element of a program. Variable names are examples of identifiers. You may choose your own variable names in C++, as long as you do not use any of the C++ *key words*. The key words make up the “core” of the language and have specific purposes. Table 2-4 shows a complete list of the C++ key words. Note that they are all lowercase.

| and | continue | goto | public | try |
|---|---|---|---|---|
| and_eq | default | if | register | typedef |
| asm | delete | inline | reinterpret_cast | typeid |
| auto | do | int | return | typename |
| bitand | double | long | short | union |
| bitor | dynamic_cast | mutable | signed | unsigned |
| bool | else | namespace | sizeof | using |
| break | enum | new | static | virtual |
| case | explicit | not | static_cast | void |
| catch | export | not_eq | struct | volatile |
| char | extern | operator | switch | wchar_t |
| class | false | or | template | while |
| compl | float | or_eq | this | xor |
| const | for | private | throw | xor_eq |
| const_cast | friend | protected | true | |

You should always choose names for your variables that indicate what the variables are used for. You may be tempted to give variables names like this:

```
int x;
```

However, the rather nondescript name, x, gives no clue as to the variable’s purpose. Here is a better example.

```
int itemsOrdered;
```

The name itemsOrdered gives anyone reading the program an idea of the variable’s use. This way of coding helps produce self-documenting programs, which means you can get an understanding of what the program is doing just by reading its code. Because real-world programs usually have thousands of lines, it is important that they be as self-documenting as possible.

You probably have noticed the mixture of uppercase and lowercase letters in the variable name itemsOrdered. Although all of C++’s key words must be written in lowercase, you may use uppercase letters in variable names.

The reason the o in itemsOrdered is capitalized is to improve readability. Normally “items ordered” is two words. However, you cannot have spaces in a variable name, so the two words must be combined into one. When “items” and “ordered” are stuck together you get a variable definition like this:

```
int itemsordered;
```

Capitalization of the first letter of the second word and any succeeding words makes variable names like itemsOrdered easier to read and is the convention we use for naming variables in this book. However, this style of coding is not required. You are free to use all lowercase letters, all uppercase letters, or any combination of both. In fact, some programmers use the underscore character to separate words in a variable name, as in the following.

```
int items_ordered;
```

### Legal Identifiers

Regardless of which style you adopt, be consistent and make your variable names as sensible as possible. Here are some specific rules that must be followed with all C++ identifiers.

- The first character must be one of the letters a through z, A through Z, or an underscore character (_).
- After the first character you may use the letters a through z or A through Z, the digits 0 through 9, or underscores.
- Uppercase and lowercase characters are distinct. This means itemsOrdered is not the same as itemsordered.

Table 2-5 lists variable names and indicates whether each is legal or illegal in C++.

| Variable Name | Legal or Illegal |
|---|---|
| dayOfWeek | Legal. |
| 3dGraph | Illegal. Variable names cannot begin with a digit. |
| _employee_num | Legal. |
| June1997 | Legal. |
| Mixture#3 | Illegal. Variable names may only use letters, digits, and underscores. |

## 2.7 Integer Data Types

**CONCEPT:** There are many different types of data. Variables are classified according to their data type, which determines the kind of information that may be stored in them. Integer variables can only hold whole numbers.

Computer programs collect pieces of data from the real world and manipulate them in various ways. There are many different types of data. In the realm of numeric information, for example, there are whole numbers and fractional numbers. There are negative numbers and positive numbers. Then there is textual information. Names and addresses, for instance, are stored as groups of characters. When you write a program you must determine what types of information it will be likely to encounter.

If you are writing a program to calculate the number of miles to a distant star, you'll need variables that can hold very large numbers. If you are designing software to record microscopic dimensions, you'll need to store very small and precise numbers. Additionally, if you are writing a program that must perform thousands of intensive calculations, you'll want data stored in variables that can be processed quickly. The data type of a variable determines all of these factors.

Although C++ offers many data types, in the very broadest sense there are only two: numeric and character. Numeric data types are broken into two additional categories: integer and floating-point, as shown in Figure 2-3.

### Figure 2-3 Basic C++ Data Types

![](img/34e6087a6b084e502c9233c5b61bc3ee_70_0.png)

Integers are whole numbers like –2, 19, and 24. Floating-point numbers have a decimal point like –2.35, 19.0, and 0.024. Additionally, the integer and floating-point data types are broken into even more classifications.

Your primary considerations for selecting the best data type for a numeric variable are the following:

- whether the variable needs to hold integers or floating-point values,
- the largest and smallest numbers that the variable needs to be able to store,
- whether the variable needs to hold signed (both positive and negative) or only unsigned (just zero and positive) numbers, and
- the number of decimal places of precision needed for values stored in the variable.

Let's begin by looking at integer data types. C++ has six different data types for storing integers. On most computers each of these has either two or four bytes of memory. The number of bytes a data type can hold is called its size. Typically, the larger the size a data type is, the greater the range of values it can hold.

Recall from Chapter 1 that a byte is made up of 8 bits. So a data type that stores data in two bytes of memory can hold 16 bits of information. This means it can store 2^16 bit patterns, which is 65,536 different combinations of zeros and ones. A data type that uses 4 bytes of memory has 32 bits, so it can hold 2^32 different bit patterns, which is 4,294,967,296 different combinations. What these different combinations are used for depends on the data type. For example, the unsigned short data type, which is for storing non-negative integers such as ages or weights, uses its 16 bits to represent the values 0 through +65,535. The short data type, on the other hand, stores both positive and negative numbers, so it uses its 16 bits to represent the values from –32,768 to +32,767. Figure 2-4 shows how numbers are stored in an unsigned short variable.
