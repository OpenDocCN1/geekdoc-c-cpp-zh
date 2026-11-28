
## Assigning Floating-Point Values to Integer Variables

When a floating-point value is assigned to an integer variable, the fractional part of the value (the part after the decimal point) is discarded. This occurs because an integer variable cannot hold any value containing decimals. For example, look at the following code.

```
int number;
number = 7.8;     // Assigns 7 to number
```

This code attempts to assign the floating-point value 7.8 to the integer variable number. Because this is not possible, the value 7 is assigned to number, and the fractional part is discarded. When part of a value is discarded in this manner, the value is said to be truncated.

Assigning a floating-point variable to an integer variable has the same effect. For example, look at the following code.

```
int intVar;
double doubleVar = 7.8;
intVar = doubleVar;     // Assigns 7 to intVar
                        // doubleVar remains 7.8
```

WARNING! Floating-point variables can hold a much larger range of values than integer variables can. If a floating-point value is stored in an integer variable, and the whole part of the value (the part before the decimal point) is too large for the integer variable, an invalid value will be stored in the integer variable.

## Checkpoint

- 2.16 How would the following number in scientific notation be represented in E notation? 6.31 × 10^17

- 2.17 What will the following code display?

```
int number;
number = 3.625;
cout << number;
```

- 2.18 Write a program that defines an integer variable named age and a double variable named weight. Store your age and weight as literals in the variables. The program should display these values on the screen in a manner similar to the following:

Program Output
My age is 26 and my weight is 168.5 pounds.
(Feel free to lie to the computer about your age and weight. It will never know!)

## 2.9 The char Data Type

**CONCEPT:** The char data type is used to store individual characters.

You learned earlier in this chapter that there are two basic kinds of data types, numeric and character. The previous two sections examined numeric data types. Now let's take a look at character data types.

The simplest character data type is the char data type. A variable of this type can hold only a single character and, on most systems, uses just one byte of memory. Here is an example of how you might declare a char variable named letter. Notice that the character literal holding the value being assigned to the variable is enclosed in single quotes.

```cpp
char letter = 'A';
```

Program 2-12 uses a char variable and several character literals.

```cpp
// This program uses a char variable and several character literals.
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

Program Output
A
B

Interestingly, characters are closely related to integers because internally they are stored as integers. Each printable character, as well as many nonprintable characters, is assigned a unique number. The most commonly used method for encoding characters is ASCII, which stands for the American Standard Code for Information Interchange. When a character is stored in memory, it is actually its numeric code that is stored. When the computer is instructed to print the value on the screen, it displays the character that corresponds to the numeric code. Appendix A, located at the back of this text, shows the entire ASCII character set so you can see which integer value is used to represent each character. Notice that the number 65 is the code for capital A, 66 is the code for capital B, and so on.

Program 2-13 illustrates this relationship between characters and how they are stored.

```cpp
// This program demonstrates that characters are actually
// stored internally by their ASCII integer value.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 65;      // 65 is the ASCII code for the character A
   cout << letter << endl;

   letter = 66;      // 66 is the ASCII code for the character B
   cout << letter << endl;
   return 0;
}
```

Program Output
A
B

## Figure 2-4

![](img/b0fd593dc94af7459b788a558d2ae110_87_0.png)

## The Difference Between Character Literals and String Literals

Character literals and char variables can only hold a single character. If you want to store more than one character in a literal or variable, you need to use a more complex character data type, a string. String literals and variables can hold a whole series of characters. In the next section we will examine string variables in more detail. For now, let's look at string literals and compare them to character literals.

In the following example, 'H' is a character literal and "Hello" is a string literal. Notice that while a character literal is enclosed in single quotation marks, a string literal is enclosed in double quotation marks.

```
cout << 'H' << endl;      // This displays a character literal.
cout << "Hello" << endl;    // This displays a string literal.
```

Because a string literal can be virtually any length, there must be some way for the program to know how long it is. In C++ this is done by appending an extra byte to its end and storing the number 0 in it. This is called the null terminator or null character and marks the end of the string.

Don't confuse the null terminator with the character '0'. If you look at Appendix A you will see that the character '0' has ASCII code 48, whereas the null terminator has ASCII code 0. When you print the character 0 on the screen, it is the character with ASCII code 48 that is displayed. When you use a string literal or assign a value to a string variable, it is the character with ASCII code 0 that is automatically appended to it.

Let's look at an example of how a string literal is stored in memory. Figure 2-5 depicts the way the string "Sebastian" would be stored.

## Figure 2-5

![](img/b0fd593dc94af7459b788a558d2ae110_88_0.png)

First, notice that the characters in the string are stored in consecutive memory locations. Second, notice that the quotation marks are not stored with the string. They simply mark the beginning and end of the string in your source code. Finally, notice the very last byte of the string. It contains the null terminator, which is represented by the \0 character. The addition of this last byte means that although the string "Sebastian" is nine characters long, it occupies ten bytes of memory.

The null terminator is another example of something that sits quietly in the background. It doesn't print on the screen when you display a string, but nevertheless, it is there silently doing its job.

> NOTE: C++ automatically places the null terminator at the end of string literals.

Now let's compare the way a char and a string are stored. Suppose you have the literals 'A' and "A" in a program. Figure 2-6 depicts their internal storage.

## Figure 2-6

![](img/b0fd593dc94af7459b788a558d2ae110_88_1.png)

As you can see, 'A' is a 1-byte element holding a single character and "A" is a 2-byte element holding two characters. Because characters are really stored as ASCII codes, Figure 2-7 shows what is actually being stored in memory.

## Figure 2-7

![](img/b0fd593dc94af7459b788a558d2ae110_88_2.png)

Because a char variable can only hold a single character, it can be assigned the character 'A', but not the string "A".

```
char letterOne = 'A'; // This is correct.
char letterTwo = "A"; // This will NOT work!
```

> NOTE: It is important not to confuse character literals with string literals. A character literal must be enclosed in single quotation marks. A string literal must be enclosed in double quotation marks.

You have learned that some strings look like a single character but really aren't. It is also possible to have a character that looks like a string. An example is the newline character, \n. Although it is represented by two characters, a slash and an n, it is internally represented as one character. In fact, all escape sequences, internally, are just 1 byte.

Program 2-14 shows the use of \n as a character literal, enclosed in single quotation marks. If you refer to the ASCII chart in Appendix A, you will see that ASCII code 10 is the linefeed character. This is the code C++ uses for the newline character.

## Program 2-14

```cpp
1 // This program uses character literals.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7 char letter;
8
9 letter = 'A';
10 cout << letter << '\n';
11
12 letter = 'B';
13 cout << letter << '\n';
14 return 0;
15 }
```

## Program Output

```
A
B
```

Let's review some important points regarding characters and strings:

- Printable characters are internally represented by numeric codes. Most computers use ASCII codes for this purpose.
- Characters normally occupy a single byte of memory.
- Strings hold one or more characters that occupy consecutive bytes of memory.
- String literals have a null terminator at the end. This marks the end of the string.
- Character literals are enclosed in single quotation marks.
- String literals are enclosed in double quotation marks.
- Escape sequences such as '\n' are stored internally as a single character.
