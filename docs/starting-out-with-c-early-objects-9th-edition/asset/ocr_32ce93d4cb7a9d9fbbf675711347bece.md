# 6.18 Tying It All Together: Glowing Jack-o-lantern

Functions are not just practical. They are fun. True, they let you simplify programs by breaking them into smaller modules. And they minimize repetitive code. If you need to do the same thing in several different places in your program, you can just write a function to do it, then call that function from different places in the program instead of writing the same block of code more than once. But they also let you do new and fun things. This is because even though the function code is the same, it will behave differently every time it is called with different arguments.

For example, we could write the following printSpaces function, and each time it will print a different number of spaces depending on the value passed in to its parameter n.

```
void printSpaces(int n)
{
   for (int space = 1; space <= n; space++)
      cout << " ";
}
```

Now that may not sound like fun, but let's see how we can use it and other functions to enhance the smiley face we created in Chapter 2 and the colored alphabet program we created in Chapter 5. We will start with the alphabet program and use the simple printSpaces function shown above to make the letters appear to “climb down a set of stairs” by moving them across the screen as they are displayed. So that they will all fit on one screen, we will print them in pairs.

Recall from Chapter 5, however, that the function we are using to display output in color uses a Windows operating system function, so this program will only run on Windows systems.

```
Program 6-33

// This program writes the ABCs in green, red, and yellow,
// displaying them diagonally across the screen so they
// appear to be climbing down a staircase.
#include <iostream>
#include <windows.h> // Needed to display colors and call Sleep
using namespace std;
// Prototype
void printSpaces(int n);
int main()
{
   // Bright Green = 10 Bright Red = 12 Bright Yellow = 14
   // Get the handle to standard output device (the console)
   HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
   // Write the ABCs using 3 colors
   // Display 2 per line, stair stepping across the screen
   int color = 10; // Starting color = green
```