```
// This program writes the ABCs in green, red, and yellow.
#include <iostream>
#include <windows.h> // Needed to display colors and call Sleep
using namespace std;
int main()
{
   // Green = 10   Red = 12   Bright Yellow = 14
   // Get the handle to standard output device (the console)
   HANDLE hConsole = GetStdHandle(STD_OUTPUT_HANDLE);
   // You can keep a handle to be used later
   // ...
   // Set the console color
   SetConsoleTextAttribute(hConsole, color);
   // Print the letter
   cout << letter << endl;
   // Choose next color
   color += 2;
   if (color > 14)
       color = 10;
   // Pause between characters to watch them appear
   Sleep(200);
   // Restore normal text attribute (i.e., white)
   SetConsoleTextAttribute(hConsole, 7);
   return 0;
}
```

There are three important things to remember when working with colors:
* Include the windows.h header file.
* Follow each cout statement with an endl.
* Always set the text color back to normal (i.e., white) before quitting.

# Review Questions and Exercises

# Fill-in-the-Blank

+   1. To ___ a value means to increase it by one.
+   2. To ___ a value means to decrease it by one.
+   3. When the increment or decrement operator is placed before the operand (or to the