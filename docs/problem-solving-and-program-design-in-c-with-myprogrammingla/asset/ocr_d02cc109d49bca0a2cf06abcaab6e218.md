initials. If the user types in 2015 and then the letters BMC, we would expect the second call to printf to display the message

```
BM, please enter your coin information for 2015.
```

Instead, it displays a blank line followed by

```
BM, please enter your coin information for 2015.
```

To understand why, let's examine the status of memory at the time of the call to printf.

| year | first | middle | last |
| :--- | :--- | :--- | :--- |
| 2015 | \n | B | M |

The value of year is correct, but the three characters stored are not 'B', 'M', 'C', but '\n', 'B', and 'M'. The \n in first is the character that results from the user pressing the <enter> key after entering the number 2015. The scan of 2015 stopped at this character, so it was the first character processed by the statement

```
scanf("%c%c%c", &first, &middle, &last);
```

Because the letter C was not yet scanned, it will be scanned during the next scanf call. This lead to further problems. The statement

```
scanf("%d", &dollars);
```

does not copy a value into dollars because the next character to scan is c, which is not a digit character. Consequently, dollars will retain whatever value it happens to have. The same is true for variables quarters, dimes, nickels, and pennies, and, therefore, the results displayed by the program would be meaningless.

One simple way to repair the program would be to insert a space before the first %c placeholder. Then scanf will skip spaces (including carriage returns) before scanning a character.

```
scanf(" %c%c%c", &first, &middle, &last);
```

Figure 2.19 shows another error that may or may not cause the program to abort with a run-time error message. The programmer has left out the & (address-of) operators on the variables in the call to scanf. Because scanf does not know where to find first and second, it is unable to store in them the values entered by the user. In this instance, if the program runs to completion, it will use whatever “garbage” values were originally in the memory locations named first and second.

# Logic Errors

Logic errors occur when a program follows a faulty algorithm. Because logic errors usually do not cause run-time errors and do not display error messages, they are very difficult to detect. The only sign of a logic error may be incorrect program output. You can detect logic errors by testing the program thoroughly,

logic error an error caused by following an incorrect algorithm