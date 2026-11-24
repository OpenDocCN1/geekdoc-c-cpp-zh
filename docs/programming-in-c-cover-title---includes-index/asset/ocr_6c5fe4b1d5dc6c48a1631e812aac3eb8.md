2. When the individual elements of an array are passed to the function one by one, the complete array will never be available to the called function for processing at a time. The called function will always have a piecemeal array.

The code segments listed in Program 5-14 illustrate the passing of array elements one by one.

| Line | Prog 5-14a.c | Prog 5-14b.c | Output window |
| :--- | :--- | :--- | :--- |
| 1 | //Individual elements of array passed | //Individual elements of array passed | Enter the no. of elements 5 |
| 2 | // by value | // by reference | Enter elements of array |
| 3 | #include<stdio.h> | #include<stdio.h> | 2 |
| 4 | int sum_array(int,int); | int sum_array(int*,int*); | 4 |
| 5 | void main() | void main() | 5 |
| 6 | { | { | 7 |
| 7 | int arr[10], nle, i.c, sum=0; | int arr[10], nle, i.c, sum=0; | 1 |
| 8 | printf("Enter the no. of elements\n"); | printf("Enter the no. of elements\n"); | Sum is 19 |
| 9 | scanf("%d",&nle); | scanf("%d",&nle); | Remarks: |
| 10 | printf("Enter elements of array\n"); | printf("Enter elements of array\n"); | • Iteration is used to pass |
| 11 | for(i=0;i<nle;i++) | for(i=0;i<nle;i++) | the elements of the array |
| 12 | scanf("%d",&arr[i]); | scanf("%d",&arr[i]); | one by one |
| 13 | for(i=0;i<nle;i++) | for(i=0;i<nle;i++) | • Number of iterations re- |
| 14 | { | { | quired to pass n elements |
| 15 | sum=sum_array(arr[i],sum); | sum=sum_array(&arr[i],sum); | of an array to a function |
| 16 | } | } | is n |
| 17 | printf("Sum is %d".sum); | printf("Sum is %d".sum); | |
| 18 | } | } | |
| 19 | int sum_array(int element, int sum) | int sum_array(int* element, int sum) | |
| 20 | { | { | |
| 21 | return sum+element; | return sum*element; | |
| 22 | } | } | |

Program 5-14 | A program that illustrates the passing of an array element by element

Passing entire array at a time is a preferred way of passing arrays to functions. The entire array is always passed by reference.
The following sections describe the passing of one-dimensional and multi-dimensional arrays to functions.

# 5.3.1.1.4.1 Passing One-dimensional Arrays to Functions

The syntactic rules to pass one-dimensional arrays to a function are as follows:

+   1. The actual argument in the function call should only be the name of the array without any subscript.
+   2. The corresponding formal parameter in the function definition must be of array type or pointer type (i.e. pointer to the first element of the array). If a formal parameter is of array type, it will be implicitly converted to pointer type.
+   3. The corresponding parameter type in the function declaration should be of array type or pointer type.