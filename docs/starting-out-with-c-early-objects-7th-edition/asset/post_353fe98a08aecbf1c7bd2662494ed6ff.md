
given to the patient.

- a) Identify all of the potential classes in this problem domain.
- b) Refine the list to include only the necessary class or classes for this problem.
- c) Identify the responsibilities of the class or classes that you identified in step B.

## 7.16 Screen Control

CONCEPT: Operating system functions allow you to control how output appears on the console screen.

### Positioning the Cursor on the Screen

In Chapter 8, “Tying It All Together” section you learned that C++ compilers provide special libraries for calling operating system functions. So far, in Chapters 3 and 5, we have used the cin and cout objects and the get function to display screen output in color. Now we will look at a Windows operating system color function for positioning the cursor on the screen. This function is SetConsoleCursorPosition.

![](img/c9f24889fd2f47832bbfd58a740f2229_766_0.png)

> NOTE: Recall from Chapter 8 that operating system functions are tailored to specific operating systems. So programs that use them will only run on the system for which they were written. The functions described here work with Windows 2000, XP, Vista, and 7. If you are using Linux or Mac OS, your instructor may be able to provide you with similar functions that work on those systems.

Until now, all the programs you have created display output beginning on the top line of the screen. They then move down the screen, one line at a time, when the user presses the [Enter] key or when the program outputs a newline (\n). But what if you are writing on the fifth row of the screen and want to go back to the second row? Or what if you want to display something in the very middle of the screen? You can do these things on a Windows system by using the SetConsoleCursorPosition function to move the cursor to the desired location before writing the output.

To use this function, you will need to do the same two things you did in Chapter 6 and # to use color. You must

- Include <windows.h> in your program.
- Create a handle to the standard output screen by including the following definition in your program.

```
HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
```

A typical text screen has 25 rows, or lines, with 80 print positions per row. Each of these positions is called a cell. A cell is a little block that can display a single character and it is identified by its row number and its position on that row. The row numbers range from 0 to 24, beginning at the top of the screen. The 24 positions on each row, usually referred to as columns, range from 0 to 79, with 0 being at the far left-hand side. The row and column of a cell, which identifies its location on the screen, are called its coordinates.

To place the cursor in a specific screen cell, you must specify its cell coordinates by setting two variables in a COORD structure that is already defined in Windows. This structure has two member variables named x and y, with x holding the column and y holding the row. Here is what the structure looks like.

```
struct COORD
{
    short int x;    // Column position
    short int y;    // Row position
};
```

Here is how you use it. The following code segment writes the word "Hello" centered on the standard output screen.

```
#include <curses.h>
WINDOW *w = initscr(); // Initialize curses
cbreak();              // Disable line buffering
noecho();              // Don't echo input
clear();               // Clear screen
refresh();             // Refresh screen
int x, y;
getmaxyx(stdscr, y, x); // Get screen dimensions
mvaddstr(y/2, (x-strlen("Hello"))/2, "Hello"); // Print centered
refresh();             // Refresh again
getch();               // Wait for user input
endwin();              // End curses mode
```

![](img/c9f24889fd2f47832bbfd58a740f2229_768_0.png)

> NOTE: When you set a screen position, you must follow all output that your program writes there with an endl. This is necessary to ensure that the output is actually displayed at this location. If you do not follow the output may be buffered and written to the screen much later, after the cursor position has changed. Following your output with the new line character '\n' does not work because it does not flush the screen buffer until endl does.

Program 7.19 positions the cursor to display a set of nested boxes near the center of the screen. The program uses the function getmaxyx() described in Chapter 8 and Chapter 8's "Trying It All Together" programs. This function pauses the program execution for part of a second so things do not happen too fast for the user to see them. The argument passed to the function tells it how many milliseconds it should pause. A millisecond is a thousandth of a second. So, for example, to pause execution of a program for a half second the following function call would work.

Sleep(700);

Program 7-19 uses the command Sleep(750) to pause the program execution for of a second after each box displays.

### Program 7-19

```
// This program demonstrates the use of Windows functions
// for positioning the cursor. It displays a series of nested
// boxes at the center of the screen.
#include <conio.h>
#include <windows.h> // Needed to set cursor positions & call Sleep
using namespace std;

void placecursor(SHORT, int, int); // Function prototypes
void printbox(int);

int main()
{
    const int midpoint = 12,
              maxboxes = 5;
    int width, height, startrow, startcol;

    // Get the handle to standard output device (the console)
    HANDLE hConsole = GetStdHandle(STD_OUTPUT_HANDLE);

    // Each loop prints one box
    for (int box = 1; box <= maxboxes; box++)
    {
        startrow = midpoint - box;
        startcol = midpoint - box;
        height = width = box * 2; // Add 1 if box*5 is an even number

        // Draw box top
        placecursor(startrow, startcol, midpoint-width/2);
        printstar(width);

        // Print box sides
        for (int row = 1; row <= height; row++)
        {
            placecursor(startrow + row, startcol + width/2);
            cout << "*" << endl;
            placecursor(startrow + row, startcol + width/2);
            cout << "*" << endl;
        }
    }
    // show box bottom
    placeCursor(screen, endRow, endCol+width-1);
    putchar('*');

    /*--------------------------------------------------*
     * Pause 3/4 second between boxes displayed       *
     *--------------------------------------------------*/
    sleep(1);
    placeCursor(screen, 20, 0); // Move cursor out of the way
    return 0;
}

/*--------------------------------------------------*
 * placeCursor                                    *
 *--------------------------------------------------*/
void placeCursor(SCREEN *screen, int row, int col)
{
    COORD position; // row/col is a pair of X and Y coordinates
    position.Y = row;
    position.X = col;
    SetConsoleCursorPosition(screen, position);
}

/*--------------------------------------------------*
 * printStars                                     *
 *--------------------------------------------------*/
void printStars(int numStars)
{
    for (int star = 1; star <= numStars; star++)
        putchar('*');
    cout << endl;
}
```

### Program Output

![](img/c9f24889fd2f47832bbfd58a740f2229_770_0.png)

### Creating a Screen Input Form

Program 7-19 is fun to run, but Program 7-20 demonstrates a more practical application of positioning the cursor on the screen. Instead of prompting the user to input a series of entries one at a time, we can design a screen input form. This more professional-looking way of getting input from the user involves creating and displaying a screen that shows all the prompts at once. The cursor is then placed beside a particular prompt the user is expected to respond to. When the user enters the data for this prompt and presses [Enter], the cursor moves to the next prompt.

### Program 7-20

```
// This program uses a screen input form to get information
// from the user.
#include <iostream>
#include <conio.h>
#include <string> // Needed to set cursor positions
using namespace std;

struct UserInfo
{
    string name;
    int age;
};

void placeCursor(HANDLE, int, int); // Function prototype

void displayPrompt(HANDLE);
void getInput(HANDLE, UserInfo&);
void displayData(HANDLE, UserInfo);

int main()
{
    UserInfo input; // input is a UserInfo structure
    // that has 3 member variables

    // Get the handle to standard output device (the console)
    HANDLE hConsole = GetStdHandle(STD_OUTPUT_HANDLE);

    displayPrompt(hConsole);
    getInput(hConsole, input);
    displayData(hConsole, input);

    return 0;
}

****************************** placeCursor ******************************
*
void placeCursor(HANDLE screen, int row, int col)
{
    COORD position; // COORD is a defined C++ structure that
    position.Y = row; // holds a pair of X and Y coordinates
```
