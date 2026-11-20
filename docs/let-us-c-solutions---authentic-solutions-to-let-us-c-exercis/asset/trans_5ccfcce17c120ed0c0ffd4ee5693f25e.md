
3. pj i. F9E
4. *pj h. 65
5. i c. 35
6. pi j. F9E
7. *pi h. 65
8. (pi + 2) d. FA2
9. (*pi + 2) f. 67
10. *(pi + 2) g. 未指定

### (c) 根据以下程序片段，将下列项进行匹配：

```c
int x[3][5] = {
{ 1, 2, 3, 4, 5 },
{ 6, 7, 8, 9, 10 },
{ 11, 12, 13, 14, 15 }
}, *n = &x;
```

1. *(*(x + 2) + 1) a. 9
2. *(*(x + 2) + 5) b. 13
3. *(*(x + 1)) c. 4
4. *(*(x) + 2) + 1 d. 3
5. *(*(x + 1) + 3) e. 2
6. *n f. 12
7. *(n + 2) g. 14
8. (*(n + 3) + 1) h. 7
9. *(n + 5) + 1 i. 1
10. ++*n j. 8
k. 5
l. 10
m. 6

### 答案：

1. *(*(x + 2) + 1) f. 12
2. *(*x + 2) + 5 j. 8
3. *(*(x + 1)) m. 6
4. *(*(x + 2) + 1) c. 4
5. *(*(x + 1) + 3) a. 9
6. *n i. 1
7. *(n + 2) d. 3
8. *(n + 3) + 1 k. 5
9. *(n + 5) + 1 h. 7
10. ++*n e. 2

### (d) 根据以下程序片段，将下列项进行匹配：

```c
unsigned int arr[3][3] = {
    2, 4, 6,
    9, 1, 10,
    16, 64, 5
};
```

1. **arr a. 64
2. **arr < *(*arr + 2) b. 18
3. *(arr + 2) / (*(*arr + 1) > **arr) c. 6
4. *(arr[1] + 1) | arr[1][2] d. 3
5. *(arr[0]) | *(arr[2]) e. 0
6. arr[1][1] < arr[0][1] f. 16
7. arr[2][1] && arr[2][0] g. 1
8. arr[2][2] | arr[0][1] h. 11
9. arr[0][1] ^ arr[0][2] i. 20
10. ++**arr + -arr[1][1] j. 2

k. 5
l. 4

### 答案：

1. **arr j. 2
2. **arr < *(*arr + 2) g. 1
3. *(arr + 2) / (*(*arr + 1) > **arr) c. 6
4. *(arr[1] + 1) | arr[1][2] h. 11
5. *(arr[0]) | *(arr[2]) b. 18
6. arr[1][1] < arr[0][1] g. 1
7. arr[2][1] && arr[2][0] e. 0
8. arr[2][2] | arr[0][1] k. 5
9. arr[0][1] ^ arr[0][2] j. 2
10. ++**arr + -arr[1][1] d. 3

### (e) 编写一个程序来判断方阵是否对称。

### 程序：

```c
/* To check if a square matrix is symmetric */
#include <stdio.h>
int main()
{
    int arr[3][3], i, j, count = 0;

    printf("\nEnter the elements of the Matrix:\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
            scanf("%d", &arr[i][j]);
    }
    printf("\nThe matrix formed is...\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
            printf("%d ", arr[i][j]);
        printf("\n");
    }
    /* Check for symmetry */
    for (i = 0; i <= 2; i++)
    {
        for (j = i; j <= 2; j++)
        {
            if (arr[i][j] == arr[j][i])
                count++;
        }
    }
    if (count == 6)
    {
        printf("\n\nThe matrix is symmetric\n");
    }
    else
        printf("\n\nThe matrix is not symmetric\n");
    return 0;
}
```

### (f) 编写一个程序来添加两个 6 x 6 矩阵。

### 程序：

```c
/* Program to add two 6 x 6 matrices */
#include <stdio.h>
int main()
{
    int mat1[6][6], mat2[6][6], mat3[6][6], i, j;
    printf("\nEnter values for first 6 x 6 matrix:\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            scanf("%d", &mat1[i][j]); /* Enter 1st Matrix */
    }
    printf("\nEnter values for second 6 x 6 matrix:\n");
    for (i = 0; i <= 5; i++)
    {
        for (j = 0; j <= 5; j++)
            scanf("%d", &mat2[i][j]); /* Enter 2nd Matrix */
    }
    /* print both matrices as entered */
    printf("\nMatrices entered by you are: \nMatrix 1:\n");
    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
        {
            printf("%d\t", mat1[i][j]); /* print each row */
            printf("\n"); /* new row on new line */
        }
    }
    printf("\nMatrix 2:\n");
    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
        {
            printf("%d\t", mat2[i][j]); /* print each row */
            printf("\n"); /* new row on new line */
        }
    }
    /* Calculate the sum of two matrices */
    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
            mat3[i][j] = mat1[i][j] + mat2[i][j];
    }
    /* print the matrix with the sum */
    printf("\nThe new matrix after addition of the above two matrices is:\n");
    for (i = 0; i < 5; i++)
    {
        for (j = 0; j < 5; j++)
        {
            printf("%d\t", mat3[i][j]);
            printf("\n");
        }
    }
    return 0;
}
```

### (g) 编写一个程序来乘以任意两个 3 x 3 矩阵。

### 程序：

```c
/* Program to multiply two 3 x 3 matrices */
#include <stdio.h>
int main()
{
    int mat1[3][3], mat2[3][3], mat3[3][3], i, j, k, sum;
    /* get values for first matrix */
    printf("\nEnter values for first 3 x 3 matrix : \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            scanf("%d", &mat1[i][j]);
    }
    /* get values for second matrix */
    printf("\nEnter values for second 3 x 3 matrix : \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            scanf("%d", &mat2[i][j]);
    }
    /* print the first matrix as entered */
    printf("\nThe first 3 x 3 matrix entered by you is : \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            printf("%d\t", mat1[i][j]);
        printf("\n");
    }
    /* print the second matrix as entered */
    printf("\nThe second 3 x 3 matrix entered by you is : \n");
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
            printf("%d\t", mat2[i][j]);
        printf("\n");
    }
    /* calculate the product of the two matrices */
    for (i = 0; i <= 2; i++)
    {
        for (j = 0; j <= 2; j++)
        {
            sum = 0;
            for (k = 0; k <= 2; k++)
                sum = sum + mat1[i][k] * mat2[k][j];
            mat3[i][j] = sum;
        }
    }
    /* print the new matrix containing the product */
    printf("\nThe product of the above two matrices is:\n");
    for (i = 0; i < 2; i++)
    {
        for (j = 0; j < 2; j++)
            printf("%d\t", mat3[i][j]);
        printf("\n");
    }
    return 0;
}
```

### (h) 给定一个数组 p[5]，编写一个函数将其循环左移两位。因此，如果原始数组是 { 15, 30, 28, 19, 61 }，则移位后将是 { 28, 19, 61, 15, 30 }。对一个 4 x 5 矩阵调用此函数，并使其行左移。

### 程序：

```c
/* Circular rotation of array elements and its use in matrix */
#include <stdio.h>
void swap(int *);
int main()
{
    int p[4][5];
    int i, j;
    /* Enter data for a matrix */
    for (i = 0; i < 3; i++)
    {
        printf("\nEnter the %d row elements:\n", i);
        for (j = 0; j < 4; j++)
        {
            scanf("%d", &p[i][j]);
        }
    }
    /* Print matrix as entered */
    printf("\nMatrix elements as entered:\n");
    for (i = 0; i < 3; i++)
    {
        printf("\nThe %d row elements: ", i);
        for (j = 0; j < 4; j++)
            printf("\t%d", p[i][j]);
        printf("\n");
    }
    /* Function call to left shift rows */
    swap(p); /* Base address of array passed to function */

    /* Print new Matrix after left shifting */
    printf("\nMatrix after left shifting the row elements:");
    for (i = 0; i < 3; i++)
    {
        printf("\nThe %d row elements: ", i);
        for (j = 0; j < 4; j++)
            printf("\t%d", p[i][j]);
    }
    return 0;
}

/* Function for left shifting of the rows */
void swap(int *p)
{
    int k, i, j, tt, t;
    for (k = 0; k < 3; k++) /* 4 rows to be shifted */
    {
        for (i = 0; i < 1; i++) /* shifting done twice */
        {
            t = *(p + k * 5 + 0);
            for (j = 0; j <= 3; j++)
            {
                tt = *(p + k * 5 + j);
                *(p + k * 5 + j) = *(p + k * 5 + j + 1);
                *(p + k * 5 + j + 1) = tt;
            }
            *(p + k * 5 + j) = t;
        }
    }
}
```

## 第十五章

### 字符串

### [A] 以下程序的输出将是什么？

```c
(a) #include <stdio.h>
int main()
{
    char c[2] = "A";
    printf("%c\n", c[0]);
    printf("%s\n", c);
    return 0;
}
```

输出：
A
A

```c
(b) #include <stdio.h>
int main()
{
    char s[] = "Get organised ! learn C!!";
    printf("%s\n", &s[2]);
    printf("%s\n", s);
    printf("%s\n", &s);
    printf("%c\n", s[2]);
    return 0;
}
```

输出：
t organised ! learn c !!
Get organised ! learn c !!

