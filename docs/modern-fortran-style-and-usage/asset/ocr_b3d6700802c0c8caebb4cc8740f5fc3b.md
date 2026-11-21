```
print *, text
do i = 1, size (a, dim=1)
   print *, a(i,:)
end do
end subroutine Print_matrix
end program Shift_demo
```

When run, this program prints:

```
initial configuration
11 12 13 14
21 22 23 24
31 32 33 34
41 42 43 44
after dimension 1 shift
31 32 33 34
41 42 43 44
0 0 0 0
0 0 0 0
after dimension 2 shift
33 34 0 0
43 44 0 0
0 0 0 0
0 0 0 0
```

The **transpose** intrinsic flips a two-dimensional matrix across its diagonal. Since a transpose must process array elements in both column-wise and row-wise patterns, it can represent an extreme case to the computer’s memory and communications system. The term “bisection bandwidth” relates to how well one-half of a machine can interchange data with the other half. The bisectional bandwidth is often a key indicator of how well a machine can scale.

The **reshape** intrinsic function is used to rearrange array elements from one dimensionality to another. We saw earlier where **reshape** is used to turn a one-dimensional array into a two-dimensional array in an initialization expression. The one-dimensional array was laid out row-wise to look like a textbook representation of a matrix for ease of reading. The **reshape** intrinsic function is used to perform the task of properly creating a two-dimensional matrix from it (see Rule 93).

The **dot_product** and **matmul** intrinsic functions are transformations, because for every point in the input matrices both row-wise and column-wise access are used.