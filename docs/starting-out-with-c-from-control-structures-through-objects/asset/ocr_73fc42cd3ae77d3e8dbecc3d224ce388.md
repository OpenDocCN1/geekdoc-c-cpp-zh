```
cout << "Enter A, B, or C: ";
cin >> choice;
// The following switch is
// missing its break statements!
// switch ( choice
{
   case 'A': cout << "You entered A.\n";
   case 'B': cout << "You entered B.\n";
   case 'C': cout << "You entered C.\n";
   default: cout << "You did not enter A, B, or C!\n";
   }
   return 0;
}
```

# Program Output with Example Input Shown in Bold

```
Enter A, B, or C: A [Enter]
You entered A.
You entered B.
You entered C.
You did not enter A, B, or C!
```

# Program Output with Example Input Shown in Bold

```
Enter A, B, or C: C [Enter]
You entered C.
You did not enter A, B, or C!
```

Without the break statement, the program “falls through” all of the statements below the one with the matching case expression. Sometimes this is what you want. Program 4-25 lists the features of three TV models a customer may choose from. The Model 100 has remote control. The Model 200 has remote control and stereo sound. The Model 300 has remote control, stereo sound, and picture-in-picture capability. The program uses a switch statement with carefully omitted breaks to print the features of the selected model.

# Program 4-25

```
// This program is carefully constructed to use the "fall through"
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
```