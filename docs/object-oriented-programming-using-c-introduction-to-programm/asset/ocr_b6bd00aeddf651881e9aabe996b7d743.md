The application in Figure 3-20 works correctly. If the user enters a test score of 90 or greater, the “Great job!” message is displayed. If the user enters a test score that is not greater than or equal to 90, then the second question determines if the score is at least 70. If so, “You are above average” is displayed. There is no need to ask whether the test score is less than 70, because if it is not at least 70, then it must be less than 70. The answer to the question testScore < 70 must be Yes; it is impossible for the logic to take the shaded No path. Therefore, the final cout statement can never execute. Figure 3-21 shows a diagram that illustrates the dead logical path which the program will never take. The more-efficient decision-making process is as follows:

```
if (testScore >= HIGH_GRADE)
    cout << "Great job!" << endl;
else
    if (testScore >= MED_GRADE)
        cout << "You are above average" << endl;
    else
        cout << "Below average performance" << endl;
```

# T T F
»TWO TRUTHS AND A LIE: AVOIDING COMMON PITFALLS
WITH if STATEMENTS

Consider the following code segment:

```
if (c < d)
    ++d;
else if (c == d)
    c = 2;
else
    d = 7;
c = 5;
```

+   1. If, when this code segment starts, c is 8 and d is 8, then when it ends, c is 5.
+   2. If, when this code segment starts, c is 8 and d is 3, then when it ends, c is 2.
+   3. If, when this code segment starts, c is 10 and d is 10, then when it ends, c is 11.

# USING THE SWITCH STATEMENT

When you want to create different outcomes depending on specific values, you can use a series of ifs. For example, the series of nested decisions in Figure 3-22 displays an appropriate department name based on the value of a numeric variable that holds the department number.