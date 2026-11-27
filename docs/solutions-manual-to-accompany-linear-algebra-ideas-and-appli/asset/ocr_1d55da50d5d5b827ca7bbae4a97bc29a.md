# EXAMPLE 2.2

Check the set {A, B, C} for linear independence using the test for independence, where

```
A = [1] , B = [1] , C = [0]
    [3]     [0]     [1]
    [1]     [1]     [0]
```

Solution. Before we begin, let us first note that the test will yield “dependent” as an answer, since

```
A = B + 3C
```

If we had not been required to use the test, we could stop here. For the test, consider the dependency equation

```
x [1] + y [1] + z [0] = 0  (2.2)
  [3]   [0]   [1]
  [1]   [1]   [0]
```

This is the same as

```
[ x + y ]   [ 0 ]
  [ 3x + z ] = [ 0 ]
  [ x + y ]   [ 0 ]
```

Thus,

```
x + y = 0
3x + z = 0
x + y = 0
```

The augmented matrix for this system is

```
[ 1  1  0  0 ]
[ 3  0  1  0 ]
[ 1  1  0  0 ]
```

We row reduce, obtaining

```
[ 1   1  0  0 ]
[ 0  -3  1  0 ]
[ 0   0  0  0 ]
```