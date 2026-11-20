
Further suppose that you opened a file using the variable infile. Consider the expression:

```
infile.eof()
```

This is a logical (Boolean) expression. The value of this expression is true if the program has read past the end of the input file, infile; otherwise, the value of this expression is false.

Using the function eof to determine the end-of-file status works best if the input is text. The earlier method of determining the end-of-file status works best if the input consists of numeric data.

Suppose you have the declaration:

```
ifstream infile;
char ch;
```

```
infile.open("inputDat.dat");
```

The following while loop continues to execute as long as the program has not reached the end of the file:

```
infile.get(ch);
```

```
while (!infile.eof())
{
    cout << ch;
    infile.get(ch);
}
```

As long as the program has not reached the end of the input file, the expression:

```
infile.eof()
```

is false and so the expression:

```
!infile.eof()
```

in the while statement is true. When the program reads past the end of the input file, the expression:

```
infile.eof()
```

becomes true, so the expression:

```
!infile.eof()
```

in the while statement becomes false and the loop terminates.

**NOTE** In the Windows console environment, the end-of-file marker is entered using Ctrl+z (hold the Ctrl key and press z). In the UNIX environment, the end-of-file marker is entered using Ctrl+d (hold the Ctrl key and press d).

## EXAMPLE 5-7

The following code uses an EOF-controlled while loop to find the sum of a set of numbers:

```
int sum = 0;
int num;
cin >> num;
while (cin)
{
    sum = sum + num; //Add the number to sum
    cin >> num; //Get the next number
}
cout << "Sum = " << sum << endl;
```

## EXAMPLE 5-8

Suppose we are given a file consisting of students' names and their test scores, a number between 0 and 100 (inclusive). Each line in the file consists of a student name followed by the test score. We want a program that outputs each student's name followed by the test score followed by the grade. The program also needs to output the average test score for the class. Consider the following program:

```cpp
// This program reads data from a file consisting of students'
// names and their test scores. The program outputs each student's
// name followed by the test score followed by the grade.
// The program also outputs the average test score for all the students.
#include <iostream>
//Line 1
#include <fstream>
//Line 2
#include <string>
//Line 3
#include <iomanip>
//Line 4
using namespace std;
//Line 5
int main()
//Line 6
{
//Declare variables to manipulate data
string firstName;
//Line 8
string lastName;
//Line 9
double testScore;
//Line 10
char grade = ' ';
//Line 11
double sum = 0;
//Line 12
int count = 0;
//Line 13
//Declare stream variables
ifstream inFile;
ofstream outFile;
//Open input file
inFile.open("Ch5_stData.txt");
if (!inFile)
{
    cout << "Cannot open input file. "
         << "Program terminates!" << endl;
    return 1;
}
//Open output file
outFile.open("Ch5_stData.out");
outFile << fixed << showpoint << setprecision(2);
inFile >> firstName >> lastName;
inFile >> testScore; //read the test score
while (inFile)
{
    sum = sum + testScore; //update sum
    count++; //increment count
}
//determine the grade
switch (static_cast<int> (testScore) / 10)
{
    case 0:
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:
        grade = 'F';
        break;
    case 6:
        grade = 'D';
        break;
    case 7:
        grade = 'C';
        break;
    case 8:
        grade = 'B';
        break;
    case 9:
    case 10:
        grade = 'A';
        break;
    default:
    cout << "Invalid score." << endl;
} //end switch
outFile << left << setw(12) << firstName
<< setw(12) << lastName
<< right << setw(4) << testScore
<< setw(2) << grade << endl; //Line 56
inFile >> firstName >> lastName; //read the name Line 57
inFile >> testScore; //read the test score Line 58
} //end while //Line 59
outFile << endl; //Line 60
if (count != 0) //Line 61
outFile << "Class Average: " << sum / count
<< endl; //Line 62
else //Line 63
outFile << "No data." << endl; //Line 64
inFile.close(); //Line 65
outFile.close(); //Line 66
return 0; //Line 67
} //Line 68
```

## Sample Run:

- Input File:
- Steve Gill 89
- Rita Johnson 91.5
- Randy Brown 85.5
- Seema Arora 76.5
- Samir Mann 73
- Samantha McCoy 88.5

- Output File:
- Steve Gill 89.00 B
- Rita Johnson 91.50 A
- Randy Brown 85.50 B
- Seema Arora 76.50 C
- Samir Mann 73.00 C
- Samantha McCoy 88.50 B
- Class Average: 84.00

The preceding program works as follows. The statements in Lines 8 to 13 declare and initialize variables needed by the program. The statements in Lines 14 and 15 declares `inFile` to be an `ifstream` variable and `outFile` to be an `ofstream` variable. The statement in Line 16 opens the input file using the variable `inFile`. If the input file does not exist, the statements in Lines 17 to 21 output an appropriate message and terminate the program. The statement in Line 22 opens the output file using the variable `outFile`. The statement in Line 23 sets the output of floating-point numbers to two decimal places in a fixed form with trailing zeros.

The statements in Lines 24 and 25 and the `while` loop in Line 26 read each student's first name, last name, and test score and then output the name followed by the test score followed by the grade. Specifically, the statements in Lines 24 and 57 read the first and last name; the statements in Lines 25 and 58 read the test score. The statement in Line 28 updates the value of `sum`. (After reading all the data, the value of `sum` stores the sum of all the test scores.) The statement in Line 29 updates the value of `count`. (The variable `count` stores the number of students in the class.) The `switch` statement from Lines 30 to 55 determines the grade from `testScore` and stores it in the variable `grade`. The statement in Line 56 outputs a student's first name, last name, test score, and grade.

The `if...else` statement in Lines 61 to 64 outputs the class average and the statements in Lines 65 and 66 close the files.

The Programming Example: Checking Account Balance, available on the Web site accompanying this book, further illustrates how to use an EOF-controlled `while` loop in a program.

## More on Expressions in `while` Statements

In the examples of the previous sections, the expression in the `while` statement is quite simple. In other words, the `while` loop is controlled by a single variable. However, there are situations when the expression in the `while` statement may be more complex.

For example, the program in Example 5-6 uses a flag-controlled `while` loop to implement the Number Guessing Game. However, the program gives as many tries as the user needs to guess the number. Suppose you want to give the user no more than five tries to guess the number. If the user does not guess the number correctly within five tries, then the program outputs the random number generated by the program as well as a message that you have lost the game. In this case, you can write the `while` loop as follows (assume that `noOfGuesses` is an `int` variable initialized to 0):

```cpp
while (noOfGuesses < 5 && !isGuessed)
{
    cout << "Enter an integer greater than or equal to 0 and "
         << "less than 100: ";
    cin >> guess;
    cout << endl;
    noOfGuesses++;
    if (guess == num)
    {
        cout << "Winner! You guessed the correct number."
            << endl;
        isGuessed = true;
    }
    else if (guess < num)
        cout << "Your guess is lower than the number.\n"
            << "Guess again!" << endl;
    else
        cout << "Your guess is higher than the number.\n"
            << "Guess again!" << endl;
}//end while
```

You also need the following code to be included after the while loop in case the user cannot guess the correct number in five tries:

```
if (!isGuessed)
    cout << "You lose! The correct number is " << num << endl;
```

Programming Exercise 15 at the end of this chapter asks you to write a complete C++ program to implement the Number Guessing Game in which the user has, at most, five tries to guess the number.

As you can see from the preceding while loop, the expression in a while statement can be complex. The main objective of a while loop is to repeat certain statement(s) until certain conditions are met.

## PROGRAMMING EXAMPLE: Fibonacci Number

![](img/aa84ba351d82a9d82a66bc1df372151c_341_0.png)

So far, you have seen several examples of loops. Recall that in C++, while loops are used when certain statements must be executed repeatedly until certain conditions are met. Following is a C++ program that uses a while loop to find a Fibonacci number.

Consider the following sequence of numbers:

- 1, 1, 2, 3, 5, 8, 13, 21, 34, ...

This sequence is called the Fibonacci sequence. Given the first two numbers of the sequence (say, a1 and a2), the nth number an, n > 3, of this sequence is given by:

an = an-1 + an-2

Thus:

- a3 = a2 + a1 = 1 + 1 = 2,
- a4 = a3 + a2 = 2 + 1 = 3,

and so on.
