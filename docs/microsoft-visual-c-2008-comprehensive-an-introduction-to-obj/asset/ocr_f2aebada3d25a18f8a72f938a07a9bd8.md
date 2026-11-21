+   6. Create a Form that contains a guessing game with five RadioButtons numbered 1 through 5. Randomly choose one of the RadioButtons as the winning button. When the user clicks a RadioButton, display a message indicating whether the user is right.
+   
+   Add a Label to the Form that provides a hint. When the user's mouse hovers over the label, notify the user of one RadioButton that is incorrect. After the user makes a selection, disable all the RadioButtons. Save the project as GuessANumber.

> >> NOTE You can create a random number that is at least min but less than max using the following statements:
> 
> ```
> Random RandomClass = new Random();
> int randomNumber;
> randomNumber = RandomClass.Next(min, max);
> ```

+   7. Create a Form that contains two randomly generated arrays, each containing 100 numbers. Include two Buttons labeled “1” and “2”. Starting with position 0 in each array, ask the user to guess which of the two arrays contains the higher number and to click one of the two buttons to indicate the guess. After each button click, the program displays the values of the two compared numbers, as well as running counts of the number of correct and incorrect guesses. After the user makes a guess, disable the Buttons while the user views the results. After clicking a Next button, the user can make another guess using the next two array values. If the user makes more than 100 guesses, the program should reset the array subscript to 0 so the comparisons start over, but continue to keep a running score. Save the project as PickLarger.

# DEBUGGING EXERCISES

> >> NOTE Immediately save the two project folders with their new names before starting to correct their errors.

Each of the following files or projects in the Chapter.12 folder on your Student Disk has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file or project using the same filename preceded with Fixed. For example, the file DebugTwelve1.cs will become FixedDebugTwelve1.cs and the project folder for DebugTwelve3 will become FixedDebugTwelve3.

+   a. DebugTwelve1.cs
+   b. DebugTwelve2.cs
+   c. DebugTwelve3.cs
+   d. DebugTwelve4.cs