
NOTE: You might have noticed in the output that for some months, such as months 5 and 6, the interest amount plus the principal amount does not add up to the monthly payment amount. Also, for some months, the previous balance minus the principal paid does not exactly equal the new balance. These problems are due to round-off error, which is caused by a disparity between the precision of a value a computer stores internally and the precision of the value it displays. Do not worry about this for now. You will learn later how to deal with this.

### Testing the Program

Testing the program has been left as an exercise for you to do. Use what you learned in Section 5.13 about developing good test cases to develop a set of cases you can use to test Program 5.25. The program runs correctly except for one special case, where it fails. The program design failed to realize the need to handle this special case differently than it handles other data. Try to come up with input data for a test case that reveals the error. Then, once you have identified the problem, see if you can revise the program to fix it. A corrected version of Program 5-25 can be found in the pr5-25B.cpp file of the Chapter 5 programs folder on the book's companion website.

### Lightning Lanes Case Study

The following additional case study, which contain applications of material introduced in Chapter 5, can be found on the book's companion website.

On Tuesday afternoons, Lightning Lanes Bowling Alley runs a special class to teach children to bowl. Each lane has an instructor who works with a team of four student bowlers and instructs them as they bowl three lines (i.e., games). The management of Lightning Lanes has asked you to develop a program that will report each student's three-game average score and compare it to the average score they bowled the previous week. In this way, the students can see how much they are improving. The program will use looping structures and data validation techniques learned in Chapter 5.

## 5.15 Tying It All Together: What a Colorful World

In Chapter 5's Tying It All Together section we'll take a look at how to use the looping constructs you learned about in this chapter, along with colorful output characters, to create interesting screen displays.

All the C++ programs you have seen so far produce output that is white on a black background. This is because they use the standard C++ iostream libraries, which can only display output in these two colors. However, C++ compilers provide other libraries you can use to call operating system functions that can display output in many colors. Because these libraries are tailored to specific operating systems, programs that use them will only run on the system they were written for.

Here is how to use Microsoft Windows functions to create programs with colorful output that can run on Windows 2000 and newer operating systems.

The first thing you need to do is include the following file in your program so you will be able to use the functions you need:

```
#include <windows.h>
```

Next, because programs can actually access more than one screen device at a time, you will need to indicate which screen you want the colors you set to appear on. The cout object writes to the standard output screen. You can set colors on this screen by providing a handle to it. A handle is an object of type HANDLE, which is defined by Microsoft Windows. Here is how to obtain a handle to the standard output screen:

```
HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
```

GetStdHandle is a Windows-specific library function and STD_OUTPUT_HANDLE is a Windows-specific constant.

The easiest way to set a color is to call the SetConsoleTextAttribute function and pass it the name of the handle to the output screen and a number that tells what color you want the output text to appear in. Table 5-5 shows the number that corresponds to each color.

| Number | Text Color | Number | Text Color |
|---|---|---|---|
| 0 | Black | 8 | Bright Black |
| 1 | Blue | 9 | Bright Blue |
| 2 | Green | 10 | Bright Green |
| 3 | Cyan | 11 | Bright Cyan |
| 4 | Red | 12 | Bright Red |
| 5 | Purple | 13 | Bright Purple |
| 6 | Yellow | 14 | Bright Yellow |
| 7 | White | 15 | Bright White |

Once you set a color it will remain in effect for all output text until you set a new one.

The following code segment shows how you can write the string “red” in red, “white” in white, “blue” in blue, and “bright yellow” in bright yellow.

```
SetConsoleTextAttribute(screen, 4);
cout << "Red" << endl;
SetConsoleTextAttribute(screen, 7);
cout << "White" << endl;
SetConsoleTextAttribute(screen, 1);
cout << "Blue" << endl;
SetConsoleTextAttribute(screen, 14);
cout << "Bright Yellow" << endl;
```

Here are two programs that use color. Neither one requires any input. Try running them to see their output displayed in color. Program 5-26 uses a loop to display “Hello World” on a black background in each of the 16 colors shown in Table 5-5.

### Program 5-26

```
// This program demonstrates Windows functions to print colored
// text. It displays " Hello World!" in 16 different colors.
#include <iostream>
#include <windows.h>     // Needed to display colors and call Sleep
using namespace std;

int main()
{
   // Create a handle to the computer screen.
   HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);

   // Write 16 lines in 16 different colors.
   for (int color = 0; color < 16; color++)
   {
      SetConsoleTextAttribute(screen, color);
      cout << " Hello World!" << endl;
      Sleep(400);     // Pause between lines to watch them appear
   }

   // Restore the normal text color
   SetConsoleTextAttribute(screen, 7);
   return 0;
}
```

Notice in Program 5-26 that each cout statement ended with an endl. This is needed to “flush” the buffer to ensure that all the output has been written to the screen before you change to another color. A \n will not work because it causes output to go to the next line, but does not flush the output buffer.

Program 5-27 provides another example of creating colorful output. It uses a loop to print the ABCs in color, alternating between bright green, red, and yellow.

### Program 5-27

```
// This program writes the ABCs in green, red, and yellow.
#include <iostream>
#include <windows.h>     // Needed to display colors and call sleep
using namespace std;

int main()
{
   // Bright Green = 10   Bright Red = 12   Bright Yellow = 14

   // Get the handle to standard output device (the console)
   HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
   (program continues)
```

### Program 5-27 (continued)

```
// Write the ABCs using 3 colors
int color = 10; // Starting color = green
for (char letter = 'A'; letter <= 'Z'; letter++)
{
    SetConsoleTextAttribute(screen, color); // Set the color
    cout << letter << " " << endl; // Print the letter

    color += 2; // Choose next color
    if (color > 14)
        color = 10;

    Sleep(280); // Pause between characters to watch them appear
}
// Restore normal text attribute (i.e. white)
SetConsoleTextAttribute(screen, 7);
return 0;
}
```

There are three important things to remember when working with colors:

- Include the `<windows.h>` header file.
- Follow each cout statement with an endl.
- Always set the text color back to normal (i.e., white) before quitting.

## Review Questions and Exercises

### Fill-in-the-Blank

- 1. To ______ a value means to increase it by one.
- 2. To ______ a value means to decrease it by one.
- 3. When the increment or decrement operator is placed before the operand (or to the operand’s left), the operator is being used in ______ mode.
- 4. When the increment or decrement operator is placed after the operand (or to the operand’s right), the operator is being used in ______ mode.
- 5. The statement or block that is repeated is known as the ______ of the loop.
- 6. Each repetition of a loop is known as a(n) ______.
- 7. A loop that evaluates its test expression before each repetition is a(n) ______ loop.
- 8. A loop that evaluates its test expression after each repetition is a(n) ______ loop.
- 9. A loop that does not have a way of stopping is a(n) ______ loop.
- 10. A(n) ______ is a variable that “counts” the number of times a loop repeats.
