
The second, and more common, form begins with two slashes (//) and extends to the end of that line of the program:

```
string idNumber; // Identification number of the aircraft
```

The compiler ignores anything after the two slashes.

Writing fully commented programs is good programming style. A comment should appear at the beginning of a program to explain what the program does:

```
// This program computes the weight and balance of a Beechcraft
// Starship-1 airplane, given the amount of fuel, number of
// passengers, and weight of luggage in fore and aft storage.
// It assumes that there are two pilots and a standard complement
// of equipment, and that passengers weigh 170 pounds each.
```

Another good place for comments is in constant and variable declarations, where the comments explain how each identifier is used. In addition, comments should introduce each major step in a long program and should explain anything that is unusual or difficult to read (for example, a lengthy formula).

It is important to make your comments concise and to arrange them in the program so that they are easy to see and it is clear what they refer to. If comments are too long or crowd the statements in the program, they make the program more difficult to read—just the opposite of what you intended!

- 2.1.1 What is the name of the one function that every C++ program must have? (p. 44)
- 2.1.2 What is the purpose of a metalanguage? (p. 47)
- 2.1.3 What is a data type? (p. 50)
- 2.1.4 Use the following syntax template to decide if the string "C++ 6th edition" is a valid "Sentence." (pp. 47–48)
  Sentence
  { Letter
    Digit
    ...
    Space
    + } ?
- 2.1.5 Which of the following are valid C++ identifiers? (pp. 49–50)
  Hello Bob 6th-edition C++ maximum all_4_one
- 2.1.6 The only difference between a variable declaration and a constant declaration is that the reserved word const precedes the declaration. True or false? (pp. 55–56)
- 2.1.7 The reserved words listed in Appendix A cannot be used as identifiers. True or false? (p. 49)
- 2.1.8 Write a statement to assign the letter "A" to the char variable initial. (pp. 57–60)

- 2.1.9 What value is stored in the variable `name` by the following statement? (pp. 57–60)
  `name = "Alexander" + " Q. " + "Smith";`
- 2.1.10 Write a statement that sends the value in variable `name` to the stream `cout`. (pp. 60–62)
- 2.1.11 What is printed by the following statement, given the value assigned to `name` in Exercise 2.1.10? (pp. 60–62)
  `cout << name << " Jr." << endl;`
- 2.1.12 What are the two ways to write comments in C++? (pp. 62–63)

## 2.2 Program Construction

We have looked at basic elements of C++ programs: identifiers, declarations, variables, constants, expressions, statements, and comments. Now let's see how to collect these elements into a program. As you saw earlier, C++ programs are made up of functions, one of which must be named `main`. A program also can have declarations that lie outside of any function. The syntax template for a program looks like this:

![](img/072322c3be4443731901ac3fb2a79d1a_91_0.png)

A function definition consists of the function heading and its body, which is delimited by left and right braces:

![](img/072322c3be4443731901ac3fb2a79d1a_91_1.png)

Here's an example of a program with just one function, the `main` function:

```
// ************************************************
// PrintName program
// This program prints a name in two different formats
// ************************************************
#include <iostream>        // For cout, endl
#include <string>

using namespace std;

const string FIRST = "Herman";   // Person's first name
const string LAST = "Smith";     // Person's last name
const char   MIDDLE = 'G';       // Person's middle initial

int main()
{
   string firstLast;   // Name in first-last format
   string lastFirst;   // Name in last-first format

   firstLast = FIRST + " " + LAST;
   cout << "Name in first-last format is " << firstLast << endl;

   lastFirst = LAST + ", " + FIRST + ", ";
   cout << "Name in last-first-initial format is ";
   cout << lastFirst << MIDDLE << '.' << endl;

   return 0;
}
```

The program begins with a comment that explains what the program does. Immediately after the comment, the following lines appear:

```
#include <iostream>
#include <string>
using namespace std;
```

The #include lines instruct the C++ system to insert into our program the contents of the files named iostream and string. The first file contains information that C++ needs to output values to a stream such as cout. The second file contains information about the programmer-defined data type string. We discuss the purpose of these #include lines and the using statement a little later in the chapter.

Next comes a declaration section in which we define the constants FIRST, LAST, and MIDDLE. Comments explain how each identifier is used. The rest of the program is the function definition for our main function. The first line is the function heading: the reserved word int, the name of the function, and then opening and closing parentheses. (The parentheses inform the compiler that main is the name of a function, and not a variable or named constant.) The body of the function includes the declarations of two variables, firstLast and lastFirst, followed by a list of executable statements. The compiler translates these executable statements into machine language instructions. During the execution phase of the program, these instructions will be executed.

3. As with our earlier demonstration programs, we could have declared these constants within main. Here we place them before main as an example of what are called global declarations. We return to this topic in a later chapter.

Our main function finishes by returning 0 as the function value:

```
return 0;
```

Recall that main returns an integer value to the operating system when it completes execution. This integer value is called the exit status. On most computer systems, you return an exit status of 0 to indicate successful completion of the program; otherwise, you return a nonzero value. Here is the output from the program.

![](img/072322c3be4443731901ac3fb2a79d1a_93_0.png)

Notice how we use spacing in the PrintName program to make it easy for someone to read. We use blank lines to separate statements into related groups, and we indent the entire body of the main function. The compiler doesn't require us to format the program this way; we do so only to make it more readable. We will have more to say about formatting a program in Chapter 3.

### Blocks (Compound Statements)

The body of a function is an example of a block (or compound statement). This is the syntax template for a block:

### Block

![](img/072322c3be4443731901ac3fb2a79d1a_93_1.png)

A block is just a sequence of zero or more statements enclosed (delimited) by a { } pair.

Now we can redefine a function definition as a heading followed by a block:

### FunctionDefinition

![](img/072322c3be4443731901ac3fb2a79d1a_93_2.png)

In later chapters, when we learn how to write functions other than main, we will define the syntax of the heading in detail. In the case of the main function, the heading is simply

```
int main()
```

Here is the syntax template for a statement, limited to the C++ statements discussed in this chapter:

### Statement

![](img/072322c3be4443731901ac3fb2a79d1a_94_0.png)

A statement can be empty (the null statement). The null statement is just a semicolon (;) and looks like this:

```
;
```

It does absolutely nothing at execution time; execution just proceeds to the next statement. The null statement is not used often.

As the syntax template shows, a statement can also be a declaration, an executable statement, or even a block. The last term means that you can use an entire block wherever a single statement is allowed. In later chapters in which we introduce the syntax for branching and looping structures, this fact is very important.

We use blocks often, especially as parts of other statements. Leaving out a { } pair can dramatically change the meaning as well as the execution of a program. This is why we always indent the statements inside a block—the indentation makes a block easy to spot in a long, complicated program.

Notice in the syntax templates for the block and the statement that there is no mention of semicolons—yet the PrintName program contains many semicolons. If you look back at the templates for constant declaration, variable declaration, assignment statement, and output statement, you can see that a semicolon is required at the end of each kind of statement. However, the syntax template for the block shows no semicolon after the right brace. The rule for using semicolons in C++, then, is quite simple: Terminate each statement except a compound statement (block) with a semicolon.

One more thing about blocks and statements: According to the syntax template for a statement, a declaration is officially considered to be a statement. A declaration, therefore, can appear wherever an executable statement can. In a block, we can mix declarations and executable statements if we wish:

```
{
    char ch;
    ch = 'A';
    cout << ch;
    string str;
    str = "Hello";
    cout << str;
}
```

We prefer, however, to group the declarations together before the start of the executable statements:
