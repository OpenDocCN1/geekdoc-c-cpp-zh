+   17. Write a single simple statement that has the same effect on cout as the code segment in Exercise 16.

+   18. What does the following code segment (which is written in poor style) output?
+   
+   ```
+   count = 1;
+   for ( ; ; count++)
+       if (count < 3)
+           cout << count;
+       else
+           break;
+   ```

+   19. The difference between an assignment expression and an assignment statement is a semicolon. True or false?

+   20. The sizeof operator can be used to determine whether a machine's int type is 32 or 64 bits long. True or false?

+   21. Which group of C++ operators has the lowest precedence of all?

+   22. What is the difference in effect of writing count++ versus ++count?

+   23. In what situation is it necessary to use prefix notation for the cast operation instead of functional notation?

# Programming Warm-Up Exercises

+   1. Write a Switch statement that outputs the day of the week to cout according to the int value in day that ranges from 0 to 6, with 0 being Sunday.

+   2. Extend the Switch statement in Exercise 1 so that it outputs “Error” if the value in day is not in the range of 0 through 6.

+   3. Write a For loop that outputs the days of the week, each on a separate line, starting from Saturday and working backward to Sunday.

+   4. Change the For loop in Exercise 3 so that it outputs the days of the week in forward order, starting on Wednesday and going through Tuesday.

+   5. Write a Do-While loop that prompts for and inputs a user entry of “Y” or “N”. If the user fails to enter a correct value, the loop outputs an error message and then repeats the request for the user to enter the value.

+   6. Write a code segment that adds up the positive integers, starting at 1, until the sum equals or exceeds a value read from the keyboard, and then prints the last integer added to the sum. Use a Do-While loop to do the summing.

+   7. Write a nested For loop that prints out a multiplication table for the integers 1 through 10.

+   8. Write a nested For loop that prints a filled right triangle of stars, one star on the first line, two on the next, and so on, up to the tenth line having ten stars.

+   9. Rewrite the nested loop in Exercise 8 with Do-While loops.

+   10. Rewrite the nested loop in Exercise 8 with While loops.

+   11. Write a code segment, using For loops, that prints a hollow rectangle of stars whose width and height are specified by two values read from the keyboard. The top and bottom of the rectangle is a solid row of stars, each row between the top and bottom consists of a star, then width – 2 spaces, and another star.

+   12. Write a nested For loop that outputs the hours and minutes in the period from 3:15 to 7:30.