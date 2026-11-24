The key here is that when we are on row 0, we need column 2, or more generally, column SIZE-1. When we are on row 1, we need column 1, or more generally column SIZE-2. Following this pattern, we realize that the column should be the row index subtracted from SIZE-1. Thus, this code will add square[0][2], square[1][1] and square[2][0], which are 6, 5, and 4, respectively, to obtain 15. Once again, the if statement doesn't trigger.

Once we have gone through all of these checks, if none of the if statements have triggered, we know that we have a Magic Square and output that. If any of these if statements have triggered, checksquare will be 0 and the corresponding message will get printed at the end.

Notice in the solution that all of the initial work has been generalized to work for potential magic squares of other sizes than 3x3.

Doing this forces the programmer to truly determine many patterns and figure out how to express those patterns in code. In particular, notice the use of the formula for the sum of each row, column and diagonal.

Also notice the tedious nature of this code. For this particular problem it is unavoidable. In fact, in many types of games with two dimensional grids, there is no other solution than doing an exhaustive search, as we have done here. Although this program seems complicated, no individual part of it is terribly complicated. The key to successfully putting a program such as this together is first breaking down the problem into its several different parts and solving each of those parts separately. (This typically seems less daunting than the whole task.) In the development process, only one piece at a time should be written before it is tested. Once the programmer is fairly confident that the tested piece works she should move on to working on the next part.

# 12.2 Practice Programs

Sample solutions to these problems will be included by the beginning of 2013 at the following website:

http://www.cs.ncf.ca/~dmarrero/ucf/transparency/cop3223/book

Note: Most programs with two dimensional arrays tend to involve more complexity than many of the previous examples in this book. Thus, solutions to most of these practice problems are significantly longer than practice programs in previous chapters and are likely to take significantly more time than previous practice problems may have taken. All of the solutions to these programs can be improved once functions (Chapters 13, 14) are incorporated.

+   1) Write a program that allows two users to play tic-tac-toe against each other. Ask the user to enter in their move with integers in between 0 and 2, inclusive, specifying the row and column of the square to place a piece. Assume