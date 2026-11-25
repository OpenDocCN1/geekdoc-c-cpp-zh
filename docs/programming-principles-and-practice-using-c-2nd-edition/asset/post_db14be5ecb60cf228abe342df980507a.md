
## Postscript

What's so important about the “Hello, World!” program? Its purpose is to get us acquainted with the basic tools of programming. We tend to do an extremely simple example, such as “Hello, World!,” whenever we approach a new tool. That way, we separate our learning into two parts: first we learn the basics of our tools with a trivial program, and later we learn about more complicated programs without being distracted by our tools. Learning the tools and the language simultaneously is far harder than doing one first and then the other. This approach to simplifying learning a complex task by breaking it into a series of small (and more manageable) steps is not limited to programming and computers. It is common and useful in most areas of life, especially in those that involve some practical skill.

## Objects, Types, and Values

> “Fortune favors the prepared mind.”
> —Louis Pasteur

This chapter introduces the basics of storing and using data in a program. To do so, we first concentrate on reading in data from the keyboard. After establishing the fundamental notions of objects, types, values, and variables, we introduce several operators and give many examples of use of variables of types char, int, double, and string.

- 3.1 Input
- 3.2 Variables
- 3.3 Input and type
- 3.4 Operations and operators
- 3.5 Assignment and initialization
- 3.5.1 An example: detect repeated words
- 3.6 Composite assignment operators
- 3.6.1 An example: find repeated words
- 3.7 Names
- 3.8 Types and objects
- 3.9 Type safety
- 3.9.1 Safe conversions
- 3.9.2 Unsafe conversions

## 3.1 Input

The “Hello, World!” program just writes to the screen. It produces output. It does not read anything; it does not get input from its user. That’s rather a bore. Real programs tend to produce results based on some input we give them, rather than just doing exactly the same thing each time we execute them.

To read something, we need somewhere to read into; that is, we need somewhere in the computer’s memory to place what we read. We call such a “place” an object. An object is a region of memory with a type that specifies what kind of information can be placed in it. A named object is called a variable. For example, character strings are put into string variables and integers are put into int variables. You can think of an object as a “box” into which you can put a value of the object’s type:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_93_0.png)

This would represent an object of type int named age containing the integer value 42. Using a string variable, we can read a string from input and write it out again like this:

```
// read and write a first name
#include "std_lib_facilities.h"

int main()
{
    cout << "Please enter your first name (followed by 'enter'):\n";
    string first_name;        // first_name is a variable of type string
    cin >> first_name;        // read characters into first_name
    cout << "Hello, " << first_name << "!\n";
}
```

The #include and the main() are familiar from Chapter 2. Since the #include is needed for all our programs (up to Chapter 12), we'll leave it out of our presentation to avoid distraction. Similarly, we'll sometimes present code that will work only if it is placed in main() or some other function, like this:

```
cout << "Please enter your first name (followed by 'enter'):\n";
```

We assume that you can figure out how to put such code into a complete program for testing.

The first line of main() simply writes out a message encouraging the user to enter a first name. Such a message is typically called a prompt because it prompts the user to take an action. The next lines define a variable of type string called first_name, read input from the keyboard into that variable, and write out a greeting. Let's look at those three lines in turn:

```
string first_name; // first_name is a variable of type string
```

This sets aside an area of memory for holding a string of characters and gives it the name first_name:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_94_0.png)

A statement that introduces a new name into a program and sets aside memory for a variable is called a definition.

The next line reads characters from input (the keyboard) into that variable:

```
cin >> first_name; // read characters into first_name
```

The name cin refers to the standard input stream (pronounced "see-in," for "character input") defined in the standard library. The second operand of the >> operator ("get from") specifies where that input goes. So, if we type some first name, say Nicholas, followed by a newline, the string "Nicholas" becomes the value of first_name:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_94_1.png)

The newline is necessary to get the machine's attention. Until a newline is entered (the Enter key is hit), the computer simply collects characters. That "delay" gives you the chance to change your mind, erase some characters, and replace them with others before hitting Enter. The newline will not be part of the string stored in memory.

Having gotten the input string into first_name, we can use it:

```
cout << "Hello, " << first_name << "!\n";
```

This prints Hello, followed by Nicholas (the value of first_name) followed by ! and a newline ("\n") on the screen:

```
Hello, Nicholas!
```

If we had liked repetition and extra typing, we could have written three separate output statements instead:

```
cout << "Hello";
cout << first_name;
cout << "!\n";
```

However, we are indifferent typists, and – more importantly – strongly dislike needless repetition (because repetition provides opportunity for errors), so we combined those three output operations into a single statement.

Note the way we use quotes around the characters in "Hello," but not in first_name. We use quotes when we want a literal string. When we don't quote, we refer to the value of something with a name. Consider:

```
cout << "first_name" << " is " << first_name;
```

Here, "first_name" gives us the ten characters first_name and plain first_name gives us the value of the variable first_name, in this case, Nicholas. So, we get

```
first_name is Nicholas
```

## 3.2 Variables

Basically, we can do nothing of interest with a computer without storing data in memory, the way we did it with the input string in the example above. The "places" in which we store data are called objects. To access an object we need a name. A named object is called a variable and has a specific type (such as int or string) that determines what can be put into the object (e.g., 123 can go into an int and "Hello, World!" can go into a string) and which operations can be applied (e.g., we can multiply ints using the * operator and compare strings using the <= operator). The data items we put into variables are called values. A statement that defines a variable is (unsurprisingly) called a _definition_, and a definition can (and usually should) provide an initial value. Consider:

```
string name = "Annemarie";
int number_of_steps = 39;
```

You can visualize these variables like this:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_96_0.png)

You cannot put values of the wrong type into a variable:

```
string name2 = 39;     // error: 39 isn't a string
int number_of_steps = "Annemarie"; // error: "Annemarie" is not an int
```

The compiler remembers the type of each variable and makes sure that you use it according to its type, as specified in its definition.

C++ provides a rather large number of types (see §A.8). However, you can write perfectly good programs using only five of those:

- int number_of_steps = 39;     // int for integers
- double flying_time = 3.5;     // double for floating-point numbers
- char decimal_point = '.';     // char for individual characters
- string name = "Annemarie";    // string for character strings
- bool tap_on = true;           // bool for logical values

The reason for the name _double_ is historical: _double_ is short for “double-precision floating point.” Floating point is the computer’s approximation to the mathematical concept of a real number.

Note that each of these types has its own characteristic style of literals:

- 39     // int: an integer
- 3.5    // double: a floating-point number
- '!'    // char: an individual character enclosed in single quotes
- "Annemarie" // string: a sequence of characters delimited by double quotes
- true   // bool: either true or false

That is, a sequence of digits (such as 1234, 2, or 976 denotes an integer, a single character in single quotes (such as '1', '0', or 'x') denotes a character, a sequence of digits with a decimal point (such as 1.234, .012, or .98) denotes a floating point value, and a sequence of characters enclosed in double quotes (such as "1234", "Howdy!", or "Annemarie") denotes a string. For a detailed description of literals see §A.2.
