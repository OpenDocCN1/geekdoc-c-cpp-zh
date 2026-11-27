
## 4.25 The following statements use conditional expressions. Rewrite each with an if/else statement.

- A) j = k > 90 ? 57 : 12;
- B) factor = x >= 10 ? y * 22 : y * 35;
- C) total += count == 1 ? sales : count * sales;
- D) cout << ((num % 2) == 0 ? "Even\n" : "Odd\n");

## 4.26 What will the following program display?

```cpp
#include <iostream>
using namespace std;

int main()
{
    const int UPPER = 8, LOWER = 2;
    int num1, num2, num3 = 12, num4 = 3;

    num1 = num3 < num4 ? UPPER : LOWER;
    num2 = num4 > UPPER ? num3 : LOWER;
    cout << num1 << " " << num2 << endl;

    return 0;
}
```

## 4.14 The switch Statement

CONCEPT: The switch statement lets the value of a variable or expression determine where the program will branch.

A branch occurs when one part of a program causes another part to execute. The if/else if statement allows your program to branch into one of several possible paths. It performs a series of tests (usually relational) and branches when one of these tests is true. The switch statement is a similar mechanism. It, however, tests the value of an integer expression and then uses that value to determine which set of statements to branch to. Here is the format of the switch statement:

```cpp
switch (IntegerExpression)
{
    case ConstantExpression:
        // place one or more
        // statements here

    case ConstantExpression:
        // place one or more
        // statements here

    // case statements may be repeated as many
    // times as necessary

    default:
        // place one or more
        // statements here
}
```

The first line of the statement starts with the word switch, followed by an integer expression inside parentheses. This can be either of the following:

- a variable of any of the integer data types (including char)
- an expression whose value is of any of the integer data types

On the next line is the beginning of a block containing several case statements. Each case statement is formatted in the following manner:

```cpp
case ConstantExpression:
    // place one or more
    // statements here
```

After the word case is a constant expression (which must be of an integer type), followed by a colon. The constant expression may be an integer literal or an integer named constant. The case statement marks the beginning of a section of statements. The program branches to these statements if the value of the switch expression matches that of the case expression.

WARNING! The expression of each case statement in the block must be unique.

NOTE: The expression following the word case must be an integer literal or constant. It cannot be a variable, and it cannot be an expression such as x < 22 or n == 50.

An optional default section comes after all the case statements. The program branches to this section if none of the case expressions match the switch expression. So, it functions like a trailing else in an if/else if statement.

Program 4-23 shows how a simple switch statement works.

### Program 4-23

```cpp
// The switch statement in this program tells the user something
// he or she already knows: the data just entered!
#include <iostream>
using namespace std;

int main()
{
    char choice;

    cout << "Enter A, B, or C: ";
    cin >> choice;

    switch (choice)
    {
        case 'A': cout << "You entered A\n";
            break;
        case 'B': cout << "You entered B\n";
            break;
        case 'C': cout << "You entered C\n";
            break;
        default: cout << "You did not enter A, B, or C!\n";
    }
    return 0;
}
```

**Program Output with Example Input Shown in Bold**
Enter A, B, or C: B [Enter]
You entered B.

**Program Output with Example Input Shown in Bold**
Enter A, B, or C: F [Enter]
You did not enter A, B, or C

The first case statement is case 'A':, the second is case 'B':, and the third is case 'C':. These statements mark where the program is to branch to if the variable choice contains the values 'A', 'B', or 'C'. (Remember, character variables and literals are considered integers.) The default section is branched to if the user enters anything other than A, B, or C.

Notice the break statements that are in the case 'A', case 'B', and case 'C' sections.

```cpp
switch (choice)
{
   case 'A': cout << "You entered A.\n";
              break;
   case 'B': cout << "You entered B.\n";
              break;
   case 'C': cout << "You entered C.\n";
              break;
   default:  cout << "You did not enter A, B, or C\n";
              break;
}
```

The case statements show the program where to start executing in the block and the break statements show the program where to stop. Without the break statements, the program would execute all of the lines from the matching case statement to the end of the block.

> NOTE: The default section (or the last case section, if there is no default) does not need a break statement. Some programmers prefer to put one there anyway, for consistency.

Program 4-24 is a modification of Program 4-23, without the break statements.

### Program 4-24

```cpp
1 // The switch statement in this program tells the user something
2 // he or she already knows: the data just entered!
3
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9    char choice;

   cout << "Enter A, B, or C: ";
   cin >> choice;
   // The following switch is
   // missing its break statements!
   switch (choice)
   {
      case 'A': cout << "You entered A.\n";
      case 'B': cout << "You entered B.\n";
      case 'C': cout << "You entered C.\n";
      default: cout << "You did not enter A, B, or C!\n";
   }
   return 0;
}
```

**Program Output with Example Input Shown in Bold**

```
Enter A, B, or C: A [Enter]
You entered A.
You entered B.
You entered C.
You did not enter A, B, or C!
```

**Program Output with Example Input Shown in Bold**

```
Enter A, B, or C: C [Enter]
You entered C.
You did not enter A, B, or C!
```

Without the break statement, the program “falls through” all of the statements below the one with the matching case expression. Sometimes this is what you want. Program 4-25 lists the features of three TV models a customer may choose from. The Model 100 has remote control. The Model 200 has remote control and stereo sound. The Model 300 has remote control, stereo sound, and picture-in-picture capability. The program uses a switch statement with carefully omitted breaks to print the features of the selected model.

### Program 4-25

```cpp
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

   // Display the model's features.
   cout << "That model has the following features: \n";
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

**Program Output with Example Input Shown in Bold**
Our TVs come in three models:
The 100, 200, and 300. Which do you want? **100 [Enter]**
That model has the following features:
Remote control.

**Program Output with Example Input Shown in Bold**
Our TVs come in three models:
The 100, 200, and 300. Which do you want? **200 [Enter]**
That model has the following features:
Stereo sound.
Remote control.

**Program Output with Example Input Shown in Bold**
Our TVs come in three models:
The 100, 200, and 300. Which do you want? **300 [Enter]**
That model has the following features:
Picture-in-a-picture.
Stereo sound.
Remote control.

**Program Output with Example Input Shown in Bold**
Our TVs come in three models:
The 100, 200, and 300. Which do you want? **500 [Enter]**
That model has the following features:
You can only choose the 100, 200, or 300.

Another example of how useful this "fall through" capability can be is when you want the program to branch to the same set of statements for multiple case expressions. For instance, Program 4-26 asks the user to select a grade of pet food. The available choices are A, B, and C. The switch statement will recognize either upper or lowercase letters.

### Program 4-26

```cpp
1 // The switch statement in this program uses the "fall through"
2 // feature to catch both uppercase and lowercase letters entered
3 // by the user.
4 #include <iostream>
5 using namespace std;
6
```
