
word int stands for "integer." It indicates that the function sends an integer value back to the operating system when it is finished executing.

Although most C++ programs have more than one function, every C++ program must have a function called main. It is the starting point of the program. If you are ever reading someone else's C++ program and want to find where it starts, just look for the function named main.

> NOTE: C++ is a case-sensitive language. That means it regards uppercase letters as being entirely different characters than their lowercase counterparts. In C++, the name of the function main must be written in all lowercase letters. C++ doesn't see "Main" the same as "main," or "INT" the same as "int." This is true for all the C++ key words.

Line 6 contains a single, solitary character:

```
{
```

This is called a left-brace, or an opening brace, and it is associated with the beginning of the function main. All the statements that make up a function are enclosed in a set of braces. If you look at the third line down from the opening brace you'll see the closing brace. Everything between the two braces is the contents of the function main.

> WARNING! Make sure you have a closing brace for every opening brace in your program!

After the opening brace you see the following statement in line 7:

```
cout << "Programming is great fun!";
```

To put it simply, this line displays a message on the screen. You will read more about cout and the << operator later in this chapter. The message "Programming is great fun!" is printed without the quotation marks. In programming terms, the group of characters inside the quotation marks is called a string literal or string constant.

> NOTE: This is the only line in the program that causes anything to be printed on the screen. The other lines, like #include <iostream> and int main(), are necessary for the framework of your program, but they do not cause any screen output. A program is a set of instructions for the computer. If something is to be displayed on the screen, you must use a programming statement for that purpose.

At the end of the line is a semicolon. Just as a period marks the end of a sentence, a semicolon marks the end of a complete statement in C++. Comments are ignored by the compiler, so the semicolon isn't required at the end of a comment. Preprocessor directives, like #include statements, simply end at the end of the line and never require semicolons. The beginning of a function, like int main(), is not a complete statement, so you don't place a semicolon there either.

It might seem that the rules for where to put a semicolon are not clear at all. Rather than worry about it now, just concentrate on learning the parts of a program. You'll soon get a feel for where you should and should not use semicolons.

Line 8 reads:

```
return 0;
```

This sends the integer value 0 back to the operating system upon the program's completion. The value 0 usually indicates that a program executed successfully.

Line 9 contains the closing brace:

```
}
```

This brace marks the end of the main function. Since main is the only function in this program, it also marks the end of the program.

In the sample program you encountered several sets of special characters. Table 1 provides a short summary of how they were used.

## Table 1 Special Characters

| Character | Name | Description |
| :--- | :--- | :--- |
| // | Double slash | Marks the beginning of a comment. |
| # | Pound sign | Marks the beginning of a preprocessor directive. |
| < > | Opening and closing brackets | Encloses a filename when used with the #include directive. |
| ( ) | Opening and closing parentheses | Used in naming a function, as in int main() |
| { } | Opening and closing braces | Encloses a group of statements, such as the contents of a function. |
| " " | Opening and closing quotation marks | Encloses a string of characters, such as a message that is to be printed on the screen. |
| ; | Semicolon | Marks the end of a complete programming statement. |

## Checkpoint

- The following C++ program will not compile because the lines have been mixed up.

```
int main()
}
// A crazy mixed up program
return 0;
#include <iostream>
cout << "In 1492 Columbus sailed the ocean blue.";
{
using namespace std;
```

When the lines are properly arranged the program should display the following on the screen:

In 1492 Columbus sailed the ocean blue.

Rearrange the lines in the correct order. Test the program by entering it on the computer, compiling it, and running it.

## 2 The cout Object

**CONCEPT:** Use the cout object to display information on the computer's screen.

In this section you will learn to write programs that produce output on the screen. The simplest type of screen output that a program can display is console output, which is merely plain text. The word console is an old computer term. It comes from the days when a computer operator interacted with the system by typing at a terminal. The terminal, which consisted of a simple screen and keyboard, was known as the console.

On modern computers, running graphical operating systems such as Windows or Mac OS X, console output is usually displayed in a window such as the one shown in Figure 1. In C++ you use the cout object to produce console output. (You can think of the word cout as meaning console output.)

### Figure 1 A Console Window

![](img/ea048bc65e8ee21d98a0fbb890f80641_37_0.png)

cout is classified as a stream object, which means it works with streams of data. To print a message on the screen, you send a stream of characters to cout. Let's look at line 7 from Program 1:

```
cout << "Programming is great fun!";
```

Notice that the << operator is used to send the string "Programming is great fun!" to cout. When the << symbol is used this way, it is called the stream insertion operator. The item immediately to the right of the operator is sent to cout and then displayed on the screen.

The stream insertion operator is always written as two less-than signs with no space between them. Because you are using it to send a stream of data to the cout object, you can think of the stream insertion operator as an arrow that must point toward cout. This is illustrated in Figure 2.

Program 2 is another way to write the same program.

![](img/ea048bc65e8ee21d98a0fbb890f80641_37_1.png)

```
cout << "Programming is great fun!";
   Think of the stream insertion operator as an
   arrow that points toward cout.
cout << "Programming is great fun!";
```

### Program 2

```
// A simple C++ program
#include <iostream>
using namespace std;
int main()
{
    cout << "Programming is " << "great fun!";
    return 0;
}
```

### Program Output

Programming is great fun!

As you can see, the stream-insertion operator can be used to send more than one item to cout. The output of this program is identical to that of Program 1. Program 3 shows yet another way to accomplish the same thing.

### Program 3

```
// A simple C++ program
#include <iostream>
using namespace std;
int main()
{
    cout << "Programming is ";
    cout << "great fun!";
    return 0;
}
```

### Program Output

Programming is great fun!

An important concept to understand about Program 3 is that, although the output is broken up into two programming statements, this program will still display the message on a single line. Unless you specify otherwise, the information you send to cout is displayed in a continuous stream. Sometimes this can produce less-than-desirable results. Program 4 is an example.

The layout of the actual output looks nothing like the arrangement of the strings in the source code. First, notice there is no space displayed between the words “sellers” and “during,” or between "June:" and "Computer." cout displays messages exactly as they are sent. If spaces are to be displayed, they must appear in the strings.

### Program 4

```
// An unruly printing program
#include <iostream>
using namespace std;
int main()
{
    cout << "The following items were top sellers";
    cout << "during the month of June:";
    cout << "Computer games";
    cout << "Coffee";
    cout << "Aspirin";
    return 0;
}
```

### Program Output

The following items were top sellersduring the month of June:Computer gamesCoffeeAspirin

Second, even though the output is broken into five lines in the source code, it comes out as one long line of output. Because the output is too long to fit on one line on the screen, it wraps around to a second line when displayed. The reason the output comes out as one long line is because cout does not start a new line unless told to do so. There are two ways to instruct cout to start a new line. The first is to send cout a stream manipulator called endl (which is pronounced "end-line" or "end-L"). Program 5 is an example.

### Program 5

```
// A well-adjusted printing program
#include <iostream>
using namespace std;
int main()
{
    cout << "The following items were top sellers" << endl;
    cout << "during the month of June:" << endl;
    cout << "Computer games" << endl;
    cout << "Coffee" << endl;
    cout << "Aspirin" << endl;
    return 0;
}
```

### Program Output

The following items were top sellers
during the month of June:
Computer games
Coffee
Aspirin
