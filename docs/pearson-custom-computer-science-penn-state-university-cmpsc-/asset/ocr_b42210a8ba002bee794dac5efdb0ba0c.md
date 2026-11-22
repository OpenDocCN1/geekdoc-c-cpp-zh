```
using namespace std;
// It's a mad, mad program
// include <iostream>
cout << "Success\n";
{
return 0;
}
```

When the lines are properly arranged the program should display the following on the screen:

# Program Output

Success
Success Success
Success

Rearrange the lines in the correct order. Test the program by entering it on the computer, compiling it, and running it.

3 Study the following program and show what it will print on the screen.

```
// The Works of Wolfgang
#include <iostream>
using namespace std;
int main()
{
    cout << "The works of Wolfgang\ninclude the following";
    cout << "\nThe Turkish March" << endl;
    cout << "and Symphony No. 40 ";
    cout << "In G minor." << endl;
    return 0;
}
```

4 On paper, write a program that will display your name on the first line, your street address on the second line, your city, state, and ZIP code on the third line, and your telephone number on the fourth line. Place a comment with today's date at the top of the program. Test your program by entering, compiling, and running it.

# Variables and Literals

> — CONCEPT: Variables represent storage locations in the computer's memory. Literals are constant values that are assigned to variables.

Variables allow you to store and work with data in the computer's memory. They provide an "interface" to RAM. Part of the job of programming is to determine how many variables a program will need and what types of information they will hold. Program 7 is an example of a C++ program with a variable. Take a look at line 7:

```
int number;
```

This is called a variable definition. It tells the compiler the variable's name and the type of data it will hold. This line indicates the variable's name is number. The word int stands for integer, so number will only be used to hold integer numbers. Later in this chapter you will learn all the types of data that C++ allows.