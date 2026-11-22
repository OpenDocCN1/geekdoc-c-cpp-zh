
| Function's Purpose | Output Parameter Type(s) | Input Parameter Type(s) | Where Defined |
|---|---|---|---|
| `strncpy` copies n characters of one string into another. | `char *` (string result) | `const char *` (source string) `int` | string |
| `strcat` concatenates one string on the end of another. | `char *` (input/output argument — first string and string result) | `const char *` (second source string) | string |
| `strlen` finds the length of its argument, counting the letters that precede the null character. | none | `const char *` (source string) | string |
| `strncat` concatenates two arguments by adding up to n characters from the second argument to the end of the first argument. | `char *` (input/output argument — first source string and string result) | `const char *` (second source string) `int` (maximum number of characters to copy from second string) | string |
| `scanf` takes one line of input as a string, stores as much as will fit in its output argument, and discards the rest. | `char *` (string result) | `int` (space available in result string) | user |
| `strcmp` compares arguments and returns a negative integer if first is less than second, zero if they are equal, and a positive integer otherwise. | none | `const char *` (two input strings) | string |

- 2. Results differ for a, b, e.

- 3. parameter: s2; pointer: s1

- 4. The call to `scanf` may be getting a string too long to fit in `s2`, and the extra characters could be overwriting memory allocated to `s1`.

- 5. `char str[6]`. The longest value ("March") has five characters, and one more is needed for the null character.

- 6. "\m"

- 7. concatenation

- 8. `strcpy(s1, s2[3]);`

```
gets(line);
for (i = 0; i < strlen(line); ++i)
    if (isupper(line[i]))
        putchar(line[i]);
```

## Review Questions

Refer to these declarations when determining the effect of the statements in Questions 1–4.

```c
char s5[5], s10[10], s20[20];
char aday[7] = "Sunday";
char another[9] = "Saturday";
```

- 1. strncpy(s5, another, 4); s5[4] = '\0';

- 2. strcpy(s10, aday[3]);

- 3. strlen(another)

- 4. strcpy(s20, aday); strcat(s20, another);

- 5. Write a function that pads a variable-length string with blanks to its maximum size. For example, if s10 is a ten-character array currently holding the string "screen", blank_pad would add three blanks (one of which would overwrite the null character) and finish the string with the null character. Be sure your function would work if no blank padding were necessary.

- 6. Write a function that would return a copy of its string argument with the first occurrence of a specified letter in uppercase.

- 7. Write functions isvowel and isconsonant that return true if their type int argument is the character code of a vowel (or consonant). Hint: Use a switch statement in isvowel.

- 8. Which one of the following would call istricky only if the string value of character array a preceded the string value of character array b?
  - a. if (a > b) istricky();
  - b. if (strcmp(a, b) < 0) istricky();
  - c. if (a < b) istricky();
  - d. if (strcmp(a, b) > 0) istricky();

- 9. What does this program fragment display?

```c
char x[80] = "Divide";
char y[80] = "Question";
printf("%s%s\n", x, y);
strcpy(x, y);
```

  - a. Divide Question
  - b. DivideQuestion
  - c. Divide Divide
  - d. Question Question

- 10. What does this program fragment display?

```c
char x[80] = "Divide";
char y[80] = "Question";
printf("%s%s\n", x, y);
strcpy(x, y);
printf("%s %s\n", x, y);
int n = strlen(x);
if (strcmp(x, y) == 0)
    printf("STRLEN = %d\n", n);
```

## Programming Projects

- 1. Write a program that loads from a data file a list of hurricanes making landfall in the U.S. along with the year they occurred and the states affected before the storm was downgraded. Place each hurricane's data on a separate line of the file. Allow the user to select whether the hurricanes should be sorted by year of occurrence or by name. Display the data in the order selected, with the year in the first column, the hurricane name in the second, and the affected states in the third. Be sure to design your sort functions to keep the year list and affected states list parallel with the hurricane names. Allow for a maximum of 30 hurricanes, but use a constant macro for this number to permit easy future expansion of the database. Sample output sorted by year:

### U.S. Hurricanes by Year of Occurrence

| Year | Name | States |
|------|------|--------|
| 1960 | Donna | FL, NC |
| 1969 | Camille | MS |
| 1972 | Agnes | FL ... |

### Hurricane Data for 1960-2012 from the National Hurricane Center

| Year | Name | States | Year | Name | States |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1960 | Donna | FL, NC | 2004 | Ivan | AL |
| 1969 | Camille | MS | 2004 | Jeanne | FL |
| 1972 | Agnes | FL | 2005 | Dennis | FL, AL |
| 1983 | Alicia | TX | 2005 | Katrina | FL, LA, MS |
| 1989 | Hugo | SC, NC | 2005 | Rita | TX, LA |
| 1992 | Andrew | FL, LA | 2005 | Wilma | FL |
| 1995 | Opal | FL, AL | 2008 | Ike | TX |
| 1999 | Floyd | NC | 2009 | Ida | MS |
| 2003 | Isabel | NC, VA | 2011 | Irene | NC, NJ, MA, VT |
| 2004 | Charley | FL, SC, NC | 2012 | Isaac | LA |
| 2004 | Frances | FL | | | |

- 2. A resistor is a circuit device designed to have a specific resistance value between its ends. Resistance values are expressed in ohms (Ω) or kilo-ohms (kΩ). Resistors are frequently marked with colored bands that encode their resistance values, as shown in Fig. 8.23. The first two bands are digits, and the third is a power-of-ten multiplier. The table below shows the meanings of each band color. For example, if the first band is green, the second is black, and the third is orange, the resistor has a value of 50 × 10³Ω or 50 kΩ. The information in the table can be stored in a C program as an array of strings.

```c
char COLOR_CODES[10][7] = {"black", "brown", "red",
"orange", "yellow", "green", "blue", "violet", "gray",
"white"};
```

Notice that "red" is COLOR_CODES[2] and has a digit value of 2 and a multiplier value of 10². In general, COLOR_CODES[n] has digit value n and multiplier value 10ⁿ.

### FIGURE 8.23 Bands Encoding the Resistance Value of a Resistor

![](img/e2e5ec857f54673e4aa2136a3f11f564_536_0.png)

### Color Codes for Resistors*

| Color | Value as Digit | Value as Multiplier |
|---|---|---|
| Black | 0 | 1 |
| Brown | 1 | 10 |
| Red | 2 | 10² |
| Orange | 3 | 10³ |
| Yellow | 4 | 10⁴ |
| Green | 5 | 10⁵ |
| Blue | 6 | 10⁶ |
| Violet | 7 | 10⁷ |
| Gray | 8 | 10⁸ |
| White | 9 | 10⁹ |

*Adapted from Sears and Zemansky's University Physics, 10th ed., edited by Hugh D. Young and Roger A. Freedman (Boston: Addison-Wesley, 2000), p. 507.

Write a program that prompts for the colors of Band 1, Band 2, and Band 3, and then displays the resistance in kilo-ohms. Include a helper function `search` that takes three parameters—the list of strings, the size of the list, and a target string, and returns the subscript of the list element that matches the target or returns –1 if the target is not in the list. Here is a short sample run:

```
Enter the colors of the resistor's three bands, beginning with
the band nearest the end. Type the colors in lowercase letters
only, NO CAPS.
Band 1 => green
Band 2 => black
Band 3 => yellow
Resistance value: 500 kilo-ohms
Do you want to decode another resistor?
=> y
Enter the colors of the resistor's three bands, beginning with
the band nearest the end. Type the colors in lowercase letters
only, NO CAPS.
Band 1 => brown
Band 2 => violet
Band 3 => gray
Invalid color: violet
Do you want to decode another resistor?
=> n
```

- 3. Write a function fact_calc that takes a string output argument and an integer input argument n and returns a string showing the calculation of n!. For example, if the value supplied for n were 6, the string returned would be "6! = 6 x 5 x 4 x 3 x 2 x 1 = 720". Write a program that repeatedly prompts the user for an integer between 0 and 9, calls fact_calc and outputs the resulting string in a box of asterisks of the right size to surround the result. If the user inputs an invalid value, the program should display an error message and reoutput for valid input. Input of the sentinel -1 should cause the input loop to exit. Sample run:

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

- 4. Write a C program that reverses the input data, as shown below:

| Input | Output |
| :--- | :--- |
| 32023 | 32023 |
| teacher | rehcaet |

- 5. Write a program that takes verbs and forms their past tense on the basis of these rules:

  - a. If verb ends in "e", add "d".
  - b. If verb ends in "ss" or "gh", add "ed".
  - c. In all other cases, inform the user that the verb may have an irregular past tense.

Print each verb and its past tense. Try the following data:
smile discuss confess declare laugh run cough teach buy

- 6. Write a program that stores lists of names (the last name first) and ages in parallel arrays and sorts the names into alphabetical order keeping the ages with the correct names. Sample output:
