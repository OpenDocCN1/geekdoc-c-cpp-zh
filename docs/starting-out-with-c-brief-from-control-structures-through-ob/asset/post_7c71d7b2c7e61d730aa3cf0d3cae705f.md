
```
Program Output with Example Input Shown in Bold
Enter A, B, or C: C [Enter]
You entered C.
You did not enter A, B, or C!
```

Without the break statement, the program “falls through” all of the statements below the one with the matching case expression. Sometimes this is what you want. Program 4-30 lists the features of three TV models a customer may choose from. The Model 100 has remote control. The Model 200 has remote control and stereo sound. The Model 300 has remote control, stereo sound, and picture-in-picture capability. The program uses a switch statement with carefully omitted breaks to print the features of the selected model.

### Program 4-30

```cpp
// This program is carefully constructed to use the "fallthrough"
// feature of the switch statement.
#include <iostream>
using namespace std;

int main()
{
   int modelNum; // Model number

   // Get a model number from the user.
   cout << "Our TVs come in three models:\n";
   cout << "The 100, 200, and 300. Which do you want? ";
   cin >> modelNum;

   // Display the model's features.
   cout << "That model has the following features:\n";
   switch (modelNum)
   {
      case 300: cout << "\tPicture-in-a-picture.\n";
      case 200: cout << "\tStereo sound.\n";
      case 100: cout << "\tRemote control.\n";
                  break;
      default: cout << "You can only choose the 100,";
                 cout << " 200, or 300.\n";
   }
   return 0;
}
```

Program Output with Example Input Shown in Bold
Our TVs come in three models:
The 100, 200, and 300. Which do you want? 100 [Enter]
That model has the following features:
Remote control.

(program output continues)

### Program 4-30 (continued)

Program Output with Example Input Shown in Bold
Our TVs come in three models:
The 100, 200, and 300. Which do you want? 200 [Enter]
That model has the following features:
Stereo sound.
Remote control.

Program Output with Example Input Shown in Bold
Our TVs come in three models:
The 100, 200, and 300. Which do you want? 300 [Enter]
That model has the following features:
Picture-in-a-picture.
Stereo sound.
Remote control.

Program Output with Example Input Shown in Bold
Our TVs come in three models:
The 100, 200, and 300. Which do you want? 500 [Enter]
That model has the following features:
You can only choose the 100, 200, or 300.

Another example of how useful this “fall through” capability can be is when you want the program to branch to the same set of statements for multiple case expressions. For instance, Program 4-31 asks the user to select a grade of pet food. The available choices are A, B, and C. The switch statement will recognize either upper or lowercase letters.

### Program 4-31

```cpp
// The switch statement in this program uses the "fall through"
// feature to catch both uppercase and lowercase letters entered
// by the user.
#include <iostream>
using namespace std;

int main()
{
   char feedGrade;

   // Get the desired grade of feed.
   cout << "Our pet food is available in three grades:\n";
   cout << "A, B, and C. Which do you want pricing for? ";
   cin >> feedGrade;

   // Display the price.
   switch(feedGrade)
   {
   case 'a':
   case 'A': cout << "30 cents per pound.\n";
      break;
   case 'b':
   case 'B': cout << "20 cents per pound.\n";
      break;
   case 'c':
   case 'C': cout << "15 cents per pound.\n";
      break;
   default:  cout << "That is an invalid choice.\n";
   }
   return 0;
}
```

Program Output with Example Input Shown in Bold
Our pet food is available in three grades:
A, B, and C. Which do you want pricing for? **b** [Enter]
20 cents per pound.

Program Output with Example Input Shown in Bold
Our pet food is available in three grades:
A, B, and C. Which do you want pricing for? **B** [Enter]
20 cents per pound.

When the user enters 'a' the corresponding case has no statements associated with it, so the program falls through to the next case, which corresponds with 'A'.

```cpp
case 'a':
case 'A': cout << "30 cents per pound.\n";
   break;
```

The same technique is used for 'b' and 'c'.

## Using switch in Menu Systems

The switch statement is a natural mechanism for building menu systems. Recall that Program 4-15 gives a menu to select which health club package the user wishes to purchase. The program uses if/else statements to determine which package the user has selected and displays the calculated charges. Program 4-32 is a modification of that program, using a switch statement instead of if/else if.

### Program 4-32

```cpp
// This program displays a menu and asks the user to make a
// selection. A switch statement determines which item
// the user has chosen.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int choice;           // Menu choice
   int months;           // Number of months
   double charges;       // Monthly charges

   // Constants for membership rates
   const double ADULT = 40.0;
   const double SENIOR = 30.0;
   const double CHILD = 20.0;

   // Display the menu and get a choice.
   cout << "\t\tHealth Club Membership Menu\n\n";
   cout << "1. Standard Adult Membership\n";
   cout << "2. Child Membership\n";
   cout << "3. Senior Citizen Membership\n";
   cout << "4. Quit the Program\n\n";
   cout << "Enter your choice: ";
   cin >> choice;

   // Set the numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   // Respond to the user's menu selection.
   switch (choice)
   {
   case 1:
      cout << "For how many months? ";
      cin >> months;
      charges = months * ADULT;
      cout << "The total charges are $" << charges << endl;
      break;

   case 2:
      cout << "For how many months? ";
      cin >> months;
      charges = months * CHILD;
      cout << "The total charges are $" << charges << endl;
      break;

   case 3:
      cout << "For how many months? ";
      cin >> months;
      charges = months * SENIOR;
      cout << "The total charges are $" << charges << endl;
      break;

   case 4:
      cout << "Program ending.\n";
      break;

   default:
      cout << "The valid choices are 1 through 4. Run the\n";
      cout << "program again and select one of those.\n";
   }
   return 0;
}
```

Program Output with Example Input Shown in Bold
Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: **2** [Enter]
For how many months? **6** [Enter]
The total charges are $120.00

## Checkpoint

- **4.33** Explain why you cannot convert the following if/else if statement into a switch statement.

```cpp
if (temp == 100)
    x = 0;
else if (population > 1000)
    x = 1;
else if (rate < .1)
    x = -1;
```

- **4.34** What is wrong with the following switch statement?

```cpp
switch (temp)
{
    case temp < 0 : cout << "Temp is negative.\n";
                    break;
    case temp == 0: cout << "Temp is zero.\n";
                    break;
    case temp > 0 : cout << "Temp is positive.\n";
                    break;
}
```

- **4.35** What will the following program display?

```cpp
#include <iostream>
using namespace std;

int main()
{
    int funny = 7, serious = 15;

    funny = serious * 2;
    switch (funny)
    {
    case 0 : cout << "That is funny.\n";
    break;
    case 30: cout << "That is serious.\n";
    break;
    case 32: cout << "That is seriously funny.\n";
    break;
    default: cout << funny << endl;
    }
    return 0;
}
```

- **4.36** Complete the following program skeleton by writing a switch statement that displays “one” if the user has entered 1, “two” if the user has entered 2, and “three” if the user has entered 3. If a number other than 1, 2, or 3 is entered, the program should display an error message.

```cpp
#include <iostream>
using namespace std;
int main()
{
    int userNum;
    cout << "Enter one of the numbers 1, 2, or 3 : ";
    cin >> userNum;
    //
    // Write the switch statement here.
    //
    return 0;
}
```

- **4.37** Rewrite the following program. Use a switch statement instead of the if/else statement.

```cpp
#include <iostream>
using namespace std;
int main()
{
    int selection;
    cout << "Which formula do you want to see?\n\n";
    cout << "1. Area of a circle\n";
    cout << "2. Area of a rectangle\n";
    cout << "3. Area of a cylinder\n";
    cout << "4. None of them\n";
    cin >> selection;
    if (selection == 1)
    cout << "Pi times radius squared\n";
    else if (selection == 2)
    cout << "Length times width\n";
    else if (selection == 3)
    cout << "Pi times radius squared times height\n";
    else if (selection == 4)
    cout << "Well okay then, good bye!\n";
    else
    cout << "Not good with numbers, eh?\n";
    return 0;
}
```
