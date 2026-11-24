
all_4_one are the valid C++ identifiers. 2.1.6 False. The constant declaration also assigns a literal value to the identifier 2.1.7 True. Identifiers must differ from reserved words. 2.1.8 initial = "A"; 2.1.9 Alexander Q. Smith 2.1.10 cout << "name: "; 2.1.11 The string Alexander Q. Smith is output and then successive output will appear on the next line. 2.1.12 Between the delimiters /* and */, or following // to the end of the line. 2.2.1 #include <iostream> #include <string> using namespace std; 2.2.2 A function returns a value that is returned from the main function to the operating system when it completes execution. 2.2.3 A 0 value indicates success. 2.2.4 A block is a sequence of zero or more statements enclosed by a { } pair. 2.2.5 The body of a function. 2.2.6 Null, Declaration, Assignment, Output, and Block. 2.2.7 A semicolon (;) 2.2.8 Block. 2.2.9 Preprocessor phase. 2.2.10 A preprocessor directive. 2.2.11 A namespace. 2.3.1 and 2.3.2. "An 2.4.1 Machine Language. 2.4.2 A logic error or runtime error. 2.4.3 No. You go back to the algorithm, correct the general solution to the problem, and then translate the correction into code before you use the editor to change your program.

## Exam Preparation Exercises

1. Mark the following identifiers as either valid or invalid.

| | Valid | Invalid |
|---|---|---|
| a. theDog | | |
| b. all-In-One | | |
| c. const | | |
| d. recycling | | |
| e. DVD_ROM | | |
| f. elizabeth_the_2nd | | |
| g. 2morrow | | |
| h. page# | | |

2. Match the following terms with the definitions given below.

- a. Function
- b. Syntax
- c. Semantics
- d. Metalanguage
- e. Identifier
- f. Data type
- g. Variable
- h. Named constant
- i. Literal

- i. An identifier referring to a value that can be changed.
- ii. A specific set of values, along with operations that can be applied to those values.
- iii. A value that appears in a program.
- iv. The set of rules that determines the meaning of instructions written in a programming language.
- v. A language that is used to write the rules for another language.
- vi. A subprogram in C++.
- vii. A name that is used to refer to a function or data object.
- viii. An arrangement of identifiers, literals, and operators that can be evaluated.
- ix. The formal rules governing how valid instructions are written in a programming language.
- x. An identifier referring to a value that cannot be changed.

3. A reserved word is a named constant that is predefined in C++. True or false?

4. What is wrong with the following syntax template for a C++ identifier?

```
{
  Letter
  Digit ...
  -
}
```

5. A char literal can be enclosed either in single or double quotes. True or false?

6. The null string represents a string containing no characters. True or false?

7. Concatenation works with a char value only when its other operand is a string value. True or false?

8. What is output by the following statement?

```
cout << "Four score and" << endl << "seven years ago"
<< "our fathers" << endl
<< "brought forth on this" << endl
<< "a continent a new nation..." << endl << endl;
```

9. Given these assignments to string variables:

```
string1 = "Bjarne Stroustrup";
string2 = "C";
string3 = "programming language";
string4 = "++ because it is a successor to the ";
string5 = " named his new ";
```

What is the value of the following expression?

```
string1 + string5 + string3 + " " + string2 + string4 +
string2 + " " + string3 + "."
```

10. How do we insert a double quote into a string?

11. What danger is associated with the use of the /* and */ form of comment, and is avoided by use of the // comment form?

12. What are the limitations associated with the // form of comment?

13. What is the name of the << operator, and how might we pronounce it in reading a line of code that contains it?

14. Can we concatenate endl with a string in an expression? Explain.

15. What does the #include preprocessor directive do?

16. For the following output statement, the compiler reports this error message: UNDECLARED IDENTIFIER: cout.

```
cout << "Hello everybody!" << endl;
```

The program includes the statement

```
using namespace std;
```

What is the most likely source of this error?

17. What is the name of the C++ construct that begins with { and ends with }?

18. How do you write a string that is too long to fit on a single line?

19. Reorder the following lines to make a working program.

```
{
#include <iostream>
const string TITLE = "Dr. :";
cout << "Hello " + TITLE + " Stroustrup!";
int main()
#include <string>
return 0;
using namespace std;
```

## Programming Warm-Up Exercises

1. Write an output statement that prints today's date and then goes to the next line.

2. Write a single output statement that outputs the following three lines:

> He said. "How is that possible?"
> She replied. "Using manipulators."
> "Of course!" he exclaimed.

3. Write declarations for the following:

- a. A named constant, called ANSWER, of type string, with the value "True"
- b. A char variable with the name middleinitial
- c. A string variable with the name courseTitle
- d. A named char constant, called PERCENT, with the value '%'

4. Change the three constants in the PrintName program on page 67 so that it prints your name.

5. Give the following declarations:

```
const string PART1 = "Pro";
const string PART2 = "gramming and ";
const string PART3 = "blem Solving with C++";
```

Write an output statement that prints the title of this book, using only the cout stream, the stream insertion operator, and the above-named constants.

6. Write an expression that results in a string containing the title of this book, using only the concatenation operator and the declarations of Exercise 5.

7. Write C++ output statements to print the following exactly as shown (a portion of the text found in the preface of this book, relating the action of a weaver's loom to the complexity of human thought). You should write one output statement for each line of text.

> Yet the web of thought has no such creases
> And is more like a weaver's masterpieces;
> One step a thousand threads arise,
> Hither and thither shoots each shuttle,
> The threads flow on unseen and subtle,
> Each blow effects a thousand ties.

### B. Problem: Find the 10 missing items in the following program.

```cpp
#include <iostream>

const string A = "A";
const string B = "B";
const char C = 'C';

int main
string forward;
string backward;

forward = A + "" + B + "" + "" + C;
cout "Forward order: " forward << endl;

backward = C + "" + "" + B + "" ;
cout << "Backward order: "
cout << backward << A << endl;
}
```

### Solution

```cpp
#include <iostream>
#include <string>
using namespace std;

const string A = "A";
const string B = "B";
const char C = 'C';

int main()
{
string forward;
string backward;

forward = A + "" + B + "" + "" + C;
cout << "Forward order: " << forward << endl;

backward = C + "" + "" + B + "" ;
cout << "Backward order: ";
cout << backward << A << endl;
return 0;
}
```

9. Fill in the missing lines in the following program, which outputs:

Rev. H.G. Jones
________________
________________

```
const string TITLE = "Rev. ";
const char FIRST = 'H';
const char MID = 'G';
```

```
{
cout << TITLE << FIRST << DOT << MID << DOT << " Jones";
}
```

10. Enter and run the following program. Be sure to type it exactly as it appears here, but substitute your name and the date as indicated.

```
//********************************************************
// Program entry and compilation exercise
// Your name goes here
// Today's date goes here
//********************************************************

#include <iostream>
#include <string>
using namespace std;

const string STARS35 = "***********************************";
const char STAR = '*';
const string BLANKS33 = " ";
const string MSG = "Welcome to C++ Programming!";
const string BLANKS3 = "   ";

int main()
{
    cout << STARS35 << endl << STAR << BLANKS33 << STAR << endl;
    cout << STAR << BLANKS33 << MSG << BLANKS33 << STAR << endl;
    cout << STAR << BLANKS33 << STAR << endl << STARS35 << endl;
}
```

## Programming Problems

1. Write a program that prints out your course schedule for a single week. Here's an example of the output for one day:

Monday 9:00 Computer Science 101
Monday 11:00 Physics 201
Monday 2:00 Dance 153
