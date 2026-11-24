
### 39. 1 2 3

**Explanation:**
The compiler uses the initializers in the initialization list to determine the size of the array and to initialize the array locations.

### 40. Compilation error (Too many initializers)

**Explanation:**
The number of initializers in the initialization list cannot be more than the value of the size specifier. They can be less than or at most equal to the value of the size specifier.

### 41. 1 2 3 4 0 0

**Explanation:**
If the number of initializers in the initialization list is less than the value of the size specifier, the leading array locations equal to the number of initializers get initialized with the values of initializers. The rest of the array locations get initialized to 0 (if it is an integer array), 0.0 (in case of float array) and '\0', i.e. null character (if array is of character type).

### 42. 2 3 Garbage Value

**Explanation:**
In C language, an array index starts from 0 and the maximum value of the valid index is size-1. However, if the index value greater than the maximum valid value is used, there will be no compilation error as C language does not provide an array index out-of-bound check. If array is accessed with an out-of-bound index, the result will be a garbage value. In the extreme case, the program may terminate.

### 43. 1 2 10

**Explanation:**
To access an array location, an expression of array type and an expression of integral type are used with a subscript operator. In the statement arr[0][2]=0; arr is an expression of array type and 0,1,2 is an expression of integer type. The expression 0,1,2 evaluates to 2 as the result of the evaluation of a comma operator is the result of evaluation of the right-most sub-expression. Hence, 0 is assigned to arr[2].

### 44. 1 2 3 10 5

**Explanation:**
Backward Reference: Refer to the explanation given in Answer number 43.

### 45. Compilation error (Illegal use of floating point)

**Explanation:**
An expression of float type cannot be used with a subscript operator. Hence, writing d[2.5+1.5] is not valid and leads to a compilation error.

### 46. The number of elements in array are 4

**Explanation:**
When the sizeof operator is applied on the operand of an array type, the result is the total number of bytes allocated to the array. So, sizeof(array) results in 8. However, sizeof(array[0]) gives the size of one element of the array, i.e. 2. Hence, sizeof(array)/sizeof(array[0]) results in 4.

### 47. Compilation Error (L-value required error)

**Explanation:**
The name of an array refers to the address of the first element of an array and does not have a modifiable l-value. Since it does not have a modifiable l-value, it cannot be placed on the left side of the assignment operator. Hence, writing brr=arr is not valid and leads to a compilation error.

### 48. Contents of array arr and brr are not same

**Explanation:**
Suppose, the array arr gets allocated at the memory location 2000 and brr gets allocated at the memory location 4000. This is shown in the figure below:

| | 1 | 2 | 3 |
|---|---|---|---|
| arr | 2000 | 2002 | 2004 |
| brr | 4000 | 4002 | 4004 |

Since, the name of the array refers to the address of the first element of the array, arr refers to 2000 and brr refers to 4000. The addresses are not equal (in fact they can never be) and, hence, the printf statement of the else body gets executed to produce the mentioned result.

### 49. 11
1397:21EA 1367:21EA

**Explanation:**
Backward Reference: Refer to the explanations given in Answer numbers 15 and 20.

The name of type ‘array of type T’ is implicitly converted to pointer of type ‘pointer to T’ (with two exceptions). The pointer refers to the address of the first element of the array. Hence, the initialization statement int *ptr = a; initializes ptr with the address of the first element of the array.

```
ptr
71EA
22A8
   a
[0] [1] [2] [3] [4]
  2   3   4   5
21EA-21EB 21EC-21ED 21EE-21EF 21F0-21F1 21F2-21F3
```

Therefore, ‘a’ and ‘ptr’ give the value of the first element of the array, and a ptr give the address of the first element of the array (i.e. base address of the array).

> The mentioned addresses are in hexadecimal number system.

### 50. Compilation error (L-value required error)

**Explanation:**
Backward Reference: Refer to the explanation given in Answer number 15.

The name arr refers to the address of the first element of the array and brr refers to the base address of the entire array. Both arr and brr are constant objects and do not have a modifiable l-value. The increment operator can operate only on operands that have a modifiable l-value. Hence, the expressions ++arr and ++brr are erroneous.

### 51. 230F:2IEC 230F:2IEC
230F:2IEE 230F:2IF6

**Explanation:**
Backward Reference: Refer to the explanation given in Answer number 15.

Both the expressions arr and &arr refer to the starting address of the array arr, say 230F:2IEC. The expression arr+1 evaluates to 230F:2IEE as the type of arr is 'int' and the sizeof(int*) is 2. The expression &arr+1 evaluates to 230F:2IF6 as the type of arr is int(*)[5] and the sizeof(int(*)[5]) is 10.

![](img/3d14756609e8eafda95ec23c7624d706_249_0.png)

### 52. 11111

**Explanation:**
All the expressions '*a', '(*a+0)', '*(a+0)', 'a[0]' and '0[a]' are equivalent and refer to the first element of array, i.e. 1.

### 53. 3 3

**Explanation:**
Both the expressions arr[2] and ptr[2] are equivalent to '*(arr+2)' and '*(ptr+2)', respectively. Since arr has been assigned to ptr, '*(ptr+2)' is equivalent to '*(arr+2)', i.e. 3.

### 54. 2 3 4 6 5

**Explanation:**
Since initializers in the initialization list of an integer array are of float type, the initializers will be demolished before initializing array locations. As ptr is initialized with arr, it points to the first element of the array arr. During every iteration of the loop, the value of element pointed to by ptr is printed, and ptr is made to point to the next element of the array arr. In this way, the entire array gets printed.

### 55. 10 20 30 40 50

**Explanation:**
Initializers in the initialization list can be pre-defined variables. Hence, writing int arr[]={i,j,30,40,50} is valid as j is a predefined variable having a value of 20.

### 56. 1 2 3 4 0 0

**Explanation:**
As the number of initializers in the initialization list is less than the value of the size specifier, the leading array locations equal to the number of initializers get initialized with the values of initializers. The rest of the array locations get initialized to 0. Since multi-dimensional arrays in C are stored in row major order, elements of the array are initialized row by row. Thus, the contents of initialized array will be:

![](img/3d14756609e8eafda95ec23c7624d706_249_1.png)

### 57. 1 2 0 3 4 0

**Explanation:**
The initializers in the initialization list are bracketed to initialize individual rows. Since the number of initializers within the inner brackets is less than the row size, the last element of each row gets initialized to 0. The contents of the initialized array are as follows:

| | 0 | 1 | 2 |
|---|---|---|---|
| 0 | 1 | 2 | 0 |
| 1 | 3 | 4 | 0 |

### 58. Compilation error (Size of type is unknown or zero)

**Explanation:**
While declaring 2-D arrays, even if the initialization list is present, both the row size specifier and the column size specifier cannot be skipped. In the declaration statement int arr[][] = {1,2,3,4}; there are four initializers, so the number of elements in the array will be at least four. There are three different ways to create an array of four elements:

- 1. int arr[][4]={1,2,3,4}, i.e. array having one row and four columns, or
- 2. int arr[4][]={1,2,3,4}, i.e. array having four rows and one column, or
- 3. int arr[2][2]={1,2,3,4}, i.e. array having two rows and two columns

So, the compiler will not be able to determine the number of rows and columns in an array. Since arrays are stored in row major order, if the number of columns in a row of an array is specified, the compiler will be able to determine the number of rows and can create the array. Look at the following declarations and the arrays that get created:

```
int arr[4]={1,2,3,4}
```

| 0 | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 2 | 3 | 4 |

```
int arr[][2]={1,2,3,4}
```

| 0 | 1 |
|---|---|
| 1 | 2 |
| 3 | 4 |

```
int arr[][]={1,2,3,4}
```

| 0 |
|---|
| 1 |
| 2 |
| 3 |
| 4 |

```
int arr[][3]={1,2,3,4} (Number of elements in the array will be greater than 4)
```

| 0 | 1 | 2 |
|---|---|---|
| 1 | 2 | 3 |
| 4 | 0 | 0 |
