+   3. Write a function fact_calc that takes a string output argument and an integer input argument n and returns a string showing the calculation of n!. For example, if the value supplied for n were 6, the string returned would be "6! = 6 x 5 x 4 x 3 x 2 x 1 = 720". Write a program that repeatedly prompts the user for an integer between 0 and 9, calls fact_calc and outputs the resulting string in a box of asterisks of the right size to surround the result. If the user inputs an invalid value, the program should display an error message and reoutput for valid input. Input of the sentinel -1 should cause the input loop to exit. Sample run:

```
Enter an integer between 0 and 9 or -1 to quit => 6
**************************************************
* 6! = 6 x 5 x 4 x 3 x 2 x 1 = 720 *
**************************************************
Enter an integer between 0 and 9 or -1 to quit => 12
Invalid entry
Enter an integer between 0 and 9 or -1 to quit => 0
***************
* 0! = 1 *
***************
Enter an integer between 0 and 9 or -1 to quit => -1
```

+   4. Write a C program that reverses the input data, as shown below:

| Input | Output |
| :--- | :--- |
| 32023 | 32023 |
| teacher | rehcaet |

+   5. Write a program that takes verbs and forms their past tense on the basis of these rules:

+   a. If verb ends in "e", add "d".
+   b. If verb ends in "ss" or "gh", add "ed".
+   c. In all other cases, inform the user that the verb may have an irregular past tense.

Print each verb and its past tense. Try the following data:
smile discuss confess declare laugh run cough teach buy

+   6. Write a program that stores lists of names (the last name first) and ages in parallel arrays and sorts the names into alphabetical order keeping the ages with the correct names. Sample output: