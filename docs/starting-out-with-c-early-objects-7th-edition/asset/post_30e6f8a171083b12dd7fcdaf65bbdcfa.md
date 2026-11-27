
```
Loop 1000 times
possible selections
1 in 6 ways
// Number of different
// Only 1 of them can "win"
// Probability of winning
```

## Detailed Pseudocode for Each Module

In a modular program, a separate pseudocode routine should be created to capture the logic of each function. Here is the pseudocode for each function in the Little Lotto program.

### main

```
Display information on what the program does
Call getLotteryInfo // Place value in pickFrom and numPick variables
Call computeWays // Returns number of ways numbers can be selected
Display the results // Output in the easy variable
Display pause and 1 // ways
End main
```

### getLotteryInfo

```
// Places inputs in reference variables
Input pickFrom
While numPick < 1 or numPick > 12
Display an error message
End while
Input numPick
While numPick < 1 or numPick > pickFrom
Display an error message
End while
Input pickFrom
End while
End getLotteryInfo
```

### computeWays

```
// Receives pickFrom as n and numPick as k
Call factorial 3 times to get information for its calculations
Return
factorial(n) / (factorial(n-k) * factorial(k))
End computeWays
```

### factorial

```
// Receives number whose factorial is to be calculated
factorial = 1
Loop for count = number down to 1
factorial = factorial * count
End loop
Return factorial
End factorial
```

## The Program

The next step, after the pseudocode has been checked for logic errors, is to expand the pseudocode into the final program. This is shown in Program 6-31.

## Program 6-31

```
// This program finds the probability of winning a "mini" lottery
// when the user's set of numbers must exactly match the set drawn
// by the lottery organizers. It uses three functions.
#include <stdio.h>
#include <windows.h>
using namespace std;
// Function prototypes
long double probability(unsigned numbers, unsigned picks);
long long factorial(int n); // (n!)
long int factorial(int n);
int main()
{
    int picks;
    int pickFrom; // The number of numbers to pick from
    int numPick; // The number of numbers to select
    long double chances; // Probability of picking the set of numbers
    long double total; // Ways to pick the set of numbers
    cout << "This program will tell you your probability of "
         << "winning \"Little Lotto\" - 'n'\n";
    getLotteryInfo(&pickFrom, &numPick);
    chances = probability(pickFrom, numPick);
    cout << "You have one chance in " << chances << " of winning.\n";
    cout << "That's 1 chance in " << chances << "!\n";
    cout << "This is a probability of " << (1.0 / chances) << "\n";
    return 0;
}
```

```
// getLotteryInfo
/*
 * Gets and validates lottery info. Gets the user and places it in
 * reference parameters. Inline function, variables in the main function.
 */
void getLotteryInfo(int pickFrom, int numPicks)
{
    cout << "\nHow many numbers (1-12) are there to pick from? ";
    while (pickFrom < 1 || pickFrom > 12)
    {
        cout << "\nThere must be between 1 and 12 numbers.\n";
        cout << "\nHow many numbers (1-12) are there to pick from? ";
        cin >> pickFrom;
    }
    cout << "\nHow many numbers must you pick to play? ";
    while (numPicks < 1 || numPicks > pickFrom)
    {
        if (numPicks < 1)
        {
            cout << "\nYou must pick at least one number.\n";
        }
        else
        {
            cout << "\nYou must pick " << pickFrom << " or fewer numbers.\n";
        }
        cout << "\nHow many numbers must you pick to play? ";
        cin >> numPicks;
    }
}
*/
**************************************************************
```

```
* Computes and returns the number of different possible sets
* of n numbers that can be chosen from a set of n numbers.
*
* The formula for this is
*
* n!
* -------
* k!(n-k)!
*
* // Note that the computation is done in a way that does not require
* // multiplying two factorials together. This is done to prevent any
* // intermediate values from becoming too large that it causes overflow.
*
* loop_list_combination( n, k )
*
* return ( factorial(n) / factorial(k) / factorial(n-k) );
```

```
*
* factorial
*
* Computes and returns the factorial of the non-negative integer
* passed to it, which means n! = n * (n-1) * (n-2) * ... * 3 * 2 * 1
* 0! is a special case and is defined to be 1.
*
* Note: if number equals 0, the loop condition will
* initially be false and the loop will never be executed.
* This will, correctly, leave factorial = 1.
*


loop_list_factorial( int number ):
    int loop;
    long int factorial = 1;

    for ( loop = number; loop >= 1; loop-- )
        {
        factorial *= loop;
        }

    return factorial;
```

**Program Output with Example Input Shown in Bold**
This program will tell you your probability of winning "Little Lotto".
How many numbers (1-12) are there to pick from? [Enter]
How many numbers must you pick to play? [Enter]
Your chance of winning the lottery is 1 chance in 120.
There is a probability of 0.0083

## High Adventure Travel Agency Case Study

The following additional case study, which
contains applications of material introduced in
Chapter 6, can be found on the student CD.

High Adventure Travel Agency offers four vacation packages for thrill-seeking customers. Each has its own rates and options and can be customized to meet individual customer preferences. This case study develops a modular program that calculates and itemizes charges for these packages.

## 6.18 Tying It All Together: Glowing Jack-o-lantern

Functions are not just practical. They are fun. True, they let you simplify programs by breaking them into smaller modules. And they minimize repetitive code. If you need to do the same thing several different times in a program, you can just write a function to do it, call that function from different places in the program instead of writing the same block of code more than once. But they also let you do new and fun things. This is because even though the function code is the same, it will behave differently every time it's called with different arguments.

For example, we could write the following printSpaces function and each time it will print a different number of spaces depending on the value passed to its parameter n.

```
void printSpaces(int n)
{
    for (int space = 1; space <= n; space++)
        cout << " ";
}
```

Now that may not sound like fun, but let's see how we can use it to modify the colored alphabet program we created in Chapter 5's Tying It All Together section. We will make the letters appear to "climb down" a set of stairs by moving them across the screen as they are displayed. So that they will all fit on one screen, we will print them in pairs.

Recall from Chapter 6, however, that the function we are using to display output in color uses a Windows operating system function, so this program will only run on Windows systems.

## Program 6-2

```
1 /* This program writes the ABCs in green, red, and yellow,
2 * displays them diagonally across the screen so they
3 * appear to be climbing down a staircase. */
4 #include <stdio.h>
5 #include <conio.h>
6 #include <windows.h> // Needed to display colors and call Sleep
7 using namespace std;
8
9 // Prototype
10 void gotoxy(int x, int y);
11
12 int main()
13 {
14 // Bright Green = 10 Bright Red = 12 Bright Yellow = 14
15 // Get the handle to standard output device (the console)
16 HANDLE hStdout = GetStdHandle(STD_OUTPUT_HANDLE);
17 COORD coordScreen = { 0, 0 }; // here's where we'll home the
18 // cursor to the upper left corner.
19 // Write the ABCs using 3 colors
20 for (int color = 10; // starting color = green
21 for (char letter = 'A'; letter <= 'Z'; letter+=2)
22 {
23 SetConsoleTextAttribute (hStdout, color); // set the color
24 printf("%c%c%c", letter, letter+1, letter+2); // TextOut
25 gotoxy(4 + letter, letter); // Print 2 letters
26 }
27 printf("\n");
26 cout << static_cast<char>(letter) << endl;
27 color = ++color;
28 if (color > 10)
29 color = 10;
30 // Choose next color
31 // Sleep(200); // Pause between characters to watch them appear
32 }
33 // Restore normal text attribute (i.e., white
34 // background)
35 attrset(COLOR_PAIR(7));
36 return 0;
37 }
38 // *************************************************************
39 // printw
40 // Prints n spaces where n is passed as an
41 // argument to the function.
42 // *************************************************************
43 void printSpaces(int n)
44 {
45 for (int space = 1; space <= n; space++)
46 cout << " ";
47 }
```

Run the program and view the results. The output display should look like the one below, but in color of course.

![](img/c9f24889fd2f47832bbfd58a740f2229_623_0.png)

Now, can you modify the program to make the letters appear to climb UP the stairs? The program will still print starting with the top line and move down the screen, but the final display
