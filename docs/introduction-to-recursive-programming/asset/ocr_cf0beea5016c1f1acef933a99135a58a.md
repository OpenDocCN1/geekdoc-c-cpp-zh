![](bbox=[0.11, 0.1, 0.89, 0.36])

Figure 12.3 Recursion tree of a backtracking algorithm that finds one solution to the four-queens puzzle.

be time-consuming, since, for example, if a queen is placed in a particular column, then the algorithm does not need to try to place other queens on that same column. Instead, the method could simply move on to the next column.

A more appropriate choice consists of using a simple list of length n. In that case, the indices of the list could represent the columns of the chessboard, and the particular value could denote the row where a queen is placed. In other words, if x is a list that represents a solution, and there is a queen in column i and row j, then we have xi = j. For example, if columns are numbered from left to right, and rows from top to bottom, both starting at 0, the solution in Figure 12.1 corresponds to the list [1, 3, 0, 2]. By using a list, after placing a (valid) queen in a row for a particular column (i), the algorithm can continue to try to place a queen in the next column (i + 1). In addition, it can keep track of the rows where there are queens, and avoid placing further queens in them.

# 12.1.2 Recursive structure

We can examine how a backtracking algorithm works by analyzing its recursion tree. Figure 12.3 illustrates it for a backtracking method that finds one solution to the four-queens puzzle. The root node represents the first call to the method, where the partial solution, drawn as a 4 x 4