

The output statement has the following form:

![](img/2f70687b46b1c97cd2f65c31b526af4b_88_0.png)

The following output statements yield the output shown. These examples assume that the char variable ch contains the value '2', the string variable firstName contains "Marie", and the string variable lastName contains "Curie".

| Statement | What is Printed (□ means blank) |
|---|---|
| cout << ch; | 2 |
| cout << "ch = " << ch; | ch = 2 |
| cout << firstName + " " + lastName; | MarieCurie |
| cout << firstName << lastName; | MarieCurie |
| cout << "firstName << ' << lastName; | MarieCurie |
| cout << "ERROR MESSAGE"; | ERROR MESSAGE |
| cout << "Error" << ch; | Error2 |

An output statement prints literal strings exactly as they appear. To let the computer know that you want to print a literal string—and not a named constant or variable—you must remember to use double quotes to enclose the string. If you don't put quotes around a string, you'll probably get an error message (such as UNDECLARED IDENTIFIER) from the C++ compiler. If you want to print a string that includes a double quote, you must type a backslash (\) character and a double quote, with no space between them, in the string. For example, to print the characters

All "Butch" Jones

the output statement would look like this:

```
cout << "All \"Butch\" Jones";
```

To conclude this introductory look at C++ output, we should mention how to terminate an output line. Normally, successive output statements cause the output to continue along the same line of the display screen. For example, the sequence

```
cout << "Hi";
cout << " there";
```

writes the following to the screen, all on the same line:

Hithere

To print the two words on separate lines, we can write this:

```
cout << "Hi" << endl;
cout << "there" << endl;
```

The output from these statements is

Hi
there

The identifier endl (meaning "end line") is a special C++ feature called a manipulator. We discuss manipulators in detail in Chapter 3. For now, the important thing to note is that endl lets us finish an output line and go on to the next line whenever we wish.

Here is a program that contains declarations, assignment statements, and output statements.

![](img/2f70687b46b1c97cd2f65c31b526af4b_89_0.png)

![](img/2f70687b46b1c97cd2f65c31b526af4b_89_1.png)

## Beyond Minimalism: Adding Comments to a Program

All you need to create a working program is the correct combination of declarations and executable statements. The compiler ignores comments, but they are of enormous help to anyone who must read the program. Comments can appear anywhere in a program except in the middle of an identifier, a reserved word, or a literal constant.

C++ comments come in two forms. The first is any sequence of characters enclosed by the /* and */. The compiler ignores anything within the pair. Here’s an example:

```
string idNumber; /* Identification number of the aircraft */
```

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

## QUICK CHECK

- 2.1.1 What is the name of the one function that every C++ program must have? (p. 46)
- 2.1.2 What is the purpose of a metalanguage? (p. 49)
- 2.1.3 What is a data type? (p. 52)
- 2.1.4 Use the following syntax template to decide if the string "C++ 6th edition" is a valid "Sentence." (pp. 49–50)

### Sentence

```
{
  Letter
  Digit
  Space ... } !
+
}
```

- 2.1.5 Which of the following are valid C++ identifiers? (pp. 51–52)
- Hello Bob 6th-edition C++ maximum all_4_one
- 2.1.6 The only difference between a variable declaration and a constant declaration is that the reserved word const precedes the declaration. True or false? (pp. 51–58)
- 2.1.7 The reserved words listed in Appendix A cannot be used as identifiers. True or false? (p. 51)
- 2.1.8 Write a statement to assign the letter "A" to the char variable initial. (pp. 59–62)
- 2.1.9 What value is stored in the variable name by the following statement? (pp. 58–62)
- name = "Alexander" + " Q. " + "Smith";
- 2.1.10 Write a statement that sends the value in variable name to the stream cout. (pp. 62–64)
- 2.1.11 What is printed by the following statement, given the value assigned to name in Exercise 10? (pp. 62–64)
- cout << name << " Jr." << endl;
- 2.1.12 What are the two ways to write comments in C++? (pp. 64–65).

## 2.2 Program Construction

We have looked at basic elements of C++ programs: identifiers, declarations, variables, constants, expressions, statements, and comments. Now let's see how to collect these elements into a program. As you saw earlier, C++ programs are made up of functions, one of which must be named main. A program also can have declarations that lie outside of any function. The syntax template for a program looks like this:

![](img/2f70687b46b1c97cd2f65c31b526af4b_91_0.png)

A function definition consists of the function heading and its body, which is delimited by left and right braces:

![](img/2f70687b46b1c97cd2f65c31b526af4b_91_1.png)

Here's an example of a program with just one function, the main function:

```
// PrintName program
// This program prints a name in two different formats
//**************************************************
#include <iostream>        // For cout, endl
#include <string>
using namespace std;

const string FIRST = "Herman";  // Person's first name
const string LAST = "Smith";    // Person's last name
const char MIDDLE = 'G';        // Person's middle initial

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

Next comes a declaration section in which we define the constants FIRST, LAST, and MIDDLE. Comments explain how each identifier is used. The rest of the program is the function definition for our main function. The first line is the function heading: the reserved word int, the name of the function, and then opening and closing parentheses. (The parentheses inform the compiler that main is the name of a function, and not a variable or named

