
## Program 2-20 (continued)

```
// Calculate total wages
totalWages = regularWages + overtimeWages;
// Display total wages
cout << "Wages for this week are $" << totalWages << endl;
return 0;
}
```

### Program Output

```
Wages for this week are $1003.8
```

Notice that the output displays the wages as $1003.8, with just one digit after the decimal point. In Chapter 3 you will learn to format output so you can control how it displays.

Here is a program that illustrates two additional arithmetic operators. It uses integer division and the modulus operator to convert seconds into minutes and seconds.

## Program 2-21

```cpp
// This program converts seconds to minutes and seconds.
// It uses integer division and the modulus operator.
#include <iostream>
using namespace std;

int main()
{
   int totalSeconds = 125,       // Number of seconds to be converted
       minutes,                  // Number of minutes in totalSeconds
       seconds;                  // Number of seconds remaining

   // Calculate the number of minutes
   minutes = totalSeconds / 60;

   // Calculate the remaining seconds
   seconds = totalSeconds % 60;

   // Display the results
   cout << totalSeconds << " seconds is equivalent to ";
   cout << minutes << " minutes and " << seconds << " seconds. \n";
   return 0;
}
```

### Program Output

```
125 seconds is equivalent to 2 minutes and 5 seconds.
```

## Checkpoint

- 2.25 Is the following assignment statement valid or invalid? If it is invalid, why?

  `72 = amount;`

- 2.26 What is wrong with the following program? How would you correct it?

```cpp
#include <iostream>
using namespace std;
int main()
{
   critter = 62.7;
   double critter;
   cout << critter << endl;
   return 0;
}
```

- 2.27 What will be assigned to x in each of the following statements?

x = 8 + 3;
x = 8 - 3;
x = 8 * 3;
x = 8 % 3;

- 2.28 Is the following an example of integer division or floating-point division? What value will be displayed?

cout << 16 / 3;

## 2.16 Comments

**CONCEPT:** Comments are notes of explanation that document lines or sections of a program.

It may surprise you that one of the most important parts of a program has absolutely no impact on the way it runs. We are speaking, of course, of the comments. Comments are part of the program, but the compiler ignores them. They are intended for people who may be reading the source code.

Some programmers resist putting more than just a few comments in their source code. After all, it may seem like enough work to type the parts of the program that actually do something. It is crucial, however, that you develop the habit of thoroughly annotating your code with descriptive comments. It might take extra time now, but it will almost certainly save time in the future.

Imagine writing a program of medium complexity with about 8,000 to 10,000 lines of C++ code. Once you have written the code and satisfactorily debugged it, you happily put it away and move on to the next project. Ten months later you are asked to make a modification to the program (or worse, track down and fix an elusive bug). You pull out the massive pile of paper that contains your source code and stare at thousands of statements only to discover they now make no sense at all. You find variables with names like z2, and you can’t remember what they are for. If only you had left some notes to yourself explaining all the program's nuances and oddities. But it's too late now. All that's left to do is decide what will take less time: figuring out the old program or completely rewriting it!

This scenario might sound extreme, but it's one you don't want to happen to you. Real-world programs are big and complex. Thoroughly documented programs will make your life easier, not to mention the work of other programmers who may have to read your code in the future. In addition to telling what the program does and describing the purpose of variables, comments can also be used to explain complex procedures in your code and to provide information such as who wrote the program and when it was written or last modified.

### Single Line Comments

You have already seen one way to place comments in a C++ program. As illustrated in programs throughout this chapter, you simply place two forward slashes (//) where you want the comment to begin. The compiler ignores everything from that point to the end of the line. This is called a single line comment.

### Multi-Line Comments

The second type of comment in C++ is the multi-line comment. Multi-line comments start with /* (a forward slash followed by an asterisk) and end with */ (an asterisk followed by a forward slash). Everything between these markers is ignored. Program 2-22 illustrates the use of both a multi-line comment and single line comments. The multi-line comment starts on line 1 with the /* symbol, and ends on line 6 with the */ symbol.

```cpp
1 /*
2 PROGRAM: Payroll.cpp
3 Written by Herbert Dorfmann
4 This program calculates company payroll
5 Last modified: 8/20/2012
6 */
7 #include <iostream>
8 using namespace std;
9
10 int main()
11 {
12 int employeeID; // Employee ID number
13 double payRate; // Employees hourly pay rate
14 double hours; // Hours employee worked this week
(The remainder of this program is left out.)
```

Notice that unlike a comment started with //, a multi-line comment can span several lines. This makes it more convenient to write large blocks of comments because you do not have to mark every line. On the other hand, the multi-line comment is inconvenient for writing single line comments because you must type both a beginning and ending comment symbol.

> NOTE: Many programmers use a combination of single line comments and multi-line comments, as illustrated in the previous sample program. Convenience usually dictates which style to use.

When using multi-line comments:

- Be careful not to reverse the beginning symbol with the ending symbol.
- Be sure not to forget the ending symbol.

Both of these mistakes can be difficult to track down and will prevent the program from compiling correctly.

## 2.17 Programming Style

CONCEPT: Programming style refers to the way a programmer uses identifiers, spaces, tabs, blank lines, and punctuation characters to visually arrange a program’s source code. These are some, but not all, of the elements of programming style.

In Chapter 1 you learned that syntax rules govern the way a language may be used. The syntax rules of C++ dictate how and where to place key words, semicolons, commas, braces, and other components of the language. The compiler’s job is to check for syntax errors and, if there are none, to generate object code.

When the compiler reads a program it processes it as one long stream of characters. The compiler is not influenced by whether each statement is on a separate line, or whether spaces separate operators from operands. Humans, on the other hand, find it difficult to read programs that aren’t written in a visually pleasing manner. Consider Program 2-23 for example.

## Program 2-23

```cpp
1 #include <iostream>
2 using namespace std;int main(){double shares=220.0;double
3 avgPrice=14.67;cout
4 <<"There were "<<shares<<" shares sold at $"<<avgPrice<<
5 " per share.\n";return 0;}
```

### Program Output

There were 220 shares sold at $14.67 per share.

Although the program is syntactically correct (it doesn’t violate any rules of C++), it is difficult to read. The same program is shown in Program 2-24, written in a clearer style.

## Program 2-24

```cpp
1 // This program is visually arranged to make it readable.
2 #include <iostream>
3 using namespace std;
4
int main()
{
   double shares = 220.0;
   double avgPrice = 14.67;
   cout << "There were " << shares << " shares sold at $";
   cout << avgPrice << " per share.\n";
   return 0;
}
```

### Program Output

There were 220 shares sold at $14.67 per share.

Programming style refers to the way source code is visually arranged. Ideally, it is a consistent method of putting spaces and indentions in a program so visual cues are created. These cues quickly tell a programmer important information about a program.

For example, notice in Program 2-24 that the opening and closing braces of the main function align and inside the braces each line is indented. It is a common C++ style to indent all the lines inside a set of braces. You will also notice the blank line between the variable definitions and the cout statements. This is intended to visually separate the definitions from the executable statements.

> NOTE: Although you are free to develop your own style, you should adhere to common programming practices. By doing so, you will write programs that visually make sense to other programmers and that minimize the likelihood of errors.

Another aspect of programming style is how to handle statements that are too long to fit on one line. Because C++ is a free-flowing language, it is usually possible to spread a statement over several lines. For example, here is a cout statement that uses four lines:

```
cout << "The Fahrenheit temperature is "
     << fahrenheit
     << " and the Celsius temperature is "
     << celsius << endl;
```

This statement works just as if it were typed on one line. You have already seen variable definitions treated similarly:

```
int fahrenheit,
    celsius,
    kelvin;
```

Other issues related to programming style will be presented throughout the book.
