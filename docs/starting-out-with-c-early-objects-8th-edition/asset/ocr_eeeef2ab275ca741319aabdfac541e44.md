```
B) int count = 10;
while (count < 5)
{   cout << "My favorite day is Sunday \\n";
    count = count + 1;
}

C) int count = 1;
while (count < 5);
{   cout << "My favorite day is Sunday \\n";
    count = count + 1;
}

D) int count = 1;
while (count < 5)
    cout << "My favorite day is Sunday \\n";
    count = count + 1;
```

5.2 Write a code segment that uses a while loop to display the odd numbers from 1 through 15.

# 5.2 Using the while Loop for Input Validation

CONCEPT: The while loop can be used to create input routines that repeat until acceptable data is entered.

Chapter 4 introduced the idea of data validation and showed how to use an if statement to validate data that is entered by the user. However, the if construct can only catch one bad value. If the user enters a second bad value after being prompted to reenter the original one, it will not be checked.

The while loop solves this problem, and is especially useful for validating input. If an invalid value is entered, a loop can require that the user re-enter it as many times as necessary until an acceptable value is received. For example, the following loop asks for a number in the range of 1 through 100:

```
cout << "Enter a number in the range 1 - 100: ";
cin >> number;
while ((number < 1) || (number > 100))
{
    cout << "ERROR: Enter a value in the range 1 - 100: ";
    cin >> number;
}
```

This code first allows the user to enter a number. This takes place just before the loop. If the input is valid, the while condition will be false, so the loop will not execute. If the input is invalid, however, the while condition will be true, so the statements in the body of the loop will be executed. They will display an error message and require the user to enter another number. The loop will continue to execute until the user enters a valid number. The general logic of performing input validation is shown in Figure 5-3.