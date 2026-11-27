
Some programmers resist putting more than just a few comments in their source code. After all, it may seem like enough work to type the parts of the program that actually do something. It is crucial, however, that you develop the habit of thoroughly annotating your code with descriptive comments. It might take extra time now, but it will almost certainly save time in the future.

Imagine writing a program of medium complexity with about 8,000 to 10,000 lines of C++ code. Once you have written the code and satisfactorily debugged it, you happily put it away and move on to the next project. Ten months later you are asked to make a modification to the program (or perhaps you discover a nasty bug that you must pull out the massive pile of paper that contains your source code and stare at thousands of statements only to discover they now make no sense at all). You find yourself with no choice but to spend days or weeks trying to figure out what you had left some notes yourself explaining all the program's nuances and oddities. But it's too late now. All that's left to do is decide what will take less time: figuring out the old program or completely rewriting it!

This scenario might sound extreme, but it's one you don't want to happen to you. Real-world programs are big and complex. Thoroughly documenting your program makes it easier for others to understand the work of other programmers who may have to read your code in the future. In addition to telling what the program does and describing the purpose of variables, comments can also be used to explain complex procedures in your code and to provide information such as when the program was written or last modified.

### Single Line Comments

You have already seen one way to place comments in a C++ program. As was illustrated in Program 2-20, you simply place two forward slashes (//) where you want the comment to begin. The compiler ignores everything from that point to the end of the line.

### Multi-Line Comments

The second type of comment in C++ is the multi-line comment. Multi-line comments start with /* (a forward slash followed by an asterisk) and end with */ (an asterisk followed by a forward slash). Everything between these symbols is ignored by the compiler. Program 2-21 illustrates the use of both a multi-line comment and single line comments. The multi-line comment starts on line 1 with the /* symbol, and ends on line 6 with the */ symbol.

### Program 2-21

```
1 // This program calculates gross pay.
2 #include <iostream.h>
3
4 int main()
5 {
6    double hours, rate, pay;
7
8    // Get the number of hours worked.
9    cout << "How many hours did you work? ";
10   cin >> hours;
11
12   // Get the hourly pay rate.
13   cout << "How much do you get paid per hour? ";
14   cin >> rate;
15
16   // Calculate the gross pay.
17   pay = hours * rate;
18
19   // Display the gross pay.
20   cout << "You have earned $" << pay << endl;
21
22   return 0;
23 }
```

Notice that unlike a comment started with //, a multi-line comment can span several lines. This makes it more convenient to write large blocks of comments because you do not have to mark every line. On the other hand, the multi-line comment is inconvenient for writing single line comments because you must type both a beginning and ending comment symbol.

![](img/c9f24889fd2f47832bbfd58a740f2229_155_0.png)

NOTE: Many programmers use a combination of single line comments and multi-line comments, as illustrated in the previous sample program. Convenience usually dictates which style to use.

When using multi-line comments:

- Be careful not to reverse the beginning symbol with the ending symbol.
- Be sure not to forget the ending symbol.

Both of these mistakes can be difficult to track down, and will prevent the program from compiling correctly.

## 2.17 Focus on Software Engineering: Programming Style

CONCEPT: Programming style refers to the way a programmer uses identifiers, spaces, tabs, blank lines, and punctuation characters to visually arrange a program's source code. These are some, but not all, of the elements of programming style.

In Chapter 1 you learned that syntax rules govern the way a language may be used. The syntax rules of C++ dictate how and where to place key words, operators, and punctuation in a program. The compiler's job is to check for syntax errors and, if there are none, to generate object code.

When the compiler reads a program it processes it as one long stream of characters. The compiler is not influenced by whether each statement is on a separate line, or whether spaces separate operators from operands. Humans, on the other hand, find it difficult to read programs that aren't written in a visually pleasing manner. Consider Program 2-22 for example.

```
Program 2-22
// This program calculates stock profit.
#include <iostream>
using namespace std;

int main()
{
   double shares, // Number of shares
          sharePrice, // Price per share
          profit; // Total profit

   shares = 1000;
   sharePrice = 45.50;
   profit = shares * sharePrice;

   cout << "You made $" << profit << endl;
   return 0;
}
Program Output
There were 100 shares sold at $14.67 per share.
```

Although the program is syntactically correct (it doesn't violate any rules of C++), it is difficult to read. The same program is shown in Program 2-23, written in a more reasonable style.

```
Program 2-23
// This program is visually arranged to make it readable.
#include <iostream>
using namespace std;

int main()
{
   double shares = 1000.0,
          sharePrice = 45.50,
          profit;

   profit = shares * sharePrice;

   cout << "There were " << shares << " shares sold at $";
   cout << sharePrice << " per share.\n";
   return 0;
}
Program Output
There were 1000 shares sold at $45.5 per share.
```

Programming style refers to the way source code is visually arranged. Ideally, it is a consistent method of putting spaces and indentions in a program so visual cues are created. These cues quickly tell a programmer important information about a program.

For example, notice in Program 2-23 that the opening and closing braces of the `main` function align and inside the braces each line is indented. It is a common C++ style to indent all the lines inside a set of braces. You will also notice the blank line between the variable definitions and the `cout` statements. This is intended to visually separate the definitions from the executable statements.

![](img/c9f24889fd2f47832bbfd58a740f2229_157_0.png)

NOTE: Although you are free to develop your own style, you should adhere to common programming practices. By doing so, you will write programs that visually make sense to other programmers and that minimize the likelihood of errors.

Another aspect of programming style is how to handle statements that are too long to fit on one line. Because C++ is a free-flowing language, it is possible to spread a statement over several lines. For example, here is a cout statement that uses four lines:

```
cout << "The Fahrenheit temperature is "
     << fahrenheit
     << " and the Celsius temperature is "
     << celsius << endl;
```

This statement works just as if it were typed on one line. You have already seen variable definitions treated similarly:

```
int fahrenheit,
    celsius;
```

Other issues related to programming style will be presented throughout the book.

## 2.18 Tying It All Together: Smile!

With just the little bit of C++ covered so far, you can print pictures using cout statements. Here is the code to make a simple smiley face. Try it

```
Program 2-24

// This program prints a simple smiley face.
#include <iostream>
using namespace std;

int main()
{
   cout << "\n\n\n";
   cout << "   ^__^   \n";
   cout << "  (oo)\\_______ \n";
   cout << "  (__)\\       )\/\\ \n";
   cout << "      ||----w |\n";
   cout << "      ||     ||\n";
   return 0;
}
```

Now try revising Program 2-24 to make faces like these.

![](img/c9f24889fd2f47832bbfd58a740f2229_158_0.png)

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer
