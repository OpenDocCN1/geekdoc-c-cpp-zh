After the word case is a constant expression (which must be of an integer type such as an int or char), followed by a colon. The constant expression can be either an integer literal or an integer named constant. The expression cannot be a variable and it cannot be a Boolean expression such as x < 22 or n == 25. The case statement marks the beginning of a section of statements that are branched to if the value of the switch expression matches that of the case expression. Notice that, unlike most blocks of statements, no braces are required around this set of statements.

> WARNING! The expressions of each case statement in the block must be unique.

An optional default section comes after all the case statements. This section is branched to if none of the case expressions match the switch expression. Thus it functions like a trailing else in an if/else if statement.

Program 4-23 shows how a simple switch statement works.

# Program 4-23

```
// This program demonstrates the use of a switch statement.
// The program simply tells the user what character they entered.
#include <iostream>
using namespace std;

int main()
{
   char choice;

   cout << "Enter A, B, or C: ";
   cin >> choice;

   switch (choice)
   {
      case 'A':cout << "You entered A.\n";
         break;
      case 'B':cout << "You entered B.\n";
         break;
      case 'C':cout << "You entered C.\n";
         break;
      default: cout << "You did not enter A, B, or C!\n";
   }
   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter A, B, or C: B[Enter]
You entered B.

# Program Output with Different Example Input Shown in Bold

Enter A, B, or C: F[Enter]
You did not enter A, B, or C!