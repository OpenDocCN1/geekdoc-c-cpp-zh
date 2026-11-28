
## 4.35 Rewrite the following conditional expressions as if/else statements.

- A) j = k > 90 ? 57 : 12;
- B) factor = x >= 10 ? y * 22 : y * 35;
- C) total += count == 1 ? sales : count * sales;
- D) cout << ((num % 2) == 0 ? "Even\n" : "Odd\n");

## 4.36 What will the following program segment display?

```
const int UPPER = 8, LOWER = 2;
int num1, num2, num3 = 12, num4 = 3;

num1 = num3 < num4 ? UPPER : LOWER;
num2 = num4 > UPPER ? num3 : LOWER;
cout << num1 << " " << num2 << endl;
```

## 4.12 The switch Statement

> **CONCEPT:** The switch statement uses the value of a variable or expression to determine where the program will branch to.

A branch occurs when one part of a program causes another part to execute. The if/else if statement, introduced earlier in this chapter, allows your program to branch to one of several possible paths. It performs a series of tests (usually relational) and branches when one of these tests is true. The switch statement is a similar mechanism. It, however, tests the value of an integer expression and then uses that value to determine which set of statements to branch to. Here is the format of the switch statement:

```
switch (IntegerExpression)
{
   case ConstantExpression: // Place one or more
                              // statements here

   case ConstantExpression: // Place one or more
                              // statements here

   // case statements may be repeated
   // as many times as necessary

   default:                 // Place one or more
                              // statements here
}
```

The first line of the statement starts with the word switch, followed by an integer expression inside parentheses. This can be either of the following:

- A variable of any of the integer data types (including char).
- An expression whose value is of any of the integer data types.

On the next line is the beginning of a block containing several case statements. Each case statement is formatted in the following manner:

```
case ConstantExpression: // Place one or more
                             // statements here
```

After the word case is a constant expression (which must be of an integer type such as an int or char), followed by a colon. The constant expression can be either an integer literal or an integer named constant. The expression cannot be a variable and it cannot be a Boolean expression such as x < 22 or n == 25. The case statement marks the beginning of a section of statements that are branched to if the value of the switch expression matches that of the case expression. Notice that, unlike most blocks of statements, no braces are required around this set of statements.

> **WARNING!** The expressions of each case statement in the block must be unique.

An optional default section comes after all the case statements. This section is branched to if none of the case expressions match the switch expression. Thus it functions like a trailing else in an if/else if statement.

Program 4-23 shows how a simple switch statement works.

### Program 4-23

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

### Program Output with Example Input Shown in Bold

Enter A, B, or C: B **[Enter]**
You entered B.

### Program Output with Different Example Input Shown in Bold

Enter A, B, or C: F **[Enter]**
You did not enter A, B, or C!

The first case statement is case 'A', the second is case 'B', and the third is case 'C'. These statements mark where the program is to branch to if the variable choice contains the values 'A', 'B', or 'C'. (Remember, character variables and literals are considered integers.) The default section is branched to if the user enters anything other than A, B, or C.

Notice the break statements at the end of the case 'A', case 'B', and case 'C' sections.

```
switch (choice)
{
    case 'A':cout << "You entered A.\n";
             break; // <———
    case 'B':cout << "You entered B.\n";
             break;
    case 'C':cout << "You entered C.\n";
             break;
    default:cout << "You did not enter A, B, or C!\n";
             break;
}
```

The break statement causes the program to exit the switch statement. The next statement executed after encountering a break statement will be whatever statement follows the closing brace that terminates the entire switch statement. A break statement is needed whenever you want to "break out of" a switch statement because it is not automatically exited after carrying out a set of statements the way an if/else statement is.

The case statements show the program where to start executing in the block, and the break statements show the program where to stop. Without the break statements, the program would execute all of the lines from the matching case statement to the end of the block.

NOTE: The default section (or the last case section if there is no default) does not need a break statement. Some programmers prefer to put one there anyway for consistency.

Program 4-24 is a modification of Program 4-23 that demonstrates what happens if the break statements are omitted.

### Program 4-24

```
1 // This program demonstrates how a switch statement
2 // works if there are no break statements.
3
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9     char choice;
10
11    cout << "Enter A, B, or C: ";
12    cin >> choice;
```

### Program 4-24 (continued)

```
13 // The following switch statement is missing its break statements!
14 switch (choice)
15 {
16 case 'A':cout << "You entered A.\n";
17 case 'B':cout << "You entered B.\n";
18 case 'C':cout << "You entered C.\n";
19 default :cout << "You did not enter A, B, or C!\n";
20 }
21 return 0;
22 }
```

### Program Output with Example Input Shown in Bold

```
Enter A, B, or C: A[Enter]
You entered A.
You entered B.
You entered C.
You did not enter A, B, or C!
```

### Program Output with Different Example Input Shown in Bold

```
Enter A, B, or C: C[Enter]
You entered C.
You did not enter A, B, or C!
```

Without the break statement, Program 4-24 "falls through" all of the statements below the one with the matching case expression. Sometimes this is what you want. Program 4-25 lists the features of three TV models a customer may choose from. Model 100 includes a 42" LCD flat screen. Model 200 includes 1080p high definition picture as well as a 42" LCD flat screen. Model 300 includes all of this as well as a built-in digital video recorder (DVR). The program uses a switch statement with carefully omitted breaks to print the features of the selected model.

### Program 4-25

```
1 // This program is carefully constructed to use the
2 // "fall through" feature of the switch statement.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 int modelNum;
9
10 // Display available models and get the user's choice
11 cout << "Our TVs come in three models: The 100, 200, and 300.\n";
12 cout << "Which do you want? ";
13 cin >> modelNum;
14
```

### Program 4-25 (continued)

```
15 // Display the features of the selected model
16 cout << "\nThat model has the following features:\n";
17
18 switch (modelNum)
19 {
20   case 300: cout << " Built-in DVR \n";
21   case 200: cout << " 1080p high definition picture \n";
22   case 100: cout << " 42\" LCD flat screen \n";
23      break;
24
25   default : cout << "You can only choose the 100, 200, or 300. \n ";
26
27   return 0;
28 }
```

### Program Output with Example Input Shown in Bold

```
Our TVs come in three models: The 100, 200, and 300.
Which do you want? 100[Enter]
That model has the following features:
42" LCD flat screen
```

### Program Output with Different Example Input Shown in Bold

```
Our TVs come in three models: The 100, 200, and 300.
Which do you want? 200[Enter]
That model has the following features:
1080p high definition picture
42" LCD flat screen
```

### Program Output with Different Example Input Shown in Bold

```
Our TVs come in three models: The 100, 200, and 300.
Which do you want? 300[Enter]
That model has the following features:
Built-in DVR
1080p high definition picture
42" LCD flat screen
```

### Program Output with Different Example Input Shown in Bold

```
Our TVs come in three models: The 100, 200, and 300.
Which do you want? 500[Enter]
That model has the following features:
You can only choose the 100, 200, or 300.
```

Another example of how useful this "fall through" capability can be is when you want the program to branch to the same set of statements for multiple case expressions. For instance, Program 4-26 asks the user to select a grade of dog food. The available choices are A, B, and C. The switch statement will recognize either uppercase or lowercase letters.
