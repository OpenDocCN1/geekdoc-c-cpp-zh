
Notice in lines 9 and 11 that the character literals are enclosed in single quotation marks. It is important that you do not confuse character literals with string literals, which are enclosed in double quotation marks. String literals cannot be assigned to char variables, because of the way string literals are stored internally.

Strings, which are a series of characters are stored in consecutive memory locations, can be virtually any length. This means that there must be some way for the program to know how long a string is. In C++ an extra byte is appended to the end of string literals when they are stored in memory. In this last byte, the number 0 is stored. It is called the null terminator or null character, and it marks the end of the string.

Don't confuse the null terminator with the character '0'. If you look at Appendix B, you will see that ASCII code 48 corresponds to the character '0', whereas the null terminator is the same as the ASCII code 0. If you want to print character 0 on the screen, you use ASCII code 0.

Let's look at an example of how a string literal is stored in memory. Figure 2-5 depicts the way the string literal “Sebastian” would be stored.

### Figure 2-5

| S | e | b | a | s | t | i | a | n | \0 |

First, notice the quotation marks are not stored with the string. They are simply a way of marking the beginning and end of the string in your source code. Second, notice the very last byte of the string. It contains the null terminator, which is represented by the \0 character. The addition of this last byte means that although the string “Sebastian” is 9 characters long, it occupies 10 bytes of memory.

The null terminator is another example of something that sits quietly in the background. It doesn't print on the screen when you display a string, but nevertheless, it is there silently doing its job.

> NOTE: C++ automatically places the null terminator at the end of string literals.

Now let's compare the way a string and a char are stored. Suppose you have the literals “A” and ‘A’ in a program. Figure 2-6 depicts their internal storage.

### Figure 2-6

| 'A' is stored as | A |
| "A" is stored as | A | \0 |

As you can see, ‘A’ is a 1-byte element and “A” is a 2-byte element. Since characters are really stored as ASCII codes, Figure 2-7 shows what is actually being stored in memory.

### Figure 2-7

![](img/cb50af9c16179642c9b2f83307a76847_77_0.png)

Because char variables are only large enough to hold one character, you cannot assign string literals to them. For example, the following code defines a `char` variable named `letter`. The character literal `'A'` can be assigned to the variable, but the string literal `"A"` cannot.

```
char letter;
letter = 'A'; // This will work.
letter = "A"; // This will not work!
```

One final topic about characters should be discussed. You have learned that some strings look like a single character but really aren't. It is also possible to have a character that looks like a string. A good example is the newline character, `\n`. Although it is represented by two characters, a slash and an `n`, it is internally represented as one character. In fact, all escape sequences, internally, are just 1 byte.

Program 2-14 shows the use of `\n` as a character literal, enclosed in single quotation marks. If you refer to the ASCII chart in Appendix B, you will see that ASCII code 10 is the linefeed character. This is the code C++ uses for the newline character.

### Program 2-14

```
// This program uses character literals.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 'A';
   cout << letter << " \n";
   letter = 'B';
   cout << letter << " \n";
   return 0;
}
```

### Program Output

```
A
B
```

Let's review some important points regarding characters and strings:

- Printable characters are internally represented by numeric codes. Most computers use ASCII codes for this purpose.
- Characters normally occupy a single byte of memory.
- Strings are consecutive sequences of characters that occupy consecutive bytes of memory.
- String literals are always stored in memory with a null terminator at the end. This marks the end of the string.
- Character literals are enclosed in single quotation marks.
- String literals are enclosed in double quotation marks.
- Escape sequences such as ' \n ' are stored internally as a single character.

## 2.8 The C++ string Class

**CONCEPT:** Standard C++ provides a special data type for storing and working with strings.

Because a char variable can store only one character in its memory location, another data type is needed for a variable able to hold an entire string. Although C++ does not have a built-in data type able to do this, standard C++ provides something called the string class that allows the programmer to create a string type variable.

### Using the string Class

The first step in using the string class is to #include the string header file. This is accomplished with the following preprocessor directive:

```
#include <string>
```

The next step is to define a string type variable, called a string object. Defining a string statement is similar to defining a variable of a primitive type. For example, the following statement defines a string object named movieTitle.

```
string movieTitle;
```

You can assign a string literal to movieTitle with the assignment operator:

```
movieTitle = "Wheels of Fury";
```

You can use cout to display the value of the movieTitle object, as shown in the next statement:

```
cout << "My favorite movie is " << movieTitle << endl;
```

Program 2-15 is a complete program that demonstrates the preceding statements.

### Program 2-15

```
1 // This program demonstrates the string class.
2 #include <iostream>
3 #include <string> // Required for the string class.
4 using namespace std;

int main()
{
    string movieTitle;
    movieTitle = "Wheels of Fury";
    cout << "My favorite movie is " << movieTitle << endl;
    return 0;
}
```

### Program Output

My favorite movie is Wheels of Fury

As you can see, working with string objects is similar to working with variables of other types. Throughout this text we will continue to discuss string class features and capabilities.

### Checkpoint

myprogramminglab www.myprogramminglab.com

- 2.11 What are the ASCII codes for the following characters? (Refer to Appendix B)
  - C
  - F
  - W
- 2.12 Which of the following is a character literal?
  - 'B'
  - "B"
- 2.13 Assuming the char data type uses 1 byte of memory, how many bytes do the following literals use?
  - 'Q'
  - "Q"
  - "Sales"
  - '\n'
- 2.14 Write a program that has the following character variables: first, middle, and last. Store your initials in these variables and then display them on the screen.
- 2.15 What is wrong with the following program statement?
  - char letter = "Z";
- 2.16 What header file must you include in order to use string objects?
- 2.17 Write a program that stores your name, address, and phone number in three separate string objects. Display the contents of the string objects on the screen.

## 2.9 Floating-Point Data Types

**CONCEPT:** Floating-point data types are used to define variables that can hold real numbers.

Whole numbers are not adequate for many jobs. If you are writing a program that works with dollar amounts or precise measurements, you need a data type that allows fractional values. In programming terms, these are called floating-point numbers.

Internally, floating-point numbers are stored in a manner similar to scientific notation. Take the number 47,281.97. In scientific notation this number is 4.728197 x 10^4. (10^4 is equal to 10,000, and 4.728197 x 10,000 is 47,281.97.) The first part of the number, 4.728197, is called the mantissa. The mantissa is multiplied by a power of ten.

Computers typically use E notation to represent floating-point values. In E notation, the number 47,281.97 would be 4.728197E4. The part of the number before the E is the mantissa, and the part after the E is the power of 10. When a floating point number is stored in memory, it is stored as the mantissa and the power of 10.

Table 2-7 shows other numbers represented in scientific and E notation.

| Decimal Notation | Scientific Notation | E Notation |
|---|---|---|
| 247.91 | 2.4791 x 10^2 | 2.4791E2 |
| 0.00072 | 7.2 x 10^-4 | 7.2E-4 |
| 2,900,000 | 2.9 x 10^6 | 2.9E6 |

In C++ there are three data types that can represent floating-point numbers. They are

```
float
double
long double
```

The float data type is considered single precision. The double data type is usually twice as big as float, so it is considered double precision. As you've probably guessed, the long double is intended to be larger than the double. Of course, the exact sizes of these data types are dependent on the computer you are using. The only guarantees are:

- A double is at least as big as a float.
- A long double is at least as big as a double.

Table 2-8 shows the sizes and ranges of floating-point data types usually found on PCs.

| Data Type | Key Word | Description |
|---|---|---|
| Single precision | float | 4 bytes. Numbers between ±3.4E-38 and ±3.4E38 |
| Double precision | double | 8 bytes. Numbers between ±1.7E-308 and ±1.7E308 |
| Long double precision | long double* | 8 bytes. Numbers between ±1.7E-308 and ±1.7E308 |

*Some compilers use 10 bytes for long doubles. This allows a range of ±3.4E-4932 to ±1.1E4932
