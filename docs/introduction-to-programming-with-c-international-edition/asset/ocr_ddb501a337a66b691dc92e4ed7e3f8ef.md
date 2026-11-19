wrap a rock.) The program randomly generates a number 0, 1, or 2 representing scissor, rock, or paper. The program prompts the user to enter a number 0, 1, or 2 and displays a message indicating whether the user or the computer wins, loses, or draws. Here are sample runs:

```
scissor (0), rock (1), paper (2): 1 [Enter]
The computer is scissor. You are rock. You won
```

![](bbox=[0.74, 0.17, 0.79, 0.2])

```
scissor (0), rock (1), paper (2): 2 [Enter]
The computer is paper. You are paper too. It is a draw
```

![](bbox=[0.74, 0.24, 0.79, 0.27])

+   **3.16** (Compute the area of an equilateral triangle) Write a program that reads three edges of a triangle and computes the area if the input is valid. Otherwise, it displays that the input is invalid. The input is valid if all the edges of the triangle are equal.

+   **3.17** (Sum the digits in an integer) Programming Exercise 2.6 prompts the user to enter an integer between 0 and 1000, and displays the sum of all digits in the integer. Write a program that prompts the user to enter a three-digit integer. The program displays the sum of all digits in the integer if the input is valid; otherwise, it displays a message indicating that the integer is not a three-digit number and hence, is invalid.

+   **3.18** (Game: Multiplication for four numbers) Listing 3.4, SubtractionQuiz.cpp, randomly generates a subtraction question. Revise the program to randomly generate a multiplication question with four integers less than 5.

# Comprehensive

+   **3.19** (Geometry: point in a circle?) Write a program that prompts the user to enter a point (x, y) and checks whether the point is within the circle centered at (0, 0) with radius 10. For example, (4, 5) is inside the circle and (9, 9) is outside the circle, as shown in Figure 3.7a.

![](bbox=[0.15, 0.65, 0.7, 0.83])

FIGURE 3.7 (a) Points inside and outside of the circle. (b) Points inside and outside of the rectangle.

(Hint: A point is in the circle if its distance to (0, 0) is less than or equal to 10. The formula for computing the distance is √((x2 − x1)2 + (y2 − y1)2. Test your program to cover all cases.) Two sample runs are shown here: