with 100 unknowns, 681,550 might be required. Such large systems are not at all uncommon in “real-world” applications.

# 1.89 Let A be an n x (n + 1) matrix.

+   (a) Explain why it takes at most n flops to reduce A to a matrix of the following form. Note that row exchanges do not count as flops.

![](bbox=[0.436, 0.229, 0.563, 0.306])

+   (b) Explain why it takes at most 2n additional flops to create a 0 in the (2, 1) position of the matrix in part (a) using row reduction.

+   (c) Use parts (a) and (b) to explain why it takes at most n + 2n(n - 1) = 2n^2 - n flops to reduce A to a matrix with a 1 in the (1, 1) position and 0's in the rest of column 1.

+   (d) Use part (c) to explain why it takes a total of at most

```
2(n^2 + (n - 1)^2 + ... + 1) - (n + (n - 1) + ... + 1)   (1.36)
```

flops to reduce A to an echelon matrix.

+   (e) Explain why it only takes at most

```
2(n - 1) + 2(n - 2) + ... + 2
```

additional flops to bring the matrix from part (b) into row reduced echelon form.

+   (f) Use parts (d) and (e) and the following formulas to prove that it requires at most 2n^3/3 + 3n^2/2 - 7n/6 flops to reduce A to row reduced echelon form.

```
n + (n - 1) + ... + 1 = n(n + 1) / 2
n^2 + (n - 1)^2 + ... + 1 = n(n + 1)(2n + 1) / 6
```

# 1.3.1 Computer Projects

MATLAB can row reduce many matrices almost instantaneously. One begins by entering the matrix into MATLAB. We mentioned in the last section that rows can be separated by semicolons. One can also separate rows by putting them on different lines. Thus, we can enter a matrix A by stating that