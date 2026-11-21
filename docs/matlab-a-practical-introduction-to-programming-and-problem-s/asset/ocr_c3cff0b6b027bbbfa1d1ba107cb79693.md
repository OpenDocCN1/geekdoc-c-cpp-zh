```
```
>> v = [3 7 2 1];
>> v ^ 2
??? Error using ==> mpower
Inputs must be a scalar and a square matrix.
To compute elementwise POWER, use POWER (.^) instead.
>> v .^ 2
ans =
  9  49   4   1
```
```

Similarly, the operator .* must be used for array multiplication and ./ or .\\ for array division. The following examples demonstrate array multiplication and array division.

```
```
>> v1 = 2:5
v1 =
  2   3   4   5
>> v2 = [33 11 5 1]
v2 =
  33  11   5   1
>> v1 .* v2
ans =
  66  33  20   5
```
```

```
```
>> mata = [5:8; 9:-2:3]
mata =
  5   6   7   8
  9   7   5   3
```
```

```
```
>> math = reshape(1:8, 2, 4)
math =
  1   3   5   7
  2   4   6   8
```
```

```
```
>> mata ./ math
ans =
  5.0000   2.0000   1.4000   1.1429
  4.5000   1.7500   0.8333   0.3750
```
```

The operators ^, .*, ./, and \\ are called array operators and are used when multiplying or dividing vectors or matrices of the same size term by term.

**Note**
Matrix multiplication is a very different operation, and will be covered in Chapter 12.

# PRACTICE 5.1

+   1. Create a vector variable and add 2 to every element in it.
+   2. Create a matrix variable and divide every element by 3.
+   3. Create a matrix variable and square every element.