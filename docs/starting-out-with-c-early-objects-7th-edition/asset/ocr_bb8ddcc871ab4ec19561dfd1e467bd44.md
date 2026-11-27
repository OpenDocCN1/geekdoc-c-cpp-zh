the following function call would work.

Sleep(700);

Program 7-19 uses the command Sleep(750) to pause the program execution for of a second after each box displays.

# Program 7-19

```
1 // This program demonstrates the use of Windows functions
2 // for positioning the cursor. It displays a series of nested
3 // boxes at the center of the screen.
4 #include <conio.h>
5 #include <windows.h> // Needed to set cursor positions & call Sleep
6 using namespace std;
7
8 void placecursor(SHORT, int, int); // Function prototypes
9 void printbox(int);
10
11 int main()
12 {
13 const int midpoint = 12,
14 maxboxes = 5;
15 int width, height, startrow, startcol;
16
17 // Get the handle to standard output device (the console)
18 HANDLE hConsole = GetStdHandle(STD_OUTPUT_HANDLE);
19
20 // Each loop prints one box
21 for (int box = 1; box <= maxboxes; box++)
22 {
23 startrow = midpoint - box;
24 startcol = midpoint - box;
25 height = width = box * 2; // Add 1 if box*5 is an even number
26
27 // Draw box top
28 placecursor(startrow, startcol, midpoint-width/2);
29 printstar(width);
30
31 // Print box sides
32 for (int row = 1; row <= height; row++)
33 {
34 placecursor(startrow + row, startcol + width/2);
35 cout << "*" << endl;
36 placecursor(startrow + row, startcol + width/2);
37 cout << "*" << endl;
38 }
39 }
```