
Unsigned data types can only store nonnegative values. They can be used when you know your program will not encounter negative values. For example, variables that hold ages or weights would rarely hold numbers less than 0.

> **NOTE:** An unsigned int variable can also be defined using only the word unsigned.
> For example, the following variable definitions are equivalent.
>
> ```cpp
> unsigned int days;
> unsigned days;
> ```

Notice in Table 2-6 that the int and long data types have the same sizes and ranges, and that the unsigned int data type has the same size and range as the unsigned long data type. This is not always true because the size of integers is dependent on the type of system you are using. Here are the only guarantees:

- Integers are at least as big as short integers.
- Long integers are at least as big as integers.
- Unsigned short integers are the same size as short integers.
- Unsigned integers are the same size as integers.
- Unsigned long integers are the same size as long integers.

Later in this chapter you will learn to use the sizeof operator to determine how large all the data types are on your computer.

As mentioned before, variables are defined by stating the data type keyword followed by the name of the variable. In Program 2-10 an integer, an unsigned integer, and a long integer have been defined.

## Program 2-10

```cpp
// This program has variables of several of the integer types.
#include <iostream>
using namespace std;

int main()
{
   int checking;
   unsigned int miles;
   long days;

   checking = -20;
   miles = 4276;
   days = 189000;
   cout << "We have made a long journey of " << miles;
   cout << " miles.\n";
   cout << "Our checking account balance is " << checking;
   cout << "\nAbout " << days << " days ago Columbus ";
   cout << "stood on this spot.\n";
   return 0;
}
```

### Program Output

We have made a long journey of 4276 miles.
Our checking account balance is -20
About 189000 days ago Columbus stood on this spot.

In most programs you will need more than one variable of any given data type. If a program uses two integers, length and width, they could be defined separately, like this:

```cpp
int length;
int width;
```

It is easier, however, to combine both variable definitions on one line:

```cpp
int length, width;
```

You can define several variables of the same type like this, simply separating their names with commas. Program 2-11 illustrates this.

## Program 2-11

```cpp
// This program shows three variables defined on the same line.
#include <iostream>
using namespace std;
int main()
{
   int floors, rooms, suites;
   floors = 15;
   rooms = 300;
   suites = 30;
   cout << "The Grande Hotel has " << floors << " floors\n";
   cout << "with " << rooms << " rooms and " << suites;
   cout << " suites.\n";
   return 0;
}
```

### Program Output

The Grande Hotel has 15 floors
with 300 rooms and 30 suites.

## Integer and Long Integer Literals

Look at lines 9, 10, and 11 in Program 2-11:

```cpp
floors = 15;
rooms = 300;
suites = 30;
```

Each of these lines contains an integer literal. In C++, integer literals are normally stored in memory just as an int. On a system that uses 2 byte integers and 4 byte longs, the literal 50000 is too large to be stored as an int, so it is stored as a long.

One of the pleasing characteristics of the C++ language is that it allows you to control almost every aspect of your program. If you need to change the way something is stored in memory, the tools are provided to do that. For example, what if you are in a situation where you have an integer literal, but you need it to be stored in memory as a long integer? (Rest assured, this is a situation that does arise.) C++ allows you to force an integer literal to be stored as a long integer by placing the letter L at the end of the number. Here is an example:

```cpp
32L
```

On a computer that uses 2-byte integers and 4-byte long integers, this literal will use 4 bytes. This is called a long integer literal.

> **NOTE:** You can use either an uppercase or lowercase L. The lowercase l looks too much like the number 1, so you should always use the uppercase L.

## If You Plan to Continue in Computer Science: Hexadecimal and Octal Literals

Programmers commonly express values in numbering systems other than decimal (or base 10). Hexadecimal (base 16) and octal (base 8) are popular because they make certain programming tasks more convenient than decimal numbers do.

By default, C++ assumes that all integer literals are expressed in decimal. You express hexadecimal numbers by placing 0x in front of them. (This is zero-x, not oh-x.) Here is how the hexadecimal number F4 would be expressed in C++:

```cpp
0xF4
```

Octal numbers must be preceded by a 0 (zero, not oh). For example, the octal 31 would be written

```cpp
031
```

> **NOTE:** You will not be writing programs for some time that require this type of manipulation. It is important, however, that you understand this material. Good programmers should develop the skills for reading other people’s source code. You may find yourself reading programs that use items like long integer, hexadecimal, or octal literals.

## Checkpoint
myprogramminglab www.myprogramminglab.com

- 2.7 Which of the following are illegal variable names, and why?
  - x
  - 99bottles
  - july97
  - theSalesFigureForFiscalYear98
  - red
  - grade_report

- 2.8 Is the variable name Sales the same as sales? Why or why not?

- 2.9 Refer to the data types listed in Table 2-6 for these questions.
  - A) If a variable needs to hold numbers in the range 32 to 6,000, what data type would be best?
  - B) If a variable needs to hold numbers in the range –40,000 to +40,000, what data type would be best?
  - C) Which of the following literals uses more memory? 20 or 20L

- 2.10 On any computer, which data type uses more memory, an integer or an unsigned integer?

## The char Data Type

You might be wondering why there isn’t a 1-byte integer data type. Actually there is. It is called the char data type, which gets its name from the word “character.” As its name suggests, it is primarily for storing characters, but strictly speaking, it is an integer data type.

> **NOTE:** On some systems the char data type is larger than 1 byte.

The reason an integer data type is used to store characters is because characters are internally represented by numbers. Each printable character, as well as many nonprintable characters, is assigned a unique number. The most commonly used method for encoding characters is ASCII, which stands for the American Standard Code for Information Interchange. (There are other codes, such as EBCDIC, which is used by many IBM mainframes.)

When a character is stored in memory, it is actually the numeric code that is stored. When the computer is instructed to print the value on the screen, it displays the character that corresponds to the numeric code.

You may want to refer to Appendix B, which shows the ASCII character set. Notice that the number 65 is the code for A, 66 is the code for B, and so on. Program 2-12 demonstrates that when you work with characters, you are actually working with numbers.

```cpp
// This program demonstrates the close relationship between
// characters and integers.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 65;
   cout << letter << endl;
   letter = 66;
   cout << letter << endl;

   return 0;
}
```

## Program 2-12 (continued)

### Program Output

A
B

Figure 2-4 illustrates that when characters, such as A, B, and C, are stored in memory, it is really the numbers 65, 66, and 67 that are stored.

## Figure 2-4

![](img/cb50af9c16179642c9b2f83307a76847_75_0.png)

## Character and String Literals

Although Program 2-12 nicely illustrates the way characters are represented by numbers, you do not have to work with the ASCII codes themselves. Program 2-13 is another version that works that same way.

Program 2-13 assigns character literals to the variable letter. Any time a program works with a character, it internally works with the code that represents that character, so this program is still assigning the values 65 and 66 to letter.

## Program 2-13

```cpp
// This program uses character literals.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 'A';
   cout << letter << endl;
   letter = 'B';
   cout << letter << endl;
   return 0;
}
```

### Program Output

A
B
