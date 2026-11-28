# **Program 7-18** (continued)

```
52 void placeCursor(HANDLE screen, int row, int col)
53 {
54     COORD position;       // holds a pair of X and Y coordinates
55     position.Y = row;
56     position.X = col;
57     SetConsoleCursorPosition(screen, position);
58 }
59
60 /**********************************************************************
61 *                       printStars                                   *
62 **********************************************************************/
63 void printStars(int numStars)
64 {
65     for (int star = 1; star <= numStars; star++)
66         cout << '*'; 
67     cout << endl;
68 }
```

# **Program Output**

![](bbox=[0.37, 0.425, 0.53, 0.535])

# # Creating a Screen Input Form

Program 7-18 is fun to run, but Program 7-19 demonstrates a more practical application of positioning the cursor on the screen. Instead of prompting the user to input a series of entries one prompt at a time, we can design a *screen input form*. This more professional looking way of getting input from the user involves creating and displaying a screen that shows all the prompts at once. The cursor is then placed beside a particular prompt the user is expected to respond to. When the user enters the data for this prompt and presses [Enter], the cursor moves to the next prompt.

# **Program 7-19**

```
1 // This program creates a screen form for user input.
2 // from the user.
3 #include <iostream>
4 #include <windows.h>      // Needed to set cursor positions
5 #include <string>
6 using namespace std;
7
8 struct UserInfo
9 {   string name;
10     int age;
11     char gender;
12 };
```