+   13. An array of characters that ends with a null terminator is called a C-string.
+   14. A string literal is a C-string.
+   15. C++ provides several functions for processing C-strings.
+   16. You can obtain a C-string length using the strlen function.
+   17. You can copy a C-string to another C-string using the strcpy function.
+   18. You can compare two C-strings using the strcmp function.
+   19. You can use the itoa function to convert an integer to a C-string, and use atoi to convert a string to an integer.

# Quiz

Answer the quiz for this chapter online at www.cs.armstrong.edu/liang/cpp3e/quiz.html.

# PROGRAMMING EXERCISES

# Sections 7.2–7.4

*7.1 (Assign grades) Write a program that reads student scores, gets the best score, and then assigns grades based on the following scheme:

```
Grade is A if score is >= best - 10;
Grade is B if score is >= best - 20;
Grade is C if score is >= best - 30;
Grade is D if score is >= best - 40;
Grade is F otherwise.
```

The program prompts the user to enter the total number of students, then prompts the user to enter all of the scores, and concludes by displaying the grades. Here is a sample run:

```
Enter the number of students: 4 [Enter]
Enter 4 scores: 40 55 70 58 [Enter]
Student 0 score is 40 and grade is C
Student 1 score is 55 and grade is B
Student 2 score is 70 and grade is A
Student 3 score is 58 and grade is B
```

7.2 (Largest and Smallest integers) Write a program that reads 6 integers and displays the largest and the smallest amongst those integers.

*7.3 (Count occurrence of numbers) Write a program that reads at most 100 integers between 1 and 100 and counts the occurrence of each number. Assume the input ends with 0. Here is a sample run of the program: