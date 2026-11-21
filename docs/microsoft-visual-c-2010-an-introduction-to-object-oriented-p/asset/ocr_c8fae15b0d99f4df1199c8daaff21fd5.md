until the correct guess is made. After the user guesses correctly, display the number of guesses made. Save the file as GuessingGame2.cs.

Recall that you can generate a random number between min and max using the following statements:

```
Random ranNumberGenerator = new Random();
int randomNumber;
randomNumber = ranNumberGenerator.Next(min, max);
```

+   b. Modify the GuessingGame2 program so that the player is criticized for making a “dumb” guess. For example, if the player guesses that the random number is 4 and is told that the guess is too low, and then the player subsequently makes a guess lower than 4, display a message that the user should have known not to make such a low guess. Save the file as GuessingGame3.cs.

# Debugging Exercises

Each of the following files in the Chapter.05 folder of your downloadable student files has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file using the same filename preceded by Fixed. For example, save DebugFive1.cs as FixedDebugFive1.cs.

+   a. DebugFive1.cs
+   b. DebugFive2.cs
+   c. DebugFive3.cs
+   d. DebugFive4.cs

# Up For Discussion

+   1. Suppose you wrote a program that you suspect is in an infinite loop because it keeps running for several minutes with no output and without ending. What would you add to your program to help you discover the origin of the problem?

+   2. Suppose that every employee in your organization has a seven-digit logon ID number for retrieving personal information, some of which might be sensitive in nature. For example, each employee has access to his own salary data and insurance claim information, but not to the information of others. Writing a loop would be useful to guess every combination of seven digits in an ID. Are there any circumstances in which you should try to guess another employee’s ID number?