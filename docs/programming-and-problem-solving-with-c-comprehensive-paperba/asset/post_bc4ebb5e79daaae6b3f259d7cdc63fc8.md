
Because the middle character is a blank, we could have used the following three lines to input the data.

```cpp
cin >> ch1;
cin.get(ch2);
cin >> ch3;
```

However, the first version always works.

Here are some more examples of character input using both the >> operator and the get function. ch1, ch2, and ch3 are all char variables. As before, \n denotes the newline character.

| Example | Statement | Variable Value | Input Stream |
| :--- | :--- | :--- | :--- |
| 1 | (initial) | | A B<br>CD |
| 1 | `cin >> ch1;` | ch1 = 'A' | A B<br>CD |
| 1 | `cin >> ch2;` | ch2 = 'B' | A B<br>CD |
| 1 | `cin >> ch3;` | ch3 = 'C' | A B<br>CD |
| 2 | (initial) | | A B<br>CD |
| 2 | `cin.get(ch1);` | ch1 = 'A' | A B<br>CD |
| 2 | `cin.get(ch2);` | ch2 = ' ' | A B<br>CD |
| 2 | `cin.get(ch3);` | ch3 = 'B' | A B<br>CD |
| 3 | (initial) | | A B<br>CD |
| 3 | `cin >> ch1;` | ch1 = 'A' | A B<br>CD |
| 3 | `cin >> ch2;` | ch2 = 'B' | A B<br>CD |
| 3 | `cin.get(ch3);` | ch3 = '\n' | A B<br>CD |

## THEORETICAL FOUNDATIONS More About Functions and Arguments

When your main function tells the computer to go off and follow the instructions in another function, SomeFunc, the main function is calling SomeFunc. In the call to SomeFunc, the arguments in the argument list are passed to the function. When SomeFunc finishes, the computer returns to the main function.

With some functions you have seen, such as sqrt and abs, you can pass constants, variables, and arbitrary expressions to the function. The get function for reading character data, however, accepts only a variable as an argument. The get function stores a value into its argument when it returns, and only variables can have values stored into them while a program is running. Even though get is called as a void function—not a value-returning function—it returns or passes back a value through its argument list. The point to remember is that you can use arguments both to send data into a function and to get results back out.

### Skipping Characters with the ignore Function

Most of us have a specialized tool lying in a kitchen drawer or in a toolbox. It gathers dust and cobwebs because we almost never use it. Of course, when we suddenly need it, we’re glad we have it. The ignore function associated with the istream type is like this specialized tool. You rarely have occasion to use ignore, but when you need it, you’re glad it’s available.

The ignore function is used to skip (read and discard) characters in the input stream. It is a function with two arguments, called like this:

```cpp
cin.ignore(200, '\n');
```

The first argument is an int expression; the second, a char value. This particular function call tells the computer to skip the next 200 input characters or to skip characters until a newline character is read, whichever comes first.

Here are some examples that use a char variable ch and three int variables, i, j, and k:

| Statement | Variable Value | Input Stream |
| :--- | :--- | :--- |
| (initial) | | 957 34 1235<br>128 96 |
| `cin >> i >> j;` | i = 957, j = 34 | 957 34 1235<br>128 96 |
| `cin.ignore(100, '\n');` | | 128 96 |
| `cin >> k;` | k = 128 | 128 96 |

| Example | Statement | Variable Value | Input Stream |
| :--- | :--- | :--- | :--- |
| 2 | (initial) | | A 22, 16, 19 |
| 2 | `cin >> ch;` | ch = 'A' |  22, 16, 19 |
| 2 | `cin.ignore(100, ',');` | |  16, 19 |
| 2 | `cin >> i;` | i = 16 | , 19 |
| 3 | (initial) | | ABCDEF |
| 3 | `cin.ignore(2, '\n');` | | CDEF |
| 3 | `cin >> ch;` | ch = 'C' | DEF |

Example 1 shows the most common use of the `ignore` function, which is to skip the rest of the data on the current input line. Example 2 demonstrates the use of a character other than `\n` as the second argument. We skip over all input characters until a comma has been found, and then read the next input number into `i`. In both Example 1 and Example 2, we are focusing on the second argument to the `ignore` function, and we arbitrarily choose any large number, such as 100, for the first argument. In Example 3, we change our focus and concentrate on the first argument. Our intention is to skip the next two input characters on the current line.

### Reading String Data

To input a character string into a `string` variable, we have two options. First, we can use the extraction operator (`>>`). When reading input characters into a `string` variable, the `>>` operator skips any leading whitespace characters such as blanks and newlines. It then reads successive characters into the variable, stopping at the first `trailing` whitespace character (which is not consumed, but remains as the first character waiting in the input stream). For example, assume we have the following code:

```cpp
string firstName;
string lastName;

cin >> firstName >> lastName;
```

If the input stream initially looks like this (where `□` denotes a blank):

![](img/072322c3be4443731901ac3fb2a79d1a_174_0.png)

then our input statement stores the four characters `Mary` into `firstName`, stores the five characters `Smith` into `lastName`, and leaves the input stream as

![](img/072322c3be4443731901ac3fb2a79d1a_174_1.png)

Although the `>>` operator is widely used for string input purposes, it has a potential drawback: It cannot be used to input a string that has blanks within it. (Remember that it stops reading as soon as it encounters a whitespace character.) This fact leads us to the second option for performing string input: the `getline` function. A call to this function looks like this:

```cpp
getline(cin, myString);
```

This function call, which does not use dot notation, requires two arguments: an input stream variable (here, `cin`) and a `string` variable. The `getline` function does not skip leading whitespace characters and continues until it reaches the newline character `\n`. That is, getline reads and stores an entire input line, embedded blanks and all. Note that with getline, the newline character is consumed (but is not stored into the string variable). Given the code segment

```cpp
string inputStr;
getline(cin, inputStr);
```

and the input line

the result of the call to getline is that all 17 characters on the input line (including blanks) are stored into inputStr, and the reading marker is positioned at the beginning of the next input line.

The following table summarizes the differences between the >> operator and the getline function when reading string data into string variables.

| Statement | Skips Leading Whitespace? | Stops Reading When? |
| :--- | :--- | :--- |
| `cin >> inputStr;` | Yes | When a trailing whitespace character is encountered (which is not consumed) |
| `getline(cin, inputStr);` | No | When `\n` is encountered (which is consumed) |

The following program demonstrates the use of getline and cin.

```cpp
// This program demonstrates the use of cin and
// getline combined.
/////////////////////////////////////////////////////////
#include <iostream>
#include <string>
using namespace std;

int main()
{
   int partNumber;
   int quantity;
   float unitPrice;
   float totalPrice;
   string title;

   getline(cin, title);
   cin >> partNumber;
   cin >> quantity;
   cin >> unitPrice;
   totalPrice = quantity * unitPrice;
   cout << "Title <" << title << ">\n";
   cout << "partNumber <" << partNumber << endl;
   cout << "quantity <" << quantity << endl;
   cout << "unitPrice <" << unitPrice << endl;
   cout << "totalPrice <" << totalPrice << endl;

   return 0;
}
```

Here is a sample run of the program. The data entered by the user are highlighted, and are followed by the output.

![](img/072322c3be4443731901ac3fb2a79d1a_176_0.png)

- 4.1.1 Write an input statement that reads three integer values into variables a, b, and c. (pp. 139–142)
- 4.1.2 If an input line contains
  Jones, Walter Thomas
  what will be the values in the string variables first, middle, and last when the following statement is executed? (pp. 147–149)
  `cin >> first >> middle >> last;`
- 4.1.3 What do we call the process of placing values from an outside data set into variables in a program? (p. 138)
- 4.1.4 Which operator do you use for program input, >> or <<? (p. 139)
- 4.1.5 Why can an input statement specify only variables as its operands? (p. 141)
- 4.1.6 What is a reading marker used for? (p. 142)
- 4.1.7 The >> operator skips spaces when reading input from the console. What function can we use to read characters into a char variable ch and not skip spaces? (p. 144)
- 4.1.8 Write a C++ statement that invokes a function to skip 10 characters or skip characters until a space is encountered? (p. 146)

## 4.2 Interactive Input/Output

In Chapter 1, we defined an interactive program as one in which the user communicates directly with the computer. Many of the programs that we write are interactive. There is a certain “etiquette” involved in writing interactive programs that has to do with instructions for the user to follow.
To get data into an interactive program, we begin with input prompts—that is, printed messages explaining what the user should enter. Without these messages, the user has no idea which data values to type. In many cases, a program also should print out all of the data values typed in by the user so that the user can verify that they were entered correctly. Printing out the input values is called echo printing.
Here's a program showing the proper use of prompts:

```cpp
//************************************************
// This program demonstrates the use of input prompts.
//************************************************
#include <iostream>
```
