
### Figure 2-6

| S | e | b | a | s | t | i | a | n | \0 |
|---|---|---|---|---|---|---|---|---|---|
| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] | [8] | [9] |

First, notice that the characters in the string are stored in consecutive memory locations. Second, notice that the quotation marks are not stored with the string. They simply mark the beginning and end of the string in your source code. Finally, notice the very last byte of the string. It contains the null terminator, which is represented by the \0 character. The addition of this last byte means that although the string "sebastian" is 9 characters long, it occupies 10 bytes of memory.

The null terminator is another example of something that sits quietly in the background. It doesn’t print on the screen when you display a string, but nevertheless, it is there silently doing its job.

> NOTE: C++ automatically places the null terminator at the end of string literals.

Now let’s compare the way character and string literals are stored. Suppose you have the literals 'A' and "A" in a program. Figure 2-7 depicts their internal storage.

### Figure 2-7

| 'A' is stored as | A | |
| "A" is stored as | A | \0 |

As you can see, 'A' is a 1-byte element and "A" is a 2-byte element. Since characters are really stored as ASCII codes, Figure 2-8 shows what is actually being stored in memory.

### Figure 2-8

| 'A' is stored as | 65 | |
| "A" is stored as | 65 | 0 |

Because a char variable can only hold a single character, it can be assigned the character 'A', but not the string "A".

```
char letterOne = 'A';     // This will work.
char letterTwo = "A";     // This will NOT work!
```

You have learned that some strings look like a single character but really aren’t. It is also possible to have a character that looks like a string. An example is the newline character, \n. Although it is represented by two characters, a slash and an n, it is internally represented as one character. In fact, all escape sequences, internally, are just 1 byte.

### Program 2-14

```
// This program uses character literals.
#include <iostream>
using namespace std;

int main()
{
   char letter;

   letter = 'A';
   cout << letter << '\n';

   letter = 'B';
   cout << letter << '\n';
   return 0;
}
```

### Program Output

A
B

Let's review some important points regarding characters and strings:

- Printable characters are internally represented by numeric codes. Most computers use ASCII codes for this purpose.
- Characters normally occupy a single byte of memory.
- Strings are consecutive sequences of characters that occupy consecutive bytes of memory.
- String literals have a null terminator at the end. This marks the end of the string.
- Character literals are enclosed in single quotation marks.
- String literals are enclosed in double quotation marks.
- Escape sequences such as '\n' are stored internally as a single character.

## 2.10 The C++ string Class

CONCEPT: Standard C++ provides a special data type for storing and working with strings.

Because a char variable can store only one character in its memory location, another data type is needed for a variable able to hold an entire string. While C++ does not have a built-in data type able to do this, Standard C++ provides something called the string class that allows the programmer to create a string type variable.

### Using the string Class

The first step in using the string class is to #include the string header file. This is accomplished with the following preprocessor directive:

```
#include <string>
```

The next step is to define a string type variable, called a string object. Defining a string object is similar to defining a variable of a primitive type. For example, the following statement defines a string object named movieTitle.

```
string movieTitle;
```

You can assign a string literal to movieTitle with the assignment operator, like this.

```
movieTitle = "Wheels of Fury";
```

And you can use cout to display the value of the movieTitle object, as shown here.

```
cout << "My favorite movie is " << movieTitle << endl;
```

Program 2-15 is a complete program that demonstrates the preceding statements.

### Program 2-15

```
// This program demonstrates the string class.
#include <iostream>
#include <string> // Required for the string class.
using namespace std;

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

- 2.19 What are the ASCII codes for the following characters? (Refer to Appendix A)
  - C
  - F
  - W

- 2.20 Which of the following is a character literal?
  - 'B'
  - "B"

- 2.21 Assuming the char data type uses 1 byte of memory, how many bytes do each of the following literals use?

  'Q'
  "Q"
  "Sales"
  '\n'

- 2.22 What is wrong with the following program statement?

  char letter = "z";

- 2.23 What header file must you include in order to use string objects?

- 2.24 Write a program that stores your name, address, and phone number in three separate string objects. Then display their contents on the screen.

## 2.11 The bool Data Type

**CONCEPT:** Boolean variables are set to either **true** or **false**.

Expressions that have a true or false value are called *Boolean* expressions, named in honor of English mathematician George Boole (1815–1864).

The bool data type allows you to create variables that hold true or false values. Program 2-16 demonstrates the definition and use of a bool variable. Although it appears that it is storing the *words* true and false, it is actually an integer variable that stores 0 for false and 1 for true, as you can see from the program output.

### Program 2-16

```
// This program uses Boolean variables.
#include <iostream>
using namespace std;

int main()
{
   bool boolValue;

   boolValue = true;
   cout << boolValue << endl;

   boolValue = false;
   cout << boolValue << endl;

   return 0;
}
```

### Program Output

1
0

## 2.12 Determining the Size of a Data Type

**CONCEPT:** The `sizeof` operator may be used to determine the size of a data type on any system.

Chapter 1 discussed the portability of the C++ language. As you have seen in this chapter, one of the problems of portability is the lack of common sizes of data types on all machines. If you are not sure what the sizes of data types are on your computer, C++ provides a way to find out.

A special operator called `sizeof` will report the number of bytes of memory used by any data type or variable. Program 2-17 illustrates its use. The first line that uses the operator is line 9.

```
cout << "The size of an integer is " << sizeof(int);
```

The name of the data type or variable is placed inside the parentheses that follow the operator. The operator “returns” the number of bytes used by that item. This operator can be used anywhere you can use an unsigned integer, including in mathematical operations.

### Program 2-17

```
1 // This program displays the size of various data types.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7     long double apple;
8
9     cout << "The size of an integer is " << sizeof(int);
10    cout << " bytes.\n";
11    cout << "The size of a long integer is " << sizeof(long);
12    cout << " bytes.\n";
13    cout << "An apple can be eaten in " << sizeof(apple);
14    cout << " bytes!\n";
15    return 0;
16 }
```

### Program Output

The size of an integer is 4 bytes.
The size of a long integer is 4 bytes.
An apple can be eaten in 8 bytes!

## 2.13 More on Variable Assignments and Initialization

**CONCEPT:** An assignment operation assigns, or copies, a value into a variable. When a value is assigned to a variable as part of the variable’s definition, it is called an initialization.
