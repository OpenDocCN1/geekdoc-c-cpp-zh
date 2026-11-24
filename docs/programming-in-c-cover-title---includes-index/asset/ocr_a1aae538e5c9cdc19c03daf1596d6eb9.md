# 57. 1 2 0 3 4 0

# Explanation:

The initializers in the initialization list are bracketed to initialize individual rows. Since the number of initializers within the inner brackets is less than the row size, the last element of each row gets initialized to 0. The contents of the initialized array are as follows:

| | 0 | 1 | 2 |
|---|---|---|---|
| 0 | 1 | 2 | 0 |
| 1 | 3 | 4 | 0 |

# 58. Compilation error (Size of type is unknown or zero)

# Explanation:

While declaring 2-D arrays, even if the initialization list is present, both the row size specifier and the column size specifier cannot be skipped. In the declaration statement int arr[][]{{1,2,3,4}; there are four initializers, so the number of elements in the array will be at least four. There are three different ways to create an array of four elements:

+   1. int arr[][4]={1,2,3,4}, i.e. array having one row and four columns, or
+   2. int arr[4][]={1,2,3,4}, i.e. array having four rows and one column, or
+   3. int arr[2][2]={1,2,3,4}, i.e. array having two rows and two columns

So, the compiler will not be able to determine the number of rows and columns in an array. Since arrays are stored in row major order, if the number of columns in a row of an array is specified, the compiler will be able to determine the number of rows and can create the array. Look at the following declarations and the arrays that get created:

```
1. int arr[4]={1,2,3,4}
```

| arr | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 |

```
2. int arr[][2]={1,2,3,4}
```

| arr | 0 | 1 |
|---|---|---|
| 0 | 1 | 2 |
| 1 | 3 | 4 |

```
3. int arr[][]={1,2,3,4}
```

| arr | 0 |
|---|---|
| 0 | 1 |
| 1 | 2 |
| 2 | 3 |
| 3 | 4 |

```
4. int arr[][3]={1,2,3,4} (Number of elements in the array will be greater than 4)
```

| arr | 0 | 1 | 2 |
|---|---|---|---|
| 0 | 1 | 2 | 3 |
| 1 | 4 | 0 | 0 |