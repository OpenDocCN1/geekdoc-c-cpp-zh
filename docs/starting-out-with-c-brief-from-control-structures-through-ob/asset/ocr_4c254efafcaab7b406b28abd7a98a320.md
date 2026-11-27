Notice the break statements that are in the case 'A', case 'B', and case 'C' sections.

```
switch (choice)
{
    case 'A': cout << "You entered A.\n";
              break;
    case 'B': cout << "You entered B.\n";
              break;
    case 'C': cout << "You entered C.\n";
              break;
    default:  cout << "You did not enter A, B, or C!\n";
              break;
}
```

The case statements show the program where to start executing in the block and the break statements show the program where to stop. Without the break statements, the program would execute all of the lines from the matching case statement to the end of the block.

> NOTE: The default section (or the last case section, if there is no default) does not need a break statement. Some programmers prefer to put one there anyway, for consistency.

Program 4-29 is a modification of Program 4-28, without the break statements.

# Program 4-29

```
1 // The switch statement in this program tells the user something
2 // he or she already knows: the data just entered!
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8     char choice;
9
10    cout << "Enter A, B, or C: ";
11    cin >> choice;
12    // The following switch is
13    // missing its break statements!
14    switch (choice)
15    {
16        case 'A': cout << "You entered A.\n";
17        case 'B': cout << "You entered B.\n";
18        case 'C': cout << "You entered C.\n";
19        default:  cout << "You did not enter A, B, or C!\n";
20    }
21    return 0;
22 }
```

# Program Output with Example Input Shown in Bold

Enter A, B, or C: A [Enter]
You entered A.
You entered B.
You entered C.
You did not enter A, B, or C!