
- vi. A subprogram in C++.
- vii. A name that is used to refer to a function or data object.
- viii. An arrangement of identifiers, literals, and operators that can be evaluated.
- ix. The formal rules governing how valid instructions are written in a programming language.
- x. An identifier referring to a value that cannot be changed.

- 3. A reserved word is a named constant that is predefined in C++. True or false?

- 4. What is wrong with the following syntax template for a C++ identifier?

![](img/bd41361c8cd4e736eeb035c1237fbe0f_147_0.png)

- 5. A char literal can be enclosed either in single or double quotes. True or false?

- 6. The null string represents a string containing no characters. True or false?

- 7. Concatenation works with a char value only when its other operand is a string value. True or false?

- 8. What is output by the following statement?

```
cout << "Four score and" << endl << "seven years ago"
<< " our fathers" << endl
<< "brought forth on this" << endl
<< " continent a new nation..." << endl;
```

- 9. Given these assignments to string variables:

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

- 10. How do we insert a double quote into a string?

- 11. What danger is associated with the use of the /* and */ form of comment, and is avoided by use of the // comment form?

- 12. What are the limitations associated with the // form of comment?

- 13. What is the name of the << operator, and how might we pronounce it in reading a line of code that contains it?

- 14. Can we concatenate endl with a string in an expression? Explain.

- 15. What does the #include preprocessor directive do?

- 16. For the following output statement, the compiler reports this error message: UNDECLARED IDENTIFIER: cout.

```
cout << "Hello everybody!" << endl;
```

The program includes the statement

```
using namespace std;
```

What is the most likely source of this error?

- 17. What is the name of the C++ construct that begins with { and ends with }?

- 18. How do you write a string that is too long to fit on a single line?

- 19. Reorder the following lines to make a working program.

```
}
#include <iostream>
const string TITLE = "Dr.";
cout << "Hello " + TITLE + " Stroustrup!";
int main()
#include <string>
return 0;
using namespace std;
```

## Programming Warm-Up Exercises

- 1. Write an output statement that prints today’s date and then goes to the next line.

- 2. Write a single output statement that outputs the following three lines:

> He said, "How is that possible?"
> She replied, "Using manipulators."
> "Of course!" he exclaimed.

- 3. Write declarations for the following:
  - a. A named constant, called ANSWER, of type string, with the value "True"
  - b. A char variable with the name middleInitial
  - c. A string variable with the name courseTitle
  - d. A named char constant, called PERCENT, with the value '%'

- 4. Change the three declarations in the **PrintName** program on page 65 so that it prints your name.

- 5. Given the following declarations:

```
const string PART1 = "Pro";
const string PART2 = "gramming and ";
const string PART3 = "blem Solving with C++";
```

Write an output statement that prints the title of this book, using only the **cout** stream, the stream insertion operator, and the above-named constants.

- 6. Write an expression that results in a string containing the title of this book, using only the concatenation operator and the declarations of Exercise 5.

- 7. Write C++ output statements to print the following exactly as shown (a portion of the text found in the preface of this book, relating the action of a weaver's loom to the complexity of human thought). You should write one output statement for each line of text.

> Yet the web of thought has no such creases
> And is more like a weaver's masterpieces;
> One step a thousand threads arise,
> Hither and thither shoots each shuttle,
> The threads flow on unseen and subtle,
> Each blow effects a thousand ties.

- 8. Fill in the missing lines in the following program, which outputs:

Rev. H.G. Jones

```
const string TITLE = "Rev. ";
const char FIRST = 'H';
const char MID = 'G';

{
cout << TITLE << FIRST << DOT << MID << DOT << " Jones";
```

- 9. Enter and run the following program. Be sure to type it exactly as it appears here, but substitute your name and the date as indicated.

```
//***********************************************************************
// Program entry and compilation exercise
// Your name goes here
// Today's date goes here
//***********************************************************************
#include <iostream>
#include <string>
using namespace std;
const string STARS35 = "***********************************";
const char STAR = '*';
const string BLANKS33 = " ";
const string MSG = "Welcome to C++ Programming!";
const string BLANKS3 = " *";
int main()
{
    cout << STARS35 << endl << STAR << BLANKS33 << STAR << endl;
    cout << STAR << BLANKS33 << MSG << BLANKS3 << STAR << endl;
    cout << STAR << BLANKS33 << STAR << endl << STARS35 << endl;
}
```

- 10. Find the 10 missing items in the following program.

```
#include <iostream>
const string A = "A";
const string B = "B";
const char C = 'C';
int main()
    string forward;
    string backward;
    forward = A + " " + B + " " + C;
    cout "Forward order: " forward << endl;
    backward = C + " " + B + " " + A;
    cout << "Backward order: ";
    cout << backward << A << endl;
}
```

## Programming Problems

- 1. Write a program that prints out your course schedule for a single week.
  Here's an example of the output for one day:

  Monday 9:00 Computer Science 101
  Monday 11:00 Physics 201
  Monday 2:00 Dance 153

  Use named string constants wherever possible to avoid retyping any words or numbers. Be sure to include appropriate comments in your code, choose meaningful identifiers, and use indentation as we do with the programs in this chapter.

- 2. Write a program that prints out all six permutations of the ordering of the following three lines. Declare a named constant for each line and write an output statement for each permutation. Be sure to include appropriate comments in your code, choose meaningful identifiers, and use indentation as we do with the programs in this chapter.

```
I saw the big brown bear.
The big brown bear saw me.
Oh! What a frightening experience!
```

- 3. Write a program that displays a checkerboard pattern made of stars and blanks, as shown below. A checkerboard is eight squares by eight squares. This will be easier if you first declare two named string constants representing the two different row patterns. Be sure to include appropriate comments in your code, choose meaningful identifiers, and use indentation as we do with the programs in this chapter.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_151_0.png)

- 4. Write a program that prints out business cards for yourself. A card should include your name, street address, phone number(s), and email address. You also can make up a company name and put that on the card if you wish. To save paper, the program should print eight cards per page, arranged in two columns of four cards. To reduce typing, you should declare a named string constant for each line of that card, and then write output statements to print the eight cards using those constants. Be sure to include appropriate comments in your code, choose meaningful identifiers, and use indentation as we do with the programs in this chapter.

## Case Study Follow-Up

- 1. What change would you have to make to the Chessboard program to cause the black squares to be printed with the "%" character instead of "**"?

- 2. How would you change the Chessboard program to print periods in the white squares instead of blanks?
