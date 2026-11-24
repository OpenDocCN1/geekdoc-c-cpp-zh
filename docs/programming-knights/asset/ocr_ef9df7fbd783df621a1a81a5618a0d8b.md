the result. You may assume that the roots of the quadratic are real. The formula for the roots of a quadratic is given below:
x = -b ± √(b² - 4ac) / 2a

+   8) Write a void function that prints out a design of a specified character in the shape of a diamond. A diamond is specified by a positive odd integer, n. The design should have n rows, where the middle row has n stars. The first and last rows have 1 star each and each row in the first half of the diamond has two more stars in it than the previous row, while each row in the second half of the diamond has two fewer stars in it than the previous row. Here is the diamond that should be printed for n = 7:

```
*
***
*****
*******
*****
***
*
```

```
void printDiamond(char c, int n);
```

+   9) Write a function that in two positive integers: numProblems and maxNumber, and plays a multiplication game with numProblems multiplication problems that are randomly generated where each number in the multiplication problems are between 1 and maxNumber, inclusive. Your function should return the number of responses the user gets correct. In writing the function, assume that the random number generator has already been seeded and that you can just use the rand() function. The prototype is given below:

```
int multGame(int numProblems, int maxNumber);
```

+   10) Write a function that takes in six integer parameters: xl, y1, r1, x2, y2 and r2, where (x1,y1) is the center of a circle with radius r1 and (x2, y2) is the center of a circle with radius r2. Your program should return the number of intersection points between the two circles. (Hint: This number will always be 0, 1 or 2.) The function prototype is included for you below:

```
int numCross(int xl, int yl, int r1, int x2, int y2, int r2);
```