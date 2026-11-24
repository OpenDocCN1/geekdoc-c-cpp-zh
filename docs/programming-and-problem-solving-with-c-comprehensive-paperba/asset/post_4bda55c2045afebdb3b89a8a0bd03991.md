
- 12. What does the following If statement do when the value in float1 is 3.15?

```cpp
if (fabs(float1 - 3.14) < 0.00000001)
{
    cout << "The area of the circle of radius 6.0 "
         << " is approximately: " << endl;
    cout << 6.0 * 6.0 * float1;
}
```

- 13. Why does the following If statement always output "false" regardless of the value in someInt?

```cpp
if (someInt = 0)
    cout << "true";
else
    cout << "false";
```

- 14. What is output by the following code segment when score has the value 85?

```cpp
if (score < 50)
    cout << "Failing";
else if (score < 60)
    cout << "Below average";
else if (score < 70)
    cout << "Average";
else if (score < 80)
    cout << "Above average";
else if (score < 90)
    cout << "Very good";
else if (score < 100)
    cout << "Excellent";
```

- 15. What is output by the following code segment when score has the value 85?

```cpp
if (score < 50)
    cout << "Failing";
if (score < 60)
    cout << "Below average";
if (score < 70)
    cout << "Average";
if (score < 80)
    cout << "Above average";
if (score < 90)
    cout << "Very good";
if (score < 100)
    cout << "Excellent";
```

- 16. How do you fix a nested If statement that has a dangling else?

- 17. How would you write a Boolean expression in an If statement if you want the statement's then-clause to execute when file inData is in the fail state?

- 18. Is there any limit to how deeply we can nest If statements?

- 1. Write a Boolean expression that is true when the bool variable moon has the value "blue" or the value "Blue".

- 2. Write a Boolean expression that is true when both `inFile1` and `inFile2` are in the fail state.

- 3. Write a branching statement that reads into a string variable called `someString`, from a file called `inFile`, if the file is not in the fail state.

- 4. Write a branching statement that tests whether one date comes before another. The dates are stored as integers representing the month, day, and year. The variables for the two dates are called `month1`, `day1`, `year1`, `month2`, `day2`, and `year2`. The statement should output an appropriate message depending on the outcome of the test. For example:

12/21/01 comes before 1/27/05

or

7/14/04 does not come before 7/14/04

- 5. Change the branching statement that you wrote for Exercise 4 so that when the first date doesn't come before the second, it sets the first date equal to the second date in addition to printing the message.

- 6. Write a Boolean expression that is `true` when either of the bool variables `bool1` or `bool2` is `true`, but is `false` whenever both of them are `true` or neither of them is `true`.

- 7. Write a branching statement that tests whether `score` is in the range of 0 to 100, and outputs an error message if it is not within that range.

- 8. Change the branching statement that you wrote for Exercise 7 so that `score` is in the proper range, it adds `score` to a running total variable called `scoreTotal` and increments a counter called `scoreCount`.

- 9. Write a code segment that reads an `int` value from each of two files, `inFile1` and `inFile2`. If neither file is in the fail state, the program writes the lesser value of the two to a file called `outfile`, and reads another value from the file that had the lesser value. If either of the files is in the fail state, then the value from the file that is not in the fail state is written to `outfile`. If both files are in the fail state, then an error message is output to `cout`. The `int` values can be input into variables `value1` and `value2`.

- 10. Change the following series of if-Then statements into a nested If-Else-If structure.

```
if (score > 100)
    cout << "Buffer.";
if (score <= 100 && score > 80)
    cout << "Weekend regular.";
if (score <= 80 && score > 72)
    cout << "Competitive player.";
if (score <= 72 && score > 68)
    cout << "Turn pro!";
if (score <= 68)
    cout << "Time to go on tour!";
```

- 11. Write an if structure that outputs the least of three values, `count1`, `count2`, and `count3`. If more than one variable has the same lowest value, then output the value as many times as it is found in those variables.

- 12. The following program segment is not supposed to print anything, yet it outputs the first error message, "Error in maximum: 100". What's wrong, and how would you correct it? Why doesn't the code output both error messages?

maximum = 75;
minimum = 25;
if (maximum = 100)
    cout << "Error in maximum: " << maximum << endl;
if (minimum = 0)
    cout << "Error in minimum: " << minimum << endl;

- 13. Write an IF statement that takes the square root of the variable area only when its value is nonnegative. Otherwise, the statement should set area equal to its absolute value and then take the square root of the new value. The result should be assigned to the variable root.

- 14. Write a test plan for the following branching structure.

cout << "The water is a ";
if (temp > 212)
    cout << "gas.";
else if (temp > 32)
    cout << "liquid.";
else
    cout << "solid.";

- 15. Write a test plan for the following branching structure. (Note that the test for a leap year given here does not include the special rules for century years.)

if (month == 2 && day > 28)
    if (year%4 == 0)
        cout << "Date error. Not a leap year."
    else
        if (day > 29)
            cout << "Date error. Improper day for February.";

## Programming Problems

- 1. Write a C++ program that computes a student's grade for an assignment as a percentage given the student's score and the total points. The final score should be rounded up to the nearest whole value using the ceil function in the <cmath> header file. You should also display the floating-point result up to 5 decimal places. The input to the program must come from a file containing a single line with the score and total separated by a space. In addition, you should print to the console "Excellent" if the grade is greater than 90, "Well Done" if the grade is greater than 80, "Good" if the grade is greater than 70, "Need Improvement" if the grade is greater than or equal to 60, and "Fail" if the grade is less than 50.

- 2. ROT13 (rotate by 13 places) is a simple letter substitution cipher that is an instance of a Caesar cipher developed in ancient Rome and used by Julius Caesar who used it in his private correspondence. ROT13 replaces a letter with the letter 13 letters after it in the alphabet. The following table demonstrates the translation in ROT13:

| A | ↔ | N |
|---|---|---|
| B | ↔ | O |
| C | ↔ | P |
| D | ↔ | Q |
| E | ↔ | R |
| F | ↔ | S |
| G | ↔ | T |
| H | ↔ | U |
| I | ↔ | V |
| J | ↔ | W |
| K | ↔ | X |
| L | ↔ | Y |
| M | ↔ | Z |

Thus, the translation of the word JULIUS using ROT13 would be WHYVHE. Write a C++ program that inputs a letter and outputs the corresponding letter using the ROT13 encoding scheme above. Your output should look like G -> T.

- 3. Use functional decomposition to write a C++ program that inputs a letter and outputs the corresponding International Civil Aviation Organization alphabet word (these are the words that pilots use when they need to spell something out over a noisy radio channel). The alphabet is as follows:

| A | Alpha |
|---|---|
| B | Bravo |
| C | Charlie |
| D | Delta |
| E | Echo |
| F | Foxtrot |
| G | Golf |
| H | Hotel |
| I | India |
| J | Juliet |
| K | Kilo |
| L | Lima |
| M | Mike |
| N | November |
| O | Oscar |
| P | Papa |
| Q | Quebec |
| R | Romeo |
| S | Sierra |
| T | Tango |
| U | Uniform |
| V | Victor |
| W | Whiskey |
| X | X-ray |
| Y | Yankee |
| Z | Zulu |

Be sure to use proper formatting and appropriate comments in your code. Provide appropriate prompts to the user. The output should be labeled clearly and formatted neatly.

- 4. Use functional decomposition to write a C++ program that asks the user to enter his or her weight and the name of a planet. The program then outputs how much the user would weigh on that planet. The following table gives the factor by which the weight must be multiplied for each planet. The program should output an error message if the user doesn't type a correct planet name. The prompt and the error message should make it clear to the user how a planet name must be entered. Be sure to use proper formatting and appropriate comments in your code. The output should be labeled clearly and formatted neatly.

| Planet | Factor |
|---|---|
| Mercury | 0.4155 |
| Venus | 0.8975 |
| Earth | 1.0 |
| Moon | 0.166 |
| Mars | 0.3507 |
| Jupiter | 2.5374 |
| Saturn | 1.0677 |
| Uranus | 0.8947 |
| Neptune | 1.1794 |
| Pluto | 0.0899 |

- 5. Use functional decomposition to write a C++ program that takes a number in the range of 1 to 12 as input, and outputs the corresponding month of the year, where 1 is January, and so on. The program should output an error message if the number entered is not in the required range. The prompt and the error message should make it clear to the user how a month number must be entered. Be sure to use proper formatting and appropriate comments in your code. The output should be labeled clearly and formatted neatly.

- 6. Use functional decomposition to write a C++ program that takes a number in the range of 0 to 6 and a second number in the range of 1 to 366 as input. The first number represents the day of the week on which the year begins, where 0 is Sunday, and so on. The second number indicates the day of the year. The program then outputs the name of the day of the week corresponding to the day of the year. The number of the day of the week can be computed as follows:

```
(start day + day of year - 1) % 7
```
