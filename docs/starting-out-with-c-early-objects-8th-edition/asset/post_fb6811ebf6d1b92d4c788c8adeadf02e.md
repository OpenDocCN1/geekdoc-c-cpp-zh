
## Program 6-31 (continued)

```cpp
61 /********************************************************************
62 * computeWays                                                *
63 * Computes and returns the number of different possible sets    *
64 * of k numbers that can be chosen from a set of n numbers.      *
65 * The formula for this is   n!                                  *
66 *                                 -----------                   *
67 *                                 k!(n-k)!                      *
68 ********************************************************************/
69 // Note that the computation is done in a way that does not require
70 // multiplying two factorials together. This is done to prevent any
71 // intermediate result becoming so large that it causes overflow.
72 long int computeWays(int n, int k)
73 {
74    return ( factorial(n) / factorial(k) / factorial(n-k) );
75 }
76
77 /********************************************************************
78 * factorial                                                      *
79 * Computes and returns the factorial of the non-negative integer *
80 * passed to it. n! means n * (n-1) * (n-2) ... * 1                *
81 * 0! is a special case and is defined to be 1.                   *
82 ********************************************************************/
83 // Notice that if number equals 0, the loop condition will
84 // initially be false and the loop will never be executed.
85 // This will, correctly, leave factTotal = 1.
86
87 long int factorial(int number)
88 {
89    long int factTotal = 1;
90
91    for (int count = number; count >= 1; count--)
92    {
93       factTotal *= count;
94    }
95    return factTotal;
96 }
```

### Program Output with Example Input Shown in Bold

This program will tell you your probability of winning "Little Lotto".
How many numbers (1-12) are there to pick from? **10**[Enter]
How many numbers must you pick to play? **3**[Enter]
Your chance of winning the lottery is 1 chance in 120.
This is a probability of 0.0083

## High Adventure Travel Agency Case Study

The following additional case study, which contain applications of material introduced in Chapter 6, can be found on the book's companion website. It demonstrates all the steps needed to develop a modular program that calculates and itemizes charges for the vacation packages offered by the High Adventure Travel Agency.

## 6.18 Tying It All Together: Glowing Jack-o-lantern

Functions are not just practical. They are fun. True, they let you simplify programs by breaking them into smaller modules. And they minimize repetitive code. If you need to do the same thing in several different places in your program, you can just write a function to do it, then call that function from different places in the program instead of writing the same block of code more than once. But they also let you do new and fun things. This is because even though the function code is the same, it will behave differently every time it is called with different arguments.

For example, we could write the following printSpaces function and each time it will print a different number of spaces depending on the value passed in to its parameter n.

```cpp
void printSpaces(int n)
{
    for (int space = 1; space <= n; space++)
        cout << " ";
}
```

Now that may not sound like fun, but let's see how we can use it and other functions to enhance the smiley face we created in Chapter 2 and the colored alphabet program we created in Chapter 5. We will start with the alphabet program and use the simple printSpaces function shown above to make the letters appear to “climb down a set of stairs” by moving them across the screen as they are displayed. So that they will all fit on one screen, we will print them in pairs.

Recall from Chapter 5, however, that the function we are using to display output in color uses a Windows operating system function, so this program will only run on Windows systems.

## Program 6-32

```cpp
// This program writes the ABCs in green, red, and yellow,
// displaying them diagonally across the screen so they
// appear to be climbing down a staircase.
#include <iostream>
#include <windows.h>    // Needed to display colors and call Sleep
using namespace std;

// Prototype
void printSpaces(int n);

int main()
{
    // Bright Green = 10   Bright Red = 12   Bright Yellow = 14

    // Get the handle to standard output device (the console)
    HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);

    // Write the ABCs using 3 colors
    // Display 2 per line, stair stepping across the screen
    int color = 10;    // Starting color = green
    for (char letter = 'A'; letter <= 'Z'; letter += 2)
    {
    SetConsoleTextAttribute(screen, color); // Set the color
    printSpaces(letter-'A'); // Indent
    cout << letter // Print 2 letters
    << static_cast<char>(letter+1) << endl;
    color += 2; // Choose next color
    if (color > 14)
    color = 10;

    Sleep(280); // Pause between characters to watch them appear
    }
    // Restore normal text attribute (i.e. white)
    SetConsoleTextAttribute(screen, 7);
    return 0;
}

/********************************************************************
* printSpaces
* Prints n spaces where n is passed as an
* argument to the function.
********************************************************************/
void printSpaces(int n)
{
for (int space = 1; space <= n; space++)
cout << " ";
}
```

Run the program and view the results. The output display should look like the one below, but in color of course.

Now, can you modify the program to make the letters appear to climb UP the stairs? The program will still print starting with the top line and move down the screen, but the final display should look like this:

![](img/34e6087a6b084e502c9233c5b61bc3ee_419_0.png)

![](img/34e6087a6b084e502c9233c5b61bc3ee_419_1.png)

If you have trouble figuring this out, the solution can be found in the Program 6-32B.cpp file on the book's companion website.

## Program 6-33

```cpp
// This program displays a Jack-o-lantern glowing in the dark.
// It lets the user select what color it should be.
#include <iostream>
#include <windows.h> // Needed to display colors
using namespace std;

// Function prototypes
void displayMenu();
int getChoice();
void makeJackOLantern();

// Global constants
const int QUIT = 6, MAX_CHOICE = 6;

int main()
{
   int colorChoice;
   // Get the handle to standard output device (the console)
   HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);

   do
   {  SetConsoleTextAttribute(screen, 7); // Set to white on black
      displayMenu(); // for menu display
      colorChoice = getChoice();

      if (colorChoice != QUIT)
      {  SetConsoleTextAttribute(screen, colorChoice + 9);
         makeJackOLantern();
      }
   } while (colorChoice != QUIT);
   return 0;
}
/********************************************************************
*                         displayMenu                              *
* This function displays the menu of color choices.                *
********************************************************************/
void displayMenu()
{  system("cls"); // Clear the screen
   cout << "I will draw a Jack-o-lantern. What color should it be?\n\n"
        << "Enter 1 for Green   2 for Blue   3 for Red \n"
        << "       4 for Purple   5 for Yellow   6 to quit: ";
}

/******************************************************************
* getChoice
* This function inputs, validates, and returns *
* the user's menu choice.
******************************************************************/
int getChoice()
{
int choice;

cin >> choice;
while (choice < 1 || choice > MAX_CHOICE)
{ cout << "\nThe only valid choices are 1-" << MAX_CHOICE
<< ". Please re-enter. ";
cin >> choice;
}
return choice;
}

/******************************************************************
* makeJackOLantern
* This function draws a Jack-o-lantern
* in whatever color the user selected.
******************************************************************/
void makeJackOLantern()
{
cout << "\n\n";
cout << " ^ ^ \n";
cout << " * \n";
cout << " \\_/ " << endl;
cout << "\n\n Press ENTER to return to the menu." ;
cin.get(); // Clear the previous \n out of the input buffer
cin.get(); // Wait for the user to press ENTER
}
```

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer

- 1. The ______ is the part of a function definition that shows the function name, return type, and parameter list.
- 2. If a function doesn't return a value, the word ______ will appear as its return type.
- 3. If function showValue has the following header: void showValue(int quantity) you would use the statement ______ to call it with the argument 5.
- 4. Either a function's ______ or its ______ must precede all calls to the function.
- 5. Values that are sent into a function are called ______.
- 6. Special variables that hold copies of function arguments are called ______.
