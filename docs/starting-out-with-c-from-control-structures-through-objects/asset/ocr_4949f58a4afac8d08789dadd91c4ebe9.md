```
// Get the minimum and maximum values to display.
cout << "I will display a table of numbers and "
     << "their squares.\n";
cout << "Enter the starting number: ";
cin >> minNumber;
cout << "Enter the ending number: ";
cin >> maxNumber;

// Display the table.
cout << "Number Number Squared\n";
cout << "------------------------\n";

for (int num = minNumber; num <= maxNumber; num++)
    cout << num << "\t\t" << (num * num) << endl;

return 0;
}
```

# Program Output with Example Input Shown in Bold

I will display a table of numbers and their squares.
Enter the starting number: 6 [Enter]
Enter the ending number: 12 [Enter]

| Number | Number Squared |
| :--- | :--- |
| 6 | 36 |
| 7 | 49 |
| 8 | 64 |
| 9 | 81 |
| 10 | 100 |
| 11 | 121 |
| 12 | 144 |

Before the loop, the code in lines 11 through 16 asks the user to enter the starting and ending numbers. These values are stored in the minNumber and maxNumber variables. These values are used in the for loop's initialization and test expressions:

```
for (int num = minNumber; num <= maxNumber; num++)
```

In this loop, the num variable takes on the values from minNumber through maxNumber, and then the loop terminates.

# Using Multiple Statements in the Initialization and Update Expressions

It is possible to execute more than one statement in the initialization expression and the update expression. When using multiple statements in either of these expressions, simply separate the statements with commas. For example, look at the loop in the following code, which has two statements in the initialization expression.