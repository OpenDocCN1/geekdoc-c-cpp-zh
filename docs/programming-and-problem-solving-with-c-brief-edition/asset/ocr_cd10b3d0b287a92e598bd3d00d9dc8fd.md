called lowest that returns a value. Document the data flow of the parameters with appropriate comments.

+   5. Write the function prototype for the function in Exercise 4.
+   6. Write the function definition for the function in Exercise 4 so that it reads all of infile as a series of int values and returns the lowest integer input from infile.
+   7. Add comments to the function definition you wrote in Exercise 6 that state its precondition and postcondition.
+   8. Write the heading for a function called Reverse that takes two string parameters. In the second parameter, the function returns a string that is the character-by-character reverse of the string in the first parameter. The parameters are called original and lanigiro. Document the data flow of the parameters with appropriate comments.
+   9. Write the function prototype for the function in Exercise 8.
+   10. Write the function definition for the function in Exercise 8.
+   11. Add comments to the function definition you wrote in Exercise 10 that state its precondition and postcondition.
+   12. Write a void function called LowerCount that reads a line from cin, and that returns an int (count) containing the number of lowercase letters in the line. In Appendix C, you will find the description of function islower, which returns true if its char parameter is a lowercase character. Document the data flow of the parameters with appropriate comments.
+   13. Add comments to the function definition you wrote in Exercise 12 that state its precondition and postcondition.
+   14. Write a void function called GetNonemptyLine that takes an ifstream (infile) as an In/out parameter, and that reads lines from the file until it finds a line that contains characters. It should then return the line via a string parameter called line. Document the data flow of the parameters with appropriate comments.
+   15. Write a void function called SkipToEmptyLine that takes an ifstream (infile) as an In/out parameter, and that reads lines from the file until it finds a line that contains no characters. It should then return the number of lines skipped via an int parameter called skipped. Document the data flow of the parameters with appropriate comments.
+   16. Write a void function called TimeAdd that takes parameters representing two times in days, hours, and minutes, and then adds those parameters to get a new time. Each part of the time is an int. Hours range from 0 to 23, while minutes range from 0 to 59. There is no limit on the range of days. We assume that the time to be added is positive. The values in the parameters representing the first time are replaced by the result of adding the two times.

Here is an example call in which 3 days, 17 hours, and 49 minutes is added to 12 days, 22 hours, and 14 minutes:

```
days = 12;
hours = 22;
minutes = 14;
TimeAdd(days, hours, minutes, 3, 17, 49)
```

After the call, the values in the variables are as follows:

```
days = 16
hours = 16
minutes = 3
```