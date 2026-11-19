

| | x | y | u | v | w | |
|---|---|---|---|---|---|---|
| u | 1/2 | 0 | 1 | -1/2 | 0 | 2 <- 2/(1/2) = 4 |
| y | 1/2 | 1 | 0 | 1/2 | 0 | 10 <- 10/(1/2) = 20 |
| w | 3/2 | 0 | 0 | -1/2 | 1 | 10 <- 10/(3/2) = 20/3 |
| | -1/2 | 0 | 0 | 3/2 | 0 | 30 |

The smallest positive ratio is 4 and so we select u as the departing variable. So we must put a pivoting 1 in the first row, first column via the operation 2R1:

| | x | y | u | v | w | |
|---|---|---|---|---|---|---|
| | 1 | 0 | 2 | -1 | 0 | 4 |
| | 1/2 | 1 | 0 | 1/2 | 0 | 10 |
| | 3/2 | 0 | 0 | -1/2 | 1 | 10 |
| | -1/2 | 0 | 0 | 3/2 | 0 | 30 |

Now we put zeros in the rest of the column via the operations -(1/2)R1 + R2, -(3/2)R1 + R3 and (1/2)R1 + R4 to get

| | x | y | u | v | w | |
|---|---|---|---|---|---|---|
| x | 1 | 0 | 2 | -1 | 0 | 4 |
| y | 0 | 1 | -1 | 1 | 0 | 8 |
| w | 0 | 0 | -3 | 1 | 1 | 4 |
| | 0 | 0 | 1 | 1 | 0 | 32 |

Now the optimal criterion is satisfied with (x, y, u, v, w) = (4, 8, 0, 0, 4). Hence, the optimal solution is z = 32 with x = 4 and y = 8. In other words, the company should have the workers produce four of first toy and eight of the second in order to achieve a maximal profit of $32.

We could have also solved this problem geometrically, the graph of the feasible solution derived from the constraints together with the extreme points would look like this:

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_77_0.png)

We now test the five points in the objective function and whichever yields the largest value must correspond to the optimal solution.

| (x, y) | (0, 0) | (0, 10) | (10, 0) | (4, 8) | (8, 4) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| z = 2x + 3y | 0 | 30 | 20 | 32 | 28 |

So we reconfirm that the maximum value of objective function is 32 and occurs when x = 4 and y = 8.

### Example 2.18 We give one last example to illustrate what the case of no solution can look like. The linear programming problem is the following:

```
Maximize z = x_1 + 2x_2 + 3x_3, Subject to \begin{cases} x_1 - x_2 - x_3 \le 2 \\ x_1 + x_2 - x_3 \ge -1 \\ x_1, x_2, x_3 \ge 0 \end{cases}
```

The linear programming problem as it stands is not in standard form. This can easily be amended by multiplying the second constraint by -1 to get

```
Maximize z = x_1 + 2x_2 + 3x_3, Subject to \begin{cases} x_1 - x_2 - x_3 \le 2 \\ -x_1 - x_2 + x_3 \le 1 \\ x_1, x_2, x_3 \ge 0 \end{cases}
```

The canonical form is then

Maximize \( z = x_1 + 2x_2 + 3x_3 \), Subject to \(\left\{\begin{array}{l} x_1 - x_2 - x_3 + u = 2 \\ -x_1 - x_2 + x_3 + v = 1 \\ x_1, x_2, x_3, u, v \ge 0 \end{array}\right.\)

The initial tableau is then

| | x₁ | x₂ | x₃ | u | v | |
|---|---|---|---|---|---|---|
| u | 1 | -1 | -1 | 1 | 0 | 2 |
| v | -1 | -1 | 1 | 0 | 1 | 1 |
| | -1 | -2 | -3 | 0 | 1 | 0 |

Because of the -3 in the objective row, the entering variable is \( x_3 \). The resulting ratios yield only one which is positive, so the departing variable is v which puts the pivot in the second row, third column.

| | x₁ | x₂ | x₃ | u | v | |
|---|---|---|---|---|---|---|
| u | 1 | -1 | -1 | 1 | 0 | 2 | ← 2/-1 = -2 |
| v | -1 | -1 | 1 | 0 | 1 | 1 | ← 1/1 = 1 |
| | -1 | -2 | <u>3</u> | 0 | 1 | 0 |

The pivot is already 1, so we proceed to put zeros in the rest of the column via the operations \( R_2 + R_1 \) and \( 3R_2 + R_3 \) and yet

| | x₁ | x₂ | x₃ | u | v | |
|---|---|---|---|---|---|---|
| u | 0 | -2 | 0 | 1 | 1 | 3 |
| v | -1 | -1 | 1 | 0 | 1 | 1 |
| | -4 | -5 | 0 | 0 | 4 | 3 |

Because of the -5 in the objective row, the next entering variable is \( x_2 \). Notice now that the resulting ratios yield only negative ratios and it is at this point that we can conclude that the linear programming problem has no solution.

| | x1 | x2 | x3 | u | v | |
|---|---|---|---|---|---|---|
| u | 0 | -2 | 0 | 1 | 1 | 3 <- 3/ - 2 = -(3/2) |
| v | -1 | -1 | 1 | 0 | 1 | 1 <- 1/ - 1 = -1 |
| | -4 | -5 | 0 | 0 | 4 | 3 |

## EXERCISES

- 1. Put each of the following problems in first standard form and then canonical form and determine which of them can be solved by the method given in this section:

  - a. Minimize z = x - y, Subject to {
    x - 2y >= 24
    2x - y = 18
    x, y >= 0
    }

  - b. Minimize z = x1 - x2 - x3 + 2x4
    Subject to {
    x1 - x2 + 2x3 + x4 = 4
    x1 - x2 - 3x3 - x4 >= 2
    4x1 + 6x2 + 8x3 + 3x4 <= -1
    x1, x2, x3, x4 >= 0
    }

- 2. Solve the following linear programming problems using both the geometric method and the simplex method:

  - a. Maximize z = x + y, Subject to {
    4x + 3y <= 24
    2x + 3y <= 18
    x, y >= 0
    }

  - b. Maximize z = 2x + 4y, Subject to {
    x + y <= 15
    2x + y <= 24
    x + 3y <= 36
    x, y >= 0
    }

- 3. Solve the following linear programming problems using the simplex method:

  - a. Minimize z = x - 2y - 3z, Subject to {
    x + y + z <= 10
    x + y - z <= 30
    x - y + z <= 20
    x, y, z >= 0
    }

  - b. Maximize \( z = x_1 + 2x_2 + 3x_3 + x_4 \)

    Subject to \(\left\{\begin{array}{l} 2x_1 + 3x_2 + 6x_3 + 4x_4 \le 4 \\ -10x_1 - 4x_2 - 3x_3 - 2x_4 \ge -6 \\ 4x_1 + 6x_2 + 8x_3 + 3x_4 \le 8 \\ x_1, x_2, x_3, x_4 \ge 0 \end{array}\right.\)

  - c. The college cafeteria is offering a lunch consisting of two entrees. The first entree contains 10g of fat, 20g of carbohydrates and 12g of protein per unit serving, while the second contains 8g of fat, 12g of carbohydrates and 16g of protein per unit serving. For lunch, Harry must have no more than 100g of protein, at most 50g of fat and at most 75g of carbohydrates. The first entree costs $0.45 per serving while the second costs $0.65 per serving. How many servings of each entree should Harry take so as to meet his nutritional needs and spend the least amount of money.

| Item | Fat | Carb | Protein | Cost per Serving |
|---|---|---|---|---|
| 1 | 10 | 20 | 12 | $0.45 |
| 2 | 8 | 12 | 16 | $0.65 |

## Project for 2.4:

The following is an example of a well known linear programming problem called the Transportation Problem:

Two manufacturing plants located in New York City and Los Angeles produce a certain synthetic polymer. The plant in N.Y.C. can produce 100 tons of the polymer; while the one in L.A. produces 120 tons. This product is to be shipped to three cities: San Francisco, Dallas and Chicago. The demand in each of these cities are 60 tons, 70 tons and 90 tons, respectively.

The following table lists the relative shipping costs to transport one ton of the product from each origin city to each destination city:

| | SF | DAL | CHI |
|---|---|---|---|
| NYC | 10 | 7 | 6 |
| LA | 6 | 7 | 8 |

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_81_0.png)

Let $x_{ij}$ represent the amount of polymer shipped from origin city $i = 1, 2$ to destination city $j = 1, 2, 3$.

- 1. What is the cost function which we wish to minimize?

- 2. Assuming that the amount shipped exactly meets the demand and that all that is being produced is in fact shipped, write out the constraints for this linear programming problem and solve using a computer software package.

## 2.5 ELEMENTARY MATRICES AND MATRIX EQUIVALENCE

At this point, we have attained the first goal of the chapter, namely we have presented a systematic way of solving linear systems. Indeed, Gaussian elimination is an algorithm which can be coded up in a computer and performed without the need of a doing so by hand. Many computer algebra systems have a command which puts a matrix in reduced row echelon form. With the second goal in mind, namely to develop a theorem which lists statements which are equivalent to the statement that a matrix has an inverse, we define a special class of matrices:

### Definition 2.9 An elementary matrix is a matrix obtained by applying exactly one elementary row operation to the identity matrix (note that elementary matrices are necessarily square).

### Example 2.19

- a. An example of a $2 \times 2$ elementary matrix is $\begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix}$ since

  $I_2 = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} \xrightarrow{-2R_2+R_1} \begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix}.$

- b. An example of a $3 \times 3$ elementary matrix is $\begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}$ since

  $I_3 = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \xrightarrow{R_2 \leftrightarrow R_3} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{bmatrix}.$

The next important fact shows that there is a direct connection between elementary row operations and matrix multiplication.

### Theorem 2.8 Every elementary row operation corresponds to multiplication on the left by the corresponding elementary matrix. Stated mathematically, if $A \xrightarrow{op} B$ and $I \xrightarrow{op} E$, then $B = EA$.

### **Example 2.20** Let's illustrate this fact.

- a. Consider the matrix $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ and the elementary row operation

  $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \xrightarrow{-2R_2+R_1} \begin{bmatrix} -5 & -6 \\ 3 & 4 \end{bmatrix} = B.$

  We have just seen above that the elementary matrix corresponding to this elementary row operation is $E = \begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix}.$

  To illustrate Theorem 2.8 notice that the product

  $EA = \begin{bmatrix} 1 & -2 \\ 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} -5 & -6 \\ 3 & 4 \end{bmatrix} = B$

  yields the same result as applying the elementary row operation to $A$.

- b. Consider the matrix $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}$ and the elementary row operation

  $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} \xrightarrow{R_2 \leftrightarrow R_3} \begin{bmatrix} 1 & 2 & 3 \\ 7 & 8 & 9 \\ 4 & 5 & 6 \end{bmatrix} = B.$

