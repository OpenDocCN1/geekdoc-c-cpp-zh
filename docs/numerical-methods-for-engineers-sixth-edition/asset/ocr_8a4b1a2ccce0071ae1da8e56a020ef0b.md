Solution. First, the decomposition is implemented as

```
e2 = -1/2.04 = -0.49
f2 = 2.04 - (-0.49)(-1) = 1.550
e3 = -1/1.550 = -0.645
f3 = 2.04 - (-0.645)(-1) = 1.395
e4 = -1/1.395 = -0.717
f4 = 2.04 - (-0.717)(-1) = 1.323
```

Thus, the matrix has been transformed to

```
[ 2.04 -1 ]
[ -0.49 1.550 -1 ]
[ -0.645 1.395 -1 ]
[ -0.717 1.323 ]
```

and the LU decomposition is

```
[A] = [L][U] = [ 1 ] [ 2.04 -1 -1 ]
[ -0.49 1 ] [ 1.550 -1 -1 ]
[ -0.645 1 ] [ 1.395 -1 ]
[ -0.717 1 ] [ 1.323 ]
```

You can verify that this is correct by multiplying [L][U] to yield [A].

The forward substitution is implemented as

```
r2 = 0.8 - (-0.49)40.8 = 20.8
r3 = 0.8 - (-0.645)20.8 = 14.221
r4 = 200.8 - (-0.717)14.221 = 210.996
```

Thus, the right-hand-side vector has been modified to

```
{ 40.8 }
{ 20.8 }
{ 14.221 }
{ 210.996 }
```

which then can be used in conjunction with the [U] matrix to perform back substitution and obtain the solution

```
T4 = 210.996/1.323 = 159.480
T3 = [14.221 - (-1)159.480]/1.395 = 124.538
T2 = [20.800 - (-1)124.538]/1.550 = 93.778
T1 = [40.800 - (-1)93.778]/2.040 = 65.970
```

# 11.1.2 Cholesky Decomposition

Recall from Box PT3.1 that a symmetric matrix is one where aij = aji for all i and j. In other words, [A] = [A]T. Such systems occur commonly in both mathematical and engineering