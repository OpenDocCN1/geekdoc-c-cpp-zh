
## 6.18 Tying It All Together: Glowing Jack-o-lantern

Functions are not just practical. They are fun. True, they let you simplify programs by breaking them into smaller modules. And they minimize repetitive code. If you need to do the same thing in several different places in your program, you can just write a function to do it, then call that function from different places in the program instead of writing the same block of code more than once. But it also let you do new and fun things. This is because even though the function code is the same, it will behave differently every time it is called with different arguments.

For example, we could write the following printSpaces function and each time it will print a different number of spaces depending on the value passed in to its parameter n.

```
void printSpaces(int n)
{
    for (int space = 1; space <= n; space++)
        cout << " ";
}
```

Now that may not sound like fun, but let's see how we can use it and other functions to enhance the smiley face we created in Chapter 2 and the colored alphabet program we created in Chapter 5. We will start with the alphabet program and use the simple printSpaces function shown above to make the letters appear to "climb down a set of stairs" by moving them across the screen as they are displayed. So that they will all fit on one screen, we will print them in pairs.

Recall from Chapter 5, however, that the function we are using to display output in color uses a Windows operating system function, so this program will only run on Windows systems.

### Program 6-32

```
1 // This program writes the ABCs in green, red, and yellow,
2 // displaying them diagonally across the screen so they
3 // appear to be climbing down a staircase.
4
5 #include <iostream>
6 #include <windows.h> // Needed to display colors and call Sleep
7 using namespace std;
8
9 // Prototype
10 void printSpaces(int n);
11
12 int main()
13 {
14 // Bright Green = 10 Bright Red = 12 Bright Yellow = 14
15
16 // Get the handle to standard output device (the console)
17 HANDLE screen = GetStdHandle(STD_OUTPUT_HANDLE);
18
19 // Write the ABCs using 3 colors
20 // Display 2 per line, stair stepping across the screen
21 int color = 10; // Starting color = green
22 for (char letter = 'A'; letter <= 'Z'; letter+=2)
23 {
24 SetConsoleTextAttribute(screen, color); // Set the color
25 printSpaces(letter-'A'); // Indent
26 cout << letter; // Print 2 letters
27 cout << static_cast<char>(letter+1) << endl;
28 color +=2; // Choose next color
29 if (color > 14)
30 color = 10;
31
32 Sleep(280); // Pause between characters to watch them appear
33 }
34 // Restore normal text attribute (i.e. white)
35 SetConsoleTextAttribute(screen, 7);
36
37 return 0;
38 }
39
40 /**********************************************************************
41 * printSpaces
42 * Prints n spaces where n is passed as an *
43 * argument to the function.
44 ***********************************************************************/
45 void printSpaces(int n)
46 {
47 for (int space = 1; space <= n; space++)
48 cout << " ";
49 }
```

Run the program and view the results. The output display should look like the one below, but in color of course.

Now, can you modify the program to make the letters appear to climb UP the stairs? The program will still print starting with the top line and move down the screen, but the final display should look like this:

![](img/9245f44394d422ccff065269d9e9978e_419_0.png)

![](img/9245f44394d422ccff065269d9e9978e_419_1.png)

If you have trouble figuring this out, the solution can be found in the Program 6-32B.cpp file on the book's companion website.

Now let's use a function to turn the Smiley Face we created in Chapter 2's Tying It All Together into a spooky Jack-o-lantern glowing in the dark. We'll let the user pick what color to display it in.

### Program 6-33

```
// This program displays a Jack-o-lantern glowing in the dark.
// It lets the user select what color it should be.
#include <iostream>
#include <windows.h>     // Needed to display colors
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
   {
      SetConsoleTextAttribute(screen, 7); // Set to white on black
      displayMenu();                      // for menu display
      colorChoice = getChoice();

      if (colorChoice != QUIT)
      {
         SetConsoleTextAttribute(screen, colorChoice + 9);
         makeJackOLantern();
      }
   } while (colorChoice != QUIT);

   return 0;
}

/***************************************************************
 *                     displayMenu                             *
 * This function displays the menu of color choices.           *
 ***************************************************************/
void displayMenu()
{
   system("cls");                          // Clear the screen
   cout << "It will draw a Jack-o-lantern. What color should it be?\n\n"
        << "Enter 1 for Green   2 for Blue   3 for Red \n"
        << "       4 for Purple  5 for Yellow  6 to quit: ";
```

### Program 6-33 (continued)

```
45 /*
46 * getChoice
47 * This function inputs, validates, and returns *
48 * the user's menu choice. *
49 ****************************************************************/
50 int getChoice()
51 {
52 int choice;
53
54 cin >> choice;
55 while (choice < 1 || choice > MAX_CHOICE)
56 { cout << "\nThe only valid choices are 1-" << MAX_CHOICE
57 << ".\nPlease re-enter. ";
58 cin >> choice;
59 }
60 return choice;
61 }
62
63 /**************************************************************
64 * makeJackOLantern *
65 * This function draws a Jack-o-lantern *
66 * in whatever color the user selected. *
67 ****************************************************************/
68 void makeJackOLantern()
69 {
70 cout << "\n\n";
71 cout << " ^ ^\n";
72 cout << " * \n";
73 cout << " \ */\n";
74 cout << " Press ENTER to return to the menu. " ;
75 cin.get(); // Clear the previous \n out of the input buffer
76 cin.get(); // Wait for the user to press ENTER
77 }
```

## Review Questions and Exercises

### Fill-in-the-Blank and Short Answer

- 1. The ______ is the part of a function definition that shows the function name, return type, and parameter list.
- 2. If a function doesn't return a value, the word ______ will appear as its return type.
- 3. If function showValue has the following header: void showValue(int quantity) you would use the statement ______ to call it with the argument 5.
- 4. Either a function's ______ or its ______ must precede all calls to the function.
- 5. Values that are sent into a function are called ______.
- 6. Special variables that hold copies of function arguments are called ______.
- 7. When only a copy of an argument is passed to a function, it is said to be passed by ___________.
- 8. A(n) _________ eliminates the need to place a function definition before all calls to the function.
- 9. A(n) _________ variable is defined inside a function and is not accessible outside the function.
- 10. _________ variables are defined outside all functions and are accessible to any function within their scope.
- 11. _________ variables provide an easy way to share large amounts of data among all the functions in a program.
- 12. Unless you explicitly initialize numeric global variables, they are automatically initialized to ___________.
- 13. If a function has a local variable with the same name as a global variable, only the _________ variable can be seen by the function.
- 14. _________ local variables retain their value between function calls.
- 15. The _________ statement causes a function to end immediately.
- 16. _________ arguments are passed to parameters automatically if no argument is provided in the function call.
- 17. When a function uses a mixture of parameters with and without default arguments, the parameters with default arguments must be defined ___________.
- 18. The value of a default argument must be a(n) ___________.
- 19. When used as parameters, _________ variables allow a function to access the parameter's original argument.
- 20. Reference variables are defined like regular variables, except there is a(n) _________ in front of the name.
- 21. Reference variables allow arguments to be passed by ___________.
- 22. The _________ function causes a program to terminate immediately.
- 23. Two or more functions may have the same name, as long as their _________ are different.
- 24. What is the advantage of breaking your application's code into several small functions?
- 25. What is the difference between an argument and a parameter variable?
- 26. When a function accepts multiple arguments, does it matter what order the arguments are passed in?
- 27. What does it mean to overload a function?
- 28. If you are writing a function that accepts an argument and you want to make sure the function cannot change the value of the argument, what should you do?
- 29. Give an example where an argument should be passed by reference.
- 30. How do you return a value from a function?
- 31. Can a function have a local variable with the same name as a global variable?
- 32. When should a static local variable be used?
