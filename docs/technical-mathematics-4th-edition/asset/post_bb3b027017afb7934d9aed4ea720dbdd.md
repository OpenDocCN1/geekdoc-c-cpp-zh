
## 6.4 DETERMINANTS AND CRAMER'S RULE

We've learned to solve two equations in two variables and to solve three equations in three variables. Many problems result in having to solve four equations in four variables or five equations in five variables.

Whenever you have to solve more than two equations in two variables, the substitution and the addition methods become very long and difficult. There are other methods that are easier, especially when used with a calculator or a computer. This section gives the background material for one of the easier methods. We begin by giving the definition of a determinant.

If a, b, c, and d are any four real numbers, then the symbol

![](img/dc317dd5d49b1e251f8b6236a66beb18_347_0.png)

is called a 2 × 2 determinant or a determinant of the second order. The numbers a, b, c, and d are called the elements or entries of the determinant. The value of a determinant is the number ad − bc, so we have the following statement.

**EVALUATING A 2 × 2 DETERMINANT**

If a, b, c, and d are any four real numbers, then

| a | b |
|---|---|
| c | d |

= ad − bc

As a memory aid, you might want to draw the diagonals of the determinant.

![](img/dc317dd5d49b1e251f8b6236a66beb18_347_1.png)

### EXAMPLE 6.27

Evaluate the determinant

| 7 | 5 |
|---|---|
| 2 | 6 |

.

**SOLUTION**

| 7 | 5 |
|---|---|
| 2 | 6 |

= 7(6) − 2(5) = 42 − 10 = 32

### EXAMPLE 6.28

Evaluate the determinant

| −6 | −2 |
|---|---|
| 3 | 4 |

.

**SOLUTION**

| −6 | −2 |
|---|---|
| 3 | 4 |

= (−6)(4) − 3(−2) = −24 − (−6) = −18

Determinants have many useful properties and can be used to solve simultaneous equations, as we will see later in this section.

The determinants that we have used here have all been 2 × 2 (read 2-by-2), or second-order determinants. A 3 × 3 (3-by-3) determinant or a determinant of the third order is represented by the symbol

![](img/dc317dd5d49b1e251f8b6236a66beb18_348_0.png)

where a₁, a₂, a₃, b₁, b₂, b₃, c₁, c₂, and c₃ are any real numbers. We will learn how to evaluate a 3 × 3 determinant later in this section.

As we mentioned, the numbers a₁, a₂, …, c₃, which form the determinant, are called the elements or entries. The rows are numbered from top to bottom.

| a b | Row 1 | a₁ b₁ c₁ |
|---|---|---|
| c d | Row 2 | a₂ b₂ c₂ |
|  | Row 3 | a₃ b₃ c₃ |

The columns are numbered from left to right.

![](img/dc317dd5d49b1e251f8b6236a66beb18_348_1.png)

A determinant has the same number of rows and columns.

### MINORS

Each element in a determinant has a minor associated with it. The minor of a given element is the determinant that is formed by deleting the row and column in which the element lies.

### EXAMPLE 6.29

Consider the determinant

![](img/dc317dd5d49b1e251f8b6236a66beb18_348_2.png)

- (a) The minor of the first element, 2, is found by crossing out the first row and first column.

![](img/dc317dd5d49b1e251f8b6236a66beb18_348_3.png)

The minor of the element 2 is

| 8 | 1 |
|---|---|
| −3 | 7 |

= 56 + 3 = 59.

### EXAMPLE 6.29 (Cont.)

- (b) The minor of the element 8 is found by crossing out the second row and the second column.

| 2 | 4 | −4 |
|---|---|---|
| 5 | 8 | 1 |
| −6 | −3 | 7 |

The minor of 8 is

| 2 | −4 |
|---|---|
| −6 | 7 |

= 14 − 24 = −10.

- (c) The minor of 1 is found by crossing out the second row and third column.

| 2 | 4 | −4 |
|---|---|---|
| 5 | 8 | 1 |
| −6 | −3 | 7 |

The minor of 1 is

| 2 | 4 |
|---|---|
| −6 | −3 |

= −6 + 24 = 18.

### COFACTORS

Each element also has a cofactor. The value of the cofactor is determined by first adding the number of the row and the number of the column where the element is located. If this sum is even, the value of the cofactor is equal to the value of the minor for that element. If the sum is odd, the value is then −1 times the value of the minor for that element.

### EXAMPLE 6.30

We will consider the same determinant we used in Example 6.29.

- (a) The cofactor of 2 is 59. The element 2 is in row 1 and column 1. Since 1 + 1 is an even number and the minor for 2 had a value of 59 [see Example 6.29(a)] its cofactor has a value of 59.

- (b) The element 8 is in row 2, column 2. Since 2 + 2 = 4, an even number, the cofactor of 8 is −10, the same as its minor.

- (c) The element 1 is in row 2, column 3 and 2 + 3 = 5, an odd number. The value of the minor of 1 is 18, so the cofactor of 1 is (−1)(18) = −18.

The following box describes how to evaluate any determinant by using a cofactor.

### EVALUATING A DETERMINANT

To evaluate any determinant

- (1) select any row or column of the determinant,
- (2) multiply each element of that row or column by its cofactor, and
- (3) add the results.

Notice that this procedure allows you to choose which row or column you want to use to evaluate the determinant.

### EXAMPLE 6.31

Evaluate

| 2 | 4 | −4 |
|---|---|---|
| 5 | 8 | 1 |
| −6 | −3 | 7 |

.

**SOLUTION** We will evaluate this determinant by using, or expanding, on the second row. (We picked this row because we found the cofactor of the last two elements in Example 6.30.) The cofactor of 5 is (−1) times the determinant

| 4 | −4 |
|---|---|
| −3 | 7 |

= (−1)(28 − 12) = −16. The cofactor of 8 is −10 and the cofactor of 1 is −18. So, the value of this determinant is

| 2 | 4 | −4 |
|---|---|---|
| 5 | 8 | 1 |
| −6 | −3 | 7 |

= 5(−16) + 8(−10) + 1(−18)
= −80 − 80 − 18
= −178

### EXAMPLE 6.32

Evaluate

| 2 | 1 | −5 | −2 |
|---|---|---|---|
| 1 | 0 | 4 | 5 |
| 7 | 2 | 1 | 0 |
| 5 | 0 | −3 | 2 |

.

**SOLUTION** Since we can select any row or column, let's select the one that has the most zeros. The second column of this determinant has two zeros, so we shall use column 2 to evaluate it.

| 2 | 1 | −5 | −2 |
|---|---|---|---|
| 1 | 0 | 4 | 5 |
| 7 | 2 | 1 | 0 |
| 5 | 0 | −3 | 2 |

= −1

| 1 | 4 | 5 |
|---|---|---|
| 7 | 1 | 0 |
| 5 | −3 | 2 |

+ 0

| 2 | −5 | −2 |
|---|---|---|
| 7 | 1 | 0 |
| 5 | −3 | 2 |

− 2

| 2 | −5 | −2 |
|---|---|---|
| 1 | 4 | 5 |
| 5 | −3 | 2 |

+ 0

| 2 | −5 | −2 |
|---|---|---|
| 1 | 4 | 5 |
| 7 | 1 | 0 |

= −1

| 1 | 4 | 5 |
|---|---|---|
| 7 | 1 | 0 |
| 5 | −3 | 2 |

− 2

| 2 | −5 | −2 |
|---|---|---|
| 1 | 4 | 5 |
| 5 | −3 | 2 |

Now we need to evaluate each of these 3 × 3 determinants. We will evaluate the first determinant along column three.

### EXAMPLE 6.32 (Cont.)

| 1 | 4 | 5 |
|---|---|---|
| 7 | 1 | 0 |
| 5 | −3 | 2 |

= 5

| 7 | 1 |
|---|---|
| 5 | −3 |

− 0

| 1 | 4 |
|---|---|
| 5 | −3 |

+ 2

| 1 | 4 |
|---|---|
| 7 | 1 |

= 5[7(−3) − 5(1)] − 0 + 2[1(1) − 7(4)]
= 5[−21 − 5] − 0 + 2[1 − 28]
= 5(−26) + 2(−27)
= −130 − 54 = −184

The other 3 × 3 determinant is evaluated along row one:

| 2 | −5 | −2 |
|---|---|---|
| 1 | 4 | 5 |
| 5 | −3 | 2 |

= 2

| 4 | 5 |
|---|---|
| −3 | 2 |

− (−5)

| 1 | 5 |
|---|---|
| 5 | 2 |

+ (−2)

| 1 | 4 |
|---|---|
| 5 | −3 |

= 2[4(2) − (−3)5] + 5[1(2) − 5(5)] − 2[1(−3) − 5(4)]
= 2(8 + 15) + 5(2 − 25) − 2(−3 − 20)
= 2(23) + 5(−23) − 2(−23)
= 46 − 115 + 46
= −23

So, the value of the original determinant is

−1

| 1 | 4 | 5 |
|---|---|---|
| 7 | 1 | 0 |
| 5 | −3 | 2 |

− 2

| 2 | −5 | −2 |
|---|---|---|
| 1 | 4 | 5 |
| 5 | −3 | 2 |

= −1(−184) − 2(−23)
= 184 + 46
= 230

Needless to say, the last example was quite long. We will next show how to evaluate this same determinant using a calculator and a spreadsheet.

### EVALUATING DETERMINANTS ON A CALCULATOR

Many of today's scientific calculators allow you to evaluate a determinant quickly (and accurately). The following procedure describes how this is done on a Texas Instruments TI-83 or TI-84 graphics calculator.

To evaluate a determinant you will need to use the matrix features of this calculator. We will learn more about a matrix in Chapter 18.

### EXAMPLE 6.33

Use a graphing calculator to evaluate the determinant in Example 6.32:

| 2 | 1 | −5 | −2 |
|---|---|---|---|
| 1 | 0 | 4 | 5 |
| 7 | 2 | 1 | 0 |
| 5 | 0 | −3 | 2 |

![](img/dc317dd5d49b1e251f8b6236a66beb18_352_0.png)

SOLUTION The matrix operations on the TI-83 or TI-84 are accessed by pressing the MATRIX key over the x⁻¹ key. So, begin by pressing 2nd x⁻¹ [MATRIX]. You should see a display like the one shown in Figure 6.22a. Across the top of the screen are the titles of three menus. The NAMES menu is highlighted. This menu shows the names and the sizes of the ten matrices that can be stored in a TI-83/84 calculator. For example, the first matrix is named “matrix [A].” Its size is 2 × 4, which means that it has 2 rows and 4 columns. (What you actually enter to define a matrix.)

![](img/dc317dd5d49b1e251f8b6236a66beb18_352_1.png)

To the right of the NAMES menu is the MATH menu. It deals with several operations on matrices. We will use this menu later. The other menu, EDIT, allows us to define or modify a matrix. To do this, you first select the EDIT menu by pressing the [right arrow] key twice or by pressing the [left arrow] key once.

![](img/dc317dd5d49b1e251f8b6236a66beb18_352_2.png)

We are now ready to define the determinant we want to evaluate. The TI-83/84 calculator can store ten matrices, which it names [A] through [J]. Indicate which matrix you want to define. Press the number shown at the left of each of these matrix names. We will name our matrix [B]. Pressing a [2] results in the screen display shown in Figure 6.22b.

The TI-83/84 calculator can store ten matrices, which it names [A] through [J]. Indicate which matrix you want to define. Press the number shown at the left of each of these matrix names. We will name our matrix [B]. Pressing a [2] results in the screen display shown in Figure 6.22b.

![](img/dc317dd5d49b1e251f8b6236a66beb18_352_3.png)

The blinking cursor, shown by a black rectangle in Figure 6.22b, is on the row dimension of the determinant. We must either accept or change the dimension on the top line. To accept the number, press ENTER. To change the number, enter the numbers of rows in your determinant, and then press ENTER. We want to evaluate a 4 × 4 determinant, so press 4 ENTER 4 ENTER. You should now see the display in Figure 6.22c.

![](img/dc317dd5d49b1e251f8b6236a66beb18_352_4.png)

We are now ready to enter the elements of our determinant. Start with the element in the upper left-hand corner, 2, and press 2 ENTER. Next enter the second element in the top row, 1, by pressing 1 ENTER; the third element in the top row, −5, by pressing (−) 5 ENTER; and so on until all 16 elements have been entered. When you complete a row, the calculator will go to the left-most element in the next row.

When you have finished entering the elements, return to the HOME screen by pressing 2nd QUIT.

Now, you are ready to evaluate this determinant. To evaluate a determinant, you want the MATH menu for matrices. To get this, press MATRIX [right arrow]. The result is shown in Figure 6.22d. There are many matrix operations listed. The one we want, determinant (or “det”), is listed first, so press 1.

If you named your matrix [B], now press MATRIX [2] ENTER. The result, shown in Figure 6.22e, shows that the value of the determinant of [B] is 230.

### EVALUATING DETERMINANTS WITH A SPREADSHEET

Evaluating a determinant with a spreadsheet uses a built-in function of the spreadsheet program. Example 6.34 explains the procedure.
