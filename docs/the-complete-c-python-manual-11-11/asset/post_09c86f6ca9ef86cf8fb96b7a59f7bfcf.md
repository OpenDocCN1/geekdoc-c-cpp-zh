
## Beginner Python Mistakes

Python is a relatively easy language to get started in where there's plenty of room for the beginner to find their programming feet. However, as with any other programming language, it can be easy to make common mistakes that'll stop your code from running.

### DEF BEGINNER(MISTAKES=10)

Here are ten common Python programming mistakes most beginners find themselves making. Being able to identify these mistakes will save you headaches in the future.

### VERSIONS

To add to the confusion that most beginners already face when coming into programming, Python has two live versions of its language available to download and use. There is Python version 2.7.x and Python 3.6.x. The 3.6.x version is the most recent, and the one we'd recommend starting. But, version 2.7.x code doesn't always work with 3.6.x code and vice versa.

![](img/140ffc487d82ceeb0aea36a604da7885_139_0.png)

### INDENTS, TABS AND SPACES

Python uses precise indentations when displaying its code. The indents mean that the code in that section is a part of the previous statement, and not something linked with another part of the code. Use four spaces to create an indent, not the Tab key.

```
>>> four == 4
True
>>> if four == 4:
...     print 'four'
...     print 'hello'
...     print 'there'
  File "<stdin>", line 4
    print 'there'
        ^
IndentationError: unexpected indent
>>> 
>>> if four == 4:
...     print 'four'
...     print 'hello'
... print 'there'
  File "<stdin>", line 5
    print 'there'
        ^
IndentationError: unexpected indent
>>> 
>>> if four == 4:
...     print 'four'
...     print 'hello'
...     print 'there'
... 
four
hello
there
>>> 
```

### THE INTERNET

Every programmer has and does at some point go on the Internet and copy some code to insert into their own routines. There's nothing wrong with using others' code, but you need to know how the code works and what it does before you go blindly running it on your own computer.

![](img/140ffc487d82ceeb0aea36a604da7885_139_1.png)

### COMMENTING

Again we mention commenting. It's a hugely important factor in programming, even if you're the only one who is ever going to view the code, you need to add comments as to what's going on. Is this function where you lose a life? Write a comment and help you, or anyone else, see what's going on.

```
# set up pygame
pygame.init()

# set up the window
WINDOWWIDTH = 500
WINDOWHEIGHT = 500
windowSurface = pygame.display.set_mode((WINDOWWIDTH, WINDOWHEIGHT), 0, 32)
pygame.display.set_caption('Hello world!')

# set up movement variables
moveLeft = False
moveRight = False
moveUp = False
moveDown = False

# set up direction variables
DOWNLEFT = 1
```

## COUNTING LOOPS

Remember that in Python a loop doesn't count the last number you specify in a range. So if you wanted the loop to count from 1 to 10, then you will need to use:

```
n = list(range(1, 11))
```

Which will return 1 to 10.

![](img/140ffc487d82ceeb0aea36a604da7885_140_0.png)

## COLONS

It's common for beginners to forget to add a colon to the end of a structural statement, such as:

```
class Hangman:
    def guess(self, letter):
```

And so on. The colon is what separates the code, and creates the indents to which the following code belongs to.

![](img/140ffc487d82ceeb0aea36a604da7885_140_1.png)

## CASE SENSITIVE

Python is a case sensitive programming language, so you will need to check any variables you assign. For example, `Lives=10` is a different variable to `lives=10`, calling the wrong variable in your code can have unexpected results.

![](img/140ffc487d82ceeb0aea36a604da7885_140_2.png)

## OPERATORS

Using the wrong operator is also a common mistake to make. When you're performing a comparison between two values, for example, you need to use the equality operator (a double equals, ==). Using a single equal (=) is an assignment operator that places a value to a variable (such as, lives=10).

![](img/140ffc487d82ceeb0aea36a604da7885_140_3.png)

## BRACKETS

Everyone forgets to include that extra bracket they should have added to the end of the statement. Python relies on the routine having an equal amount of closed brackets to open brackets, so any errors in your code could be due to you forgetting to count your brackets; including square brackets.

![](img/140ffc487d82ceeb0aea36a604da7885_140_4.png)

## OPERATING SYSTEMS

Writing code for multiple platforms is difficult, especially when you start to utilise the external commands of the operating system. For example, if your code calls for the screen to be cleared, then for Windows you would use `cls`. Whereas, for Linux you need to use `clear`. You need to solve this by capturing the error and issuing it with an alternative command.

![](img/140ffc487d82ceeb0aea36a604da7885_140_5.png)

## Beginner C++ Mistakes

There are many pitfalls the C++ developer can encounter, especially as this is a more complex and often unforgiving language to master. Beginners need to take C++ a step at a time and digest what they've learned before moving on.

### VOID(C++, MISTAKES)

Admittedly it's not just C++ beginners that make the kinds of errors we outline on these pages, even hardened coders are prone to the odd mishap here and there. Here are some common issues to try and avoid.

### UNDECLARED IDENTIFIERS

A common C++ mistake, and to be honest a common mistake with most programming languages, is when you try and output a variable that doesn't exist. Displaying the value of x on-screen is fine but not if you haven't told the compiler what the value of x is to begin with.

![](img/140ffc487d82ceeb0aea36a604da7885_141_0.png)

### STD NAMESPACE

Referencing the Standard Library is common for beginners throughout their code, but if you miss the `std::` element of a statement, your code errors out when compiling. You can combat this by adding:

```cpp
using namespace std;

#ifdef __INCLUDE_PART__
#include <iostream>
using namespace std;

int main()
{
    int a, b, c, d;
    a=10;
    b=20;
    c=30;
    d=40;

    cout << a, b, c, d;
}
```

### SEMICOLONS

Remember that each line of a C++ program must end with a semicolon. If it doesn't then the compiler treats the line with the missing semicolon as the same line with the next semicolon on. This creates all manner of problems when trying to compile, so don't forget those semicolons.

![](img/140ffc487d82ceeb0aea36a604da7885_141_1.png)

### GCC OR G++

If you're compiling in Linux then you will no doubt come across gcc and g++. In short, gcc is the Gnu Compiler Collection (or Gnu C Compiler as it used to be called) and g++ is the Gnu++ (the C++ version) of the compiler. If you're compiling C++ then you need to use g++, as the incorrect compiler drivers will be used.

![](img/140ffc487d82ceeb0aea36a604da7885_141_2.png)

## COMMENTS (AGAIN)

Indeed the mistake of never making any comments on code is back once more. As we've previously mentioned, the lack of readable identifiers throughout the code makes it very difficult to look back at how it worked, for both you and someone else. Use more comments.

![](img/140ffc487d82ceeb0aea36a604da7885_142_0.png)

## QUOTES

Missing quotes is a common mistake to make, for every level of user. Remember that quotes need to encase strings and anything that's going to be outputted to the screen or into a file, for example. Most compiler errors are due to missing quotes in the code.

![](img/140ffc487d82ceeb0aea36a604da7885_142_1.png)

## EXTRA SEMICOLONS

While it's necessary to have a semicolon at the end of every C++ line, there are some exceptions to the rule. Semicolons need to be at the end of every complete statement but some lines of code aren't complete statements. Such as:

```
#include
<iostream>
using namespace std;
int main()
switch
lines
```

If it sounds confusing don't worry, the compiler lets you know where you went wrong.

![](img/140ffc487d82ceeb0aea36a604da7885_142_2.png)

## TOO MANY BRACES

The braces, or curly brackets, are beginning and ending markers around blocks of code. So for every { you must have a }. Often it's easy to include or miss out one or the other facing brace when writing code, usually when writing in a text editor, as an IDE adds them for you.

![](img/140ffc487d82ceeb0aea36a604da7885_142_3.png)

## INITIALISE VARIABLES

In C++ variables aren't initialised to zero by default. This means if you create a variable called x then, potentially, it is given a random number from 0 to 18,446,744,073,709,551,616, which can be difficult to include in an equation. When creating a variable, give it the value of zero to begin with: x=0.

![](img/140ffc487d82ceeb0aea36a604da7885_142_4.png)

## A.OUT

A common mistake when compiling in Linux is forgetting to name your C++ code post compiling. When you compile from the Terminal, you enter:

```
g++ code.cpp
```

This compiles the code in the file code.cpp and create an .out file that can be executed with ./a.out. However, if you already have code in a.out then it's overwritten. Use:

```
g++ code.cpp -o nameofprogram
```

![](img/140ffc487d82ceeb0aea36a604da7885_142_5.png)
