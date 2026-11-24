2. Write a Boolean expression that is true when both `inFile1` and `inFile2` are in the fail state.

3. Write a branching statement that reads into a string variable called `someString`, from a file called `inFile`, if the file is not in the fail state.

4. Write a branching statement that tests whether one date comes before another. The dates are stored as integers representing the month, day, and year. The variables for the two dates are called `month1`, `day1`, `year1`, `month2`, `day2`, and `year2`. The statement should output an appropriate message depending on the outcome of the test. For example:

12/21/01 comes before 1/27/05

or

7/14/04 does not come before 7/14/04

5. Change the branching statement that you wrote for Exercise 4 so that when the first date doesn't come before the second, it sets the first date equal to the second date in addition to printing the message.

6. Write a Boolean expression that is `true` when either of the bool variables `bool1` or `bool2` is `true`, but is `false` whenever both of them are `true` or neither of them is `true`.

7. Write a branching statement that tests whether `score` is in the range of 0 to 100, and outputs an error message if it is not within that range.

8. Change the branching statement that you wrote for Exercise 7 so that `score` is in the proper range, it adds `score` to a running total variable called `scoreTotal` and increments a counter called `scoreCount`.

9. Write a code segment that reads an `int` value from each of two files, `inFile1` and `inFile2`. If neither file is in the fail state, the program writes the lesser value of the two to a file called `outfile`, and reads another value from the file that had the lesser value. If either of the files is in the fail state, then the value from the file that is not in the fail state is written to `outfile`. If both files are in the fail state, then an error message is output to `cout`. The `int` values can be input into variables `value1` and `value2`.

10. Change the following series of if-Then statements into a nested If-Else-If structure.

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

11. Write an if structure that outputs the least of three values, `count1`, `count2`, and `count3`. If more than one variable has the same lowest value, then output the value as many times as it is found in those variables.