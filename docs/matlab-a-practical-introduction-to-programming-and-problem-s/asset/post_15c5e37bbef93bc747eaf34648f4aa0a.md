
35. Write a function that is called `pickone`, which will receive one input argument `x`, which is a vector, and will return one random element from the vector. For example,

```
>> pickone (4:7)
ans =
5
```

```
>> help pickone
pickone (x) returns a random element from vector x
```

36. A function can return a vector as a result. Write a function `vecout` that will receive one integer argument and will return a vector that increments from the value of the input argument to its value plus 5, using the colon operator. For example.

```
>> vecout(4)
ans =
4 5 6 7 8 9
```

37. If the lengths of two sides of a triangle and the angle between them are known, the length of the third side can be calculated. Given the lengths of two sides (`b` and `c`) of a triangle, and the angle between them `x` in degrees, the third side `a` is calculated as follows:

$a^2 = b^2 + c^2 - 2 b c \cos(x)$

Write a script: `thirdside` that will prompt the user and read in values for `b`, `c` and `x` (in degrees), and then calculate and print the value of `a` with three decimal places. (Note: To convert an angle from degrees to radians, multiply the angle by `pi/180`.) The format of the output from the script should look exactly like this:

```
>> thirdside
Enter the first side: 2.2
Enter the second side: 4.4
Enter the angle between them: 50

The third side is 3.429
```

For more practice, write a function to calculate the third side, so that the script will call this function.

38. A part is being turned on a lathe. The diameter of the part is supposed to be 20.000 mm. The diameter is measured every 10 minutes and the results are stored in a file called `partdiam.dat`. Create a data file to simulate this. The file will store the time in minutes and the diameter at each time. Plot the data.

39. A file `floatnums.dat` has been created for use in an experiment. However, it contains float (real) numbers and what is desired instead is integers. Also, the file is not exactly in the correct format; the values are stored columnwise rather than rowwise. For example, if the file contains the following:

```
90.5792 27.8498 97.0593
12.6987 54.6882 95.7167
91.3376 95.7507 48.5376
63.2359 96.4889 80.0280
9.7540 15.7613 14.1886
```

what is really desired is:

```
91 13 91 63 10
28 55 96 96 16
97 96 49 80 14
```

Create the data file in the specified format. Write a script that would read from the file floatnums.dat into a matrix, round the numbers, and write the matrix in the desired format to a new file called intnums.dat.

40. A file named costsales.dat stores a company's cost and sales figures for the last n quarters (n is not defined ahead of time). The costs are in the first column, and the sales are in the second column. For example, if five quarters were represented, there would be five lines in the file, and it might look like this:

![](img/bc8d48fdf2085fada03ec857f02d9145_95_0.png)

```
1100 800
1233 650
1111 1001
1222 1300
999 1221
```

Write a script called salescosts that will read the data from this file into a matrix. When the script is executed, it will do three things. First, it will print how many quarters were represented in the file, such as:

```
>> salescosts
There were 5 quarters in
the file
```

Next, it will plot the costs using black circles and sales using black stars (*) in a Figure Window with a legend (using default axes) as seen in Figure 2.8.

### FIGURE 2.8 Plot of cost and sales data

Finally, the script will write the data to a new file called newfile.dat in a different order. The sales will be in the first row, and the costs in the second row. For example, if the file is as shown before, the resulting file will store the following:

```
800 650 1001 1300 1221
1100 1233 1111 1222 999
```

> **Note**
> It should not be assumed that the number of lines in the file is known.

## Selection Statements

- KEY TERMS
- selection statements
- branching statements
- condition
- relational expression
- Boolean expression
- logical expression
- relational operators
- logical operators
- truth table
- action
- temporary variable
- error-checking
- nesting statements
- cascading if-else
- "is" functions

- CONTENTS
- 3.1 Relational Expressions ... 83
- 3.2 The If Statement ... 87
- 3.3 The If-Else Statement ... 91
- 3.4 Nested If-Else Statements ... 93
- 3.5 The Switch Statement ... 98
- 3.6 The Menu Function ... 100
- 3.7 The "is" Functions in MATLAB ... 102

In the scripts and functions we've seen thus far, every statement was executed in sequence. That is not always desirable, and in this section we'll see how to make choices as to whether statements are executed or not, and how to choose between or among statements. The statements that accomplish this are called selection or branching statements.

The MATLAB® software has two basic statements that allow choices: the if statement and the switch statement. The if statement has optional else and elseif clauses for branching. The if statement uses expressions that are logically true or false. These expressions use relational and logical operators. MATLAB also has "is" functions that ask whether something is true or false; these functions are covered at the end of this chapter.

### 3.1 RELATIONAL EXPRESSIONS

Conditions in if statements use expressions that are conceptually either true or false. These expressions are called relational expressions; they are also sometimes called Boolean expressions or logical expressions. These expressions can use both relational operators, which relate two expressions of compatible types, and logical operators, which operate on logical operands.

The relational operators in MATLAB are:

| Operator | Meaning |
|---|---|
| > | greater than |
| < | less than |
| >= | greater than or equals |
| <= | less than or equals |
| == | equality |
| ~= | inequality |

All concepts should be familiar, although the operators used may be different from those used in other programming languages or in mathematics classes. In particular, it is important to note that the operator for equality is two consecutive equal signs, not a single equal sign (since the single equal sign is already used as the assignment operator).

For numerical operands, the use of these operators is straightforward. For example, 3 < 5 means “3 less than 5,” which is conceptually a true expression. In MATLAB, as in most programming languages, “true” is represented by the logical value 1, and “false” is represented by the logical value 0. So, the expression 3 < 5 actually displays the Command Window value 1 (logical) in MATLAB. Displaying the result of expressions like this in the Command Window demonstrates the values of the expressions.

```
>> 3 < 5
ans =
1
```

```
>> 2 > 9
ans =
0
```

The result type is logical. MATLAB also has built-in true and false. In other words, true is equivalent to logical(1) and false is equivalent to logical(0). (In some versions of MATLAB, the value shown for the result of these expressions is true or false in the Workspace Window.) Although these are logical values, mathematical operations could be performed on the resulting 1 or 0.

```
>> 5 < 7
ans =
1
```

```
>> ans + 3
ans =
4
```

Comparing characters (e.g., ‘a’ < ‘c’) is also possible. Characters are compared using their ASCII equivalent values in the character encoding. So, ‘a’ < ‘c’ is a true expression, because the character ‘a’ comes before the character ‘c’.

```
>> 'a' < 'c'
ans =
  1
```

The logical operators are:

| Operator | Meaning |
|---|---|
| \| \| | or (for scalars) |
| && | and (for scalars) |
| ~ | not |

Note The logical operators for matrices will be covered in Chapter 5.

All logical operators operate on logical or Boolean operands. The not operator is a unary operator; the others are binary. The not operator will take a logical expression, which is true or false, and give the opposite value. For example, ~(3 < 5) is false since (3 < 5) is true. The or operator has two logical expressions as operands. The result is true if either or both of the operands are true, and false only if both operands are false. The and operator also operates on two logical operands. The result of an and expression is true only if both operands are true; it is false if either or both are false.

In addition to these logical operators, MATLAB also has a function xor, which is the exclusive-or function. It returns logical true if one (and only one) of the arguments is true: For example, in the following only the first argument is true, so the result is true:

```
>> xor(3 < 5, 'a' < 'c')
ans =
  1
```

In this example, both arguments are true so the result is false:

```
>> xor(3 < 5, 'a' < 'c')
ans =
  0
```

Given the logical values of true and false in variables x and y, the truth table (see Table 3.1) shows how the logical operators work for all combinations. Note that the logical operators are commutative (e.g., x | y is the same as y | x).
