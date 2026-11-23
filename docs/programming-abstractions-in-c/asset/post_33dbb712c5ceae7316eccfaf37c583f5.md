
![](img/0b1a45d6f24e03accf8c3b950de16661_133_0.png)

16. Use the graphics library to draw a rainbow that looks something like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_133_1.png)

Starting at the top, the six stripes in the rainbow are red, orange, yellow, green, blue, and magenta, respectively; cyan makes a lovely color for the sky.

17. Use the graphics library to write a program that draws a checkerboard on the graphics window. Your picture should include the red and black pieces, as they exist at the beginning of the game, like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_133_2.png)

## Chapter 3 Strings

> Whisper music on those strings.
> — T. S. Eliot, *The Waste Land*, 1922

Up to now, most of the programming examples you have seen in this book have used numbers as their basic data type. These days, computers work less with numeric data than with **text data**, which is a generic term for information composed of individual characters. The ability of modern computers to process text data has led to the development of text messaging, electronic mail, word processing systems, online reference libraries, and a wide variety of other useful applications.

This chapter introduces the C++ `<string>` library, which provides a convenient abstraction for working with strings of characters. Having this library in your toolbox will make it much easier to write interesting applications. This chapter, however, also introduces the notion of a **class**, which is the term computer scientists have adopted for data types that support the object-oriented programming paradigm. Although C++ also defines a more primitive string type, most text-processing applications work instead with objects of a class called `string`. By working with the `string` class in this chapter, you will have a better sense of what classes are when you begin to define your own classes in Chapter 7.

### 3.1 Using strings as abstract values

Conceptually, a *string* is simply a sequence of characters. For example, the string "hello, world" is a sequence of 12 characters including ten letters, a comma, and a space. In C++, the **string** class and its associated operations are defined in the `<string>` library, and you must therefore include this library in any source file that manipulates string data.

In Chapter 1, you learned that data types are defined by two properties: a *domain* and a *set of operations*. For strings, the domain is easy to identify: the domain of type `string` is the set of all sequences of characters. The more interesting problem is to identify the appropriate set of operations. Early versions of C++ followed the lead of the older C language and offered little support for manipulating strings. The only facilities were low-level operations that required you to understand the underlying representation. The designers of C++ soon solved that problem by introducing a **string** class that enables clients to work at a more abstract level.

For the most part, you can use `string` as a primitive data type in much the same way that you use types like `int` and `double`. You can, for example, declare a variable of type `string` and assign it an initial value, much as you would with a numeric variable. When you declare a `string` variable, you typically specify its initial value as a **string literal**, which is a sequence of characters enclosed in double quotes. For example, the declaration

```
const string ALPHABET = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
```

sets the constant `ALPHABET` to a 26-character string containing the uppercase letters.

You can also use the operators >> and << to read and write data values of type string, although doing so requires some caution. For example, you could make the Hello program more conversational by rewriting the main function like this:

```
int main() {
    string name;
    cout << "Enter your name: ";
    cin >> name;
    cout << "Hello, " << name << "!" << endl;
    return 0;
}
```

This program reads a string from the user into the variable name and then includes that name as part of the greeting, as shown in the following sample run:

![](img/0b1a45d6f24e03accf8c3b950de16661_136_0.png)

This program, however, behaves in a somewhat surprising way if you enter a user's full name instead of the first name alone. For example, if I had typed my full name in response to the prompt, the sample run would look like this:

![](img/0b1a45d6f24e03accf8c3b950de16661_136_1.png)

Even though the program contains no code to take the two pieces of my name apart, it somehow still uses only my first name when it prints its greeting. How does the program know to be so colloquial?

Answering this question requires you to understand in more detail how the >> operator behaves when you use it to read a string value. Although you might expect it to read an entire line of input, the >> operator stops as soon as it hits the first whitespace character, which is defined to be any character that appears as blank space on the display screen. The most common whitespace character is the space character itself, but the set of whitespace characters also includes tabs and the characters that mark the end of a line.

If you want to read a string that contains whitespace characters, you can’t use the >> operator. The standard approach is to call the function

```
getline(cin, str);
```

which reads an entire line from the console input stream cin into the variable str, which is passed by reference. It is, however, often more convenient use the getline function introduced at the end of Chapter 1, which displays a prompt on the console, waits for the user to enter a line, and then returns the entire input line to the caller. Incorporating the getline function into the HelloName program gives rise to the code shown in Figure 3-1 and enables the program to display the full name of the user, as follows:

![](img/0b1a45d6f24e03accf8c3b950de16661_137_0.png)

In practice, reading a complete line is a much more common operation than reading a substring bounded by whitespace characters. As a result, programs that need to read a string from the user are far more likely to use the getline function than the >> operator.

FIGURE 3-1 An interactive version of the “Hello World” program

```
/*
 * File: HelloName.cpp
 * ------------------
 * This program extends the classic "Hello world" program by asking
 * the user for a name, which is then used as part of the greeting.
 * This version of the program reads a complete line into name and
 * not just the first word.
 */

#include <iostream>
#include <string>
#include "simpio.h"
using namespace std;

int main() {
   string name = getLine("Enter your full name: ");
   cout << "Hello, " << name << "!" << endl;
   return 0;
}
```

### 3.2 String operations

If you need to perform more complex operations using the `<string>` library, you will discover that the data type `string` doesn't behave in precisely the same way that more traditional types do. One of the major differences is in the syntax used to invoke function calls. For example, if you were assured that the `<string>` library exports a function named `length`, you might imagine that the way to determine the length of a string `str` would be to use a statement like this:

```
int nChars = length(str);
```

![](img/0b1a45d6f24e03accf8c3b950de16661_138_0.png)

As the bug icon emphasizes, this statement is incorrect in C++. The problem with this expression is that the data type `string` is not a traditional type but is instead an example of a `class`, which is probably easiest to define informally as a template that describes a set of values together with an associated set of operations. In the language of object-oriented programming, the values that belong to a class are called `objects`. A single class can give rise to many different objects; each such object is said to be an `instance` of that class.

The operations that apply to instances of a class are called `methods`. In C++, methods look and behave much like traditional functions, although it helps to give them a new name to emphasize that there are differences. Unlike functions, methods are tightly coupled to the class to which they belong. In cases where it is useful to emphasize the distinction, traditional functions are sometimes called `free functions` because they are not bound to a particular class.

In the object-oriented world, objects communicate by sending information and requests from one object to another. Collectively, these transmissions are called `messages`. The act of sending a message corresponds to having one object invoke a method that belongs to a different object. For consistency with the conceptual model of sending messages, the object that initiates the method is called the `sender`, and the object that is the target of that transmission is called the `receiver`. In C++, sending a message is specified using the following syntax:

```
receiver.name(arguments)
```

The object-oriented version of the statement that sets `nChars` to the length of the string object `str` is therefore

```
int nChars = str.length();
```

Table 3-1 lists the most common methods exported by the `<string>` library, all of which use the receiver syntax.
