
```cpp
#include <iostream>
using namespace std;
// ...
char name[21];
cin >> name;
```

Suppose this code segment is embedded in a correct program. What is the longest name that can be entered into the string variable name?

## 6.3 CHARACTER I/O

> Polonius: What do you read, my lord?
> Hamlet: Words, words, words.
> WILLIAM SHAKESPEARE, Hamlet

All data is input and output as character data. When your program outputs the number 10, it is really the two characters '1' and '0' that are output. Similarly, when the user wants to type in the number 10, he or she types in the character '1' followed by the character '0'. Whether the computer interprets this 10 as two characters or as the number 10 depends on how your program is written. But, however your program is written, the computer hardware is always reading the characters '1' and '0', not the number 10. This conversion between characters and numbers is usually done automatically so that you need not think about such detail. Sometimes, however, all this automatic help gets in the way. Therefore, C++ provides some low-level facilities for input and output of character data. These low-level facilities include no automatic conversions. This allows you to bypass the automatic facilities and do input/output in absolutely any way you want. You could even write input and output functions that read and write numbers in Roman numeral notation, if you wanted to be so perverse.

### The Member Functions get and put

The function get allows your program to read in one character of input and store it in a variable of type char. Every input stream, whether it is an input-file stream or the stream cin, has get as a member function. We will describe get as a member function of the stream cin, but it behaves in exactly the same way for input-file streams as it does for cin, so you can apply all that we say about get to input-file streams as well as to the stream cin.

Before now, we have used cin with the extraction operator >> in order to read a character of input (or any other input, for that matter). When you use the extraction operator >>, as we have been doing, some things are done for you automatically, such as skipping blanks. With the member function get, nothing is done automatically. If you want, for example, to skip over blanks using cin.get, you must write code to read and discard the blanks.

The member function get takes one argument, which should be a variable of type char. That argument receives the input character that is read from the input stream. For example, the following reads in the next character from the keyboard and stores it in the variable next_symbol:

```cpp
char next_symbol;
cin.get(next_symbol);
```

It is important to note that your program can read any character in this way. If the next input character is a blank, this code will not skip over the blank, but will read the blank and set the value of next_symbol equal to the blank character. If the next character is the new-line character '\n', that is, if the program has just reached the end of an input line, then the call to cin.get shown earlier sets the value of next_symbol equal to '\n'.

Although we write it as two symbols, '\n' is just a single character in C++. With the member function get, the character '\n' can be input and output just like any other character. For example, suppose your program contains the following code:

```cpp
char c1, c2, c3;
cin.get(c1);
cin.get(c2);
cin.get(c3);
```

and suppose you type in the following two lines of input to be read by this code:

```
AB
CD
```

That is, suppose you type AB followed by Return and then CD followed by Return. As you would expect, the value of c1 is set to 'A' and the value of c2 is set to 'B'. That's nothing new. But when this code fills the variable c3, things are different from what they would be if you had used the extraction operator >> instead of the member function get. When this code is executed on the input shown, the value of c3 is set to '\n'; that is, the value of c3 is set equal to the new-line character. The variable c3 is not set equal to 'C'.

One thing you can do with the member function get is to have your program detect the end of a line. The following loop will read a line of input and stop after passing the new-line character '\n'. Then, any subsequent input will be read from the beginning of the next line. For this first example, we have simply echoed the input, but the same technique would allow you to do whatever you want with the input:

```cpp
cout << "Enter a line of input and I will echo it:\n";
char symbol;
do
{
 cin.get(symbol);
 cout << symbol;
} while (symbol != '\n');
cout << "That's all for this demonstration.";
```

This loop will read any line of input and echo it exactly, including blanks. The following is a sample dialogue produced by this code:

```
Enter a line of input and I will echo it:
Do Be Do 1 2 34
Do Be Do 1 2 34
That's all for this demonstration.
```

Notice that the new-line character '\n' is both read and output. Since '\n' is output, the string that begins with the word "That's" is on a new line.

### The Member Function get

Every input stream has a member function named get that can be used to read one character of input. Unlike the extraction operator >>, get reads the next input character, no matter what that character is. In particular, get reads a blank or the new-line character '\n' if either of these is the next input character. The function get takes one argument, which should be a variable of type char. When get is called, the next input character is read and the argument variable (called Char_Variable below) has its value set equal to this input character.

### SYNTAX

```cpp
Input_Stream.get(Char_Variable);
```

### EXAMPLE

```cpp
char next_symbol;
cin.get(next_symbol);
```

If you wish to use get to read from a file, you use an input-file stream in place of the stream cin. For example, if in_stream is an input stream for a file, then the following reads one character from the input file and places the character in the char variable next_symbol:

```cpp
in_stream.get(next_symbol);
```

Before you can use get with an input-file stream such as in_stream, your program must first connect the stream to the input file with a call to open.

### '\n' and "\n"

'\n' and "\n" sometimes seem like the same thing. In a cout statement, they produce the same effect, but they cannot be used interchangeably in all situations. '\n' is a value of type char and can be stored in a variable of type char. On the other hand, "\n" is a string that happens to be made up of exactly one character. Thus, "\n" is not of type char and cannot be stored in a variable of type char.

The member function put is analogous to the member function get except that it is used for output rather than input. put allows your program to output one character. The member function put takes one argument, which should be an expression of type char, such as a constant or a variable of type char. The value of the argument is output to the stream when the function is called. For example, the following outputs the letter 'a' to the screen:

```cpp
cout.put('a');
```

The function cout.put does not allow you to do anything you could not do by using the methods we discussed previously, but we include it for completeness.

If your program uses cin.get or cout.put, then just as with other uses of cin and cout, your program should include the following directive:

```cpp
#include <iostream>
```

Similarly, if your program uses get for an input-file stream or put for an output-file stream, then just as with any other file I/O, your program should contain the following directive:

```cpp
#include <fstream>
```

### The Member Function put

Every output stream has a member function named put, which takes one argument which should be an expression of type char. When the member function put is called, the value of its argument (called Char_Expression below) is output to the output stream.

### SYNTAX

```cpp
Output_Stream.put(Char_Expression);
```

(continued)
