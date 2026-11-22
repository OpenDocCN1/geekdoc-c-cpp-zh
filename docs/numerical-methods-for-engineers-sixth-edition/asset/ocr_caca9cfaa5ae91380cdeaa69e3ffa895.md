The first and last numbers establish the endpoints of the range variable, and the second number sets the increment. For example,

| Type | See on Screen |
|---|---|
| z:0,0.5;2 | z:=0, 0.5..2 |
| z = | z = |
| | 0 |
| | 0.5 |
| | 1 |
| | 1.5 |
| | 2 |

# Matrix Computations and Operations

To enter a matrix, click on the 3 × 3 matrix icon in the Matrix Palette (or choose Matrix from the Insert menu), choose the number of rows and columns, then fill in the placeholders. For example,

```
A := [ 4 5 1 ]
    [ 5 0 -12 ]
    [ -7 2 8 ]
```

To compute the inverse,

| Type | See on Screen |
|---|---|
| A^-1= | A^-1 = [ 0.074 -0.117 -0.184 ] |
| | [ 0.135 0.12 0.163 ] |
| | [ 0.031 -0.132 -0.077 ] |

Mathcad has a comprehensive set of commands to perform various matrix operations. For example, to find the determinant, type a vertical bar ( | ) or use the button on the Matrix Palette.

```
|A| = 326
```

# Units

Mathcad can also handle units. To see the built-in units, choose Unit from the Insert menu, or click on the appropriate toolbar button. Let's start with a simple example. Open a new worksheet in Mathcad and type Mass := 75kg[Enter]. You should see

```
Mass := 75 kg
```