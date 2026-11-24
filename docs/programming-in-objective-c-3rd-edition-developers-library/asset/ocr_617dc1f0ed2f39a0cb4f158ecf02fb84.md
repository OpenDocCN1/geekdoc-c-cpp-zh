The continue statement is most often used to bypass a group of statements inside a loop based on some condition, but then to otherwise continue executing the loop. The format of the continue statement is as follows:

```
continue;
```

Don't use the break or continue statements until you become very familiar with writing program loops and gracefully exiting from them. These statements are too easy to abuse and can result in programs that are hard to follow.

# Summary

Now that you are familiar with all the basic looping constructs the Objective-C language provides, you're ready to learn about another class of language statements that enables you to make decisions during the execution of a program. The next chapter describes these decision-making capabilities in detail.

# Exercises

+   1. Write a program to generate and display a table of n and n², for integer values of n ranging from 1 through 10. Be sure to print the appropriate column headings.

+   2. A triangular number can also be generated for any integer value of n by this formula:
+   
+   triangularNumber = n (n + 1) / 2
+   
+   For example, the 10th triangular number, 55, can be calculated by substituting 10 as the value for n into the previous formula. Write a program that generates a table of triangular numbers using the previous formula. Have the program generate every fifth triangular number between 5 and 50 (that is, 5, 15, 10, ..., 50).

+   3. The factorial of an integer n, written n!, is the product of the consecutive integers 1 through n. For example, 5 factorial is calculated as follows:
+   
+   5! = 5 x 4 x 3 x 2 x 1 = 120
+   
+   Write a program to generate and print a table of the first 10 factorials.

+   4. A minus sign placed in front of a field width specification causes the field to be displayed left-justified. Substitute the following NSLog statement for the corresponding statement in Program 5.3, run the program, and compare the outputs produced by both programs:
+   
+   NSLog (@"%2i %i", n, triangularNumber);