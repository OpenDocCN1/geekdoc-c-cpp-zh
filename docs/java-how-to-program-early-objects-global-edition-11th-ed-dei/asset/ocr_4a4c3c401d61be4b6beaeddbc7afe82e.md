```
1 if (x > 5)
2    if (y > 5)
3       System.out.println("x and y are > 5");
4    else
5       System.out.println("x is <= 5");
```

in which the body of the first if is a nested if...else. The outer if statement tests whether x is greater than 5. If so, execution continues by testing whether y is also greater than 5. If the second condition is true, the proper string—"x and y are > 5"—is displayed. However, if the second condition is false, the string "x is <= 5" is displayed, even though we know that x is greater than 5. Equally bad, if the first if statement's condition is false, the inner if...else is skipped and nothing is displayed. For this exercise, add braces to the preceding code snippet to force the nested if...else statement to execute as it was intended.

# 4.28 (Another Dangling-else Problem) Based on the dangling-else discussion in Exercise 4.27, state the output for each of the following code segments when x is 9 and y is 11 and when x is 11 and y is 9. We eliminate the indentation from the following code to make the problem more challenging. [Hint: Apply the indentation conventions you've learned.]

+   a)

```
1 if (x < 10)
2    if (y > 10)
3       System.out.println("*****");
4    else
5       System.out.println("#####");
6    System.out.println("$$$$$");
```

+   b)

```
7 if (x < 10) {
8    if (y > 10)
9       System.out.println("*****");
10    else {
11       System.out.println("#####");
12       System.out.println("$$$$$");
13    }
14 }
```

# 4.29 (Another Dangling-else Problem) Based on the dangling-else discussion in Exercise 4.27, modify the following code to produce the output shown. Use proper indentation techniques. You must not make any additional changes other than inserting braces and changing the code's indentation. We've eliminated the indentation from the following code to make the problem more challenging. [Note: It's possible that no modification is necessary.]

```
1 if (y == 8)
2    if (x == 5)
3       System.out.println("90000");
4    else
5       System.out.printIn("*****");
6       System.out.println("$$$$$");
7       System.out.println("&&&&&");
```