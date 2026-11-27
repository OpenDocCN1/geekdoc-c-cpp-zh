```
Option Explicit
Option Base 1
Dim A(i, j) As Integer
Dim i As Integer, j As Integer
ReDim A(n, n)
For i = 1 To n
For j = 1 To n
A(i, j) = 1 / (i + j - 1)
Next j
Next i
End Sub
```

![](bbox=[0.53, 0.1, 0.88, 0.2])

```
Option Explicit
Option Base 1
Dim A(i, j) As Integer
Dim i As Integer, j As Integer
ReDim A(n, n)
For i = 1 To n
For j = 1 To n
A(i, j) = 1 / (i + j - 1)
Next j
Next i
End Sub
```

![](bbox=[0.53, 0.21, 0.88, 0.35])

# FIGURE 11.27 Nested For-Next loops to establish an n x n Hilbert matrix.

For-Next loops commonly reference array subscripts and can be embedded one within another when referencing the subscripts of a two-dimensional array. An example of such *nesting* is based on establishing a Hilbert matrix, which has the following format:

\(\mathbf{H} = \left[ \begin{array}{ccccc} 1 & 1/2 & 1/3 & \cdot & 1/n \\ 1/2 & 1/3 & 1/4 & \cdot & 1/(n+1) \\ 1/3 & 1/4 & 1/5 & \cdot & 1/(n+2) \\ \cdot & \cdot & \cdot & \cdot & \cdot \\ 1/n & 1/(n+1) & 1/(n+2) & \cdot & 1/(n+n-1) \end{array} \right] \quad h_{ij} = \frac{1}{i+j-1} \quad (11.4)\)

You can see that the individual elements of the matrix depend on the row (i) and column (j) indices. Figure 11.27 provides a VBA Sub that produces a Hilbert matrix, H, of dimension n x n. The value of n is obtained from the user, and the H matrix is ReDim'd to that size. The outer For-Next loop iterates the i index, the row number, and the inner loop iterates j, the column number. The example execution inputs 3 as n, and ReDim's H to a 3 x 3 array. By single-stepping the code, the final version of the H array is shown in the Locals window.

# 11.6 VBA PROGRAMMING APPLICATIONS

The VBA examples you have seen so far have contained only a few statements. As you develop your own VBA applications, their length and complexity will increase, possibly to hundreds, even thousands, of statements. Good programming practice is to break down the programming project into manageable sub-tasks. In this way, the sub-tasks can be tested independently before they are integrated