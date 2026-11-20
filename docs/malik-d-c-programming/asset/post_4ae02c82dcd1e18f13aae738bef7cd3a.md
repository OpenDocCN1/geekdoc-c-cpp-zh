
## EXAMPLE 3-3

Suppose you have the following variable declarations:

```cpp
int a, b;
double z;
char ch, ch1, ch2;
```

The following statements show how the extraction operator >> works.

| Statement | Input | Value Stored in Memory |
|---|---|---|
| 1 `cin >> z >> ch >> a;` | 36.78B34 | z = 36.78, ch = 'B', a = 34 |
| 2 `cin >> z >> ch >> a;` | 36.78 B34 | z = 36.78, ch = 'B', a = 34 |
| 3 `cin >> a >> b >> z;` | 11 34 | a = 11, b = 34, computer waits for the next number |
| 4 `cin >> a >> z;` | 78.49 | a = 78, z = 0.49 |
| 5 `cin >> ch >> a;` | 256 | ch = '2', a = 56 |
| 6 `cin >> a >> ch;` | 256 | a = 256, computer waits for the input value for ch |
| 7 `cin >> ch1 >> ch2;` | A B | ch1 = 'A', ch2 = 'B' |

In statement 1, because the first right-side operand of the extraction operator >> is z, which is a double variable, 36.78 is extracted from the input stream, and the value 36.78 is stored in z. Next, 'B' is extracted and stored in ch. Finally, 34 is extracted and stored in a. Statement 2 works similarly.

In statement 3, 11 is stored in a, and 34 is stored in b, but the input stream does not have enough input data to fill each variable. In this case, the computer waits (and waits, and waits ...) for the next input to be entered. The computer does not continue to execute until the next value is entered.

In statement 4, the first right-side operand of the extraction operator >> is a variable of the type int, and the input is 78.49. Now for int variables, after inputting the digits of the number, the reading stops at the first whitespace character or a character other than a digit. Therefore, the operator >> stores 78 into a. The next right-side operand of >> is the variable z, which is of the type double. Therefore, the operator >> stores the value .49 as 0.49 into z.

In statement 5, the first right-side operand of the extraction operator >> is a char variable, so the first nonwhitespace character, '2', is extracted from the input stream. The character '2' is stored in the variable ch. The next right-side operand of the extraction operator >> is an int variable, so the next input value, 56, is extracted and stored in a.

In statement 6, the first right-side operand of the extraction operator >> is an int variable, so the first data item, 256, is extracted from the input stream and stored in a. Now the computer waits for the next data item for the variable ch.

In statement 7, 'A' is stored into ch1. The extraction operator >> then skips the blank, and 'B' is stored in ch2.

NOTE Recall that during program execution, when entering character data such as letters, you do not enter the single quotes around the character.

What happens if the input stream has more data items than required by the program? After the program terminates, any values left in the input stream are discarded. When you enter data for processing, the data values should correspond to the data types of the variables in the input statement. Recall that when entering a number for a double variable, it is not necessary for the input number to have a decimal part. If the input number is an integer and has no decimal part, it is converted to a decimal value. The computer, however, does not tolerate any other kind of mismatch. For example, entering a char value into an int or double variable causes serious errors, called input failure. Input failure is discussed later in this chapter.

The extraction operator, when scanning for the next input in the input stream, skips whitespace such as blanks and the newline character. However, there are situations when these characters must also be stored and processed. For example, if you are processing text in a line-by-line fashion, you must know where in the input stream the newline character is located. Without identifying the position of the newline character, the program would not know where one line ends and another begins. The next few sections teach you how to input data into a program using the input functions, such as get, ignore, putback, and peek. These functions are associated with the data type istream and are called istream member functions. I/O functions, such as get, are typically called stream member functions or stream functions.

Before you can learn about the input functions get, ignore, putback, peek, and other I/O functions that are used in this chapter, you need to first understand what a function is and how it works. You will study functions in detail and learn how to write your own in Chapter 6.

## Using Predefined Functions in a Program

As noted in Chapter 2, a function, also called a subprogram, is a set of instructions. When a function executes, it accomplishes something. The function main, as you saw in Chapter 2, executes automatically when you run a program. Other functions execute only when they are activated—that is, called. C++ comes with a wealth of functions, called predefined functions, that are already written. In this section, you will learn how to use some predefined functions that are provided as part of the C++ system. Later in this chapter, you will learn how to use stream functions to perform a specific I/O operation.

Recall from Chapter 2 that predefined functions are organized as a collection of libraries, called header files. A particular header file may contain several functions. Therefore, to use a particular function, you need to know the name of the function and a few other things, which are described shortly.

A very useful function, pow, called the power function, can be used to calculate x^y in a program. That is, pow(x, y) = x^y. For example, pow(2.0, 3.0) = 2.0^3.0 = 8.0 and pow(4.0, 0.5) = 4.0^0.5 = √(4.0) = 2.0. The numbers x and y that you use in the function pow are called the arguments or parameters of the function pow. For example, in pow(2.0, 3.0), the parameters are 2.0 and 3.0.

An expression such as pow(2.0, 3.0) is called a function call, which causes the code attached to the predefined function pow to execute and, in this case, computes 2.0^3.0. The header file cmath contains the specification of the function pow.

To use a predefined function in a program, you need to know the name of the header file containing the specification of the function and include that header file in the program. In addition, you need to know the name of the function, the number of parameters the function takes, and the type of each parameter. You must also be aware of what the function is going to do. For example, to use the function pow, you must include the header file cmath. The function pow has two parameters, which are decimal numbers. The function calculates the first parameter to the power of the second parameter. (Appendix F describes some commonly used header files and predefined functions.)

The program in the following example illustrates how to use predefined functions in a program. More specifically, we use some math functions, from the header file cmath, and the string function length, from the header file string. Note that the function length determines the length of a string.

## EXAMPLE 3-4

```cpp
//How to use predefined functions.
//This program uses the math functions pow and sqrt to determine
//and output the volume of a sphere, the distance between two
//points, respectively, and the string function length to find
//the number of characters in a string.
//If the radius of the sphere is r, then the volume of the sphere
//is (4/3)*PI*r^3. If (x1,y1) is (x2,y2) are the coordinates of two
//points in the X-Y plane, then the distance between these points is
//sqrt((x2-x1)^2 + (y2-y1)^2).
#include <iostream>
#include <cmath>
#include <string>

using namespace std;
const double PI = 3.1416;
int main()
{
    double sphereRadius;
    double sphereVolume;
    double point1X, point1Y;
    double point2X, point2Y;
    double distance;
    string str;
    cout << "Line 7: Enter the radius of the sphere: "; //Line 7
    cin >> sphereRadius; //Line 8
    cout << endl; //Line 9
    sphereVolume = (4.0 / 3) * PI * pow(sphereRadius, 3); //Line 10
    cout << "Line 11: The volume of the sphere is: " << sphereVolume << endl << endl; //Line 11
    cout << "Line 12: Enter the coordinates of two " << "points in the X-Y plane: "; //Line 12
    cin >> point1X >> point1Y >> point2X >> point2Y; //Line 13
    cout << endl; //Line 14
    distance = sqrt(pow(point2X - point1X, 2) + pow(point2Y - point1Y, 2)); //Line 15
    cout << "Line 16: The distance between the points " << "(" << point1X << ", " << point1Y << ") and " << "(" << point2X << ", " << point2Y << ") is: " << distance << endl << endl; //Line 16
    str = "Programming with C++"; //Line 17
    cout << "Line 18: The number of characters, " << "including blanks, in \"" << str << "\" is: " << str.length() << endl; //Line 18
    return 0; //Line 19
}
```

Sample Run: In this sample run, the user input is shaded.
Line 7: Enter the radius of the sphere: 3
Line 11: The volume of the sphere is: 113.098
Line 12: Enter the coordinates of two points in the X-Y plane: 4 7 9 -5
Line 16: The distance between the points (4, 7) and (9, -5) is: 13
Line 18: The number of characters, including blanks, in "Programming with C++" is: 20
