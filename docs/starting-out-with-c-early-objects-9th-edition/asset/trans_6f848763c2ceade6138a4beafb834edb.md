

## Figure 7-12

Figure 7-12 shows a UML class diagram for the ServiceQuote class.

![](img/b0fd593dc94af7459b788a558d2ae110_519_0.png)

## This Is Only the Beginning

You should look at the process that we have discussed in this section as merely a starting point. It's important to realize that designing an object-oriented application is an iterative process. It may take you several attempts to identify all of the classes that you will need and to determine all of their responsibilities. As the design process unfolds, you will gain a deeper understanding of the problem, and consequently you will see ways to improve the design.

## Object Reusability

We have mentioned several advantages offered by object-oriented programming. Still another is object reusability. A class is not a stand-alone program. It is a mechanism for creating objects used by programs that need its service. Ideally, a class created for use in one program can be made general enough to be used by other programs as well. For example, the Customer class can be designed to create objects used by many different applications that have customers. The Car class can be designed to create objects used by many different programs that involve vehicles.

## Object-Oriented versus Object-Based Programming

Although classes and objects form the basis of object-oriented programming, by themselves they are not sufficient to constitute true object-oriented programming. Using them might more correctly be referred to as object-based programming. When we add the ability to define relationships among different classes of objects, to create classes of objects from other classes (inheritance), and to determine the behavior of a member function depending on which object calls it (polymorphism), it becomes true object-oriented programming. You will learn about these more advanced object-oriented programming features later in the book.

## Checkpoint

- 7.35 What is a problem domain?
- 7.36 When designing an object-oriented application, who should write a description of the problem domain?
- 7.37 How do you identify the potential classes in a problem domain description?
- 7.38 What two questions should you ask to determine a class's responsibilities?
- 7.39 Look at the following description of a problem domain:

A doctor sees patients in her practice. When a patient comes to the practice, the doctor performs one or more procedures on the patient. Each procedure performed has a description and a standard fee. As patients leave, they receive a statement that shows their name and address, as well as the procedures that were performed and the total charge for the procedures.

Assume that you are creating an application to generate a statement that can be printed and given to the patient.

- A) Identify all of the potential classes in this problem domain.
- B) Refine the list to include only the necessary class or classes for this problem.
- C) Identify the responsibilities of the class or classes that you identified in step B.

## 7.16 Screen Control

CONCEPT: Operating system functions allow you to control how output appears on the console screen.

### Positioning the Cursor on the Screen

In Chapter 5’s Tying It All Together section you learned that C++ compilers provide special libraries for calling on operating system functions. So far, in Chapters 5 and 6, we have used the Windows SetConsoleTextAttribute function to display screen output in color. Now we will look at a Windows operating system function for positioning the cursor on the screen. This function is SetConsoleCursorPosition.

> NOTE: Recall from Chapter 5 that operating system functions are tailored to specific operating systems. So programs that use them will only run on the system for which they were written. The functions described here work with Windows 2000 and newer operating systems. If you are using Linux or Mac OS, your instructor may be able to provide you with similar functions that work on those systems.

Until now, all the programs you have created display output beginning on the top line of the screen. They then move down the screen, one line at a time, when the user presses the [Enter] key or when the program outputs an endl or "\n". But what if you are writing on the fifth row of the screen and want to go back to the second row? Or what if you want to display something in the very middle of the screen? You can do these things on a Windows system by using the SetConsoleCursorPosition function to move the cursor to the desired location before writing the output.

To use this function, you will need to do the same two things you did in Chapters 5 and 6 to use color. You must

- #include <windows.h> in your program.
- Create a handle to the standard output screen by including the following definition in your program.

```
HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
```

A typical text screen has 25 rows, or lines, with 80 print positions per row. Each of these positions is called a cell. A cell is a little block that can display a single character, and it is identified by its row number and its position on that row. The rows range from 0 to 24, with 0 being the top row of the screen. The print positions on each row, usually referred to as columns, range from 0 to 79, with 0 being at the far left-hand side. The row and column of a cell, which identifies its location on the screen, are called its coordinates.

To place the cursor in a specific screen cell, you must specify its cell coordinates by setting two variables in a COORD structure that is already defined in Windows. This structure has two member variables named X and Y, with X holding the column and Y holding the row. Here is what the structure looks like.

```
struct COORD
{
   short int X; // Column position
   short int Y; // Row position
};
```

Here is how you use it. The following code segment writes the word Hello centered on the standard output screen.

```
HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
COORD position; // position is a COORD structure
position.X = 38; // Set column near screen center
position.Y = 11; // Set row near screen center
// Place cursor there, then print
SetConsoleCursorPosition(screen, position);
cout << "Hello" << endl;
```

![](img/b0fd593dc94af7459b788a558d2ae110_521_0.png)

> NOTE: When you set a screen position, you must follow all output that your program writes there with an endl. This is necessary to ensure that the output is actually displayed at this location. If you do not use an endl, the output may be buffered and written to the screen much later, after the cursor position has changed. Following your output with the new line character '\n' does not work because it does not flush the screen buffer like endl does.

Program 7-18 positions the cursor to display a set of nested boxes near the center of the screen. Notice that it uses the Sleep function, previously seen in Chapter 5 and Chapter 6's Tying It All Together programs. This function pauses the program execution for part of a second so things do not happen too fast for the user to see them. The argument passed to the function tells it how many milliseconds it should pause. A millisecond is a thousandth of a second. So, for example, to pause execution of a program for a half second, the following function call would work.

```
Sleep(500);
```

Program 7-18 uses the command Sleep(750) to pause the program execution for 3/4 of a second after each box displays.

### Program 7-18

```
// This program demonstrates the use of Windows functions
// for positioning the cursor. It displays a series of nested
// boxes near the center of the screen.
#include <iostream>
#include <windows.h> // Needed to set cursor positions & call Sleep
using namespace std;

void placeCursor(HANDLE, int, int); // Function prototypes
void printStars(int);

int main()
{
   const int midRow = 12,
             midCol = 40,
             numBoxes = 3;

   int width, startRow, endRow;

   // Get the handle to standard output device (the console)
   HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);

   // Each loop prints one box
   for (int box = 1, height = 1; box <= numBoxes; box++, height+=2)
   {
      startRow = midRow - box;
      endRow = midRow + box;
      width = box*5 + (box+1)%2; // Adds 1 if box*5 is an even number

      // Draw box top
      placeCursor(screen, startRow, midCol-width/2);
      printStars(width);

      // Print box sides
      for (int sideRow = 1; sideRow <= height; sideRow++)
      {
         placeCursor(screen, startRow + sideRow, midCol-width/2);
         cout << '*' << endl;
         placeCursor(screen, startRow + sideRow, midCol+width/2);
         cout << '*' << endl;
      }

      // Draw box bottom
      placeCursor(screen, endRow, midCol-width/2);
      printStars(width);

      Sleep(750); // Pause 3/4 second between boxes displayed
   }

   placeCursor(screen, 20, 0); // Move cursor out of the way
   return 0;
}

